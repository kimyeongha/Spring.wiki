# Controller의 파라미터 수집
## 스프링을 사용하기 전에는...
Spring 전에는 Action 파일에서 매개변수값을 던지고 Dao의 method는 받는형식이였다.

Action 에서도 request.getParameter를 통해 매개변수를 다 받아왔다.!

## Spring을 사용하면 내부적으로 자동으로 수집을 해준다!

# 흐름   (바로 그냥 리퀘스트 해서 controller에서 처리할것인가 , 자료가 많아서 DTO에 매개변수로 던저서 할것인가.)
1.url주소로 http://localhost:8080/kyh/ex02?name=AAA&age=27
2.controller에ex02에 변수 를 저장해서 보낸다.
`	  @GetMapping("/ex02")
	  public String ex1(SampleDTO dto) {
		  logger.info(""+dto);
		  return "ex02";
	  }`

(SampleDto)

`
public class SampleDTO {

	  private String name;
	  private int age;
	
	  // getter , setter를 생성해준다.
	  public String getName() {
		return name;
	}
	
	public void setName(String name) {
		this.name = name;
	}
	public int getAge() {
		return age;
	}
	public void setAge(int age) {
		this.age = age;
	}
	
	@Override
	public String toString() {
		return "SampleDTO [name=" + name + ", age=" + age + "]";
	}
	
}
`
## SampleDto를 매개변수로 선언하여, 자동으로 setter메소드 동작하여 데이터 수집

`
  @GetMapping("/ex03")
	  public String ex3(@RequestParam("name") String name,
			  @RequestParam("age") String age) {
		  logger.info("name="+name);
		  logger.info("age="+age);
		  return "ex03";
	  }


`

