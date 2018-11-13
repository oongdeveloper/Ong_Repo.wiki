WEB/WAS

JAVA

*Memory 에 Load 되는 순서
 - 클래스 파일 -> static -> main


--------------------------------------------------------------
src/main/webapp/jsp
	- jsp 파일들
	
	jsp/tt2/small/demo/demo.jsp - 시작(main) 페이지
	- /category/socialCategory/retrieveKeywordBuzzCounts.tt2
		-> socialCategory - xml 파일 명시
		-> retrieveKeywordBuzzCounts - action name 명시
		-> tt2 는 navigation 패키지 명시
	
src/main/resources
	/devonhome/navigation_tt2
		/category/socialCategory.xml
		
		-> xml 파일 - navigation
		- navigation 내의 command 태그 (command java파일명 명시)
		- com.lgcns.tt2.categoryy.cmd.RetriveKeywordBuzzCountsCmd
		
		* return handler - return type 명시
		
src/main/java
	/com.lgcns.tt2/category/cmd/RetriveKeywordBuzzCountsCmd.java
	- java 클래스 파일, 동작
	
	* TtSessionManager.getUserData() == null - Session 정보 Get()
	* LData - Hash 와 같음, Key-value
	
	- CategoryBiz.getInstance().retrieveKeywordBuzzCounts(input)
		-> CategoryBiz 클래스의 retrieveKeywordBuzzCounts 호출
	- TtSessionManager.getUserData() == null - Session Check
		
Util Class - StringToknizer - String을 특정 문자단위로 쪼갬
	!"".equals(nullChk(keyword))
	nullChk
	
	
src/main/java
	/com.lgcns.tt2/category/biz/CategoryBiz.java
	
	- LCommonDao - DAO Class

-------------------------------------------------------------------------------------------
JavaScript

- slice method - 문자열의 일정 부분 반환 함수.


- #content1 -> id로 찾음
- $(). -> 자바스크립트 객체임을 명시적으로 나타내기 위함
- #content1 .help -> . 은 class 를 나타냄, content라는 id를 가진 것 밑의 class help

*ready

`- $(document).ready(function(){`
             `$("input[name=toDate]").val('2018-03-31');`
             `$("input[name=dateRange]:eq(0)").click();`
        `})`

*JSGrid

`-$(obj).jsGrid({`
            `width: "100%",`
            `height: 330,`
            `autoload: true,`
            `selecting: false,`
            `sorting: true,`
            `fields: [`
                `{ name: "rank", title: "순위", type: "number", width: 30, align: "center" },`
                `{ name: "keyword", title: "키워드", type: "text" },`
                `{ name: "cnt", title: "버즈량", type: "number", width: 40, itemTemplate: function(value, item) {`
                        `return value.numberFormat();`
                    `}},`
                `{ name: "inc_arrow", title: "증감", type: "text", width: 40, align: "center", sorting: false, itemTemplate: function(value, item) {`
                        `if(item.inc > 0) {`
                            `item.inc_arrow = "▲";`
                            `return "<span style='color:red'>▲</span>";`
                        `} else if(item.inc < 0) {`
                            `item.inc_arrow = "▼";`
                            `return "<span style='color:blue'>▼</span>";`
                        `} else {`
                            `item.inc_arrow = "-";`
                            `return "-";`
                        `}`
                    `}},`
                `{ name: "inc", title: "증감량", type: "number", width: 40, itemTemplate: function(value, item) {`
                        `return value.numberFormat();`
                    `}}`
            `],`
            `controller: {`
                `loadData: function() {`
                    `var d = $.Deferred();`
                    `$.ajax({`
                        `url: "/category/socialCategory/retrieveKeywordBuzzCounts.tt2",`
                        `dataType: "json",`
                        `data: {`
                            `code: cateCode,`
                            `fromDate: $("input[name=fromDate]").val(),`
                            `toDate: $("input[name=toDate]").val(),`
                            `pFromDate: $("input[name=pFromDate]").val(),`
                            `pToDate: $("input[name=pToDate]").val(),`
                            `order: "inc"`
                        `}`
                    `}).done(function(response){`
                        `console.log(response.body.data);`
                        `d.resolve(response.body.data);`
                    `});`
                    `return d.promise();`
                `}`
            `},`
            `rowClick: function(args) {`
	                `var getData = args.item;`
	                `var keys = Object.keys(getData);`
	                `var text = [];`
	
	                `$.each(keys, function(idx, value) {`
	                  `text.push(value + " : " + getData[value])`
	                `});`
	
	                `//$("#chart20").text(text.join(", "))`
	                `//$("#chart20").text(getData.keyword);`
	                `$("#calBefore1yDate").val(getData.keyword);`
	                `DMloadBuzzCountsChartData("chart20", "lem_01_01_01", "Zoom");`
              `}`
        `});`

	
