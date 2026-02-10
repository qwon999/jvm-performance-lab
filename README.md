# JVM Performance Lab

JVM 내부 구조, 동시성, Spring 동작 원리를 **실험과 벤치마크**로 학습하는 12주 스터디 레포.

> "이해했다"가 아니라 "측정했다"가 남아야 한다.

---

## 목표

- JVM 내부 구조(클래스 로딩, 메모리 모델, GC, JIT)를 코드로 직접 검증
- 동시성 메커니즘을 벤치마크로 정량 비교
- Spring의 IoC·AOP·JPA 동작 원리를 구현 수준으로 파악
- 성능 최적화 역량을 수치로 증명하는 포트폴리오 완성

---

## 전체 로드맵

| 주차 | 단계 | 주제 | 핵심 벤치마크 |
|---|---|---|---|
| 1–2 | 1단계 | JVM 구조 + GC | GC별 pause time 비교 |
| 3–5 | 2단계 | 동시성 | Map 3종 벤치마크, thread pool 튜닝, virtual thread |
| 6–8 | 3단계 | Spring 내부 | 미니 IoC 구현, 프록시 오버헤드, N+1 해결 |
| 9–12 | 4단계 | 통합 프로젝트 | 재고 동시성 4종, GC 튜닝, 전체 최적화 before/after |

---

## 모듈 구조

```
jvm-performance-lab/
├── 01-jvm-internals/        # 클래스 로딩, 메모리 모델, GC 튜닝, JIT
├── 02-concurrency/          # 스레드 기초, 동시 컬렉션, 스레드 풀, CompletableFuture, 가상 스레드
├── 03-spring-internals/     # IoC 컨테이너, AOP 프록시, MVC 흐름, JPA 최적화
├── 04-integration-project/  # 통합 프로젝트
└── docs/
    ├── weekly-log/          # 주차별 학습 기록
    └── benchmark-results/   # 벤치마크 결과 JSON
```

---

## 실행 방법

```bash
# JDK 21 필요 (가상 스레드 지원)
./gradlew build

# 특정 모듈 테스트
./gradlew :02-concurrency:test

# JMH 벤치마크 실행
./gradlew :02-concurrency:jmh
```

---

## 각 모듈 README 구조

모든 실험 문서는 다음 구조를 따른다:

1. **왜** — 실험 동기 및 질문
2. **실험 설계** — 측정 방법 및 환경
3. **결과** — 수치 및 그래프
4. **결론** — 해석 및 실무 적용

---

## 환경

- **JDK:** 21 (Temurin)
- **Gradle:** 9.x (Groovy DSL)
- **JMH:** 1.37
- **OS:** macOS (Apple Silicon)
