# IoC 컨테이너 (IoC Container)

## 왜 (Why)

Spring의 DI(Dependency Injection)는 내부적으로 어떻게 동작하는가?
미니 IoC 컨테이너를 직접 구현함으로써 `BeanFactory`, `ApplicationContext`, Bean 생명주기를 이해한다.

## 실험 설계 (Experiment Design)

**구현할 것:**
- [ ] Reflection 기반 미니 IoC 컨테이너 (`@Component`, `@Autowired` 지원)
- [ ] Bean 스코프: Singleton vs Prototype
- [ ] Bean 생명주기 콜백: `@PostConstruct`, `@PreDestroy`
- [ ] `ApplicationContext` vs `BeanFactory` 초기화 시점 차이 실험

**Spring 소스 분석:**
- `DefaultListableBeanFactory` — Bean 등록 및 조회
- `AbstractAutowireCapableBeanFactory` — Bean 인스턴스화 및 의존성 주입
- `BeanDefinition` — Bean 메타데이터

**측정:**
- Spring `ApplicationContext` 초기화 시간
- Bean 조회 시간 (getBean)
- Singleton vs Prototype Bean 생성 비용

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
