1.root-에서 db주소확인
root-context 에 db와 연결정보 있음
2.db실행 할떄는  
1. annotation+interface
###`boardMapper(interface)`
###`package org.zerock.mapper;`

###`import java.util.List;`

###`import org.apache.ibatis.annotations.Select;`
###`import org.zerock.domain.BoardVO;`

###`public interface BoardMapper {`
###` //annotation+interface 로 할까 xml로 할까 둘중 하나로 골라야 함 밑에는 xml로 할꺼니까 일단 주석 처리 `
###	`//@Select("select* from tbl_board where bno>0")`
### ` public List<BoardVO> getList();  //추상메소드 interface는 추상매소드만 쓸수잇잖어`
  
###`}`

# MapperTest
###
###
###
###
###
###
###

1. interface+xml
