# [레퍼런스] 01 주문 포인트 적용 API

체크리스트의 각 항목이 실제로 어떤 사고에서 나왔는지. 모든 URL 은 본문을 확인한 것입니다.

---

## D. 잔액 차감 (lost update)

**올리브영 - 올영세일 선착순 쿠폰, 미발급 0%를 향한 여정**
<https://oliveyoung.tech/2025-12-15/fcfs-coupon/>

2025년 6월 올영세일에서 고객에게는 발급 성공 응답을 보냈는데 워커가 실제 처리에 실패했습니다.
미발급률 0.014%(1만 건당 1.4건). 원인은 Redis GET 과 INCR 을 따로 실행해 원자성이 깨진 것.
Lua 스크립트는 정확도 100%였지만 성능 21% 저하로 기각하고, 프론트 선차감 + 롤백 + 이중 카운터로 0% 달성.

> 정확성과 성능은 교환 관계이고, **어디까지 포기할지가 요구사항**이라는 점이 중요합니다.

**토스 - 은행 최초 코어뱅킹 MSA 전환기**
<https://toss.tech/article/slash23-corebanking>

"계좌 단위 현재 잔액 데이터에 대해서만 고유하게 Row Locking" + 대기 시 재시도와 타임아웃.
**락 범위를 넓게 잡으면 데드락과 성능 저하로 번진다**는 것을 명시합니다.

**AWS - DynamoDB US-EAST-1 장애 (2025-10-19)**
<https://aws.amazon.com/message/101925/>

계획 신선도 검사를 **긴 작업의 시작 시점에 단 한 번만** 했습니다. 원문:
"The check that was made at the start of the plan application process ... was stale by this time."
지연됐던 프로세스가 옛 계획으로 최신을 덮어썼고, 정리 작업이 그걸 삭제하며 엔드포인트 IP 가 전부 사라졌습니다.

---

## E. 멱등성

**Airbnb - Avoiding double payments in a distributed payments system**
<https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb>

SOA 전환 후 연결 끊김/타임아웃 시 성공인지 실패인지 구분할 수 없게 됐습니다.
Orpheus 라이브러리로 요청당 멱등키 + Pre-RPC(의도 기록) / RPC(DB 작업 금지) / Post-RPC(결과 기록)
3단계를 각각 원자 트랜잭션으로 처리. 결제 정합성 five nines.

**결정적인 조항 하나**: 멱등성 데이터는 **오직 master DB 에서만** 읽고 씁니다.
replica lag 몇 초가 이미 완료된 결제를 미실행으로 보이게 해 재실행시킬 수 있기 때문입니다.

**멱등 응답 계약 4종 - 회사마다 선택이 다릅니다**

| 회사 | 같은 키 재요청 시 | 파라미터가 다르면 | 진행 중이면 |
|---|---|---|---|
| [Stripe](https://docs.stripe.com/api/idempotent_requests) | 첫 응답을 **500 포함** 그대로 재생. 24시간 후 pruning | 에러 | 저장 안 함 (재시도 가능) |
| [토스페이먼츠](https://docs.tosspayments.com/blog/what-is-idempotency) | 검증 키 = 멱등키 + API 키 + 주소 + 메서드 조합 | `422` | `409` |
| [GoCardless](https://gocardless.com/blog/idempotency-keys) | 재생하지 않고 **`409` + `conflicting_resource_id`** | - | - |
| [AWS](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) | `ResourceAlreadyExists` 가 아니라 **의미적으로 동등한 응답** | validation error | - |

Stripe 와 GoCardless 가 정반대 선택을 했다는 점을 보세요.
**정답이 하나가 아니고, 그 선택이 프론트엔드의 복잡도를 결정합니다.**

AWS 는 추가로 "토큰 기록과 자원 생성이 반드시 하나의 ACID 단위"여야 하고, 토큰을
**자원 수명 + 유예기간**만큼 보관해야 자원 삭제 뒤 늦게 온 재시도도 계약을 지킨다고 명시합니다.

---

## F. 동시 요청

**incident.io - Building Workflows, Part 2**
<https://incident.io/blog/building-workflows-part-2>

"존재하는지 조회 -> 없으면 생성" 패턴은 조회와 삽입 사이 간극 때문에 둘 다 통과합니다.
`once_for` 컬럼에 unique index 를 걸어 **애플리케이션이 아니라 Postgres 가 충돌을 판정**하게 했습니다.

---

## G. 부분 실패와 트랜잭션 경계

**우아한형제들 - 결제는 계속된다: 결제 담당자가 장애에 대응하는 방법**
<https://techblog.woowahan.com/15236/>

PG 에서는 승인이 났는데 시스템에는 기록되지 않는 "고아 승인". 원문 그대로
"실제로 돈이 출금되는 경우도 발생합니다". 해법은 결제 상태를 실시간 조회해 **1시간 이내 자동 취소**.

**Twilio - Billing Incident Post-Mortem (2013-07-18)**
<https://twilio.com/en-us/blog/billing-incident-post-mortem-breakdown-analysis-and-root-cause-html>

Redis master 가 잔액 데이터를 날리고 read-only 로 뜨자, 잔액이 0 으로 보여 자동충전이
카드를 반복 청구했습니다. 잔액을 못 쓰니 계속 청구. 고객 1.4% 영향.
추가한 fail-safe: **"잔액을 읽거나 쓸 수 없으면 카드를 청구하지도, 계정을 정지하지도 않는다."**

> 외부 부수효과는 성공하는데 내부 상태 쓰기가 실패하는 조합. `debugging/03-partial-failure` 와 같은 구조입니다.

**Slack - Data Consistency Checks**
<https://slack.engineering/data-consistency-checks/>

실제로 발견된 드리프트들: 필수인 첫 공개 채널 없이 생성된 팀, 장애 후 남은 고아 가입 행,
1만 행당 1행이 잘못 삽입되는 현상. scan/detect/repair 프레임워크를 1급 운영 도구로 구축했습니다.

> **부분 실패는 "탐지 가능한가"가 요구사항입니다.** 지문에는 절대 안 나옵니다.

---

## 데드락 (락 범위를 넓게 잡았을 때)

**Mercari - デッドロックおじさん戦記**
<https://engineering.mercari.com/blog/entry/2017-12-18-deadlock/>

판매자와 구매자 두 user 행을 한 트랜잭션에서 갱신하는데 순서를 통제하지 않아,
A 가 B 에게서 사는 동시에 B 가 A 에게서 사면 데드락. 해법은 "id などの絶対値で sort".

---

## 이 문제와 연결된 디버깅 박스

| 체크리스트 구획 | 박스 |
|---|---|
| D 잔액 차감 | [`debugging/01-lost-update`](https://github.com/junhyeong9812/debugging/tree/main/01-lost-update) |
| E 멱등성, F 동시 요청 | [`debugging/02-toctou-idempotency`](https://github.com/junhyeong9812/debugging/tree/main/02-toctou-idempotency) |
| G 부분 실패 | [`debugging/03-partial-failure`](https://github.com/junhyeong9812/debugging/tree/main/03-partial-failure) |
