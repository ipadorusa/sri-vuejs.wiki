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

         ​