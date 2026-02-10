# CLAUDE.md — JVM Performance Lab

## Project Overview

Learning repository for deep study of JVM internals, concurrency, and Spring internals.
All claims must be backed by **measurements**, not just understanding.

- **Duration:** 12 weeks
- **Daily study:** 6+ hours
- **Build tool:** Gradle 9 (Groovy DSL)
- **Java version:** 21 (required — virtual threads, pattern matching)

---

## Build & Run

### Prerequisites

- JDK 21 (Temurin recommended)
- Gradle 9.x (wrapper provided: `./gradlew`)

### Common Commands

```bash
# Build all modules
./gradlew build

# Test a specific module
./gradlew :01-jvm-internals:test
./gradlew :02-concurrency:test

# Run JMH benchmarks for a module
./gradlew :01-jvm-internals:jmh
./gradlew :02-concurrency:jmh

# Run specific benchmark class
./gradlew :02-concurrency:jmh --args='-b ".*MapBenchmark.*"'

# Clean build
./gradlew clean build

# Check dependency tree
./gradlew :01-jvm-internals:dependencies
```

---

## Module Structure

Each top-level directory is a Gradle subproject:

| Module | Scope |
|---|---|
| `01-jvm-internals` | Class loading, memory model, GC tuning, JIT compilation |
| `02-concurrency` | Thread basics, concurrent collections, thread pool, CompletableFuture, virtual threads |
| `03-spring-internals` | IoC container, AOP proxy, MVC request flow, JPA optimization |
| `04-integration-project` | Full integration combining all concepts + end-to-end optimization |

Subdirectories within each module (e.g., `01-jvm-internals/classloading/`) hold:
- `README.md` — experiment documentation
- Java source lives in `src/main/java/com/jvmlab/{module}/{topic}/`
- JMH benchmarks in `src/jmh/java/com/jvmlab/{module}/{topic}/`

---

## Language Policy

| Artifact | Language |
|---|---|
| Java source code | English (class names, methods, variables, comments) |
| Commit messages | English |
| README files | Korean |
| CLAUDE.md | English |

---

## Commit Message Format (Conventional Commits)

```
<type>(<scope>): <description>

[optional body]
```

**Types:** `feat`, `fix`, `test`, `bench`, `docs`, `refactor`, `chore`

**Scopes:** `jvm`, `gc`, `jit`, `classloading`, `concurrency`, `collections`, `threadpool`,
`virtual-thread`, `spring`, `ioc`, `aop`, `mvc`, `jpa`, `integration`

**Examples:**
```
feat(gc): add G1GC vs ZGC pause time benchmark
bench(concurrency): compare ConcurrentHashMap vs synchronized HashMap throughput
docs(jvm): add class loading delegation model experiment results
test(aop): add JDK proxy vs CGLIB proxy overhead test
chore(build): configure JMH plugin for 02-concurrency module
```

---

## Module README Structure

Every experiment subdirectory README must follow this structure:

```markdown
## 왜 (Why)
<!-- 이 실험을 하는 이유, 어떤 질문에 답하려는지 -->

## 실험 설계 (Experiment Design)
<!-- 측정 방법, JMH 설정, JVM 옵션, 환경 -->

## 결과 (Results)
<!-- 벤치마크 결과 표/그래프, 수치 -->

## 결론 (Conclusion)
<!-- 결과 해석, 실무 적용 포인트 -->
```

---

## Benchmark Standards

- Use **JMH** (Java Microbenchmark Harness) for all performance measurements
- Benchmark class naming: `{Topic}Benchmark.java`
- Minimum warmup: **3 iterations**
- Minimum measurement: **5 iterations**
- Always specify `@Fork`, `@Warmup`, `@Measurement` annotations explicitly
- Save JSON results to `docs/benchmark-results/{module-name}.json`
- Commit benchmark results alongside code changes

**Benchmark annotation template:**
```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 3, time = 1)
@Measurement(iterations = 5, time = 1)
@Fork(1)
@State(Scope.Benchmark)
public class TopicBenchmark {
    // ...
}
```

---

## Key Dependencies

| Dependency | Version | Usage |
|---|---|---|
| JMH Core | 1.37 | All microbenchmarks |
| JUnit Jupiter | 5.11.x | Unit tests |
| Spring Boot | 3.4.x | `03-spring-internals`, `04-integration-project` |
| Spring Data JPA | (via Boot) | `jpa-optimization` |
| H2 Database | (via Boot) | In-memory DB for JPA experiments |

---

## Important Constraints

- **Never** skip benchmark warmup — JIT effects must stabilize first
- **Never** benchmark in a tight loop without JMH — results will be unreliable
- **Always** document environment (JVM flags, heap size) when recording results
- Prefer `@State(Scope.Benchmark)` unless testing thread-local vs shared state
- For GC experiments, explicitly set GC algorithm via JVM flags in benchmark or test
