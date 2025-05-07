## ℹ️ Info
- 작성자: [최진영]
- 작성일: [2025-05-07]
- 관련 이슈/PR: #[이슈 번호] 또는 [PR 링크]
- 태그: #트레이싱 #로깅 #메트릭

---

## 📝 고민 배경

- 목표: 트레이스, 로그, 메트릭 기반의 관측 환경 구축

- 현재 상황: 분산 환경에서 요청에 대해 분산 추적을 할 수 없었고, 디버깅하기에 어려움이 있음


## 🤔 고민 내용

- 고민 포인트: 
  - #1 Observability 스택 구성을 어떻게 할 것인가
  - #2 Spring Boot 환경에서 어떻게 관측 데이터들을 수집할 것인가 

- 고려한 대안 #1: Observability 스택 구성을 어떻게 할 것인가
  - ELK vs Grafana Loki
  - Zipkin vs Tempo

- 고려한 대안 #2: Spring Boot 환경에서 어떻게 관측 데이터들을 수집할 것인가
  - Spring Boot 3.x 부터는 micrometer-tracing을 디폴트로 사용하게된다
    - micrometer brave vs micrometer openTelemetry 선택


- 기술적 제약: 한정된 운영 비용, 확장성, 사용 언어와 구현 기능에 부합하는 지 고려


---


## 💡 제안/선택한 방향

- OpenTelemetry 기반 Grafana Tempo + Loki + Prometheus 선택
  - ELK 대신 Grafana + Loki를 선택한 이유: 
    - ELK 설정과 운영의 복잡성 & 높은 비용
    - 개발 시간과 예산, 복잡도를 고려했을 때 Loki가 맞다고 판단
    - 빅테크 기업도 ELK의 복잡성에서 벗어난 Grafana + Loki로 전환하는 사례들이 존재
  - Zipkin 대신 Tempo를 선택한 이유:
    - Loki를 선택하게 되면서 Tempo, Loki, Prometheus를 하나의 Grafana 통해서 한 번에 시각화 가능
  - brave 대신 OpenTelemetry 기반을 선택한 이유
    - OpeeTelemetry가 CNCF에서 표준으로 자리 잡음
    - 많은 관측 도구(Tempo, Loki, Prometheus 등)들이 OpenTelemetry Protocol(OTLP)을 따르는 추세
    - OpenTelemetry 기반으로 진행하면 관측 도구들의 변경에서의 확장성이나 관측 데이터의 직렬화/역직렬화에서의 이점이 존재
    - brave는 래퍼런스가 많이 존재했기 때문에 적용하기에 간단했지만, 표준과 트랜드를 좆고 싶은 마음 또한 포함

- 구현 계획:   
  - OpenTelemetry 분석
  - OpemTelemetry Collector 탑재
  - 트레이싱(Tempo)부터 적용 후 Grafana UI로 확인
  - 로깅(Loki), 메트릭(Prometheus) 수집 진행


- 예상 결과: 실시간 추적, 로깅, 메트릭 정보를 시각화하여 간편한 디버깅과 더 빠른 장애대응 가능

