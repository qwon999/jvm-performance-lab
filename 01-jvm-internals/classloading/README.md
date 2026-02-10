# 클래스 로딩 (Class Loading)

## 왜 (Why)

JVM은 바이트코드를 어떻게 메모리에 올리는가?
부모 위임 모델(Parent Delegation Model)이 실제로 어떻게 동작하며, 이를 깨는 사례(OSGi, Tomcat)는 왜 존재하는가?

## 실험 설계 (Experiment Design)

- [ ] 커스텀 `ClassLoader` 구현 — 특정 패키지를 직접 로드
- [ ] 부모 위임 모델 검증 — `Bootstrap → Extension → Application` 계층 확인
- [ ] 클래스 로딩 이벤트 관찰 — `-verbose:class` JVM 옵션 활용
- [ ] 동일 클래스를 두 ClassLoader로 로드했을 때의 `instanceof` 결과 확인

**환경:**
- JDK 21
- JVM flags: `-verbose:class`

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

| 실험 | 결과 |
|---|---|
| 커스텀 ClassLoader 동작 | - |
| 부모 위임 모델 우회 | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
