# 스레드 기초 (Thread Basics)

## 왜 (Why)

Java 동기화의 세 가지 핵심 메커니즘(`synchronized`, `ReentrantLock`, `volatile`)은 각각 언제 쓰는가?
이론적 이해를 넘어 실제 성능 수치와 사용 패턴을 파악한다.

## 실험 설계 (Experiment Design)

- [ ] `synchronized` 메서드 vs `synchronized` 블록 granularity 비교
- [ ] `ReentrantLock` (fair vs unfair) vs `synchronized` 처리량 비교
- [ ] `volatile` 변수 읽기/쓰기 vs `AtomicLong` vs plain field
- [ ] Thread 상태 전이 관찰 (`NEW → RUNNABLE → BLOCKED → WAITING → TERMINATED`)
- [ ] `Thread.sleep` vs `LockSupport.park` 차이

**JMH 시나리오:**
- 스레드 수: 1, 2, 4, 8, 16 (contention 증가에 따른 성능 변화)
- 측정: `AverageTime` 모드

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

| 메커니즘 | 4 threads ops/ms | 16 threads ops/ms |
|---|---|---|
| synchronized | - | - |
| ReentrantLock | - | - |
| AtomicLong | - | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
