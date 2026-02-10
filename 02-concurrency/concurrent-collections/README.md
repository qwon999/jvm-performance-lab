# 동시 컬렉션 (Concurrent Collections)

## 왜 (Why)

멀티스레드 환경에서 Map을 안전하게 쓰는 방법이 여러 가지다.
`Collections.synchronizedMap`, `Hashtable`, `ConcurrentHashMap`의 내부 잠금 전략 차이가 실제 처리량에 어떻게 나타나는가?

## 실험 설계 (Experiment Design)

**비교 대상:**
1. `Collections.synchronizedMap(new HashMap<>())` — 전체 맵 락
2. `Hashtable` — 메서드 수준 `synchronized`
3. `ConcurrentHashMap` — 세그먼트/버킷 락 (Java 8+: CAS 기반)

**시나리오:**
- Read-heavy (95% read / 5% write)
- Write-heavy (50% read / 50% write)
- Mixed (80% read / 20% write)

**JMH 설정:**
```java
@Threads(4)   // contention 시나리오
@Threads(16)  // high contention
```

**측정:** Throughput (ops/s)

## 결과 (Results)

<!-- 벤치마크 완료 후 채워주세요 -->

| 구현 | Read-heavy (ops/s) | Write-heavy (ops/s) | Mixed (ops/s) |
|---|---|---|---|
| synchronizedMap | - | - | - |
| Hashtable | - | - | - |
| ConcurrentHashMap | - | - | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->

**예상 결론:**
- `ConcurrentHashMap`이 경합 상황에서 압도적 우위
- `synchronizedMap`과 `Hashtable`은 전체 락으로 인해 경합 시 선형 저하
