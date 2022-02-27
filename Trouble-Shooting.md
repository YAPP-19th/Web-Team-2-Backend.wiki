## 프로젝트 진행 중 발생했던 이슈들에 대해 정리한 Wiki
- 정리를 하게 된 배경
- 개념 & 해결 방법(선택한 이유)
- 참고문서

<br>

### _💡 반복되는 코드에 대한 리팩토링 및 디자인 패턴 적용기 - 주현_

<br>

### _💡 JPA N+1 - 주현_

<br>

### _💡 Join vs Subquery - 지환_

<details>
<summary> 펼쳐보기</summary>

## 정리를 하게 된 배경

→ 비슷한 역할을 하는 것 같은 두 기능이 무슨 차이가 있는지?

→ 성능 상의 차이가 존재하는지에 대한 궁금증

## 차이점과 사용법(개념)

한줄로 요약해보면, 될 수 있으면 join을 사용하는 게 성능적으로 좋다.

subquery의 경우에는 내부 쿼리만으로는 실행이 불가능하기 때문에 외부 쿼리문에 의존해야한다!

```sql
SELECT
 name,
 cost
FROM product
WHERE id =
( SELECT product_id
   FROM sale
   WHERE price = 2000
        AND product_id = product.id );
```

price가 2000인 친구들을 검색하는 subquery는 외부의 product.id를 계속해서 참조해야한다. 따라서 한번에 두개를 모두 들고와서 연산하는 join보다는 성능적으로 안좋을 수밖에 없다.

하지만, subquery만이 가능한 것들이 존재한다.

그렇다면 join으로 변경할 수 있는 것들과 subquery로 사용할 수 있는 것들을 정리해보자!

### join과 subquery문 둘다 사용이 가능한 것 → join을 사용하자!

스칼라 서브 쿼리 

→ 그냥 join으로 변경이 가능하다.

IN 연산자 안에 있는 서브 쿼리 

→ 그냥 join으로 변경이 가능하다.

NOT IN 연산자 안에 있는 서브 쿼리 

→ NOT 대신 NULL을 사용함으로써 join으로 변경하자, JOIN하는 위치를 잘 지정해서 JOIN해주자

EXISTS, NOT EXISTS 연산자 안의 상관관계 서브 쿼리 

→ NOT 대신 NULL을 사용함으로써 join으로 변경하자, JOIN하는 위치를 잘 지정해서 JOIN해주자

### subquery만 사용이 가능한 쿼리

GROUP BY를 사용한 서브 쿼리가 FROM 절에 있을 때

집계된 값을 반환하는 서브쿼리가 WHERE 절에 있을 때

서브 쿼리가 ALL 연산자에 있을 때

