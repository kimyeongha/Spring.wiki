# 스프링mvc를 이용할경우 특징
* 스프링mvc를 사용할경우 작성되는 controller는 httpServletRequest,httpServletResponse를 사용할필요가 거의 없다
* get,post방식을 어노테이션으로 처리가능
* 상속/인터페이스방식대신 어노테이션만으로 필요한 설정가능

실습
`
<!-- Handles HTTP GET requests for /resources/** by efficiently serving up static resources in the ${webappRoot}/resources directory -->
	<resources mapping="/resources/**" location="/resources/" />

	<!-- Resolves views selected for rendering by @Controllers to .jsp resources in the /WEB-INF/views directory -->
	<beans:bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<beans:property name="prefix" value="/WEB-INF/views/" />
		<beans:property name="suffix" value=".jsp" />
	</beans:bean>
	
	<context:component-scan base-package="org.zerock.controller" />    <<여기 말하는거임
	
	

conroller안에 만들라 했으니 만들겟다. 그러므로 스프링에서 스캔한다음  객체(Bean)로 등록이 된다.
그리고 컨트롤러 안에 하나 의class를 생성한다.

`package org.zerock.controller;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
@RequestMapping(value="/sample/*")

public class SampleController {
	private static final Logger logger = LoggerFactory.getLogger(SampleController.class);
   // value 생략가능
	@RequestMapping("")
    public void basic() {   //리턴타입이 없는 basic 이름의 매소드 
	    logger.info("------------------------------basic-----------------------------");
    }
	
	
}`


이것을 통해 우리는 주소가 http://localhost:8080/controller/sample/아무값으로  주소를 통제 가능하다.  (여기서controller는 내가 tomcat에서 server 주소 controller까지 설정햇음.)



