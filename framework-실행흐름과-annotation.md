# 6/17 framework spring start!

maven repository  - 잡다한 라이브러리 다모아져있어서 유익하다.

- 다양하게 의존하기위한 파일을 검색해 올수 있음. 이곳에서 text를 위한 framework 도 다운받음

1.annotation
한국어로 주석이란 뜻이지만 주석과는 다르다 컴파일할때 사용되는 주석으로 . //와 다르게는 의미를 가진다.
번역을 제대로 하게 하는것 . 예를 들어 오버라이딩의 경우 같은 이름이 많다. 그러면 어 ? 이상하네 하고 컴파일 오류가 날수 이으나 
착각하지 않게 도와주는 주석! @overriding
대표적으로는 
root-context에서 Scan 해서 해당 패키지 안에 있는 @component 가 있는 클래스를 객체화 해서 빈으로 관리한다. 



* Spring  annotation

@Autowired : 자신의 클래스가 의존적이므로 해당 클래스를 주입해달라고 요청하는 느낌! 꼭 넣어줘 !

 @Component:해당클래스가 스프링에서 객체로 만들어져서 관리하는 대상임을 jvm이 컴파일 할때 인식하도록함

* test관련 annotaion

@ContextConfiguration
일단 읽을라면 root -context로 읽어야하는데. 이 파일은 main에 있다 이것을 가능하게 해주는게

@runwith 
테스트시 이거를 런하라는 것을 알려줌

