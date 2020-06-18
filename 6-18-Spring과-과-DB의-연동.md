mavenrepository 에서 connector 를 받은 다음 pom.xml에 추가 !


만약 java.org. 다음 패키지를 또 만들려고 하면 root.context 에서 base-package주소 바꿔줌 persistence

Connection pool 
여러명의 사용자를 동시에 처리해야 하는 웹 어플의 경우 커넥션 풀을 이용해야 한다. 

-spring-jdbcㅡ이 라이브러리 사용하거나
-hikariCP사용 한다.

Mybatis  -api 는 (https://mybatis.org/mybatis-3/ko/configuration.html 참조)

sql사용 했을때 전통적인jdbc와 비교했을떄 자동으로 connection close 기능 자동 resultset처리  pstmt.setxxx도 자동으로 처리

4개의 라이브러리 다운 받아서 pom 에 저장

mybatis ,mybatis-spring ,spring-transaction, spring -jdbc

mapper xml 파일을 저장해야 한다.(mybatis-spring이 여기서 사용!)or interface+annotation 

sql과 그의 정보를 처리하는것을 정의  