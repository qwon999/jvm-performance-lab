# 02 — 동시성 (Concurrency)

Java 동시성 메커니즘을 벤치마크로 정량 비교한다.

## 실험 목록

| 디렉토리 | 주제 | 핵심 질문 |
|---|---|---|
| [thread-basics](./thread-basics/) | 스레드 기초 | `synchronized` vs `ReentrantLock` vs `volatile` 성능 차이는? |
| [concurrent-collections](./concurrent-collections/) | 동시 컬렉션 | `HashMap(sync)` vs `Hashtable` vs `ConcurrentHashMap` 처리량 차이는? |
| [thread-pool](./thread-pool/) | 스레드 풀 | `FixedThreadPool` vs `CachedThreadPool` vs `ForkJoinPool` — 어떤 상황에 무엇을? |
| [completable-future](./completable-future/) | CompletableFuture | 순차 vs 병렬 비동기 체이닝 성능 비교 |
| [virtual-thread](./virtual-thread/) | 가상 스레드 | Platform thread vs Virtual thread — I/O 바운드 시나리오에서의 차이는? |

## 핵심 벤치마크

- **Map 3종 비교:** `Collections.synchronizedMap` vs `ConcurrentHashMap` — read-heavy / write-heavy 시나리오
- **Thread Pool 튜닝:** CPU-bound vs I/O-bound 작업별 최적 pool 설정
- **Virtual Thread:** 10k 동시 연결 처리 — platform thread vs virtual thread 메모리·처리량 비교

## 실행

```bash
./gradlew :02-concurrency:test
./gradlew :02-concurrency:jmh
```
