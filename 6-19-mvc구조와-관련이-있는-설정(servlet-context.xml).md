# 설정

* mvc 구조와 관련이 있는 설정(servlet-context.xml)

* mvc 구조와 관련이 없는 설정(root-context.xml):spring에서 필요한 환경설정

    db연동-jdbc,커넥션풀,mybatis,로그설정 등등 6/18일 했었던 것들.

tomcat 의 
web.xml은 tomcat설정 


# Spring 이 실행되는 순서 

프로젝트run!
 ->프로젝트내(main>webapp>web-inf>class>spring>view) web.xml 

 ->dispatcher.servlet > app-inf-servlet-context*(mvc는여기)

                      > root-context (mvc이외)
request 를 하면 
* . .  .  front-controller(Spring에서는DispatcherServlet)를 통해 처리한다.{forward로할지 redirect로할지}


`
<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/spring/root-context.xml</param-value>
	</context-param>
	
	<!-- Creates the Spring Container shared by all Servlets and Filters -->
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>

	<!-- Processes application requests -->
	<servlet>
		<servlet-name>appServlet</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>/WEB-INF/spring/appServlet/servlet-context.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
		
	<servlet-mapping>
		<servlet-name>appServlet</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>

</web-app>

`
*    그러고나면 url패턴을 맵핑해서 url-pattarn과 일치하면 src<java>org>zerock>homecontroller... @RequestMapping<이 어노테이션이 있는곳으로 에서 value 값이 pattern 과 같은 곳으로 이동한다.
`
private static final Logger logger = LoggerFactory.getLogger(HomeController.class);

/**

Simply selects the home view to render by returning its name. */ @RequestMapping(value = "/", method = RequestMethod.GET) public String home(Locale locale, Model model) { logger.info("Welcome home! The client locale is {}.", locale); //logger.info ==System.out.println();

Date date = new Date(); DateFormat dateFormat = DateFormat.getDateTimeInstance(DateFormat.LONG, DateFormat.LONG, locale);

String formattedDate = dateFormat.format(date);

model.addAttribute("serverTime", formattedDate );

return "home"; // 아무것도 없으면 forward 로 가고 redirect:로 쓰면 redirect로 간다. }

} 




`

* 3.다시 return home;을돌려주고 servlet-으로 간다 default값 forward형식으로 

`
<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/spring/root-context.xml</param-value>
	</context-param>
	
	<!-- Creates the Spring Container shared by all Servlets and Filters -->
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>

	<!-- Processes application requests -->
	<servlet>
		<servlet-name>appServlet</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>/WEB-INF/spring/appServlet/servlet-context.xml</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
		
	<servlet-mapping>
		<servlet-name>appServlet</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>

</web-app>



`
결국 servelet이랑 controller에서 데이더 가져가라 마라 컨트롤 하는것!  

