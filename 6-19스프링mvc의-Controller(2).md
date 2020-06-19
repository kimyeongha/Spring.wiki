`


@Controller
public class SampleController {
	
	private static final Logger logger = LoggerFactory.getLogger(HomeController.class);
	
	/**
	 * Simply selects the home view to render by returning its name.
	 */
	@RequestMapping(value = "/sample/abc", method = RequestMethod.GET)  //주소창에 넣는것이나 a태그는 get 방식이다. post방식은 form으로 밖에 못한다.
	public String sample() {
		logger.info("-----------------------------------sample");   //logger.info ==System.out.println();
		
	   //forward로 가버려
	
	return "sample/papa2";   //만약 return 값이 없이면 그냥 value 가 그대로 return 되어 버린다.  forward방식으로 
	        //만약 @RuquestMapping 이 두개면 전에꺼 + 뒤에꺼가 경로가 된다.  또 만약 리턴 없으면 가장 최근에꺼 가 리턴이 되어버림.
	}
	//@RequestMapping의 속성으로 get 을 하는 방법
	@RequestMapping(value="/basic",method= {RequestMethod.GET,RequestMethod.POST})
	public String basicGet1() {
		logger.info("basic111--------------------------both----------------------------------");
	   return "sample/papa2";
	}
	//@GetMapping으로 get 하는 방법
	  @GetMapping("/basicOnlyGet")
	  public void basicGet() {
		  logger.info("basic2-------------only-------222222222222222222-2222-22");
	  }

`

# @control 에서 RequestMapping에는 get방식과post방식을 속성을 통해 정할수 있다. 또한 annotation으로 지정할수도 있다.