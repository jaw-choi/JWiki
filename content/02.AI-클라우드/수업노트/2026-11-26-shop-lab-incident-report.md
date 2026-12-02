---
title: 쇼핑몰 장애 대응 보고서 (Part 07 shop-lab)
date: 2026-11-26
tags: [postmortem, incident, aws, rds, postgresql, fastapi, redis, cloudformation, troubleshooting]
---

# 쇼핑몰 장애 대응 보고서 (Part 07 · shop-lab)

> 넘겨받은 쇼핑몰에서 "상품이 안 보여요 / 주문이 안 돼요" 신고 → 증거 수집 → 원인 확정 → 최소 변경 복구 → 데이터 검증.
> 원칙: ① 증상부터 기록 ② 아래 계층부터 ③ 한 번에 하나만 ④ 고친 뒤 반드시 확인.
> 비밀번호·토큰은 기록하지 않았고, 비교는 길이·해시로만 했다. 계정 ID 일부는 가렸다.

## 요약

| 항목 | 값 |
|---|---|
| 환경 | CloudFormation `shop-lab` (ScenarioCode S9), 서울 리전, 리소스 이름 `test-` |
| 조사 시작 | 2026-11-26 06:14:45 UTC (15:14:45 KST) |
| 필수 미션 완료 | 06:52:44 UTC (15:52:44 KST), 약 38분 |
| 도전 미션 완료 | 07:08:03 UTC (16:08:03 KST) |
| 장애 수 | 4건 (네트워크 · 인증 · DB 권한 · 캐시) |
| 데이터 손실 | 없음 (실패 요청은 모두 트랜잭션 롤백) |

```
[나] ──SSM──▶ [EC2 test-shop-api 10.0.1.46]
                 ├─ shop-api (FastAPI, systemd)  ~/shop/.env
                 ├──▶ [RDS test-shop-db 10.0.12.197:5432]  ← #1 SG · #2 암호 · #4 권한
                 └──▶ [Redis :6379 shop-redis]             ← #3 컨테이너
```

## 장애 타임라인 (UTC)

| 시각 | 이벤트 |
|---|---|
| 05:32:01 | 스택 CREATE_COMPLETE |
| 05:33:04 | shop-redis 종료 (시작 3초 후, Exit 0) |
| 05:32~ | shop-api 재시작 반복 (PoolTimeout) |
| 06:14:45 | 조사 시작 |
| 06:29:48 | #1 조치: DB SG 5432 허용 추가 |
| 06:29:55 | DB 초기화(shop-db-init) 자동 완료 — #1이 막고 있던 것 |
| 06:30:04 | TCP 5432 검사 124 → 0 |
| 06:30:27 | #1 조치: 잘못된 5433 규칙 제거 |
| 06:31:22 | #2 노출: `password authentication failed` |
| 06:34:35 | #2 조치: `.env` DB_PASSWORD 교체 (백업 `.env.bak-pw`) |
| 06:34:52 | 앱 startup complete |
| 06:35:23 | `/health` 200 |
| 06:44:13 | #3 확인: 두 번째 조회도 postgresql |
| 06:44:27 | #4 재현: 주문 500 |
| 06:47:36 | #4 조치: `GRANT INSERT ON order_items TO shop_app` |
| 06:47:52 | 주문 201 |
| 06:49:32 | #3 조치: `docker start shop-redis` |
| 06:49:51 | 두 번째 조회 `redis` |
| 06:50:07 | #3 조치: 재시작 정책 `unless-stopped` |
| 06:52:44 | 5단계 데이터 검증 완료 |

---

## 장애 #1 — DB 보안 그룹 포트 오류 (네트워크)

