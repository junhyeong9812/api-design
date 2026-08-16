# [레퍼런스] 02 선착순 쿠폰 발급 API

---

## 이 문제의 정본 사례

**올리브영 - 올영세일 선착순 쿠폰, 미발급 0%를 향한 여정**
<https://oliveyoung.tech/2025-12-15/fcfs-coupon/>

같은 도메인, 같은 규모의 실제 사고입니다. 체크리스트 A와 C가 전부 여기서 나왔습니다.

**무슨 일이 있었나**
2025년 6월 올영세일에서 **고객에게는 쿠폰 발급 성공 응답을 보냈는데 워커가 실제 처리에 실패**했습니다.
미발급률 0.014%(1만 건당 약 1.4건). 브랜드 신뢰도 하락과 CS 비용으로 이어졌습니다.

**원인 두 가지**
- Redis `GET` 과 `INCR` 을 따로 실행해 원자성이 깨졌고, 그 사이에 다른 요청이 끼어들어 수량 오버플로우
- 게이트웨이의 1차 검증과 워커의 2차 검증 **사이 간극에 수백 요청이 동시 도착**

**해법 선택이 흥미롭습니다**
Lua 스크립트는 정확도 100% 였지만 **성능 21% 저하로 기각**하고,
프론트 선차감 + 롤백 + 이중 카운터(실발급 키와 요청 키를 분리)를 채택해 미발급률 0% 달성.

> 정확성과 성능은 교환 관계이고, **어느 쪽을 얼마나 포기할지가 요구사항**입니다.
> "정확한 방법"을 알고도 안 쓰는 판단이 실무입니다.

---

## D. 트래픽 - metastable overload

**Slack - Slack's Incident on 2-22-22**
<https://slack.engineering/slacks-incident-on-2-22-22/>

Consul 롤아웃이 피크 시간에 memcached 플릿의 25% 를 순환시켜 따뜻한 노드를 빈 노드로 교체했습니다.
캐시 히트율이 떨어지자 조회가 **모든 샤드로 흩어지는 scatter 쿼리**로 폴백했고,
DB 가 너무 바빠서 캐시를 다시 채울 수 없는 **metastable overload** 에 갇혔습니다.

원문: "when the whole system is in overload, retries increase load and make recovery less likely"

> **재시도가 복구를 막습니다.** 지수 백오프만으로는 부족하고 retry budget 이 필요합니다.
> AWS 의 정량 근거: OCC 경합 시 총 작업량이 N^2 로 증가하고,
> full jitter 가 100 클라이언트 경합에서 작업량을 50% 이상 절감합니다.
> <https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/>

---

## B. 인당 1매 - check-then-insert 는 멱등성이 아니다

**incident.io - Building Workflows, Part 2**
<https://incident.io/blog/building-workflows-part-2>

`once_for` 컬럼에 unique index 를 걸어 **애플리케이션이 아니라 Postgres 가 충돌을 판정**하게 했습니다.
executor 가 conflict 를 잡으면 이미 처리된 것으로 압니다.

---

## E. 취소와 복원 - 오버셀과 언더셀은 방향만 다른 같은 버그

**Shopify - We replaced Redis with MySQL for inventory reservations**
<https://shopify.engineering/scaling-inventory-reservations>

예약은 Redis, 영구 원장은 MySQL 에 있었는데 claim 단계가 두 스토어에 걸쳐 있어
하나의 원자 단위로 묶을 수 없었습니다. 원문:
"The claim step required updating MySQL and cleaning up Redis, and those two operations
couldn't be wrapped in a single atomic step."

순서에 따라 **오버셀**(결제는 됐는데 원장 미차감) 또는 **언더셀**(원장은 깎였는데 예약 미해제)이 발생.

그리고 이 문장이 중요합니다.
"we tell a buyer something is sold out when it isn't, and the merchant loses a sale"

> **품절이 아닌데 품절이라고 답하는 것도 장애입니다.** 수량이 새는 것만 사고가 아닙니다.

---

## 카운터의 멱등성

**Netflix - Distributed Counter Abstraction**
<https://netflixtechblog.com/netflixs-distributed-counter-abstraction-8d0c45eb66b2>

글로벌 약 75K req/sec 카운터. increment 는 본질적으로 멱등하지 않아 모든 재시도가 새 변경으로 보입니다.
각 increment 를 `event_time + event_id + event_item_key` 를 멱등키로 하는 durable event 로 기록하고,
rollup 이 이벤트를 Set 으로 배출해 한 카운터가 rollup 창당 한 번만 집계되게 했습니다.

Best-Effort / Eventually Consistent / Accurate **3가지 모드로 정확도와 지연을 교환**할 수 있게 한 점도 참고할 만합니다.

---

## 연결된 디버깅 박스

- A 수량 관리 -> [`debugging/01-lost-update`](https://github.com/junhyeong9812/debugging/tree/main/01-lost-update)
- B 인당 제한 -> [`debugging/02-toctou-idempotency`](https://github.com/junhyeong9812/debugging/tree/main/02-toctou-idempotency)
- C 응답 시점 -> [`debugging/03-partial-failure`](https://github.com/junhyeong9812/debugging/tree/main/03-partial-failure)
