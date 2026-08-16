# [레퍼런스] 05 배송 상태 웹훅 수신 API

---

## A. 중복 수신 - at-least-once 는 정상 동작이다

**incident.io - Building Workflows, Part 2**
<https://incident.io/blog/building-workflows-part-2>

Google Pub/Sub 의 at-least-once 특성상 같은 메시지가 **두 컨슈머에 동시 전달**되어
같은 workflow run 이 동시에 실행될 수 있었습니다. 원문:
"Pub/Sub could deliver this message to more than one consumer, causing two consumer to
attempt execution of the same workflow run concurrently"

"존재하는지 조회 -> 없으면 생성" 패턴은 조회와 삽입 사이 간극 때문에 둘 다 통과합니다.
`once_for` 컬럼에 unique index 를 걸어 **애플리케이션이 아니라 Postgres 가 충돌을 판정**하게 했습니다.

**Segment (현 Twilio) - Delivering billions of messages exactly once**
<https://www.twilio.com/en-us/blog/insights/exactly-once-delivery/>

4주 창 안에서 **수집된 이벤트의 0.6% 가 중복**이었습니다.
전자상거래 고객에게는 "0.6% 차이가 수백만 달러의 이익과 손실을 가르는" 수준.
원인은 모바일 클라이언트가 터널을 지나며 연결이 끊겨 서버 확인을 못 받고 재전송한 것.

해법: Kafka 를 `messageId` 로 파티셔닝해 같은 ID 가 항상 같은 워커로 가게 하고,
워커마다 로컬 RocksDB 로 **시간 기반이 아닌 크기 기반** 4주 dedup 창(600억 키, 1.5TB)을 유지.

> **dedup 창을 크기로 제한하면 트래픽 스파이크 때 우아하게 degrade 합니다.** 고급 선택입니다.

**CircleCI - Jobs stuck in running state (2025-12-02)**
<https://status.circleci.com/incidents/kvzp8x242n34>

배포가 workflow status 계산에 race condition 을 도입해 **중복 완료 이벤트**가 발행됐고,
auto-rerun 컨슈머가 중복마다 새 워크플로를 만들었습니다.
결과: 38개 프로젝트에서 **중복 워크플로 33,135건**, job 3,500건 지연, 8,000건이 canceling 상태로 정지.

> **생산자의 사소한 race 가 비멱등 컨슈머를 만나면 33,000건이 됩니다.**
> 생산자만 고칠지 컨슈머만 고칠지가 설계 질문입니다. (답: 컨슈머는 언제나 멱등해야 합니다)

**Grab - Turbocharging GrabUnlimited with Temporal**
<https://engineering.grab.com/turbocharging-grabunlimited-with-temporal>

**멱등키를 쓰고 있었는데도 중복이 났습니다.** 핸들러가 (1) 멱등키 생성 (2) 혜택1 지급 (3) 혜택2 지급을
한 덩어리로 처리했는데, 3단계에서 실패하면 핸들러 전체가 재큐잉되어 **1단계부터 다시 시작하며
새 멱등키를 생성**했습니다. 원문:
"This generates a new idempotency key, meaning the Reward system wouldn't recognize the retry
and will award Benefits1 twice"

> **재시도 단위가 "핸들러 전체"면 이미 성공한 앞 단계가 다시 실행됩니다.**
> 재시도는 단계 단위여야 하고 멱등키는 재시도 바깥에서 한 번만 만들어져야 합니다.

---

## B. 순서 뒤바뀜

**AWS - DynamoDB US-EAST-1 장애 (2025-10-19)**
<https://aws.amazon.com/message/101925/>

DNS Enactor 하나가 비정상적으로 지연되는 동안 다른 Enactor 가 최신 계획을 적용해버렸고,
**지연됐던 Enactor 가 뒤늦게 자기 옛 계획으로 덮어썼습니다.** 그 뒤 정리 작업이 그 옛 계획을
"너무 오래됐다"며 삭제하면서 리전 엔드포인트의 모든 IP 가 사라졌습니다.

> 오래된 이벤트가 새 상태를 덮어쓰는 것이 얼마나 크게 터질 수 있는지의 실증입니다.
> `DELIVERED` 뒤에 `IN_TRANSIT` 이 도착하는 것과 같은 구조입니다.

**Uber - Revolutionizing Money Movements at Scale**
<https://www.uber.com/us/en/blog/money-scale-strong-data/>

같은 job 에 대한 비동기 동시 조정이 **순서 없이 적용**되어 값이 갈렸습니다.
해법: 사용자별 **순차 버전 번호를 가진 entity change log** 로 순서를 강제하고 빈 곳을 자동으로 메움.

> 이벤트에 순번을 붙여야 한다는 요구는 지문에 절대 안 나옵니다.

---

## D. 유실 - 웹훅만 믿으면 안 되는 이유

**GitHub - October 21 post-incident analysis (2018)**
<https://github.blog/news-insights/company-news/oct21-post-incident-analysis/>

복구 과정에서 웹훅 이벤트 500만 건 이상이 적체됐고, Pages 빌드 8만 건이 밀렸으며,
**TTL 이 지난 웹훅 페이로드 약 20만 건이 폐기**됐습니다.

> **발신 측이 이벤트를 버립니다.** "우리가 안 놓치면 된다"로는 부족하고,
> 폴링이나 대사 경로가 남아 있어야 합니다. 지문의 "폴링을 걷어낸다"가 함정인 이유입니다.

---

## F. 처리량 - head-of-line blocking 과 poison pill

**Uber - Kafka Async Queuing with Consumer Proxy**
<https://www.uber.com/blog/kafka-async-queuing-with-consumer-proxy/>

느린 Visa 처리가 Mastercard 이벤트를 막는 head-of-line blocking 과,
처리 불가능한 메시지가 파티션 전체를 막는 poison pill 문제를 다룹니다. 해법은 DLQ 와 비동기 처리.

---

## 멱등 응답 계약 참고

같은 키 재요청 시 무엇을 돌려줄지는 회사마다 다릅니다. 웹훅 수신에는 보통 200 을 주면 되지만,
**클라이언트가 재시도하는 API 를 설계할 때**는 아래 선택지를 알고 있어야 합니다.

- [Stripe](https://docs.stripe.com/api/idempotent_requests) - 첫 응답을 **500 포함** 그대로 재생, 24시간 후 pruning
- [토스페이먼츠](https://docs.tosspayments.com/blog/what-is-idempotency) - body 다르면 `422`, 진행 중이면 `409`
- [GoCardless](https://gocardless.com/blog/idempotency-keys) - 재생하지 않고 `409` + `conflicting_resource_id`
- [AWS](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) - 토큰 기록과 자원 생성이 하나의 ACID 단위

---

## 연결된 디버깅 박스

- A -> [`debugging/06-retry-duplication`](https://github.com/junhyeong9812/debugging/tree/main/06-retry-duplication), [`debugging/02-toctou-idempotency`](https://github.com/junhyeong9812/debugging/tree/main/02-toctou-idempotency)
- C, D -> [`debugging/03-partial-failure`](https://github.com/junhyeong9812/debugging/tree/main/03-partial-failure)
