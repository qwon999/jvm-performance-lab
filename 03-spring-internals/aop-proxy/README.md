# AOP 프록시 (AOP Proxy)

## 왜 (Why)

Spring AOP는 JDK Dynamic Proxy 또는 CGLIB 중 하나를 선택해 프록시를 생성한다.
두 방식의 동작 원리 차이와 메서드 호출 오버헤드를 측정한다.

## 실험 설계 (Experiment Design)

**비교 대상:**
1. 직접 호출 (Direct call) — 기준값
2. JDK Dynamic Proxy (`java.lang.reflect.Proxy`) — 인터페이스 기반
3. CGLIB Proxy — 서브클래싱 기반 (Spring Boot 기본값)

**시나리오:**
- 단순 메서드 호출 오버헤드 (no-op 메서드)
- 트랜잭션 어드바이스 포함 시 오버헤드
- 체이닝된 어드바이스 (여러 Aspect 적용)

**JMH 측정:**
```java
@Benchmark
public void directCall() { service.doWork(); }

@Benchmark
public void jdkProxyCall() { jdkProxy.doWork(); }

@Benchmark
public void cglibProxyCall() { cglibProxy.doWork(); }
```

## 결과 (Results)

<!-- 벤치마크 완료 후 채워주세요 -->

| 호출 방식 | avg time (ns) | 직접 호출 대비 오버헤드 |
|---|---|---|
| Direct | - | 1x |
| JDK Dynamic Proxy | - | ?x |
| CGLIB | - | ?x |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->

**핵심 학습 포인트:**
- JDK Proxy: 인터페이스 필수, reflection 기반
- CGLIB: 인터페이스 불필요, 바이트코드 생성 기반
- Spring Boot 2.0+: 기본값 CGLIB (`proxyTargetClass=true`)
