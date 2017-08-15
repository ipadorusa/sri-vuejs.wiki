### JavaScript Patterns



1. 전역 변수 최소화

   1. 변수 선언시 항상 var를 사용할것 (의도하지 않았더라도 전역 변수를 만들기 쉬움 변수를 선언하지 않고도 사용할 수 있기 때문에,암묵적 전역이라는 개념이 있다.)

      1. ```javascript
         function sum(x,y){
           // 안티패턴 : 암묵적 전역
           result = x + y;
           return result;
         }
         // result가 전역임
         ```

      2. ```Javascript
         function sum(x,y){
             var result = x + y;
           	return result;
         }
         //개선된 버전
         ```

      3. ```javascript
         //안티패턴. 사용하지 말것.
         function foo(){
             var a = b = 0;
         }
         // a는 지역변수지만 b는 전역변수가 된다.
         function food(){
             var a, b;
          	a = b = 0;s 
         }
         ```

   2. 호이스팅(hoisting): 분산된 var 선언의 문제점

      1. ```javascript
         myname = 'global';
         function a(){
           console.log(myname); //'undefined'
           var myname = 'local';
           console.log(myname); // 'local'
         }
         /* 구현방식에 대해서 이야기를 해야하는데 두 단계로 처리 첫 번째 단계에서는 변수, 함수 선언, 형식 매개변수들이 생성되며 코드를 파싱하고 실행 문맥으로 들어간다. 두 번째 단계는 런타임 고트 실행 단계로, 함수 표현식과 지정되지 않는 식별자들이 생성*/
         ```

   3. for 루프

      1. ```javascript
         /* for 루프 문제점 루프 순회시마다 배열의 length에 접근한다는점 */
         // 최적화되지 않은 루프
         for(var i=0;i<myarray.length;i++){
             // myarray[i]
         }
         // length를 캐싱
         for(var i=0,max=myarray.length; i<max;i++){
             // myarray[i]를 다루는 루프
         }
         /* 이 패턴은 단일 var 태펀을 고수하여 일관성을 지킨다. 하지만 코드를 리팩터링할 때 전체 루프를 복사하여 붙여 넣기는 힘듬 */
         function looper(){
             var i=0,
                 max,
                 myarray = [];
           	for(i=0,max = myarray.length;i<max;i++){
                 //myarray[i]
             }
         }
         /* for문에는 두 가지 변형 패턴이 있다 */
         /*
         1. 변수를 하나 덜 쓴다(max가 없다)
         2. 카운트를 거꾸로 하여 0으로 내려간다. 0과 비교하는 것이 배열의 length 또는 0이 아닌 값과 비교하는 것보다 대개 더 빠르다.
         */
         // 1 pattern 
         var i,myarray = [];
         for (i = myarray.length;i--;){
             // myarray[i]를 다루는 코드
         }

         // 2 pattern
         var myarray = [],
             i = myarray.length;
         while (i--){
             // myarray[i]
         }
         ```

         ​	

   ​

