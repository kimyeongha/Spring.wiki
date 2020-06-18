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

log4jdbc-log4j2설정
.console 화면을 어떻게 표시할까 설정할수 있는 라이브러리 
1. sql값을 표처럼 나오게 함.
2.info값에 레벨을설정해 결과를필터링해 깔끔하게 나오게함. 

1.라이브러리 추가(pom.xmk)
2.로그 설정 파일 추가하는 작업
  src/main/resource 밑에 log4jdbc.log4j2.pror
3.JDBC 의 연결 정보를 수정(root-context.xml)
(로그레벨의 범위)
fatal:아직 심각한 에러가 발생한 상태 시스템적으로 심각한 문제가 발생하여 어플리케이션 작동이 불가능 하다 일반적으로 보기 힘듬.
ERROR : 요청을 처리하는중 문제가 발생한 상태 
WARN : 처리가능한 문제지만 향후 시스템 에러의 원인이 될수 있으므로 경고성 메세지
INFO  로그인, 상태변경과 같은 정보성 메세지
DEBUG :개발시 디버그 용도로 사용한 메세지
TRACE :![](https://blogfiles.pstatic.net/MjAyMDAzMjJfMTM5/MDAxNTg0ODY2OTc0NTQw.N97km_z9xXC3h13qrRVxpl8cmItZu0kxN2GUuX3v3rMg.5zRHKQH49_9L4t9A9tgV5IGzb2P9tdsBA_jyxLzOM4Ag.PNG.pyh3887/image.png)