## 1.root-에서 db주소확인
root-context 에 db와 연결정보 있음
## 2.db실행 할떄는  
### interface + annotation
`
###1.인터페이스
package org.zerock.mapper;

import java.util.List;

import org.apache.ibatis.annotations.Select;
import org.zerock.domain.BoardVO;

public interface BoardMapper {
 
	@Select("select* from tbl_board where bno>0")
  public List<BoardVO> getList(); 
  
}
`
### 테스트 
`RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
public class BoardMapperTests {
	private final Logger logger = LoggerFactory.getLogger(this.getClass());
	@Autowired
	private BoardMapper mapper;

	@Test
	public void testGetList() {
		mapper.getList().forEach(board -> logger.info(""+board));

	}
`

 
  ### -interface+ xml
  인터페이스는 위와 동일하나 어너테이션을 지운다 

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  
  <mapper namespace="org.zerock.mapper.BoardMapper">  <!-- 뭐 참조할꺼니  -->
      <select id="getList" resultType="org.zerock.domain.BoardVO">   <!-- 어디서 저장해서 return 하거냐 interface의 메소드이름이랑 id랑 가탕야함 -->   
        select * from tb1_board where bno>0
      
      </select>
  </mapper>
  






