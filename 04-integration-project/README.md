# 04 — 통합 프로젝트 (Integration Project)

1~3단계에서 학습한 모든 내용을 통합하여 실제 시스템 수준의 성능 최적화를 시연한다.

## 시나리오: 재고 관리 시스템

동시 재고 차감 요청이 몰리는 상황에서 **정확성**과 **성능**을 동시에 달성하는 4가지 전략을 비교한다.

## 핵심 벤치마크

### 재고 동시성 4종 비교

| 전략 | 특징 | 예상 강점 |
|---|---|---|
| `synchronized` | JVM 수준 상호 배제 | 단순, 낮은 처리량 |
| `ReentrantLock` | 명시적 락, fair/unfair 선택 | 유연성 |
| Database Optimistic Lock | `@Version` 어노테이션 | 낙관적 — 충돌 적을 때 유리 |
| Database Pessimistic Lock | `SELECT ... FOR UPDATE` | 비관적 — 충돌 많을 때 유리 |

### GC 튜닝 전/후 비교

부하 시나리오에서 G1GC → ZGC 전환 후 응답 시간 p99 변화 측정.

### 전체 최적화 Before/After

| 최적화 항목 | Before | After |
|---|---|---|
| N+1 쿼리 제거 | - | - |
| GC 튜닝 | - | - |
| 동시성 전략 최적화 | - | - |
| 캐싱 적용 | - | - |

## 디렉토리 구조

```
04-integration-project/
├── src/
│   └── main/java/com/jvmlab/integration/
│       ├── domain/          # Entity, Repository
│       ├── service/         # 비즈니스 로직 (4가지 동시성 전략)
│       ├── api/             # REST Controller
│       └── config/          # Spring 설정
├── benchmark/               # JMH 벤치마크 클래스
└── docs/                    # 실험 설계 및 결과 문서
```

## 실행

```bash
# 애플리케이션 실행
./gradlew :04-integration-project:bootRun

# 통합 테스트
./gradlew :04-integration-project:test

# 벤치마크
./gradlew :04-integration-project:jmh
```
