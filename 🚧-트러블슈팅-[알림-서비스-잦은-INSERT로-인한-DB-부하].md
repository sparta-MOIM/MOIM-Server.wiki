## ℹ️ Info

**작성자**: [kim946509]  
**작성일**: [2025-05-07]  
**태그**: [#성능, #데이터베이스, #알림, #Batch-Insert]

---

## ❓ 문제

- **문제 설명**: 겪었던 오류/에러 또는 트러블 사항을 구체적으로 작성해주세요.  
  - 어떤 상황에서 발생했는지? 
성능 테스트를 진행한 결과 잦은 insert로 인하여 DB 부하가 매우 심하였고, TPS가 상당히 낮게 측정되었습니다. 이러한 문제를 발견하여 성능 개선을 진행하게 되었습니다.

- **서비스 소개 단계**: 알림은 다음과 같이 처리됩니다.
  - 알림 처리 로직: 
    1. `organization-apply-notification 토픽 발송' (메세지에 받은 유저 list가 담겨있음)
    2. notification-service에서 토픽 consume.
    3. 알림 전송 및 db에 저장

- **테스트 단계**: 문제를 재현하기 위한 구체적인 절차를 작성해주세요.  
  - 테스트 환경: 
    1. 쓰레드 수(사용자 수) : 1000
    2. 지속시간 : 3분
    3. 타켓 처리량 : 6000

타켓 처리량을 설정하여 1초에 100개의 토픽이 발송되었습니다. 200명을 대상으로 하는 알림으로 1초에 100개 * 200 = 20000개 데이터가 DB에 insert 되도록 진행하였습니다.
테스트 결과는 다음과 같습니다.

![image](https://github.com/user-attachments/assets/85252e59-43e2-43e3-a5c7-acf396fe567a)
![image](https://github.com/user-attachments/assets/1f60782b-3bda-4cc5-8ba5-80e19f6f8261)

<div align="center">
<img src="https://github.com/user-attachments/assets/8f97cc18-f35f-4160-8eaa-47b11c6fdc15" width="300"/>
</div>
---

## 🤔 원인 분석

- 트러블의 원인을 분석한 내용을 구체적으로 작성해주세요.  
  - TPS가 매우 낮습니다. 원인은 분당 약 30,000개의 쿼리를 전달하기 때문에 이로인해 DB쓰기가 지연이 되었습니다.
  - 서비스의 특성상 여러명에게 동시에 보내는 알림이 많았습니다. 예를들어 모임에 새로운 인원이 신청했을때 해당 모임의 관리자들에게 모두 알림이 가도록 하였는데  이때 알림 한건만으로도 상당히 많은 insert문이 생성되었습니다. 해당 메서드는 jpa의 saveAll() 메서드를 사용하였었습니다.
- **근본 원인**: (선택) 문제의 근본적인 원인을 요약해주세요.  
  - JPA의 saveAll() 메서드의 내부 구현을 살펴보면 save()메서드가 반복적으로 실행되며, 쿼리를 하나씩 보내는 형식입니다.

---

## ✨ 문제 해결

- **해결책**: 문제를 해결한 구체적인 방법과 그 이유를 작성해주세요.  
  - Insert 성능을 개선하기 위해 Batch연산을 적용하여 Insert 쿼리를 하나로 묶어서 보냈습니다.
  - 왜 이 해결책을 선택했는지? : 매번 save요청을 보내면 요청을 보내는것보다 묶어서 보낼시 개별 Insert보다 네트워크 및 DB I/O 비용이 훨씬 적기 때문입니다.
- **구현 단계**:  DBC Tempalte을 활용해서 Batch Insert를 적용
  1. application.yml db 연결 설정 추가
`  datasource:
    url: ${NOTIFICATION_DB_URL}?rewriteBatchedStatements=true`
  2. 기존 jpa saveAll메서드 대신 jdbcTeamplate을 활용한 batchUpdate로 수정
`@Override
    public void saveAll(List<Notification> notificationList) {
        String sql = "INSERT INTO p_notification ("
                + "tracking_id, notification_type, access_tracking_id, receiver_tracking_id, content, is_read, "
                + "created_at, created_by, modified_at, modified_by) " +
                "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)";

        jdbcTemplate.batchUpdate(sql,
                new BatchPreparedStatementSetter() {
                    @Override
                    public void setValues(PreparedStatement ps, int i) throws SQLException {
                        Notification notification = notificationList.get(i);
                        UUID trackingId = UUID.randomUUID();
                        LocalDateTime createdAt = LocalDateTime.now();
                        LocalDateTime modifiedAt = LocalDateTime.now();

                        ps.setString(1, trackingId.toString());
                        ps.setString(2, notification.getNotificationType().name());
                        ps.setString(3, notification.getAccessTrackingId().toString());
                        ps.setString(4, notification.getReceiverTrackingId().toString());
                        ps.setString(5, notification.getContent());
                        ps.setBoolean(6, false); // 읽지 않음
                        ps.setTimestamp(7, Timestamp.valueOf(createdAt));
                        ps.setString(8, "System"); // 생성자
                        ps.setTimestamp(9, Timestamp.valueOf(modifiedAt));
                        ps.setString(10, "System"); // 수정자
                    }

                    @Override
                    public int getBatchSize() {
                        return notificationList.size();
                    }
            }
        );
    }`
  
- **성과**: 해결 후 어떤 개선이 있었는지 정량적/정성적으로 작성해주세요.  
  - 쿼리 실행시간
batch Insert : 평균 32ms
jpa saveAll : 평균 321ms
200명에게 알림을 보내는것 만으로 10배의 속도 차이가 발생했습니다.
   - tps 비교(0.9 -> 25, 약 25배 향상)
   0.6~1.2사이였던 반면, 계속해서 최대 25를 유지하였습니다. 
   - 처리시간 ( 800ms -> 40ms, 20배 향상)
![image](https://github.com/user-attachments/assets/c3df5713-37c1-48f9-8f6d-37fe14e6fe0d)
