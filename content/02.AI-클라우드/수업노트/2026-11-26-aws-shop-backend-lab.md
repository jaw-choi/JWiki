---
title: AWS 쇼핑몰 백엔드 실습 정리 (Part 03 ~ 07)
date: 2026-11-26
tags: [aws, rds, postgresql, fastapi, redis, pitr, upgrade, cloudformation, iac, security]
---

> 쇼핑몰 백엔드를 **만들고**(Part 03·04), 장애와 변경으로부터 **지키고**(Part 05·06), 같은 환경을 **코드로 재현**(Part 07)한 하루 기록.
> 계정 ID, 엔드포인트 일부, 비밀번호는 모두 가렸다.

## 아키텍처

```
[나] ──Session Manager──▶ [EC2 (Amazon Linux 2023)]
                              ├─ FastAPI (uvicorn, 127.0.0.1:8000)   설정: ~/shop/.env (600)
                              ├──▶ [RDS PostgreSQL :5432]  TLS verify-full, 앱 계정 shop_app
                              └──▶ [Redis :6379]           Docker, 127.0.0.1 바인딩
```

- 리전: ap-northeast-2 (서울)
- DB: `db.t4g.micro`, Single-AZ, 비공개, 자동 백업 7일
- 계정 분리: 관리자 `postgres` / 앱 `shop_app` (최소 권한)

---

## Part 03 — FastAPI · PostgreSQL API

**한 일**
- venv 생성, `.env` 권한 600, `main.py` 작성 → `py_compile` 통과
- API는 `127.0.0.1`로만 바인딩 (보안 그룹 추가 개방 없음)

**결과**

| 요청 | 응답 | 비고 |
|---|---|---|
| `GET /health` | 200 `{"db":"ok"}` | 연결 풀 정상 |
| `POST /orders` qty 2 | **201** | 재고 100 → 98 |
| `POST /orders` qty 0 | **422** | Pydantic `gt=0` |
| `POST /orders` qty 1000 | **409** | `stock >= qty` 조건부 UPDATE |

- 실패 요청(422·409) 후 `stock / orders / order_items`가 그대로 → **트랜잭션 롤백 확인**

**의의**
- 프론트가 DB에 직접 붙지 않음 → DB 자격 증명 비노출
- 입력 검증 · 파라미터 바인딩(SQL Injection 차단) · 최소 권한 · 트랜잭션을 API 계층에 모음

---

## Part 04 — Redis 캐시 · 성능 · 장애 대응

**한 일**
- Docker 설치, `redis:7-alpine`을 `-p 127.0.0.1:6379:6379`로 실행 → `ss`로 외부 미노출 확인
- `.env` `CACHE_ENABLED=1` 후 재시작

**결과**

| 항목 | 결과 |
|---|---|
| MISS → HIT | 1회차 `postgresql`, 2회차 `redis` |
| TTL | SETEX 30초, 만료 후 `TTL=-2` → 다음 조회 MISS |
| 무효화 | 가격 PATCH → `EXISTS 1→0` → 새 가격 35000 즉시 반영 |
| Redis 중단 | 조회 200(DB 우회, 약 5ms), 주문 201 |

| 200회 조회 | 캐시 OFF | 캐시 ON |
|---|---|---|
| 평균 ms | 3.75 | 1.88 |
| P95 ms | 4.06 | 2.29 |
| HIT 비율 | 0.0 | 1.0 |

(1회 측정 실측값. 개선 폭을 단정하지 않음)

**의의**
- DB = 원본, 캐시 = 재생성 가능한 사본
- "캐시가 틀리거나 죽어도 결과가 틀리지 않게": 커밋 후 DEL, TTL, `try/except` + 0.3초 timeout 우회
- 인증 없는 Redis가 외부에 열리면 실제 침해 경로가 됨 → loopback 바인딩

---

## Part 05 — RDS 백업 · 스냅샷 · PITR

**타임라인 (UTC)**

| 시각 | 이벤트 |
|---|---|
| 03:09 | 수동 스냅샷 `shop-before-incident` |
| 03:15:48 | 사고 직전 시각 기록 (**복구 목표**, KST 12:15:48) |
| ~03:16 | `UPDATE products SET price=0;` (WHERE 누락) → `UPDATE 3` |
| 03:22 | LatestRestorableTime이 목표 시각을 넘음 (약 6분 대기) |
| 03:23:53 | PITR 시작 → `shop-pitr` |
| 03:34:38 | `shop-pitr` available (약 11분) |
| 04:36:39 | `.env` DB_HOST 전환 + 캐시 삭제 + API 재시작 |

**미션 표**