| 항목 | 내용 |
|---|---|
| 발생 시각 | 배포 직후 05:32 UTC부터 / 확인 06:14:45 UTC (15:14 KST) |
| 증상 | API 전체 불가. `shop-api`가 `activating (auto-restart)`, `status=3` 반복 |
| 실행한 명령 | `systemctl status shop-api` · `journalctl -u shop-api` · `timeout 5 bash -c "echo >/dev/tcp/$DB_HOST/5432"` · `aws ec2 describe-security-groups --filters Name=group-name,Values=test-shop-db-sg` |
| 증거 | `psycopg_pool.PoolTimeout: pool initialization incomplete after 30.0 sec` → `Application startup failed` / TCP 검사 **124** / DB SG 인바운드 **tcp 5433** ← test-shop-ec2-sg (RDS는 5432) |
| 원인 | **네트워크 계층**. DB SG가 PostgreSQL 포트 5432가 아닌 5433을 허용 → 패킷 drop → timeout. DB 초기화(테이블·shop_app 생성)도 함께 막힘 |
| 조치 | `authorize-security-group-ingress` tcp 5432 소스 test-shop-ec2-sg (06:29:48) → 검증 → `revoke` 5433 (06:30:27). 0.0.0.0/0은 열지 않음 |
| 정상화 확인 | 06:30:04 TCP **0** / 06:29:55 shop-db-init 완료 / 오류 메시지가 timeout → 인증 오류로 바뀜 |
| 재발 방지 | 템플릿 155~156행 `!If [FaultSg, 5433, 5432]` → `5432` 고정. 배포 후 TCP 체크 스크립트. RDS `Endpoint.Port`와 SG 포트 일치 검사 |

## 장애 #2 — `.env` 비밀번호 불일치 (인증)

