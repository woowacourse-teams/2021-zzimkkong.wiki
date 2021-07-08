- test 메서드에 추가
```java
.given(DocumentUtils.getRequestSpecification())
.accept("application/json")
.filter(document("기능명/get", DocumentUtils.getRequestPreprocessor(), DocumentUtils.getResponsePreprocessor())) 
//기능명에 도메인명 작성하고 그 뒤에 메서드명을 적습니다.
```

- build.gradle에 asciidoctor 재생  
build/generated-snippets/기능명/메서드명 에 `http-request.adoc`, `http-response.adoc` 기타 등등 추가되었는지 확인  

- src/docs/asciidoc/index.adoc에 아래와 같이 추가  
```
include::기능명.adoc[] //기능명은 도메인명
```

- src/docs/asciidoc/기능명.doc 추가(member.doc 참고)
```
== 기능명
=== 기능명과 하나의 기능 
==== Request
include::{snippets}/기능명/http-request.adoc[]
==== Response
include::{snippets}/기능명/http-response.adoc[]
```

- ./gradlew clean bootJar 실행  

- src/main/resources/static/docs에 index.html에 자신의 api가 추가되었는지 확인  

- application 돌리고 http://localhost:8080/docs/index.html에 접속해서 반영되었는지 확인  