Spring 전에 
## `request,setAttribute("xxxx",list)     request.getAttribute(list)`  와 유사

##  Model 전달자 
보통 보면 view 에서 서버쪽으로 controller으로 데이터가 이동되는데 
반대로 컨트롤러에서 생선된 데이터를 담아서 jsp에 보내는 존재이다.
모델 2에서 사용하는.request.setattribute()와 유사한역할을 한다.
### `model.addAttribute()`를 Spring 에서 사용한다.  -매겨변수가 2개면 set 역할 1개면 get역할 overriding과 비슷

1. 나의 주소창 
### http://localhost:8080/kyh/ex05?name=aaa&age=11&page=9

2. 그럼 컨트롤러에 간다.
### ` @GetMapping("/ex05")
	  public String ex05(SampleDTO dto,@ModelAttribute("page")int page) {  //굳이 sampleDTO에 없을경우 그래도 출력하고 싶다 !
	    logger.info("dto:" +dto);
	    logger.info("page:"+page);
		  return "sample/ex05";`
3.###   private String name   , private int age;    <보시다 싶이 page가 없음

4.###  컨트롤러 의sample/ex5.jsp 의 내용  >>>> <h2>SAMPLEDTO ${sampleDTO}</h2>  <h2>page ${page}</h2>   //sample 은 소문자!!
###  이렇게 하면 page가 DTO에 없어도 출력 가능 . DTO에 생성하긴 애매한 데이터를 이렇게 출력 함.

## 그리고 또다른 데이터 전달 타입으로는 RedirectAttribute가 있다.
일회성으로 데이터 전달 
 controller에
  ###  ` @GetMapping("/ex06") `
### 	`  public String ex06(RedirectAttributes rttr) {`
### 		`  rttr.addFlashAttribute("name", "kakaka");   `
### 		`  return "redirect:ex06";  //return 할떄 redirect:을 꼭붙혀 줘야한다.`
### 	`  }`
하지만 redirect 방식으로는 controller > jsp 로 못감 controller > controller(forward)> jsp 방식밖에 안됨

그러므로 
 //redirect 방식으로 데이터 전달 
###  `@GetMapping("/ex06")` 
###  `public String ex06(RedirectAttributes rttr) {` 
### ` rttr.addFlashAttribute("name", "kakaka");   //redirect방식이니까 뭐 그 전에데이터는 됫고 이거만 보내줘라`	 
### `return "redirect:sample/ex07";  //return 할떄 redirect:을 꼭붙혀 줘야한다.`	  
### ` }    //redirect 방식은 ex06>ex06 jsp로 못가니까 06 >07(forward) >07.jsp로` 
### ` @GetMapping("/ex07")` 
### ` public String ex07(@ModelAttribute("name") String name) {` 
### ` return "sample/ex07";`	 
### `} `  
	

