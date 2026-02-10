# 메모리 모델 (Memory Model)

## 왜 (Why)

JVM Heap의 세대별 구조(Young Generation - Eden/Survivor, Old Generation)가 실제로 어떻게 동작하는가?
객체 생명주기에 따라 GC가 어떤 영역에서 수집하는지 GC 로그로 확인한다.

## 실험 설계 (Experiment Design)

- [ ] GC 로그 활성화: `-Xlog:gc*:file=gc.log:time,uptime,level,tags`
- [ ] 단기 객체 다량 생성 → Minor GC 유도 및 Eden → Survivor 이동 관찰
- [ ] 장기 생존 객체 → Old Generation 승격(promotion) 관찰
- [ ] `jmap -histo` 로 힙 구조 스냅샷 분석
- [ ] `Object` 헤더 크기 실험 (압축 포인터 on/off 비교)

**JVM Flags:**
```
-Xms256m -Xmx256m
-XX:+UseG1GC
-Xlog:gc*:stdout:time,uptime,level,tags
-XX:+PrintGCDetails (Java 8 legacy 비교용)
```

## 결과 (Results)

<!-- 실험 완료 후 채워주세요 -->

| 객체 생성 패턴 | Minor GC 빈도 | Promotion 발생 |
|---|---|---|
| 단기 객체 대량 | - | - |
| 장기 생존 객체 | - | - |

## 결론 (Conclusion)

<!-- 실험 완료 후 채워주세요 -->
