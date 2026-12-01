---
title: "OWASP A01 Broken Access Control 실습 (Juice Shop)"
date: 2026-11-20
tags:
  - security
  - owasp
  - broken-access-control
  - idor
  - juice-shop
  - web-security
target: "OWASP Juice Shop (Express ^4.22.1)"
---

# OWASP A01:2021 Broken Access Control 실습

> OWASP Juice Shop을 대상으로 접근 통제 취약점을 직접 재현한 기록. 핵심 결론은 **인증(Authentication)은 되는데 인가(Authorization)가 빠지면 뚫린다**는 것.

## 1. Broken Access Control이란

접근 통제는 로그인한 사용자가 자기 권한 안에서만 행동하도록 막는 장치다. 이게 깨지면 사용자가 원래 접근하면 안 되는 자원이나 기능에 접근할 수 있다. OWASP Top 10에서 수년째 1위.

| 형태 | 설명 |
|---|---|
| 수직 권한 상승 | 일반 사용자가 관리자 기능에 접근 |
| 수평 권한 상승 (IDOR) | 내 것이 아닌 다른 사용자의 데이터에 접근 |
| 기능 수준 미인증 | 로그인 안 했는데 관리자 URL 직접 입력으로 접근 |
| 강제 브라우징 | 메뉴에 노출 안 된 숨은 경로를 직접 호출 |

## 2. 실습 단계와 결과

### 작업 1. 로그인 없이 관리자 페이지 접근

- 시도: 익명 상태에서 `/#/administration` 직접 이동
- 결과: **403 "You are not allowed to access this page!"**
- 해석: Angular 라우트 가드가 막음. 겉보기엔 안전해 보이지만 이건 **프론트엔드(브라우저 측) 차단**일 뿐이다. 실제 데이터는 백엔드가 내준다.

### 작업 2. 사용자 목록 API 직접 호출

- 시도: `GET /api/Users` 를 토큰 없이 호출
- 결과: **401 "UnauthorizedError: No Authorization header was found"**
- 해석: 이 엔드포인트는 서버가 인증을 검증한다. **모든 API가 취약한 게 아니다.** 검증이 빠진 특정 지점이 취약점이 된다.

### 작업 3. 남의 장바구니 조회 (IDOR) — 진짜 취약점

재현 절차:

1. 테스트 계정 생성 → `POST /api/Users` (id 26, role customer, HTTP 201)
2. 로그인 → `POST /rest/user/login` 으로 JWT 토큰과 내 장바구니 ID(bid 6) 발급
3. 내 토큰을 그대로 들고 `GET /rest/basket/:id` 를 id만 바꿔 호출

결과:

| 바구니 ID | 소유자 UserId | 내 것 | HTTP | 노출 내용 |
|---|---|---|---|---|
| 6 | 26 | O | 200 | 빈 바구니 (정상) |
| 1 | 1 | X | 200 | Apple Juice, Orange Juice, Eggfruit Juice |
| 2 | 2 | X | 200 | Raspberry Juice |
| 3 | 3 | X | 200 | Raspberry Juice |

ID 숫자만 1, 2, 3으로 바꿨을 뿐인데 다른 사용자들의 장바구니가 그대로 조회됐다.

## 3. 근본 원인

서버의 `/rest/basket/:id` 핸들러가:

- 유효한 JWT 토큰이 있는가 → **검증함** (그래서 작업 2의 비로그인 호출은 401)
- 이 바구니가 요청자 소유인가 → **검증 안 함**

즉 **인증은 하는데 인가를 안 한다.** 이게 Broken Access Control의 핵심이자 IDOR의 교과서적 사례다.

### 세 작업의 대비

- 작업 1: 관리자 화면 → 프론트 가드 403 (눈가림, 보안 아님)
- 작업 2: 사용자 목록 API → 서버 401 (인증은 검증)
- 작업 3: 장바구니 API → 소유권 미검증 → 뚫림 (진짜 취약점)

## 4. 방어 방법

```js
// 취약: 토큰만 확인하고 바구니를 내줌
app.get('/rest/basket/:id', verifyToken, (req, res) => {
  Basket.findByPk(req.params.id)...  // 소유권 검사 없음
});

// 안전: 요청자 == 바구니 소유자 확인
app.get('/rest/basket/:id', verifyToken, (req, res) => {
  Basket.findByPk(req.params.id).then(basket => {
    if (basket.UserId !== req.user.id) return res.sendStatus(403); // 핵심
    ...
  });
});
```

핵심 원칙:

- 모든 자원 조회/수정 요청에서 **요청자 신원과 자원 소유자를 대조**한다.
- 접근 통제는 **서버에서** 한다. 프론트 라우트 가드는 UX일 뿐 보안이 아니다.
- 순차 ID(1, 2, 3) 대신 UUID를 쓰면 공격 난이도는 올라가지만 그것만으로는 방어가 아니다. 소유권 검증이 본질이다.
- 기본 거부(deny by default) 원칙. 명시적으로 허용된 경우만 통과시킨다.

## 5. 탐지 관점 (EDR / 로그 분석과 연결)

- 같은 토큰/세션이 **짧은 시간에 여러 자원 ID를 순차적으로 조회**하는 패턴 (1, 2, 3, 4...)
- 한 사용자가 평소 접근하지 않던 다른 사용자 소유 자원에 200 응답을 받는 경우
- 403/401이 연속되다가 갑자기 200으로 바뀌는 흐름
- OpenSearch 등에서 `userId`와 `resourceOwnerId` 불일치 이벤트를 상관분석

## 6. 메모

- 작업 3a 회원가입 응답이 `role` 필드를 그대로 되돌려줌 → 가입 시 `role: admin` 주입(Mass Assignment)으로 수직 권한 상승 가능성. 작업 1에서 막힌 관리자 페이지를 이 방법으로 뚫는 후속 실습 가능.
- 테스트 계정: `idor-test-1795144319272@test.local` (실습용 임시 계정)
