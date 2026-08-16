# [레퍼런스] 03 재고 차감 / 복원 API

---

## 이 문제의 정본 사례

**Shopify - We replaced Redis with MySQL for inventory reservations, and it scaled**
<https://shopify.engineering/scaling-inventory-reservations>

체크리스트 D(예약)와 E(저장소 선택)가 전부 여기서 나왔습니다.

**무슨 일이 있었나**
예약(reservation)은 Redis 에, 영구 재고 원장은 MySQL 에 있었습니다.
claim 단계가 MySQL 갱신 + Redis 정리 두 개로 나뉘는데 **하나의 원자 단위로 묶을 수 없었습니다.**

원문: "The claim step required updating MySQL and cleaning up Redis, and those two operations
couldn't be wrapped in a single atomic step."

순서에 따라 두 가지 사고가 났습니다.
- **오버셀** - 결제는 됐는데 원장 미차감
- **언더셀** - 원장은 깎였는데 예약 미해제

> **오버셀과 언더셀은 방향만 다른 같은 버그입니다.** 불변식이 두 데이터스토어에 걸쳐 있으면
> 어떤 트랜잭션으로도 강제할 수 없습니다.

**해법**
예약을 MySQL 로 옮기고, "수량 컬럼 1행"이 아니라 **"판매 단위당 1행" 모델 + `SKIP LOCKED`** 로
reserve 와 claim 을 하나의 ACID 트랜잭션에 넣었습니다.
bounded pool(1,000행) + inline replenishment 구조.

그리고 데드락을 **설계로 회피**했습니다. reserve 후 units 에서 DELETE, 그다음 reserved_quantities 로
INSERT 라는 **일관된 락 순서**로 순환을 제거하고, gap lock 이 replenishment INSERT 를 막지 않도록
격리수준을 READ COMMITTED 로 두었습니다.

**그리고 이 문장**
"we tell a buyer something is sold out when it isn't, and the merchant loses a sale"

> 품절이 아닌데 품절이라고 답하는 것도 장애입니다. 체크리스트 G 의 근거입니다.

---

## B. 여러 상품 잠금 순서

**Mercari - デッドロックおじさん戦記**
<https://engineering.mercari.com/blog/entry/2017-12-18-deadlock/>

하나의 트랜잭션이 판매자와 구매자 두 user 행을 모두 갱신하는데 순서를 통제하지 않아,
A 가 B 에게서 사는 동시에 B 가 A 에게서 사면 데드락. 원문:
"お互いにロック解放待ちをしてしまい、2つのプロセス両方が処理を進められなくなってしまいました"

해법: "id などの絶対値で sort して、書き込み順を揃えることです"

**케이스 2 도 재고와 직결됩니다.** 존재하지 않는 행에 UPDATE 를 실행하자
인덱스 갭 전체에 락이 걸려 무관한 INSERT 들이 줄줄이 막혔습니다.
UPSERT 로 재고 행을 만드는 설계라면 주의해야 합니다.

**Shopify - Mitigating Deadlocks in High Concurrency Environments**
<https://shopify.engineering/mitigating-deadlocks-in-high-concurrency-environments>

**서로 겹치지 않는 계정 집합**을 다루는 ETL 들이 데드락했습니다.
순차 대리키라 물리적 행 순서가 삽입 순서와 같아서, unique 제약 충돌 시 잡히는 gap lock 이 겹쳤습니다.
PK 를 `(account, id)` 복합키로 바꿔 데이터를 계정별로 물리 클러스터링해 gap lock 을 파티션 안에 가뒀습니다.

> "논리적으로 안 겹치는데 왜 충돌하는가" - 물리적 저장 순서와 gap lock. 고급 주제입니다.

**incident.io - Debugging deadlocks in Postgres**
<https://incident.io/blog/debugging-deadlocks-in-postgres>

같은 코드 경로, 같은 행 집합인데 간헐적 데드락. 원인은 Go map 순회 순서가 랜덤이라
bulk upsert 의 행 순서가 매번 달랐던 것. 원문:
"Postgres acquires locks individually and sequentially during a bulk insert,
rather than locking all affected rows at the beginning of the statement."

---

## A. 차감 방식 - 원자 연산

**올리브영 - 선착순 쿠폰**
<https://oliveyoung.tech/2025-12-15/fcfs-coupon/>

Redis `GET` 과 `INCR` 을 따로 실행해 원자성이 깨졌고 수량이 오버플로우됐습니다.
쿠폰이지만 재고와 완전히 같은 구조입니다.

---

## C. 복원의 멱등성

**Netflix - Distributed Counter Abstraction**
<https://netflixtechblog.com/netflixs-distributed-counter-abstraction-8d0c45eb66b2>

increment/decrement 는 본질적으로 멱등하지 않아 모든 재시도가 새 변경으로 보입니다.
"enabling clients to retry safely without the risk of over-counting"
각 변경에 멱등키를 달아 durable event 로 기록하는 것이 해법입니다.

---

## 연결된 디버깅 박스

- A -> [`debugging/01-lost-update`](https://github.com/junhyeong9812/debugging/tree/main/01-lost-update)
- B -> [`debugging/04-lock-ordering`](https://github.com/junhyeong9812/debugging/tree/main/04-lock-ordering)
- C -> [`debugging/06-retry-duplication`](https://github.com/junhyeong9812/debugging/tree/main/06-retry-duplication)
- F -> [`debugging/03-partial-failure`](https://github.com/junhyeong9812/debugging/tree/main/03-partial-failure)
