# 03 — Spring 내부 구조 (Spring Internals)

Spring의 핵심 메커니즘을 구현 수준으로 파악하고 오버헤드를 측정한다.

## 실험 목록

| 디렉토리 | 주제 | 핵심 질문 |
|---|---|---|
| [ioc-container](./ioc-container/) | IoC 컨테이너 | 미니 IoC 직접 구현 — Spring의 DI는 내부적으로 어떻게 동작하는가? |
| [aop-proxy](./aop-proxy/) | AOP 프록시 | JDK Dynamic Proxy vs CGLIB 프록시 — 오버헤드 차이는? |
| [mvc-request-flow](./mvc-request-flow/) | MVC 요청 흐름 | `DispatcherServlet` → `HandlerMapping` → `HandlerAdapter` 흐름 직접 추적 |
| [jpa-optimization](./jpa-optimization/) | JPA 최적화 | N+1 문제를 어떻게 감지하고 해결하는가? `fetch join` vs `batch size` 비교 |

## 핵심 벤치마크

- **프록시 오버헤드:** 직접 호출 vs JDK Proxy vs CGLIB — 메서드 호출당 나노초 비교
- **N+1 해결:** 쿼리 수 비교 (N+1 → 1+1) + 실행 시간 비교

## 실행

```bash
./gradlew :03-spring-internals:test
./gradlew :03-spring-internals:jmh
```
