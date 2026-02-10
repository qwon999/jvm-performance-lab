# JIT 컴파일 (JIT Compilation)

## 왜 (Why)

JVM은 처음에 인터프리터로 실행하다가 "핫스팟"을 JIT 컴파일한다.
이 warm-up 과정이 실제 성능에 어떤 영향을 주는가?
JMH가 왜 warmup iteration을 필수로 요구하는지 수치로 검증한다.

## 실험 설계 (Experiment Design)

- [ ] Warm JVM vs Cold JVM 처리량 비교 (JMH warmup 비활성화 vs 활성화)
- [ ] `-XX:+PrintCompilation` 으로 JIT 컴파일 이벤트 관찰
- [ ] 메서드 인라이닝 효과 측정 — 작은 메서드 반복 호출 전후 비교
- [ ] Tiered Compilation 단계 확인 (`-XX:+TieredCompilation` — JDK 8+ 기본)
- [ ] Loop unrolling / dead code elimination 예시

**관찰 도구:**
- `-XX:+PrintCompilation` — JIT 컴파일 로그
- `-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining` — 인라이닝 로그
- JMH의 `@CompilerControl` 어노테이션

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

| 상태 | ops/ms | 비율 |
|---|---|---|
| Cold JVM (no warmup) | - | 1x |
| Warm JVM (JIT compiled) | - | ?x |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
