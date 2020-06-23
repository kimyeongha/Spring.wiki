
## 리턴 타입으로는 여러가지 타입이 있을수 있음. 
1. void type
* value 값 그대로 반환 >ㄴerverservlet에 있는 suffix,prefix와 결합
2.String type
return 값을 반환 해서 serverservlet에 있는 suffix,prefix와 결합
3.object type

json(javaScript on Native)
controller(java) > javascript  > jsp  
json을 이용한다.
###`@GetMapping("/ex08")`
###  ` public @ResponseBody SampleDTO ex06() {  //return하기 위해서는 어너테이션 필요`
 ###       ` logger.info("/ex08.................");`
###		`  SampleDTO dto = new SampleDTO();`
 ###       ` dto.setAge(10);`
 ###       ` dto.setName("홍길동");`
###		 ` return dto;`
###	`  }`
결과값 {"name":"홍길동","age":10} javascipt  배열로 저장.
4.ResponseEntity type
ResponseEntity 타입: http protocol의 해더정보를 전달할때 사용.