# JavaScript 

  

### 개요
JavaScript는 유형 및 연산자, 표준 내장 객체 및 메소드가 있는 다중 패러다임, 동적 언어.
JavaScript는 클래스 대신 객체 프로토 타입을 사용하여 객체 지향 프로그래밍을 지원합니다 (프로토 타입 상속 및 ES2015 Classes). 
JavaScript는 함수형 프로그래밍도 지원합니다. 함수는 객체이며, 함수는 실행 가능한 코드를 유지하고 다른 객체와 마찬가지로 전달 될 수 있습니다.

    

### 타입
<ul>
<li>수 (Number)</li>
<li>문자열 (String)</li>
<li>부울 (Boolean)</li>
<li>기호 (Symbol)</li>
<li>객체 (Object)</li>
<li>부울 (Boolean)
  <ul><li>함수 (Function)</li>
      <li>배열 (Array)</li>
      <li>날짜 (Date)</li>
      <li>정규식 (RegExp)</li>
  </ul>
</li>
<li>널 (Null)</li>
<li>정의되지 않음 (Undefined)</li>
</ul>

### 수 (Numbers)
> `0.1 + 0.2 = 0.30000000000000004`<br>

> `parseInt('123', 10); // 123` <br>
> `parseInt('010', 10); // 10` <br>

> `parseInt('0x10'); // 16` <br>
> "0x"로 시작하는 문자열은 16진수로 취급

> `parseInt('hello', 10); // NaN` <br>
> `NaN + 5; // NaN` <br>
> `isNaN(NaN); // true` <br>
> 문자열이 수가 아닌 경우 NaN ("Not a Number" (수가 아님)을 줄인 약자)로 불리는 특별한 값을 돌려줍니다.

> ` 1 / 0; //  Infinity` <br>
> `-1 / 0; // -Infinity` <br>
> 내장 함수 isFinite()를 사용하여 Infinity, -Infinity 및 NaN 값을 테스트 할 수 있습니다.

> `parseFloat('10.2abc') //10.2` <br>
> `parseInt('10.2abc') //10 `<br>
> `'+ '10.2abc' // NaN`<br>
> parseInt() 와 parseFloat() 함수는 숫자로 아닌 문자가 나올때까지 문자열을 파싱하여 그 지점까지 파싱된 숫자를 반환
> 그런데 +연산자는 중간에 유효하지 않은 문자가 있으면 그대로 문자열을 NaN 으로 그냥 변환

### 기타 타입

**null** : 의도적으로 값이 없음을 가리키는 '객체' 타입의 객체

**undefined** : 초기화되지 않은 값 — 아직 어떤 값도 주어지않은(할당되지않은) 변수임을 가리키는 '정의되지 않음' 타입의 객체

**Boolean** : false, 0, 빈 문자열 (""), 수가 아님을 뜻하는 NaN, null, 와 undefined은 모두 false, 그외 모두 true


### 변수 (Variables)

새로운 변수는 let, const, var 키워드로 선언됩니다.

**let** : 블록 유효 범위 변수를 선언. 

**const** : 값이 변경되지 않는 변수를 선언

**var** : 일반적인 변수 선언 키워드. 변수가 선언 된 함수 블록에서 사용


### 연산자 (Operators)

>문자열에 어떤 수 (또는 다른 값)를 더하면 일단 모두 문자열로 바뀌게 됩니다
> `'3' + 4 + 5;  // "345"` <br>
> ` 3 + 4 + '5'; // "75"` <br>

>이중 등호 (==) 연산자는 서로 다른 타입을 줄 경우 타입 강제 변환을 수행
> `123 == '123'; // true` <br>
> `1 == true;    // true` <br>

>타입 강제 변환을 하지 않게 하려면, 삼중 등호 연산자 (===)를 사용
> `123 === '123'; // false` <br>
> `1 === true;    // false` <br>


### 제어 구조

> if

> while

> do ~ while

> for (var i = 0; i < 5; i++) 