| 항목 | 내용 |
|---|---|
| 발생 시각 | 배포 시점부터 (#1에 가려짐) / 노출 06:31:22 UTC (15:31 KST) |
| 증상 | #1 수정 후에도 앱 재시작 반복 |
| 실행한 명령 | `journalctl` · `.env` 값과 Secrets Manager 값을 **길이·SHA-256 앞 12자리·일치 여부**로만 비교 · `systemctl status shop-db-init` |
| 증거 | `FATAL: password authentication failed` / env len **21**, secret len **20**, EXACT MATCH **no**, env = secret + 1자 / shop-db-init `ALTER ROLE` 완료 (DB 쪽은 secret 값) |
| 원인 | **인증 계층**. `.env` DB_PASSWORD 끝에 한 글자(`0`)가 붙어 있음 |
| 조치 | `cp -p .env .env.bak-pw` → DB_PASSWORD 한 줄만 secret 값으로 교체 (06:34:35) → `systemctl restart shop-api` (06:34:51) |
| 정상화 확인 | EXACT MATCH yes, 권한 600 유지 / 06:34:52 startup complete / 06:35:23 `/health` **200 `{"db":"ok"}`** |
| 재발 방지 | 템플릿 419행 `ENV_PW="$APP_PW"0` 삭제. 근본적으로 앱이 `.env` 복사본 대신 Secrets Manager에서 직접 읽기(교체·rotation 대응). 배포 후 해시 비교 체크 |

## 장애 #4 — order_items INSERT 권한 없음 (DB 권한)

| 항목 | 내용 |
|---|---|
| 발생 시각 | 재현 06:44:27 UTC (15:44 KST) |
| 증상 | 조회는 200, **주문만 500 Internal Server Error** |
| 실행한 명령 | `\dp` · `curl -si -X POST /orders` · `journalctl --since 06:44:20` |
| 증거 | `psycopg.errors.InsufficientPrivilege: permission denied for table order_items` / `\dp`: order_items `shop_app=r` (SELECT만) |
| 원인 | **DB 권한 계층**. 주문 트랜잭션의 3번째 문장(order_items INSERT) 권한 누락 |
| 조치 | `GRANT INSERT ON order_items TO shop_app;` (06:47:36) — 필요한 권한 하나만. postgres 계정 사용·ALL 부여는 하지 않음 |
| 정상화 확인 | `\dp` → `ar` / 06:47:52 주문 **201** (order_id 2), 재고 100→99, orders 1, order_items 1, 짝 없는 주문 0 |
| 데이터 영향 | 06:44:27 실패 주문은 롤백 → 재고·주문 변화 없음. 단, 시퀀스는 롤백되지 않아 order_id 1은 결번 |
| 재발 방지 | 템플릿 488·491~492행 → `GRANT SELECT, INSERT ON order_items` 고정. 배포 후 `has_table_privilege('shop_app','order_items','INSERT')` 체크. 주문 API 스모크 테스트 |

## 장애 #3 — Redis 컨테이너 중지 + 재시작 정책 없음 (캐시)

| 항목 | 내용 |
|---|---|
| 발생 시각 | 05:33:04 UTC 컨테이너 종료 / 증상 확인 06:44:13 UTC (15:44 KST) |
| 증상 | 같은 상품 2회 조회 모두 `"source":"postgresql"`. 고객 응답은 200 (겉보기 정상) |
| 실행한 명령 | `journalctl | grep -i cache` · `docker ps -a` · `docker inspect shop-redis` |
| 증거 | `cache read failed` / `cache write failed` / `cache invalidation failed` 7건 / `Exited (0)`, Started 05:33:01 → Finished 05:33:04 / **RestartPolicy=no** / 포트는 127.0.0.1:6379 |
| 원인 | **캐시 계층**. 즉시 원인: 컨테이너 정지. 근본 원인: 재시작 정책 없음 → 스스로 복구 불가 |
| 조치 | `docker start shop-redis` (06:49:32, PING → PONG) → `docker update --restart unless-stopped shop-redis` (06:50:07) |
| 정상화 확인 | 06:49:51 GET 1 postgresql → GET 2 **redis**, TTL 30, 재고 99 (최신값) / RestartPolicy=unless-stopped, docker enabled |
| 영향 | 앱의 try/except 우회로 고객 기능 영향 없음. 성능 저하와 무효화 실패(옛 값 노출 위험)만 존재 |
| 재발 방지 | 템플릿 440~443행(`docker run` 무정책 + `docker stop`) → 445행처럼 `--restart unless-stopped`. `redis-cli PING` 헬스체크·알람, 로그의 `cache .* failed` 카운트 알람 |

---

## 5단계 — 복구 검증

**기준값 (06:41:24 UTC, API 테스트 전)**: 재고 Keyboard 100 / Mouse 50 / Monitor 20, orders 0, order_items 0

| 검증 항목 | 성공 주문 (Mouse ×1, 06:52:01) | 재고 부족 주문 (Mouse ×1000, 06:52:19) |
|---|---|---|
| HTTP 상태 | **201** (order_id 3) | **409** |
| 상품 재고 | 50 → **49** | 49 (변화 없음) |
| orders | 1 → **2** | 2 (변화 없음) |
| order_items | 1 → **2** | 2 (변화 없음) |
| 짝 없는 주문 | 0 | 0 |

- 상품 1: 판매 수량 합계 1 = 재고 감소량 1 → 일치
- 실패 요청 5건(500×1, 422×2, 409×2) 모두 데이터 변화 없음 → 트랜잭션 정합성 유지
- 정상적인 오류: `/products/999` → 404, qty 0 → 422, qty 1000 → 409

## 도전 미션

### C5 근본 원인 — 템플릿 위치

| 장애 | 템플릿 | 장애 코드 |
|---|---|---|
| 스위치 | 44행 | `S9: {Sg: true, Pw: true, Redis: true, Grant: true, Ca/CacheKey/Ssm: false}` |
| #1 | 155~156행 | `FromPort/ToPort: !If [FaultSg, 5433, 5432]` |
| #2 | 419행 | `ENV_PW="$APP_PW"0` |
| #3 | 440~443행 | `docker run`(정책 없음) → `sleep 3` → `docker stop` |
| #4 | 488, 491~492행 | 기본 `GRANT SELECT ON order_items`, INSERT는 장애 OFF일 때만 |

S9에서 꺼진 Ca·CacheKey·Ssm 장애는 실제로도 나타나지 않음 (인증서·캐시 키·SSM 정상) → 진단 결과와 일치.
서버 수정은 응급 처치이며, 같은 템플릿으로 재배포하면 재발한다. 오늘은 스택 업데이트 금지 규칙에 따라 템플릿 수정은 제안으로만 기록.

### C4 동시 주문 (07:05:35 UTC)

| 항목 | 결과 |
|---|---|
| 준비 | Monitor 재고 20 → 1 (실험용) |
| 동시 요청 2건 | req2 **201**, req1 **409** |
| 결과 | 재고 **0** (음수 없음), orders +1, order_items +1 |
| 원복 | 재고 = 20 − 판매 1 = **19**, `product:3` 캐시 삭제 |

`UPDATE products SET stock=stock-%s WHERE id=%s AND active AND stock >= %s` 한 문장이 확인과 차감을 원자적으로 수행 → 행 잠금으로 두 번째 요청은 0행 → 409. "SELECT로 확인 후 UPDATE" 방식이었다면 둘 다 성공해 재고 −1이 될 수 있다. 요청 순서와 성공 순서는 무관(req2가 이김).

### C1 캐시 무효화 (07:06:32 UTC)

| 순서 | source | 가격 |
|---|---|---|
| 수정 전 | redis | 30000 |
| PATCH 35000 직후 | **postgresql** | **35000** |
| PATCH 30000 (원복) 직후 | postgresql | 30000 |

커밋 후 `DEL product:{id}` → 캐시가 살아 있어도 변경 직후 최신 값. #3 수정 전에는 무효화가 실패(06:47:52 로그)했으므로, 옛 값이 남아 있었다면 최대 TTL 30초 동안 잘못된 가격이 보일 수 있었다.

### C2 캐시 성능 비교 (bench.py, 200회)

| 측정 | 캐시 OFF (07:07:12) | 캐시 ON (07:06:50) |
|---|---|---|
| 평균 ms | 5.46 | **1.69** |
| P95 ms | 5.88 | **1.74** |
| HIT 비율 | 0.0 | 1.0 |

1회 측정 실측값이며 개선 폭을 단정하지 않는다. 측정 후 `CACHE_ENABLED=1` 원복·재시작, MISS→HIT 재확인 (07:07:39).

### C3 Redis 장애 대비

장애 #3 조치에서 `docker update --restart unless-stopped shop-redis` 적용 완료.

### C6 재발 방지 제안

| 장애 | 미리 알아차리기 | 막기 |
|---|---|---|
| #1 SG 포트 | 배포 직후 `/dev/tcp` 5432 체크, CloudWatch 알람(앱 재시작 횟수) | 템플릿 포트 고정, `cfn-lint`/`checkov`로 SG 규칙 점검, AWS Config 규칙 |
| #2 비밀번호 | 배포 후 `.env`↔Secret 해시 비교 스크립트, 로그 `password authentication failed` 알람 | 앱이 Secrets Manager 직접 조회, `.env`에 비밀번호 미저장, 자동 교체 |
| #4 권한 | `has_table_privilege` 체크 쿼리, 주문 API 스모크 테스트(배포 파이프라인) | 권한을 마이그레이션 코드로 관리, 리뷰 |
| #3 캐시 | `redis-cli PING` 헬스체크, 로그 `cache .* failed` 알람, HIT 비율 지표 | `--restart unless-stopped`, 운영은 ElastiCache(관리형) |
| 공통 | `systemctl` 상태 + `/health` + 주문 1건을 묶은 **배포 후 체크 스크립트** | IaC 변경은 Change Set 검토 후 배포 |

---

## 최종 상태 (07:08:03 UTC)

- shop-api `active`, shop-redis `Up` (unless-stopped)
- DB SG: tcp 5432 ← test-shop-ec2-sg 하나
- 재고 Keyboard 99 / Mouse 49 / Monitor 19, 가격 30000 / 20000 / 200000 (원래대로)
- orders 3, order_items 3, 짝 없는 주문 0
- `.env` 권한 600, 백업 `.env.bak-pw` 존재, `CACHE_ENABLED=1`
- 셸의 `PGPASSWORD` 등 비밀 변수 unset

## 교훈

1. **에러 단어가 계층을 알려 준다** — timeout(길 막힘) → authentication failed(열쇠 틀림) → permission denied(방 출입 불가) → cache failed(보조 창고 닫힘).
2. **장애는 겹쳐서 숨는다** — #1이 #2와 DB 초기화를 가렸고, #2가 #4를 가렸다. 하나 고치고 반드시 다시 확인해야 다음 장애가 보인다.
3. **최소 변경** — SG는 EC2 SG만, GRANT는 INSERT 하나만, `.env`는 한 줄만. 0.0.0.0/0이나 postgres 계정 사용 같은 "빠른 해결"은 보안 사고를 만든다.
4. **증거는 비밀을 노출하지 않고 모은다** — 비밀번호는 길이·해시로 비교, 화면 캡처에 남기지 않음.
5. **서버 수정은 응급 처치, 템플릿 수정이 재발 방지** — IaC 환경에서는 설계도가 근본 원인이다.

## 정리 예정 (8절)

- [ ] CloudFormation `shop-lab` 스택 삭제 → DELETE_COMPLETE 및 CLI로 실제 삭제 확인
- [ ] 직접 만든 리소스(스택이 모름): 오전 `shop-pitr`, `shop-snapshot-test`, 수동 스냅샷 `shop-before-incident`, `shop-pre-upgrade`
- [ ] 서울 리전 test- EC2·RDS·EBS·스냅샷 잔존 여부 확인, 청구 대시보드 확인

<!-- nav -->
---

← [[02.AI-클라우드/수업노트/2026-11-26-aws-shop-backend-lab|AWS 쇼핑몰 백엔드 실습 정리 (Part 03 ~ 07)]] · [[02.AI-클라우드/수업노트/index|목차]] · [[02.AI-클라우드/수업노트/2026-11-26|2026-11-26 AWS 수업 정리]] →
