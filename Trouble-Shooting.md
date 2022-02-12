## 프로젝트 진행 중 발생했던 이슈들에 대해 정리한 Wiki
- 정리를 하게 된 배경
- 개념 & 해결 방법(선택한 이유)
- 참고문서

<br>

### _💡 JPA N+1 [주현]_

<br>

### _💡 Join vs Subquery [지환]_

<br>

### _💡 Kotlin에서의 데이터 유효성 검증(@Valid, @field) [주현]_

<br>

### _💡 Spring Security - WebSecurity vs HttpSecurity [지환]_

<br>

### _💡 Swagger2 vs Swagger3 [지환]_

<br>

### _💡 Spring Data JPA - CascadeType.REMOVE vs orphanRemoval true [주현]_

<br>

### _💡 RDBMS(PostgreSQL Self References Delete)[주현]_

<br>


### _💡 Hibernate - Database Initialization Strategy [주현]_
<details>
<summary> 펼쳐보기</summary>

> spring.jpa.generate-ddl vs spring.jpa.hibernate.ddl-auto
- JPA에서 데이터베이스 초기화 전략에 대해 두 속성의 차이점에 대해 정확히 파악하고 올바르게 사용하고자 정리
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
- https://docs.spring.io/spring-boot/docs/1.1.0.M1/reference/html/howto-database-initialization.html
</details>
<br>

### 💡 ~ktlint 의존성 build fail(feat. Jenkins)~

<br>

### _💡 One table vs Multiple tables [주현]_

<br>

### _💡 MongoDB Schema Design [지환]_