- 왼쪽: join, 오른쪽: Subquery
![image](https://user-images.githubusercontent.com/50076031/155868222-3d6dfcf5-0539-4012-92c2-2b7b3c1ac8ba.png)


## 참고자료

[https://kimsyoung.tistory.com/entry/SUBQUERY-와-JOIN-의-차이-上](https://kimsyoung.tistory.com/entry/SUBQUERY-%EC%99%80-JOIN-%EC%9D%98-%EC%B0%A8%EC%9D%B4-%E4%B8%8A)

[https://kimsyoung.tistory.com/entry/SUBQUERY-와-JOIN-의-차이-下](https://kimsyoung.tistory.com/entry/SUBQUERY-%EC%99%80-JOIN-%EC%9D%98-%EC%B0%A8%EC%9D%B4-%E4%B8%8B)

[https://kimsyoung.tistory.com/entry/서브-쿼리의-종류에는-무엇이-있을까](https://kimsyoung.tistory.com/entry/%EC%84%9C%EB%B8%8C-%EC%BF%BC%EB%A6%AC%EC%9D%98-%EC%A2%85%EB%A5%98%EC%97%90%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%B4-%EC%9E%88%EC%9D%84%EA%B9%8C)

</details>

<br>

### _💡 Kotlin에서의 데이터 유효성 검증(@Valid, @field) - 주현_

<br>

### _💡 Spring Security - WebSecurity vs HttpSecurity - 지환_

<br>

### _💡 Swagger2 vs Swagger3 - 지환_

<br>

### _💡 Spring Data JPA - CascadeType.REMOVE vs orphanRemoval true - 주현_

<details>
<summary> 펼쳐보기</summary>

### 정리를 하게 된 배경
- JPA에서 연관 관계에 대해 추가, 삭제 등의 작업을 할 때 사용할 수 있는 옵션인 CascadeType, orphanRemoval 등의 차이점을 파악해보고 정확하게 사용하기 위해

### 정리
#### CascadeType.REMOVE
- `CascadeType.REMOVE`는 부모 엔티티가 삭제되면 자식 엔티티도 같이 삭제
- 부모가 자식의 삭제 생명 주기를 관리
- 하지만 부모 엔티티가 자식 엔티티의 관계를 제거해도 자식 엔티티는 삭제되지 않고 그대로 유지됨

#### CascadeType 타입
```java
package javax.persistence;

public enum CascadeType {
    ALL,
    PERSIST,
    MERGE,
    REMOVE,
    REFRESH,
    DETACH;

    private CascadeType() {
    }
}
```

#### orphanRemoval = true
- `orphanRemoval = true` 설정 또한 부모 엔티티가 삭제되면 자식 엔티티도 삭제됨
- 하지만 이 옵션은 부모 엔티티가 자식 엔티티의 관계를 제거하면 자식은 고아(orphan)로 취급되어 삭제됨

```java
/* 
Team - Member이 1:N인 경우
 - 1) 부모 엔티티를 삭제하는 경우
 - 2) 부모 엔티티가 자식 엔티티의 관계를 제거하는 경우
*/

// 1)
tempRepository.delete(team);

// 2) CascadeType와는 다르게 orphanRemoval 설정의 경우 아래 쿼리에 대한 delete 쿼리문이 실행이 됨
team.getMembers().remove(1);

```

### 참고
- https://tecoble.techcourse.co.kr/post/2021-08-15-jpa-cascadetype-remove-vs-orphanremoval-true/

</details>

<br>

### _💡 RDBMS(PostgreSQL Self References Delete) - 주현_

<br>


### _💡 Hibernate - Database Initialization Strategy - 주현_
<details>
<summary> 펼쳐보기</summary>

> spring.jpa.generate-ddl vs spring.jpa.hibernate.ddl-auto

### 정리를 하게 된 배경
- JPA에서 데이터베이스 초기화 전략에 대해 두 속성의 차이점에 대해 정확히 파악하고 올바르게 사용하고자 정리

### 정리
- spring.jpa.generate-ddl
  - true 로 설정 시 서버 시작 시 DDL을 생성하여 연동된 데이터베이스에 반영
  - default values는 false
  - (boolean) true나 false만 선택 할 수 있음
- spring.jpa.hibernate.ddl-auto
  - 데이터베이스 초기화 전략을 보다 세밀하게 제어하는 설정 기능
  - (enum) 타입으로 관리하며 default value는 create-drop
    - `none`: 아무런 전략을 취하지 않음
    - `create-drop`: SessionFactory가 시작될 때 드랍 및 생성을 하고, SessionFactory가 종료될 때 드랍을 수행
    - `create`: SessionFactory가 시작될 때 데이터베이스를 드랍하고, 생성된 DDL을 실행
    - `update`: 변경된 스키마 적용
    - `validate`: 변경된 스키마가 존재하면 출력하고 애플리케이션 종료

### 참고
- https://docs.spring.io/spring-boot/docs/1.1.0.M1/reference/html/howto-database-initialization.html

</details>

<br>

### 💡 ~ktlint 의존성 build fail(feat. Jenkins)~

<br>

### _💡 One table vs Multiple tables - 주현_

<br>

### _💡 MongoDB Schema Design - 지환_