-------------------------------------------------------------------------------------------
JQuery
- 클라이언트 측 HTML 스크립트를 간소화하기 위해 고안된 크로스 플랫폼 자바스크립트 라이브러리이다.


비동기식 처리 모델 - 처리가 종료하면 호출될 함수를 미리 parameter로 전달
				   - 에러처리가 곤란함.
				   - exception은 caller 방향으로 전파되는데, 비동기 처리의 콜백함수는 콜백 큐에 들어가 있다가 호출됨.
					-> 이때, 콜백함수를 호출한 것은 콜백함수를 갖는 비동기 함수가 아니기때문에 에러를 못 잡음.					

Promise - 콜백함수를 사용한 비동기식 처리 모델의 문제점을 극복하기 위해 사용.
		- 비동기 처리가 실패하였는지 성공하였는지 등의 상태 정보와 처리 종료 후 실행될 콜백함수를 담고 있는 객체
		- JavaScript 객체
		
Deferred - 각각의 비동기식 처리에 Promise 객체를 연계하여 그 상태를 전파하는 것으로 promise를 구현한 jQuery 객체
		 - JQuery 에서는 Deferred에서 각각의 비동기식 처리를 Deferred 객체로 Wrapping 한다.
		 - resolve : 처리 성공, rejected : 처리 실패, pending : 처리 중


-------------------------------------------------------------------------------------------
Ajax

- JavaScript 라이브러리 중의 하나이며, Asynchronous Javascript And Xml(비동기식 자바스크립트와 xml)의 약자
- 브라우저가 가진 XMLHttpRequest 객체를 이용해서 전체 페이지를 새로 고치지 않고 페이지의 일부만을 위한 데이터를 로드하는 기법
- 자바스크립트를 사용한 비동기 통신, 클라이언트와 서버간에 데이터를 주고받는 기술.

*비동기 방식 - 웹페이지를 리로드하지 않고 데이터를 불러오는 방식.
			 - 페이지 리로드의 경우 전체 리소스를 다시 불러와야 하는데 필요한 부분만 불러올 수 있는 장점.

- JQuery 를 이용하면 HTTP Get 방식과 Post 방식 모두 사용하여 원격 서버로부터 데이터를 요청할 수 있다.

			 
			 
url - 클라이언트가 HTTP 요청을 보낼 서버의 주소.
옵션은 HTTP 요청을 구성하는 키/값으로 되어있는 Header의 집합.

//HTTP 요청이 성공하면 요청한 데이터가 done 메소드로 전달됨.
`.done(function(json) {`

    `$("<h1>").text(json.title).appendTo("body");`

    `$("<div class=\"content\">").html(json.html).appendTo("body");`

`})`

// HTTP 요청이 실패하면 오류와 상태에 관한 정보가 fail() 메소드로 전달됨.
`.fail(function(xhr, status, errorThrown) {`

    `$("#text").html("오류가 발생했습니다.<br>")`

    `.append("오류명: " + errorThrown + "<br>")`

    `.append("상태: " + status);`

`})`
// HTTP 요청이 성공하거나 실패하는 것에 상관없이 언제나 always() 메소드가 실행됨.

`.always(function(xhr, status) {`

    `$("#text").html("요청이 완료되었습니다!");`

`});`



-------------------------------------------------------------------------------------------
JSGrid 

- fields - controller 에서 가져온 값을 바탕으로 그림
		 - itemtemplate ?
		 
- controller - Ajax 를 통해 controller 와 연결
			 - 
	