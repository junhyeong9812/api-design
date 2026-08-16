# [레퍼런스] 06 환불 처리 API

---

## A. 멱등키를 쓰는데도 중복이 나는 경우

**Grab - Turbocharging GrabUnlimited with Temporal**
<https://engineering.grab.com/turbocharging-grabunlimited-with-temporal>

**이 항목의 정본입니다.** 멱등키를 이미 쓰고 있었는데도 혜택이 두 번 지급됐습니다.

핸들러가 (1) 멱등키 생성 (2) 혜택1 지급 (3) 혜택2 지급을 한 덩어리로 처리했는데,
3단계에서 실패하면 핸들러 전체가 SQS 로 재큐잉되어 **1단계부터 다시 시작하며 새 멱등키를 생성**했습니다.
Reward 시스템은 이걸 재시도로 인식하지 못해 혜택1을 두 번 지급했습니다. 원문:

"This generates a new idempotency key, meaning the Reward system wouldn't recognize the retry
and will award Benefits1 twice"

해법: Temporal 워크플로로 전환해 **activity 단위로 재시도**하게 하고 멱등키를 durable state 에 보관.
"If the 'AssignBenefits2' step fails ... it will restart directly from that step,
thus preventing the double awarding."

> **재시도 단위가 "핸들러 전체"면 이미 성공한 앞 단계가 다시 실행됩니다.**
> 환불처럼 여러 외부 호출이 이어지는 흐름에서 특히 위험합니다.

**Airbnb - Avoiding double payments in a distributed payments system**
<https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb>

**request-level 키와 entity-level 키를 구분**합니다.
환불처럼 "이 결제에 대한 환불은 하나"인 경우는 `payment-1234-refund` 같은
**결정적 entity-level 키**가 랜덤 UUID 보다 나을 수 있습니다.

Orpheus 라이브러리 구조: Pre-RPC(의도 기록) / RPC(DB 작업 금지) / Post-RPC(결과 기록),
각각 원자 트랜잭션. row-level lease 락으로 동시 중복 차단.
그리고 **멱등성 데이터는 오직 master DB 에서만** 읽고 씁니다 (replica lag 이 재실행을 유발).

에러를 **5XX(retryable) 와 4XX(non-retryable) 로 분류**하는 것도 여기서 나옵니다.
분류를 틀리면 영구 실패 또는 중복 청구입니다.

---

## A. 멱등 응답 계약 - 회사마다 정반대 선택

