# 스레드 풀 (Thread Pool)

## 왜 (Why)

`Executors` 팩토리가 제공하는 여러 스레드 풀은 서로 다른 최적화 목표를 가진다.
CPU-bound vs I/O-bound 작업에서 어떤 풀을 써야 하는지 수치로 판단 기준을 세운다.

## 실험 설계 (Experiment Design)

**비교 대상:**
- `Executors.newFixedThreadPool(n)` — 고정 스레드 수
- `Executors.newCachedThreadPool()` — 필요 시 생성, 유휴 시 소멸
- `ForkJoinPool.commonPool()` — work-stealing
- `Executors.newVirtualThreadPerTaskExecutor()` — JDK 21 가상 스레드

**시나리오:**
- CPU-bound: 소수 계산 (순수 연산)
- I/O-bound: `Thread.sleep(10ms)` 시뮬레이션
- Mixed: 50% CPU + 50% I/O

**측정 항목:**
- 완료 시간 (latency)
- 처리량 (throughput ops/s)
- 스레드 생성 오버헤드

## 결과 (Results)

<!-- 벤치마크 완료 후 채워주세요 -->

| 풀 타입 | CPU-bound (ms) | I/O-bound (ms) | 메모리 사용 |
|---|---|---|---|
| FixedThreadPool | - | - | - |
| CachedThreadPool | - | - | - |
| ForkJoinPool | - | - | - |
| VirtualThread | - | - | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
