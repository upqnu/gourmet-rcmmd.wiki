ORM(Object Relationship Mapping) 기술인 JPA는 Application의 Entity와 DB의 Table을 매핑하여 사용한다. DB는 데이터를 누가, 언제 생성 또는 수정했는지 기록하는 것이 매우 중요하다.
  
예를 들어 특정 데이터의 생성일시, 수정일시를 직접 입력한다고 가정해보자. 데이터의 종류, 엔티티가 1개라면 그냥 직접 입력하면 된다. 하지만 생성일시, 수정일시를 column으로 가지는 엔티티가 3~4개만 되도 이 반복작업이 질리게 될 것. 즉, 중복 작성해야 하는 필드를 손쉽게 입력할 방법일 필요함.
  
이럴 때 사용해야 하는 것이 바로 <u>_**JPA auditing**_</u>! 데이터를 감시(auditing)하고 있다가 생성 또는 수정이 발생하면 자동으로 값을 넣어주는 편리한 기능이다. 이런 감시라면 왠만하면 환영한다.
  
어떻게 활성화할까?
  
1. build.grade에 의존성 추가 ; 기본적으로 스프링 부트에서 gradle로 의존성을 관리하게 될 경우 `spring-boot-starter-data-jpa`만 추가해도 Audit을 하는데는 문제가 없다.
    
    ```groovy
    dependencies {
    		compile('org.springframework.boot:spring-boot-starter-data-jpa')
    }
    ```
    
2. SpringBootApplication에 @EnableJpaAuditing 어노테이션을 추가
    
    ```java
    *@EnableJpaAuditing*
    @SpringBootApplication
    public class SocialMediaFeedApplication {
    
        public static void main(String[] args) {
            SpringApplication.run(SocialMediaFeedApplication.class, args);
        }
    
    }
    ```
    
3. Auditing이 필요한 Entity에서 상속받을 클래스 생성 - 보통 BaseEntity 라는 이름을 붙임.
    
    ```java
    @Getter
    @MappedSuperclass
    @EntityListeners(AuditingEntityListener.class)
    public abstract class BaseEntity {
    
        @CreatedDate
        @Column(updatable = false)
        private LocalDateTime createdDate;
    
        @LastModifiedDate
        private LocalDateTime modifiedDate;
    
        @CreatedBy
        @Column(updatable = false)
        private String createdBy;
    
        @LastModifiedBy
        private String modifiedBy;
    
    }
    ```
    
    생생일시, 수정일시, 생성한 사람, 수정한 사람의 4가지 필드로 구성되는 경우가 많음.
    
    - `@MappedSuperclass`
        - Entity에서 Table에 대한 공통 매핑 정보가 필요할 때 부모 클래스에 정의하고 상속받아 해당 필드를 사용하여 중복을 제거.
        - BaseEntity가 부모 클래스가 되므로 이 어노테이션을 붙임. 그러면 위 BaseEntity의 4개 필드가 자식 클래스에서 자동으로 column으로 인식된다.

    - `@EntityListeners(AuditingEntityListener.class)`
        - 해당 클래스에 Auditing 기능을 포함시킴. 관련 엔티티 리스너(**`AuditingEntityListener`**)를 활성화시키도록 JPA에 지시. 이 리스너는 현재 사용자와 타임스탬프를 기반으로 감사 필드를 자동으로 설정
        - Entity를 DB에 적용하기 이전, 이후에 커스텀 콜백을 요청할 수 있는 어노테이션

    - `@CreatedDate (org.springframework.data)` **;** 데이터 생성 일시를 자동 저장

    - `@LastModifiedDate (org.springframework.data)` ; 데이터 수정 일시를 자동 저장

    - `@CreatedBy (org.springframework.data)` ; 데이터 생성자를 자동 저장

    - `@LastModifiedBy (org.springframework.data)` **;** 데이터 수정자를 자동 저장
  
4. Entity 클래스가 BaseEntity를 상속
    
    ```java
    @Getter
    @Entity
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    public class Football extends BaseEntity {
    
        @Id
        @GeneratedValue
        @Column(name = "user_id")
        private Long id;
    
        private String clubName;
    
        public Football(String clubName) {
            this.clubName = clubName;
        }
        
        public void changeName(String clubName) {
            this.clubName = clubName;
        }
    
    }
    ```
    
  
- 물론 BaseEntity 생성하지 않고 직접 클래스에 `@EntityListeners(AuditingEntityListener.class)` 선언하여 아래와 같이 설정해도 된다
    
    ```java
    @Getter
    *@EntityListeners(AuditingEntityListener.class)*
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @Entity
    public class Post {
    
    		// ...
    
        @Column(name = "created_at", updatable = false)
        *@CreatedDate*
        private LocalDateTime createdAt;
    
        @Column(name = "updated_at")
        *@LastModifiedDate*
        private LocalDateTime updatedAt;
    
    		// ...
    ```
    
  
참고)
  
https://web-km.tistory.com/42 (테스트까지 나와 있어 도움이 됨)
  
https://webcoding-start.tistory.com/53