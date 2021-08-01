### 준비
- 스프링 부트 `build.gradle`에서 의존성을 추가한다.

```
dependencies {
    implementation 'org.flywaydb:flyway-core:6.4.2'
}
```

- `application.properties`에 아래 설정을 추가한다.

```
# flyway
spring.flyway.baseline-on-migrate=true
spring.flyway.baseline-version=0
spring.flyway.useMysqlMetadata=true
```
- spring.flyway.baseline-on-migrate
  - 기본값 : false
  - false로 하려면 flyway_schema_history 테이블이 생성되어 있어야 함
  - true로 하면 flyway_schema_history 테이블이 없는 경우 생성함

- spring.flyway.baseline-version
  - 기본값 : 1
  - 보통 버전파일이 V1__의 형태로 버전 1부터 시작하기 때문에 0으로 하는 것을 추천
  - 