| 회사 | 같은 키 재요청 | 파라미터 다름 | 진행 중 | 보관 기간 |
|---|---|---|---|---|
| [Stripe](https://docs.stripe.com/api/idempotent_requests) | 첫 응답을 **500 포함** 그대로 재생 | 에러 | 저장 안 함(재시도 가능) | 24시간 후 pruning |
| [토스페이먼츠](https://docs.tosspayments.com/blog/what-is-idempotency) | 검증 키 = 멱등키+API키+주소+메서드 | `422` | `409` | 기간 지나면 새 요청 |
| [GoCardless](https://gocardless.com/blog/idempotency-keys) | **`409` + `conflicting_resource_id`** | - | - | - |
| [AWS](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) | **의미적으로 동등한 응답** | validation error | - | 자원 수명 + 유예기간 |

Stripe 는 응답을 재생하고 GoCardless 는 409 를 줍니다. **정반대입니다.**
어느 쪽을 고르느냐가 프론트엔드의 복잡도를 결정합니다.

AWS 의 두 조항이 특히 중요합니다.
- 토큰 기록과 자원 생성이 **반드시 하나의 ACID 단위**여야 한다
- 토큰을 **자원 수명 + 유예기간**만큼 보관해야 자원 삭제 뒤 늦게 온 재시도도 계약을 지킨다

Stripe 의 이 조항도 눈여겨보세요.
"if incoming parameters fail validation, or the request conflicts with another request
that's executing concurrently, we don't save the idempotent result"
-> 동시 충돌 건은 저장하지 않으므로 재시도가 가능합니다.

---

## C. 부분 실패 - 고아 승인/취소

**우아한형제들 - 결제는 계속된다**
<https://techblog.woowahan.com/15236/>

PG 에서는 승인이 났는데 시스템에는 기록되지 않는 상태. 원문 그대로
"실제로 돈이 출금되는 경우도 발생합니다".
해법은 결제 상태를 실시간 조회해 **1시간 이내 자동 취소**되도록 한 것.

**환불에서는 방향이 반대입니다.** PG 는 취소됐는데 우리 DB 는 아직 결제완료인 상태를 탐지해야 합니다.

**Shopify - Building Resilient Payment Systems**
<https://shopify.engineering/building-resilient-payment-systems>

`MismatchCaptureStatusAnomaly` - 로컬 상태가 파트너 상태와 드리프트하는 것을 상시 탐지합니다.

**Twilio - Billing Incident Post-Mortem (2013)**
<https://twilio.com/en-us/blog/billing-incident-post-mortem-breakdown-analysis-and-root-cause-html>

외부 부수효과(카드 청구)는 성공하는데 내부 상태 쓰기(잔액 갱신)는 실패하는 조합.
추가한 fail-safe: **"잔액을 읽거나 쓸 수 없으면 카드를 청구하지도, 계정을 정지하지도 않는다."**

> 환불에 적용하면: **포인트/재고 복원을 기록할 수 없으면 PG 취소를 부르지 않는다.**

**Slack - Data Consistency Checks**
<https://slack.engineering/data-consistency-checks/>

부분 실패로 생긴 드리프트를 scan/detect/repair 프레임워크로 상시 탐지합니다.
부분 실패는 "탐지 가능한가"가 요구사항입니다.

---

## B. 누적 상한 - 다시 lost update

**올리브영 - 선착순 쿠폰**
<https://oliveyoung.tech/2025-12-15/fcfs-coupon/>

"조회 후 계산해서 쓰기"의 read-modify-write 구조. 부분 환불의 누적 상한 검사가 정확히 같은 형태입니다.
"지금까지 환불한 금액을 조회해서 더해보고 판단"하면 두 요청이 같은 값을 읽습니다.

---

## C. 잠금 순서

**Mercari - デッドロックおじさん戦記**
<https://engineering.mercari.com/blog/entry/2017-12-18-deadlock/>

여러 자원(포인트, 쿠폰, 재고)을 잠글 때 순서를 고정해야 합니다. "id などの絶対値で sort".

---

## 불가역 작업의 감사 가능성

**토스페이먼츠 - 결제 원장**
<https://toss.tech/article/payments-legacy-5>

취소를 UPDATE 로 처리하던 것을 **"INSERT-only 원칙으로 변경"** 해 불변성을 보장하고 데드락을 방지했습니다.

**Uber - Uber's Payments Platform**
<https://www.uber.com/us/en/blog/ubers-payments-platform/>

immutable Money Order, 모든 엔트리 합이 0인 복식부기.

> **금액 수정은 UPDATE 가 아니라 상쇄 엔트리 추가여야 감사가 됩니다.**
> 환불은 원 결제를 지우는 게 아니라 반대 방향 엔트리를 더하는 것입니다.

---

## 대량 삭제/불가역 작업의 교훈

**Atlassian - Post-Incident Review on the April 2022 outage**
<https://www.atlassian.com/blog/atlassian-engineering/post-incident-review-april-2022-outage>

유지보수 스크립트를 "permanently delete" 모드로 잘못된 ID 목록에 실행해
23분 만에 883개 사이트(고객 775곳)를 삭제했습니다. **복구에 최대 14일.**
삭제 API 가 site ID 와 app ID 를 구분 없이 받았고 검증이 없었습니다.

해법: 전면 soft delete + 다층 보호.

> "환불은 되돌릴 수 없습니다"라는 지문 한 줄이 요구하는 것: 확인 절차, dry-run, soft 처리, 복구 경로.

---

## 연결된 디버깅 박스

- A -> [`debugging/02-toctou-idempotency`](https://github.com/junhyeong9812/debugging/tree/main/02-toctou-idempotency), [`debugging/06-retry-duplication`](https://github.com/junhyeong9812/debugging/tree/main/06-retry-duplication)
- B -> [`debugging/01-lost-update`](https://github.com/junhyeong9812/debugging/tree/main/01-lost-update)
- C -> [`debugging/03-partial-failure`](https://github.com/junhyeong9812/debugging/tree/main/03-partial-failure), [`debugging/04-lock-ordering`](https://github.com/junhyeong9812/debugging/tree/main/04-lock-ordering)
