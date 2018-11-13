**완주하지 못한 사람 구하기 / JAVA**

수많은 마라톤 선수들이 마라톤에 참여하였습니다. 단 한 명의 선수를 제외하고는 모든 선수가 마라톤을 완주하였습니다.

마라톤에 참여한 선수들의 이름이 담긴 배열 participant와 완주한 선수들의 이름이 담긴 배열 completion이 주어질 때, 완주하지 못한 선수의 이름을 return 하도록 solution 함수를 작성해주세요.

제한사항
마라톤 경기에 참여한 선수의 수는 1명 이상 100,000명 이하입니다.
completion의 길이는 participant의 길이보다 1 작습니다.
참가자의 이름은 1개 이상 20개 이하의 알파벳 소문자로 이루어져 있습니다.
참가자 중에는 동명이인이 있을 수 있습니다.
입출력 예
participant	completion	return

[leo, kiki, eden]	[eden, kiki]	leo

[marina, josipa, nikola, vinko, filipa]	[josipa, filipa, marina, nikola]	vinko

[mislav, stanko, mislav, ana]	[stanko, ana, mislav]	mislav
입출력 예 설명
예제 #1
leo는 참여자 명단에는 있지만, 완주자 명단에는 없기 때문에 완주하지 못했습니다.

예제 #2
vinko는 참여자 명단에는 있지만, 완주자 명단에는 없기 때문에 완주하지 못했습니다.




`import java.util.Arrays;`

`public class DemoAlgorism {`

	`private DemoAlgorism(){}`
	
	`private static class Singleton{`
		`static DemoAlgorism instance = new DemoAlgorism();`
	`}`

	`public static DemoAlgorism getInstance() {`
		`return Singleton.instance; `
	`}`
	
	`public static void main(String[] args){`
		`String [] participant ={"mislav", "stanko", "mislav", "ana"};`
		`String [] completion ={"stanko", "ana", "mislav"};`
		
		`DemoAlgorism me = new DemoAlgorism(); //객체생성 `
		`me.solution(participant,completion);`
	`}`
	
	`public String solution(String[] participant, String[] completion) {`
        `String answer = "";`
        `Arrays.sort(participant);`
        `Arrays.sort(completion);`
        `int i =0;`
        `String com = "";`
        
        `for(i=0; i<completion.length; i++ ){`
        	`com = completion[i];`
        	`Boolean result = participant[i].equals(com);`
        	`if(result == false){`
        		`/*result = participant[i+1].equals(com);`
        		`if(result == true){`
        			`com = participant[i];`
        			`break;`
        		`}*/`
        		`com = participant[i];`
        		`break;`
        	`}`
        	`else{`
        		`com = participant[i+1];`
        	`}`
        `}`
        `answer = com;`
        `System.out.println(answer);`
        `//Arrays.asList(yourArray).contains(yourValue)`
        `return answer;`
    `}`
`}`