> for (let value of array) {

> for (let property in object) {<br>
> // object의 항목(property)으로 작업을 실행합니다

&& 와 || 연산자는 첫번째 식을 평가한 결과에 따라서 두번째 식을 평가를 실행하는 단축평가(short-circuit) 논리를 사용합니다. 이는 다음과 같이 객체에 접근하기 전에 null 객체인지, 아닌지를 검사하는데 유용하게 사용될 수 있습니다
> `var name = o && o.getName();` <br>
> `var name = cachedName || (cachedName = getName());` <br>
> `var allowed = (age > 18) ? "yes" : "no";  //삼항 연산` <br>


switch 문은 숫자나 문자열을 기반으로 다중 분기
> `switch(action) { case 'draw':  //문자 ` <br>
> `switch(a) { case 1:  //숫자` <br>
> `switch(3+3) { case (1+5):  //표현식. (===)연산자로 비교` <br>



###객체 (Objects)
JavaScript 객체는 간단히 이름-값 쌍(name-value pairs)의 모임입니다. 
Java 의 HashMaps 와 비슷하다

"값"은 객체를 포함하여 아무 JavaScript 값이 될 수 있는 반면, 
"이름" 부분은 JavaScript 문자열 입니다. 

빈 객체를 생성하는데 두가지 방법
> `var obj = new Object();` <br>
> `var obj = {};  //객체 리터럴 구문 이라 부르며, JSON 구문의 핵심이다.` <br>

객체의 key는 생성시의 대괄호 표기법(bracket notation)으로 정의될수 있습니다. 그냥 var userPhone = {}; userPhone[phoneType] = 12345. 처럼 표기하는 방법 대신 {[phoneType]: 12345} 와 같은 사용법도 가능

프로토타입 기반 프로그래밍은 클래스가 존재하지 않는 객체지향 프로그래밍의 한가지 스타일.
class문을 흔하게 볼 수 있는 C++이나 자바와는 달리 자바스크립트는 class문이 포함되지 않은 프로토타입 기반 언어이다. 
이로인해 때때로 class 기반 언어에 익숙한 프로그래머들은 혼란을 일으킨다. 

자바스크립트에서는 function을 class로서 사용

> `function Person() { }   //클래스 정의` <br>
> `var person1 = new Person();  //인스턴스 생성` <br>
> `var person2 = new Person();  //인스턴스 생성` <br>

### 자바스크립트 프로토타입

자바스크립트에서 사용되는 프로토타입이란 용어는 크게 두가지로 나눈다
* Prototype Property가 가리키고 있는 Prototype Object : 객체가 생성될 당시 만들어지는 객체 자신의 원형이될 prototype 객체를 가리킨다. --> 즉 자신을 만든 원형이 아닌 **자신을 통해 만들어질 객체들이 원형으로 사용할 객체**를 말한다
* 자기 자신을 만들어낸 객체의 원형을 의미하는 Prototype Link : 객체를 만들어내기 위해 사용된 객체원형에 대한 숨겨진 연결


> 자바스크립트의 모든 객체는 자신을 생성한 객체 원형에 대한 숨겨진 연결을 갖는다. <br>
> 이때 **자기 자신을 생성하기 위해 사용된 객체원형을 프로토타입**이란 한다. <br>
> 자바스크립트의 모든 객체는 Object 객체의 프로토타입을 기반으로 확장 되었기때문에 이 연결의 끝은 Object 객체의 프로토타입 Object 다.<br>
> 즉 **어떠한 객체가 만들어지기 위해 그 객체의 모태가 되는 녀석을 프로토타입**이라고 한다. <br>

function A() {};
var A = new A();
console.log(A);

__proto__:  상위에서 물려받은 객체의 프로토타입에 대한 정보. A라는 객체를 만들어내기 위해 사용된 객체원형에 대한 숨겨진 연결
constructor.prototype : 자신을 원형으로 만들어질 새로운 객체들 즉 하위로 물려줄 연결에 대한 속성



### 배열 (Arrays)



> `` <br>
> `` <br>
> `` <br>
> `` <br>
> `` <br>
> `` <br>