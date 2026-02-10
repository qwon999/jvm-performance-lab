# GC 튜닝 (GC Tuning)

## 왜 (Why)

GC 알고리즘마다 pause time, throughput, 메모리 오버헤드가 다르다.
실제 수치로 어떤 상황에 어떤 GC가 적합한지 판단 근거를 만든다.

## 실험 설계 (Experiment Design)

**비교 대상:**
- `G1GC` (`-XX:+UseG1GC`) — JDK 9+ 기본값
- `ZGC` (`-XX:+UseZGC`) — 저지연, JDK 15+ production-ready
- `Parallel GC` (`-XX:+UseParallelGC`) — 처리량 최적화

**측정 항목:**
- Average GC pause time (ms)
- Max GC pause time (ms)
- GC throughput (% of time NOT in GC)
- Total GC count

**JMH 설정:**
- Benchmark: 대량 객체 할당 + 해제 시나리오
- 각 GC에 대해 별도 JVM fork (`@Fork`)
- 결과: `docs/benchmark-results/01-jvm-internals-results.json`

**JVM Flags (각 fork에 적용):**
```
G1GC:    -XX:+UseG1GC -Xms512m -Xmx512m -Xlog:gc:stdout
ZGC:     -XX:+UseZGC  -Xms512m -Xmx512m -Xlog:gc:stdout
Parallel:-XX:+UseParallelGC -Xms512m -Xmx512m
```

## 결과 (Results)

<!-- 벤치마크 완료 후 채워주세요 -->

| GC 알고리즘 | Avg Pause (ms) | Max Pause (ms) | Throughput (%) |
|---|---|---|---|
| G1GC | - | - | - |
| ZGC | - | - | - |
| Parallel GC | - | - | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->

**예상 결론:**
- ZGC: pause time 최소, 메모리 오버헤드 큼 → 지연 민감한 서비스
- Parallel GC: throughput 최대, pause 큼 → 배치 처리
- G1GC: 균형 → 대부분의 서버 애플리케이션
