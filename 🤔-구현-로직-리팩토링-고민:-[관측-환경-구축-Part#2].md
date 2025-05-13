## ℹ️ Info
- 작성자: [최진영]
- 작성일: [2025-05-10]
- 관련 이슈/PR: #[이슈 번호] 또는 [PR 링크]
- 태그: #트레이싱 #로깅 #메트릭

---

## 📝 고민 배경

- 목표: OpenTelemetry Collector 및 텔레메트리 백엔드 적용


## 🤔 고민 내용

- 고민 포인트: 
  - #1 OpenTelemetry의 메트릭 수집 방법 탐구
  - #2 Prometheus push/pull 방식 선택

- 고려한 대안 #1: OpenTelemetry의 메트릭 수집 방법 탐구
  - OpenTelemetry에서 지원하는 Java Agent 사용
  - OpenTelemetry에서 지원하는 Spring Boot Starter 사용
  - Micrometer에서 제공하는 otlp 라이브러리 사용

- 고려한 대안 #2: Prometheus push/pull 방식 선택
  - Push와 Pull 방법 중 선택


- 기술적 제약: 우리 서비스에 얼마나 적합한가, 유지보수성


---


## 💡 제안/선택한 방향

- OpenTelemetry의 메트릭 수집 방법으로 micrometer-otlp를 사용하기로 결정
  - Spring Boot 3.x 부터는 micrometer를 디폴트로 사용하고 있다는 점(Spring과 micrometer는 서로 잘 통합되어 있다.)
  - OpenTelemetry에서 지원하는 것들을 사용하기에는 다양한 언어를 지원하는 상황에서 Java와 Spring를 위한 개발이 Spring + micrometer보다 원활하게 이루어질까하는 생각이 듦
  - Java Agent 같은 경우 Spring native image를 사용하게 되면 반영이 되질 않음.
  - OpenTelemetry Spring Boot Starter 또한 Java Agent의 대체제 느낌으로 사용하라는 느낌으로 보여짐

- 구현 계획:   
  - micrometer-tracing-bridge-otel 디펜던시 추가
  - OpenTelemetry Collector 도커 실행
  - 로그, 트레이스, 메트릭 정보를 Collector로 전송하기 위한 앤드포인트 설정

- 참고 래퍼런스
  - 로깅
    - [Otel 로그 앤드포인트 설정](https://docs.spring.io/spring-boot/reference/actuator/loggers.html)
    - [logback 이벤트를 otel log SDK로 전송하기 위한 appender 적용](https://github.com/open-telemetry/opentelemetry-java-instrumentation/tree/main/instrumentation/logback/logback-appender-1.0/library)
    - [Otel-Collector 설정: Loki에 로그 수집](https://grafana.com/docs/loki/latest/send-data/otel/)
  - 트레이싱
    - [Tracing: OTLP 디펜던시 추가](https://docs.spring.io/spring-boot/reference/actuator/tracing.html)
  - 메트릭
    - [매트릭 데이터를 Collector로 export 하기 위한 설정](https://docs.spring.io/spring-boot/reference/actuator/metrics.html#actuator.metrics.export.otlp)
    - [(참고) 프로메테우스 pull 방식 사용 시 추가 설정](https://prometheus.io/docs/guides/opentelemetry/)
    - [프로메테우스 push 방식 사용 시 메트릭 순서 보장을 위한 설정](https://github.com/prometheus/prometheus/blob/main/documentation/examples/prometheus-otlp.yml)
    - [프로메테우스 push/pull 방식에 대한 설명](https://grafana.com/blog/2023/07/20/a-practical-guide-to-data-collection-with-opentelemetry-and-prometheus/#6-use-prometheus-remote-write-exporter)

- 구현 내용
  - 프로메테우스에서 메트릭을 스크래핑하는 방식이 아닌, Collector에서 프로메테우스로 push하는 방식을 선택
    - 프로메테우스가 직접 스크래핑하는 방식은 OTLP receiver가 여러 인스턴스 일 떄, 메트릭의 방대한 양에 의한 스파이크가 존재할 수 있음
    - push 방식은 이를 개선할 수 있음.
    - OpenTelemetry Collector의 설정 파일(.yml)에 메트릭 Expoter를 `prometheus remote write exporter`로 사용해야한다.

## otel-collector.yml 예시
```yml
# Collector 설정

# Receiver
receivers:
  otlp:
    protocols:
      http:
        endpoint: "0.0.0.0:4318" # App과 Collector간의 HTTP 통신 포트

# Processor
processors:
  batch:

# Exporters
exporters:
  # traces
  otlp/tempo:
    endpoint: tempo:4317 # 트레이스 데이터를 Tempo로 내보내겠다.
    tls:
      insecure: true
  # logs
  otlphttp/logs:
    endpoint: "http://loki:3100/otlp" # 로그 데이터를 Loki로 내보내겠다.
    tls:
      insecure: true
  # metrics
  prometheusremotewrite: # 스크래핑 방식이 아닌 push 방식을 사용할 것이다.
    endpoint: "http://prometheus:9090/api/v1/write" # 메트릭 데이터를 Prometheus로 내보내겠다.
    tls:
      insecure: true

# 파이프라인 구성
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/tempo]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/logs]
    metrics/prod:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheusremotewrite]
```