| 시점 | Keyboard | Mouse | Monitor | 주문 |
|---|---|---|---|---|
| 사고 직전 | 35000 / 재고 95 | 20000 / 50 | 200000 / 20 | 3 |
| 사고 직후 | **0** | **0** | **0** | 3 |
| PITR 복구 후 | 35000 / 95 | 20000 / 50 | 200000 / 20 | 3 |
| 쓰기 재개 후 | 재고 94 | | | 4 |

- RPO: 0건 (사고 전에 쓰기 중지)
- 스냅샷 복원(`shop-snapshot-test`)도 같은 결과 → 03:09~03:15 사이 쓰기가 없었기 때문. 주문이 있었다면 스냅샷 쪽은 손실

**의의**
- Multi-AZ는 사람의 실수(논리 오류)를 복제할 뿐 막지 못함 → 백업/PITR이 별도로 필요
- PITR은 **새 DB**를 만든다 → 엔드포인트 전환·캐시 무효화까지가 복구
- WAL 업로드 주기(약 5분) 때문에 최근 몇 분은 즉시 복원 불가 → RTO에 포함

---

## Part 06 — 메이저 버전 업그레이드 리허설 (shop-pitr)

**사전 점검**
- 현재 16.16 → 대상 `17.12`, `18.7` 중 **17.12** 선택 (한 단계씩)
- 파라미터 그룹 `default.postgres16` → `default.postgres17`
- `db.t4g.micro` 17.12 지원 확인
- 확장 `plpgsql`만, 준비된 트랜잭션 0, 복제 슬롯 0
- 기준선: products 3 / orders 4 / order_items 4

**RDS Events (UTC)**

| 시각 | 이벤트 |
|---|---|
| 04:51:55 | API 중지 (쓰기 중지) |
| 04:52:33~04:55:36 | 스냅샷 `shop-pre-upgrade` (롤백 수단) |
| 04:57:08~10 | pre-check 통과 |
| **04:57:12** | DB shutdown |
| **05:00:58** | accepting connections |
| 05:01:12 | upgrade complete `16.16.R1 → 17.12.R1` |
| 05:06:51 | API 재개 |

- DB 다운타임 **약 3분 46초**, 서비스 중단 **약 15분**

**사후 검증**

| 항목 | 전 | 후 |
|---|---|---|
| version() | 16.16 | **17.12** |
| 건수 | 3 / 4 / 4 | 3 / 4 / 4 |
| API | 200 | 200, MISS→HIT, 주문 201, 재고 초과 409 |

- `ANALYZE` 실행 (pg_upgrade는 통계를 옮기지 않음)
- psql 기존 연결 끊김 → 자동 재접속 확인

**변경계획서 요약**
- 승인 기준: version 17.x, 데이터 일치, health/조회/주문/409 정상
- 롤백 기준: pre-check 실패·이벤트 오류·데이터 불일치·API 오류 → `shop-pre-upgrade`를 `shop-rollback`으로 복원 후 엔드포인트 교체

**의의**
- 되돌릴 수 없는 작업 앞에는 "되돌릴 방법"(스냅샷)을 먼저 만든다
- 운영 원본이 아니라 복구본에서 리허설 → 실제 다운타임을 근거로 계획
- `available` 하나로 판단하지 않고 버전·이벤트·데이터·API로 교차 검증

---

## Part 07 — CloudFormation

### 기본 연습
1. `template.yaml`(VPC) 작성 → `validate-template` 통과
2. 비공개 S3 버킷 업로드 → **S3 URI / ARN / 객체 URL** 비교, 익명 접근 **403** 확인
3. 객체 URL로 스택 생성 → CREATE_COMPLETE, Outputs `VpcId`
4. 서브넷 추가 v2 → Change Set `add-subnet` 생성 (실행 전 검토)
5. 스택 삭제 → `describe-vpcs` 결과 `InvalidVpcID.NotFound`로 실제 삭제 검증

### 실습 환경 배포 (`shop-lab`)
- 배포 전 점검: RDS 16.15 available ✅ / **VPC 할당량 5/5 꽉 참** → 연습 스택 삭제로 자리 확보 (VpcLimitExceeded 사전 차단)
- 콘솔 업로드 → `cf-templates-…` 버킷 자동 생성
- 제출 05:23:02 → CREATE_COMPLETE 05:32:01 (약 9분)

| 순서 | 완료 시각 | 리소스 |
|---|---|---|
| 1 | 05:23:10 | Secrets 2개 (의존성 없음) |
| 2 | 05:23:20~29 | VPC → IGW, 서브넷, SG |
| 3 | 05:23:31~34 | IAM Role, SG 규칙, 라우팅, DB 서브넷 그룹 |
| 4 | 05:25:42 | Instance Profile (IAM 전파) |
| 5 | 05:31:15 | RDS (약 8분) |
| 6 | 05:31:30 | EC2 (DB 주소 `!GetAtt` 필요 → RDS 이후) |

