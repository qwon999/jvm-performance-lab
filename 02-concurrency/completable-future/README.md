# CompletableFuture

## 왜 (Why)

`CompletableFuture`로 비동기 체이닝을 구성할 때 순차 vs 병렬 실행의 차이는 얼마나 되는가?
`thenApply` vs `thenApplyAsync`, `thenCompose` vs `thenCombine` 등의 선택이 성능에 미치는 영향을 파악한다.

## 실험 설계 (Experiment Design)

- [ ] 순차 `thenApply` 체인 vs 병렬 `thenApplyAsync` 체인
- [ ] `allOf` 를 이용한 fan-out / fan-in 패턴 성능 측정
- [ ] 커스텀 `Executor` 지정 vs `ForkJoinPool.commonPool` 사용 비교
- [ ] 예외 처리 오버헤드: `exceptionally` vs `handle`
- [ ] 10개 비동기 작업을 순차 vs 병렬 합산 시 응답 시간 비교

**I/O 시뮬레이션:** `Thread.sleep(50ms)` per task
**측정:** 전체 완료 시간 (latency)

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

| 패턴 | 10 tasks 완료 시간 (ms) |
|---|---|
| 순차 thenApply | - |
| 병렬 thenApplyAsync | - |
| allOf 병렬 | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
