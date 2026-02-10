# MVC 요청 흐름 (MVC Request Flow)

## 왜 (Why)

`@RestController`에 HTTP 요청이 도달하면 내부적으로 어떤 과정을 거치는가?
`DispatcherServlet`부터 응답 직렬화까지 흐름을 직접 추적하여 Spring MVC의 확장 포인트를 이해한다.

## 실험 설계 (Experiment Design)

**추적할 흐름:**
```
HTTP Request
  → DispatcherServlet.doDispatch()
  → HandlerMapping.getHandler()          ← RequestMappingHandlerMapping
  → HandlerAdapter.handle()              ← RequestMappingHandlerAdapter
  → ArgumentResolver                     ← @RequestBody, @PathVariable
  → Controller Method
  → ReturnValueHandler                   ← @ResponseBody
  → MessageConverter (Jackson)
  → HTTP Response
```

**실험:**
- [ ] `DispatcherServlet` 소스 코드 분석 및 디버거로 흐름 추적
- [ ] 커스텀 `HandlerInterceptor` 추가 후 처리 시간 측정
- [ ] `HandlerMethodArgumentResolver` 커스텀 구현
- [ ] `MockMvc`로 요청 흐름 단계별 테스트

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
