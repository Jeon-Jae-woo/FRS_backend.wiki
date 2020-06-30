# backend 공통사항
- 현재 migration이 적용되어 있지 않음 - 추후 개선 예정 (flyway)
- 변수명 규칙은 카멜표기법(Camel case) 사용
- 클래스, 함수 규칙은 파스칼표기법(Pascal Case) 사용
- 객체가 디비 테이블로 매핑되는 경우 객체는 카멜 표기법이지만 MySQL에서는 스네이크 표기법(Snake case)으로 지어짐
- DAO, DTO 구분 없음(귀찮음)

## application.properties
- 자신의 디비 및 여러 환경 설정을 직접 해야 함
```
spring.output.ansi.enabled=always
logging.level.com.ex1.last_project=DEBUG


# 디비 설정
spring.datasource.url=jdbc:mysql://localhost:3306/FRS_db?serverTimezone=UTC&characterEncoding=UTF-8 # 사용할 스키마 지정
spring.datasource.username=... # DB에서 사용하는 유저
spring.datasource.password=... # PASSWORD
spring.jpa.hibernate.use-new-id-generator-mappings=false # migration을 현재 사용하지 않으므로 false

spring.jpa.hibernate.ddl-auto=create # 스키마 자동 생성 옵션 create
spring.jpa.generate-ddl=true # 사용 여부
spring.jpa.show-sql=true # 쿼리 실행 시 로그에 찍힘 true

server.port=8181 # 서버 포트 지정

spring.security.user.name=... # 스프링 시큐리티 name, password 설정
spring.security.user.password=...
```

# AWS
무료 기간 끝나서 1$ 나감 ㅋㅋ