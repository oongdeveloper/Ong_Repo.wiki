
static 변수(정적 변수) - 프로그램이 실행되고 종료될 때까지 메모리에 존재하는 변수
					   - 모든 객체가 하나의 값을 공유

final 변수 - 초기화된 값에서 변경이 불가능.
		   - 값을 바꿀 수 있는 변수가 아닌 값이 정해져 있는 상수로 선언하겠다는 의미이다.
		   - 변경시키려 하면 컴파일 에러
	
Static final - 객체가 여러개여도 하나의 값만을 가지면 될 때 사용.( + 값이 변경되면 안될 때)

IDE 란? - SW를 효율적으로 개발하기 위한 통합개발환경 SW Application Interface.
		- 코드 편집기, 디버거, 컴파일러, 인터프리터 등을 포함
		- 개발자가 SW 를 개발하는 과정에서 필요한 모든 작업을 하나의 SW에서 처리할 수 있도록 환경을 제공한다.

Maven - 라이브러리 관리, Repository 관리
	  - 프로젝트 관리 도구
	  - pom.xml 에 명시되어 있는 라이브러리를 download 해줌

웹 서버 - 정적 페이지만 서비스 가능


WAS - 동적으로 동작.
	- 동적 페이지도 서비스 가능
	- 대표적으로 Tomcat 등이 있다.
	
 * 웹 서버와 WAS 모두의 장점을 살려 두가지를 병행해서 사용하는 추세이다.
 
컴포넌트 - 독립적인 Sw 모듈
		 - 독립적인 업무 또는 기능을 수행하는 모듈로써 이후 시스템을 유지보수 할 때 교체가능한 부품
		 
싱글톤 - 기본적으로 1개만 생성, Default
프로토타입 - getBean() 마다 새로 생성

스프링 IoC 컨테이너
	-. 스프링에서 객체를 관리하는 컨테이너
	-. 컨테이너 역할을 수행하는 Interface = BeanFactory, ApplicationContext
	-. BeanFactory - 빈 객체 관리, 빈 객체 간 의존 관계 설정
	-. ApplicationContext - BeanFactory 객체를 상속받은 인터페이스, 관리기능 외에 추가 기능 제공(라이프 사이클 관리, 메세지 지원, 이벤트 지원 등)
	-. web.xml 파일 설정으로 객체 생성
	
	
MVC 패턴 
- 첫 시작 패키지는 Controller

- Model 계층
	-. DAO(DB에 접속하여 데이터를 가져오는 클래스)
	-. 자바빈과 같은 Table 의 컬럼을 Object 로 변환시키는 domain 계층
	-. dao 계층을 활용하여 직접적인 기능을 구현하는 Service 계층 등으로 나뉨

- Controller 계층
	-. 비즈니스 로직과 모델의 상호동작의 조정 역할을 한다.

패키지 패턴 - com.samsung.galaxy 
			- 회사인지, 동호회(org)인지 등의 성격 결정
			- 자사의 그룹 또는 사명 등
			- 프로젝트 ID

* Spring MVC 의 Request 처리 순서
	- Request 가 들어오면 Spring 에서 제공하는 DispatcherServlet(일종의 Front Servlet) 클래스가 요청을 가로챈다.
	- DispatcherServlet 이 HandlerMapping 에게 어떤 Controller 에게 요청을 위임하면 좋을지 요청
	- 요청에 매핑된 Controller 를 반환 (@RequestMapping 을 통하여 요청을 처리할 메소드에 도달)
	- Controller 에서는 해당 요청을 수행할 Service 객체를 주입받아 위임한다.
	- Service 에서는 요청에 필요한 대부분의 작업을 담당하며, DB 접근은 DAO 객체를 주입받아 위임
	- DAO 는 Mybatis 설정을 이용해서 DB와 연결하고 결과값을 Service 에 Return (Controller 에서부터 VO 객체를 받아 담아서 Return)
	- Return 받은 값을 Service 객체가 Controller 에 return
	- DispatcherServlet 은 ViewResolver 에 Return 받은 View 에 대한 정보를 넘긴다.
	- ViewResolver 는 해당 View 를 찾아 DispatcherServlet 에 Return
	- DispatcherServlet 은 해당 View 에 지시하고 View 는 응답 로직을 처리
	- DispatcherServlet 이 렌더링된 View 를 Response 한다.
	
	
			
 * pom.xml
	- Spring 환경에서의 설정역할.
	- dependency, properties - 의존성 관리, 설정정보들을 가지고 있음.
	- 의존성 관리 부분으로 사용된다.
	- <properties> 태그 - 변수의 개념, 상수(final static 으로 선언, 이곳저곳에서 사용)로 선언하는 변수 등을 이곳에 선언, 한번에 관리.
	- <repositories> 태그 - 실제 라이브러리를 다운받을 장소를 의미.
 
 * web.xml
	- xml 파일로 설정 부분
	- servlet 과 url-pattern 설정
	- url-pattern : URL 설정 시 사용자가 입력하는 패턴을 정의하는 부분
	- Spring 내에서는 거의 annotation 으로 대체

 * view
	- 사용자에게 보여질 화면을 정의
	- html, jsp 파일 등
	
 * appServlet
	- root-context.xml 과 servlet-context.xml
	* root-context.xml
		- 웹 component 들이 공유할 수 있는 리소스들을 정의
		- 공통적으로 적용되는 설정들을 적용
		- Service, Repository(DAO), DB Connection, Log 등
	
	* servlet-context.xml
		- bean 설정
		- View 단을 지원하는 bean 설정을 하게 된다.
		- <annotation-driven/> - 스프링에서 지원하는 어노테이션들을 사용할 수 있게 한다.
		- <resources> - css, image 등의 프로그램의 실행을 지원해주는 여러 리소스 자원들을 이용할 수 있게 해준다.(경로 설정)
	
	* resources 폴더
		- 프로그램 실행을 지원해주는 파일 (css, image 등)
		- javascript 라이브러리를 포함할 수 있다.
	
	* src/main/resources 밑의 mapper 폴더
		- SQL 문들이 포함되어 있는 파일을 가질 수 있다.
		- xml 파일로 작성된 SQL 을 이용, Mybatis 사용 권장
	
	* src/main/java
		- 일반적인 JAVA 클래스들이 위치하는 곳.
		- MVC 구조를 지원하기 위해 DAO, DTO, Service 등 패키지를 구성.

* Http vs Https
	- Http - Hypertext Transfer Protocol 로 WWW 상에서 정보를 주고 받는 프로토콜
	- 클라이언트인 웹 브라우저가 서버에 Http 를 통해 웹페이지나 이미지를 요구하면 서버는 이 요청에 응답하여 Response 를 준다.
	- 웹 브라우저와 서버 간의 웹 페이지같은 자원을 주고 받을 때 쓰는 통신규약
	
	- Https - 모든 통신 내용을 암호화 (공개키 암호화 방식)
	- 인터넷 상에서 정보를 암호화하는 SSL 프로토콜을 이용하여 웹브라우저와 서버가 데이터를 주고 받는 통신 규약 (SSL 이 TLS 라는 이름으로 변경)
	