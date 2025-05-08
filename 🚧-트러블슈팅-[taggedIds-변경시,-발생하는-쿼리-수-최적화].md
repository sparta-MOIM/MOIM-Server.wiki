## ℹ️ Info

**작성자**: 김형주([kim0527](https://github.com/kim0527))

**작성일**: [2025-05-08]

**관련 이슈/PR**: [#19](https://github.com/sparta-MOIM/MOIM-Server/issues/19#issue-2984329500)

**태그**: #DB

---

## ❓ 문제

- **문제 설명**: 
  - Post 도메인의 Feed 엔티티는 게시글을 읽어야 하는 유저의 목록을 `taggedUserIds`라는 List<UUID>로 관라히고 있었습니다.
  - JPA의 변경감지를 활용해서 taggedUserIds를 업데이트를 수행한 결과, **업데이트하려는 UUID에 개수에 맞춰** 아래와 같이 쿼리가 많이 발생한 것을 확인할 수 있었습니다.

- **재현 단계**: 
>기존 코드
```java
// Feed 엔티티의 taggedUserIds
@ElementCollection
@JdbcTypeCode(Types.VARCHAR)
@Column(name = "tagged_user_ids", nullable = false)
private List<UUID> taggedUserIds;

// 더티 체킹 로직
@Override
public Feed updateFeed(UUID id, UpdateFeedCommand command) {
  // todo : 예외처리
  Feed feed = feedRepository.findByTrackingId(id).orElseThrow(null);
  command.title().ifPresent(feed::updateTitle);
  command.content().ifPresent(feed::updateContent);
  command.imageUrl().ifPresent(feed::updateImageUrl);
  command.taggedUserIds().ifPresent(feed::updateTaggedUserIds);
  return feed;
}
```

>수정 Reqeut 내용
```
{
    "imageUrl": "www.imageUrl123.com",
    "taggedUserIds": [
        "1e036f22-5d51-4bfa-bcf5-6984d90f7181",
        "220ee70e-7f5e-405a-947a-5403dcb0dffd",
        "3ed5a7f7-8af0-49a7-ba33-54a8d1abbfc4"            // 총 3개
    ]
}
```

>발생한 쿼리
```
Hibernate: 
    delete 
    from
        feed_tagged_user_ids 
    where
        feed_id=?
Hibernate: 
    insert                        ... 1(3)
    into
        feed_tagged_user_ids
        (feed_id, tagged_user_ids) 
    values
        (?, ?)
Hibernate: 
    insert                        ... 2(3)
    into
        feed_tagged_user_ids
        (feed_id, tagged_user_ids) 
    values
        (?, ?)
Hibernate: 
    insert                        ... 3(3)
    into
        feed_tagged_user_ids
        (feed_id, tagged_user_ids) 
    values
        (?, ?)
```

---

## 🤔 원인 분석

- **근본 원인**: 
  - JPA는 List<T> 필드를 업데이트 할떄, 기존의 List<T>를 삭제하고 업데이트하려는 List의 원자 개수만큼 insert를 수행하는 것을 알 수 있었습니다.

## ✨ 문제 해결

- **해결책**: 
  - ManyToOne으로 해결할 수 있으나, **taggedUserIds의 경우 별도의 id를 가질 필요가 없고 Feed와 생명주기가 같기 떄문에** Bulk Insert로 해결하는 방식 채택

>EntityManager를 활용한 Bulk Insert 구현
```java
@Component
@RequiredArgsConstructor
public class FeedEntityManagerImpl implements FeedEntityManager {

  @PersistenceContext
  private EntityManager em;

  @Override
  @Transactional
  public void updateTaggedUserIds(Long feedId, List<UUID> userIds) {
    em.createNativeQuery("DELETE FROM feed_tagged_user_ids WHERE feed_id = :feedId")
        .setParameter("feedId", feedId)
        .executeUpdate();

    StringBuilder queryBuilder = new StringBuilder();
    queryBuilder.append("INSERT INTO feed_tagged_user_ids (feed_id, tagged_user_ids) VALUES ");

    for (int i = 0; i < userIds.size(); i++) {
      queryBuilder.append("(:feedId, :userId").append(i).append(")");
      if (i < userIds.size() - 1) {
        queryBuilder.append(", ");
      }
    }

    Query query = em.createNativeQuery(queryBuilder.toString())
        .setParameter("feedId", feedId);

    for (int i = 0; i < userIds.size(); i++) {
      query.setParameter("userId" + i, userIds.get(i).toString());
    }

    query.executeUpdate();
  }
}
```
>발생한 쿼리

```
Hibernate: 
    DELETE 
    FROM
        feed_tagged_user_ids 
    WHERE
        feed_id = ?
Hibernate: 
    INSERT 
    INTO
        feed_tagged_user_ids
        (feed_id, tagged_user_ids) 
    VALUES
        (?, ?), (
            ?, ?
        ), (
            ?, ?
        )
```
  