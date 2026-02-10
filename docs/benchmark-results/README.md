# 벤치마크 결과 (Benchmark Results)

JMH 실행 결과 JSON 파일이 자동으로 이 디렉토리에 저장된다.

## 파일 명명 규칙

```
{module-name}-results.json
```

## 결과 파일 목록

| 파일 | 모듈 | 설명 |
|---|---|---|
| `01-jvm-internals-results.json` | 01-jvm-internals | GC 비교, JIT warm-up 효과 |
| `02-concurrency-results.json` | 02-concurrency | Map 3종, thread pool, virtual thread |
| `03-spring-internals-results.json` | 03-spring-internals | 프록시 오버헤드, JPA 쿼리 비교 |
| `04-integration-project-results.json` | 04-integration-project | 재고 동시성 4종, 전체 최적화 |

## JMH 결과 분석

JMH JSON 결과를 시각화하려면 [JMH Visualizer](https://jmh.morethan.io/)에 파일을 업로드한다.

## 벤치마크 실행 명령

```bash
# 전체
./gradlew jmh

# 모듈별
./gradlew :01-jvm-internals:jmh
./gradlew :02-concurrency:jmh
./gradlew :03-spring-internals:jmh
./gradlew :04-integration-project:jmh
```
