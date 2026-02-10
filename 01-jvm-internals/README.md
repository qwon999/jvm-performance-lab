# 01 — JVM 내부 구조

JVM의 핵심 동작 메커니즘을 코드와 벤치마크로 직접 검증한다.

## 실험 목록

| 디렉토리 | 주제 | 핵심 질문 |
|---|---|---|
| [classloading](./classloading/) | 클래스 로딩 | 커스텀 ClassLoader는 어떻게 만드는가? 부모 위임 모델이 실제로 어떻게 동작하는가? |
| [memory-model](./memory-model/) | 메모리 모델 | Heap 구조(Eden/Survivor/Old)를 GC 로그로 확인할 수 있는가? |
| [gc-tuning](./gc-tuning/) | GC 튜닝 | G1GC vs ZGC vs Parallel GC — pause time과 throughput 차이는? |
| [jit-compilation](./jit-compilation/) | JIT 컴파일 | JIT가 적용된 코드와 그렇지 않은 코드의 성능 차이는 얼마나 되는가? |

## 핵심 벤치마크

- **GC Pause Time 비교:** `-XX:+UseG1GC` vs `-XX:+UseZGC` vs `-XX:+UseParallelGC`
- **JIT Warm-up 효과:** cold start vs warm JVM throughput 차이

## 실행

```bash
./gradlew :01-jvm-internals:test
./gradlew :01-jvm-internals:jmh
```