**의의**
- 오전 내내 손으로 만든 환경을 파일 하나로 9분 만에 재현
- `!Ref`/`!GetAtt` 관계 = 생성 순서 (삭제는 역순)
- 템플릿이 만드는 것(AWS 리소스) / UserData가 만드는 것(서버·DB 내부) / 사람이 하는 것(운영)을 구분

---

## 전체를 관통하는 교훈

1. **증거 기반 판단** — 모든 단계에서 이전 → 작업 → 이후 값을 기록·비교
2. **다층 방어** — 네트워크(loopback, SG) · 인증(Secrets, TLS) · 권한(최소 권한) · 입력 검증 · 트랜잭션 · 백업
3. **실패를 전제로 한 설계** — 캐시 장애, 사람 실수, 업그레이드 실패마다 정해진 우회·복구 경로
4. **운영 순서** — 쓰기 중지 → 백업 → 변경 → 검증 → 전환/재개 (Part 05·06 공통)
5. **보안 관점** — 노출된 Redis, 평문 비밀번호, 과도한 DB 권한, 미패치 버전은 실제 침해 원인. Juice Shop이 공격자 시점이라면 오늘은 방어자·운영자 시점

## 트러블슈팅 메모 (실제로 겪은 것)

| 증상 | 원인 | 조치 |
|---|---|---|
| SQL 입력 시 `command not found` | psql이 아니라 셸에 입력 | 프롬프트 `shop=>` 확인 |
| curl `HTTP 000` | Uvicorn 종료 상태 | 서버 창 확인 후 재시작 |
| 새 세션 psql `host=port=5432` 오류 | `$DB_HOST`가 이전 세션 변수 | `.env`에서 다시 읽기 |
| `password authentication failed` | 비밀번호 오입력 | 재입력 (네트워크·TLS는 정상) |
| 콘솔 스냅샷 상태가 계속 "생성 중" | 페이지 미갱신 | CLI `wait`/새로고침으로 확인 |
| `Latest restorable time` < 목표 | WAL 업로드 주기 | 5분 대기 루프 |
| VPC 할당량 5/5 | 계정 기본 한도 | 불필요 스택 삭제 후 배포 |

## 남은 자원 / 정리 체크리스트

- [ ] `shop-lab` 스택 (미션 완료 후 삭제)
- [ ] `shop-pitr` (17.12), `shop-snapshot-test`
- [ ] 오전 EC2 / `shop-db`
- [ ] 수동 스냅샷 `shop-before-incident`, `shop-pre-upgrade`
- [ ] S3 `shop-cfn-templates-…`, `cf-templates-…` (용량 작음)
- [ ] 청구 대시보드 확인

## 다음 계획

### 단기 (오늘~이번 주)
1. **Part 07 장애 대응 미션 0~5** — 계층별(접속 → 프로세스 → 로그 → 네트워크 → 인증 → 권한 → 캐시) 증거 수집, 한 번에 하나씩 수정, 장애별 포스트모템 작성
2. **도전 미션** — C4 동시 주문(재고 1에 2건), C5 템플릿에서 근본 원인 찾기, C6 재발 방지(알람·체크 스크립트)
3. **자원 정리** — 위 체크리스트 순서대로, 삭제 후 CLI로 실제 삭제 검증

### 중기 (보안 심화)
4. **비밀 관리** — `.env` 평문 비밀번호 → 앱이 Secrets Manager에서 직접 읽기, 자동 교체(rotation)
5. **로그·탐지** — CloudTrail(누가 SG/RDS를 바꿨나), RDS 로그 → CloudWatch, 실패 로그인 알람 → Wazuh 연동
6. **IaC 보안 점검** — `cfn-lint`, `checkov`/`cfn-nag`로 템플릿 정적 분석 (공개 SG, 암호화 누락 탐지)
7. **앞단 보호** — API 앞에 ALB + WAF, 인증·인가(JWT), rate limit(Redis)

### 포트폴리오
8. 이 문서 + Part 07 포스트모템을 묶어 "장애 대응·복구 경험"으로 정리 (아키텍처 그림, ERD, 측정값, 타임라인, 업그레이드 전후 검증표)

<!-- nav -->
---

← [[02.AI-클라우드/수업노트/2026-11-25|2026-11-25 AWS 수업 정리]] · [[02.AI-클라우드/수업노트/index|목차]] · [[02.AI-클라우드/수업노트/2026-11-26-shop-lab-incident-report|쇼핑몰 장애 대응 보고서 (Part 07 shop-lab)]] →
