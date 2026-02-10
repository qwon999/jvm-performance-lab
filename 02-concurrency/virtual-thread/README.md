# 가상 스레드 (Virtual Thread)

## 왜 (Why)

JDK 21에서 정식 출시된 가상 스레드(Project Loom)는 I/O 바운드 작업의 패러다임을 바꿀 수 있다.
Platform thread 1000개 vs Virtual thread 100,000개를 동시에 생성했을 때 메모리·처리량 차이는 얼마나 되는가?

## 실험 설계 (Experiment Design)

**비교 대상:**
- Platform thread (`new Thread(...)`)
- Virtual thread (`Thread.ofVirtual().start(...)`)
- `Executors.newVirtualThreadPerTaskExecutor()`

**시나리오:**
- 동시 태스크 수: 100, 1,000, 10,000, 100,000
- 각 태스크: `Thread.sleep(100ms)` (I/O 시뮬레이션)
- CPU-bound 시나리오도 비교 (가상 스레드의 한계 확인)

**측정 항목:**
- 전체 완료 시간 (ms)
- 힙 메모리 사용량 (MB)
- 스레드 생성 비용

**주의:** Pinning 현상 확인 (`-Djdk.tracePinnedThreads=full`)

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

| 태스크 수 | Platform Thread (ms) | Virtual Thread (ms) | 배율 |
|---|---|---|---|
| 1,000 | - | - | - |
| 10,000 | - | - | - |
| 100,000 | OOM 예상 | - | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->

**핵심 학습 포인트:**
- I/O-bound: 가상 스레드 압도적 우위
- CPU-bound: carrier thread 수 = CPU core 수이므로 이점 없음
- `synchronized` 블록 내 blocking → pinning 발생 주의
