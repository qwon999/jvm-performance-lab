# JPA 최적화 (JPA Optimization)

## 왜 (Why)

N+1 문제는 JPA를 사용하는 서비스의 가장 흔한 성능 병목이다.
문제를 감지하는 방법과 해결 전략(fetch join, batch size, EntityGraph)을 수치로 비교한다.

## 실험 설계 (Experiment Design)

**N+1 시나리오:**
- `Order` (1) ↔ `OrderItem` (N) 관계
- N개의 Order 조회 시 쿼리 수: N+1 vs 최적화 후

**해결 방법 비교:**
1. Lazy Loading (N+1 발생 기준값)
2. `JOIN FETCH` — JPQL fetch join
3. `@EntityGraph` — Spring Data JPA
4. `@BatchSize` — Hibernate batch fetching
5. `@Query` + DTO projection — 필요한 컬럼만 조회

**측정 방법:**
- Hibernate SQL 로그: `spring.jpa.show-sql=true`
- `hibernate.generate_statistics=true` 로 쿼리 수 카운트
- JMH로 실행 시간 측정

**DB:** H2 in-memory

## 결과 (Results)

<!-- 벤치마크 완료 후 채워주세요 -->

| 전략 | 쿼리 수 (Order 10개) | 실행 시간 (ms) |
|---|---|---|
| Lazy (N+1) | 11 | - |
| JOIN FETCH | 1 | - |
| @BatchSize | 2 | - |
| DTO Projection | 1 | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
