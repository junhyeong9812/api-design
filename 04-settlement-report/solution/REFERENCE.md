# [레퍼런스] 04 정산 리포트 조회 API

---

## D. 추적 가능성 - 이 문제의 정본

**토스페이먼츠 - 레거시 정산 개편기**
<https://toss.tech/article/payments-legacy-6>

정산 로직이 "하나의 거대한 쿼리로 처리"되어 **"거래 A, B, C 중 어떤 건에서 오류가 났는지 추적이 불가능"**
했습니다. 그리고 "집계된 상태라, 다른 목적(예: 가맹점별, 상품별 조회)에 데이터를 재활용하기도 어려웠"습니다.
수천만 건을 하나의 트랜잭션으로 처리해서 거래가 조금만 늘어도 처리 시간이 급증했습니다.

해법은 정산 로직을 단계별로 분해하고 **중간 산출물을 남기는 구조**로 재설계한 것입니다.

> **총액이 맞는 것과 근거를 되짚을 수 있는 것은 다릅니다.**
> 지문의 "정산 금액이 왜 이 숫자인지 모르겠다"가 바로 이 문제입니다.

**토스페이먼츠 - 결제 원장 (같은 시리즈)**
<https://toss.tech/article/payments-legacy-5>

두 가지가 참고할 만합니다.

- 취소를 UPDATE 로 처리하던 것을 **"INSERT-only 원칙으로 변경했습니다. 이로써 데이터의 불변성을
  보장하고, 데드락을 방지"** 했습니다. 금액 수정은 상쇄 엔트리 추가여야 감사가 됩니다.
- **"매시 5분 간격으로 실행되어 복제 지연을 고려하면서 누락된 데이터를 재적재"** 하는 정합성 검증 배치.
  복제 지연을 검증 배치 설계에 명시적으로 넣은 사례입니다.

**Uber - Revolutionizing Money Movements at Scale**
<https://www.uber.com/us/en/blog/money-scale-strong-data/>

수금과 지급이 별개 시스템이라 "end-to-end 자금 흐름의 전체 뷰가 없었"습니다.
같은 job 에 대한 비동기 동시 조정이 **순서 없이 적용**되어 값이 갈렸습니다.

해법: 주문 단위 복식부기(모든 엔트리 합이 0), 사용자별 **순차 버전 번호를 가진 entity change log**,
버전 순서를 강제하고 빈 곳을 자동으로 메우는 writeback 서비스.

---

## A. 합계가 조용히 두 배가 되는 경우

**Cloudflare - 2025년 11월 18일 장애**
<https://blog.cloudflare.com/18-november-2025-outage/>

Bot Management 피처 파일을 만드는 쿼리가 이랬습니다.

```sql
SELECT name, type FROM system.columns WHERE table = 'http_requests_features' order by name;
```

**데이터베이스 이름으로 필터링하지 않았습니다.** 권한 변경으로 사용자가 하위 테이블 메타데이터까지
보게 되자 같은 컬럼이 두 번 나왔고, 피처 파일이 약 60개에서 **200개 초과로 두 배**가 됐습니다.
프록시의 하드코딩된 한계를 넘어 Rust panic, 전 세계 5xx 약 6시간.

해법: 피처 파일을 **신뢰할 수 없는 입력으로 취급**해 강한 검증 추가.

> 필터가 하나 빠진 집계 쿼리가 조용히 중복 행을 반환하고, 그 산출물을 검증 없이 소비하면 이렇게 됩니다.
> 그리고 5분마다 파일이 재생성되고 노드별 롤아웃 진행도가 달라
> **장애가 5분 주기로 나타났다 사라졌다** 한 점도 참고할 만합니다.

---

## C. read replica 와 복제 지연

**incident.io - Don't add a read replica until you've read this**
<https://incident.io/blog/dont-add-a-read-replica-until-youve-read-this>

이벤트 처리 워커를 replica 로 옮긴 뒤 메시지의 0.1~0.5% 에서 `NotFoundError`.
primary 에 쓰고 바로 큐에 발행했는데 **워커가 메시지를 꺼내는 속도가 복제 지연보다 빨랐습니다.**
replica 는 건강했고 그냥 뒤처져 있었을 뿐이라 알람 임계치에도 안 걸렸습니다.

해법: 발행 시점에 primary 의 **LSN(log sequence number)** 을 메시지에 찍고,
워커가 replica 의 LSN 과 비교해 못 따라잡았으면 백오프하며 재큐잉.

**GitHub - October 21 post-incident analysis (2018)**
<https://github.blog/news-insights/company-news/oct21-post-incident-analysis/>

43초 네트워크 파티션으로 write set 이 갈라져 **24시간 11분 동안** 사용자가 stale 하고
불일치하는 이슈/PR 을 봤습니다. 복구 중 replica 가 몇 시간 뒤처져
"사용자가 몇 시간 된 replica 를 만날 확률이 높았다"고 기록합니다.

원문: "We believe that the extended degradation of service was worth ensuring the consistency of our users' data"

> **데이터 무결성을 가용성보다 우선한 판단**입니다. 정산에서는 특히 이 선택이 맞습니다.

---

## 대사 (외부와의 값 맞추기)

**Shopify - Building Resilient Payment Systems**
<https://shopify.engineering/building-resilient-payment-systems>

`MismatchCaptureStatusAnomaly` - "the status of a captured local charge wasn't the same as
the status as returned by our financial partners". 로컬 상태는 파트너 상태와 드리프트합니다.

**Monzo - Processing payments safely at scale**
<https://monzo.com/blog/2022/02/08/processing-payments-safely-at-scale>

입금 15파운드에 처리된 결제 10파운드 같은 대사 불일치를 규칙 기반 coherence check 로 잡습니다.
원문: "the scheduling service has a subtle bug that means 0.1% of payments are not being scheduled as expected"

> **예외를 안 던지는 실패는 에러 리포팅에 안 잡힙니다.** 규칙 기반 검사가 따로 필요합니다.

---

## B. 페이지네이션에 대한 정직한 메모

**페이지네이션 중복/누락 자체를 다룬 회사 공식 장애 회고는 찾지 못했습니다.**

두 개의 리서치 스레드가 독립적으로 시도했고 offset vs cursor 설명 튜토리얼만 나왔습니다.
시도한 검색어: "pagination duplicate results incident engineering blog",
"cursor pagination vs offset pagination duplicate skipped records engineering blog",
"keyset pagination why we moved engineering blog", "페이지네이션 누락 중복" 등.

위 Cloudflare(중복 행)와 GitHub(replica 지연으로 목록이 흔들림)이 같은 계열의 인접 근거입니다.
`debugging/05-read-consistency` 의 재현 시나리오는 이 저장소에서 직접 설계한 것입니다.

---

## 연결된 디버깅 박스

- A, B, C -> [`debugging/05-read-consistency`](https://github.com/junhyeong9812/debugging/tree/main/05-read-consistency)
- D -> [`debugging/03-partial-failure`](https://github.com/junhyeong9812/debugging/tree/main/03-partial-failure)
