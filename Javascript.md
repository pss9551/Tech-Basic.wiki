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

`0.1 + 0.2 = 0.30000000000000004`

```
parseInt('123', 10); // 123
parseInt('010', 10); // 10
```

`parseInt('0x10'); // 16`
> "0x"로 시작하는 문자열은 16진수로 취급

```
parseInt('hello', 10); // NaN
NaN + 5; // NaN
isNaN(NaN); // true
```
> 문자열이 수가 아닌 경우 NaN ("Not a Number" (수가 아님)을 줄인 약자)로 불리는 특별한 값을 돌려줍니다.

```
 1 / 0; //  Infinity
-1 / 0; // -Infinity
```
> 내장 함수 isFinite()를 사용하여 Infinity, -Infinity 및 NaN 값을 테스트 할 수 있습니다.

```
parseFloat('10.2abc') //10.2
parseInt('10.2abc') //10 
+ '10.2abc' // NaN
```
> parseInt() 와 parseFloat() 함수는 숫자로 아닌 문자가 나올때까지 문자열을 파싱하여 그 지점까지 파싱된 숫자를 반환
> 그런데 +연산자는 중간에 유효하지 않은 문자가 있으면 그대로 문자열을 NaN 으로 그냥 변환


### 기타 타입

* **null** : 의도적으로 값이 없음을 가리키는 '객체' 타입의 객체

* **undefined** : 초기화되지 않은 값 — 아직 어떤 값도 주어지않은(할당되지않은) 변수임을 가리키는 '정의되지 않음' 타입의 객체

* **Boolean** : false, 0, 빈 문자열 (""), 수가 아님을 뜻하는 NaN, null, 와 undefined은 모두 false, 그외 모두 true


### 변수 (Variables)

새로운 변수는 let, const, var 키워드로 선언됩니다.

* **let** : 블록 유효 범위 변수를 선언. 

* **const** : 값이 변경되지 않는 변수를 선언

* **var** : 일반적인 변수 선언 키워드. 변수가 선언 된 함수 블록에서 사용


### 연산자 (Operators)

>문자열에 어떤 수 (또는 다른 값)를 더하면 일단 모두 문자열로 바뀌게 됩니다
```
'3' + 4 + 5;  // "345"
 3 + 4 + '5'; // "75"
```

>이중 등호 (==) 연산자는 서로 다른 타입을 줄 경우 타입 강제 변환을 수행
```
123 == '123'; // true
1 == true;    // true
```

>타입 강제 변환을 하지 않게 하려면, 삼중 등호 연산자 (===)를 사용
```123 === '123'; // false
1 === true;    // false
```


### 제어 구조

> if

> while

> do ~ while

> for (var i = 0; i < 5; i++) 

> for (let value of array) {

> for (let property in object) {<br>
> // object의 항목(property)으로 작업을 실행합니다


> && 와 || 연산자는 첫번째 식을 평가한 결과에 따라서 두번째 식을 평가를 실행하는 단축평가(short-circuit) 논리를 사용합니다. 이는 다음과 같이 객체에 접근하기 전에 null 객체인지, 아닌지를 검사하는데 유용하게 사용될 수 있습니다
```javascript
var name = o && o.getName();
var name = cachedName || (cachedName = getName());
var allowed = (age > 18) ? "yes" : "no";  //삼항 연산
```

>switch 문은 숫자나 문자열을 기반으로 다중 분기
```
switch(action) { case 'draw':  //문자 
switch(a) { case 1:  //숫자
switch(3+3) { case (1+5):  //표현식. (===)연산자로 비교
```


### 객체 (Objects)

JavaScript 객체는 간단히 이름-값 쌍(name-value pairs)의 모임입니다. 
Java 의 HashMaps 와 비슷하다

"값"은 객체를 포함하여 아무 JavaScript 값이 될 수 있는 반면, 
"이름" 부분은 JavaScript 문자열 입니다. 

빈 객체를 생성하는데 두가지 방법
var obj = new Object();
var obj = {};  //객체 리터럴 구문 이라 부르며, JSON 구문의 핵심이다.

객체의 key는 생성시의 대괄호 표기법(bracket notation)으로 정의될수 있습니다. 그냥 var userPhone = {}; userPhone[phoneType] = 12345. 처럼 표기하는 방법 대신 {[phoneType]: 12345} 와 같은 사용법도 가능

프로토타입 기반 프로그래밍은 클래스가 존재하지 않는 객체지향 프로그래밍의 한가지 스타일.
class문을 흔하게 볼 수 있는 C++이나 자바와는 달리 자바스크립트는 class문이 포함되지 않은 프로토타입 기반 언어이다. 
이로인해 때때로 class 기반 언어에 익숙한 프로그래머들은 혼란을 일으킨다. 

자바스크립트에서는 function을 class로서 사용
```javascript
function Person() { }   //클래스 정의
var person1 = new Person();  //인스턴스 생성
var person2 = new Person();  //인스턴스 생성
```


### 자바스크립트 프로토타입

자바스크립트에서 사용되는 프로토타입이란 용어는 크게 두가지로 나눈다
* Prototype Property가 가리키고 있는 Prototype Object : 객체가 생성될 당시 만들어지는 객체 자신의 원형이될 prototype 객체를 가리킨다. --> 즉 자신을 만든 원형이 아닌 **자신을 통해 만들어질 객체들이 원형으로 사용할 객체**를 말한다
* 자기 자신을 만들어낸 객체의 원형을 의미하는 Prototype Link : 객체를 만들어내기 위해 사용된 객체원형에 대한 숨겨진 연결


> 자바스크립트의 모든 객체는 자신을 생성한 객체 원형에 대한 숨겨진 연결을 갖는다. <br>
> 이때 **자기 자신을 생성하기 위해 사용된 객체원형을 프로토타입**이란 한다. <br>
> 자바스크립트의 모든 객체는 Object 객체의 프로토타입을 기반으로 확장 되었기때문에 이 연결의 끝은 Object 객체의 프로토타입 Object 다.<br>
> 즉 **어떠한 객체가 만들어지기 위해 그 객체의 모태가 되는 녀석을 프로토타입**이라고 한다. <br>

객체의 생성은 함수로.
함수 생성 시 생성자 자격부여(new 연산자 사용가능) 및 Prototype Object 생성 및 연결(prototype 사용 가능)

__proto__:  Prototype Link. 객체(부모/클래스)의 Prototype Object를 참조
프로토타입 체인 : _proto_ 의 연결된 참조를 통하여, Object의 Prototype Object까지 조회하여 없을 경우, undefined 리턴됨

![](https://miro.medium.com/max/700/1*mwPfPuTeiQiGoPmcAXB-Kg.png)


### 배열 (Arrays)

> 'length' : 항상 배열에서 가장 큰 인덱스보다 하나 더 큰 값으로 존재합니다.
```javascript
var a = ["dog", "cat", "hen"];
a[100] = "fox"; '<br>
a.length // --> 101'<br>
typeof(a[90])  //--> undefined
```


> 반복문
```javascript
var i = 0; i < a.length; i++) {
  console.log(a[i])
}

for (const currentValue of a) {
  console.log(currentValue)
}

a.forEach(function(currentValue, index, array) {
    console.log(currentValue + " : " + index)
})
```


### 함수

```javascript
function add(x, y) {
    var total = x + y;
    return total;
}

add(); //NaN 
// undefined에 대해 덧셈을 수행할 수 없습니다

add(2, 3, 4); // 5 
// 처음의 두 수가 더해집니다. 4는 무시됨
```


> arguments
```javascript
function avg() {
    var sum = 0;
    for (var i = 0, j = arguments.length; i < j; i++) {
        sum += arguments[i];
    }
    return sum / arguments.length;
}
avg(2, 3, 4, 5); // 3.5
```


> Rest 파라미터 연산자
```javascript
function avg(...args) {
    var sum = 0;
    for (let value of args) {
        sum += value;
    }
    return sum / arr.length;
}
avg(2, 3, 4, 5); // 3.5
```


> apply()의 두번째 파라미터 활용. --> 배열을 Rest 파라미터로 변경
```javascript
avg.apply(null, [2, 3, 4, 5])
```



> 익명 함수
> 아무곳에나 함수 정의를 넣을 수 있음.
```javascript
var avg = function() {
    var sum = 0;
    for (var i = 0, j = arguments.length; i < j; i++) {
        sum += arguments[i];
    }
    return sum / arguments.length;
}
avg(1,2,3) // 2
```


>IIFEs (Immediately Invoked Function Expressions: 즉시 실행 함수 표현)
```javascript
var charsInBody = (function counter(elm) {
  if (elm.nodeType == 3) { // TEXT_NODE
    return elm.nodeValue.length;
  }
  var count = 0;
  for (var i = 0, child; child = elm.childNodes[i]; i++) {
    count += counter(child);
  }
  return count;
})(document.body);
```


### this 키워드

* this는 현재 객체를 참조
* 객체에서 dot 표기법이나 bracket 표기법을 사용해서 부른 경우, 해당 객체가 this가 됩니다. 
* 해당 호출에서 dot 표기법을 사용하지 않은 경우, this는 **전역 객체**를 참조하게 됩니다.

```javascript
function makePerson(first, last) {
  return {
    first: first,
    last: last,
    fullName: function() {
      return this.first + ' ' + this.last;
    },
    fullNameReversed: function() {
      return this.last + ', ' + this.first;
    }
  };
}

var s = makePerson('Simon', 'Willison');
s.fullName(); // "Simon Willison"
s.fullNameReversed(); // "Willison, Simon"
```

```javascript
var s = makePerson('Simon', 'Willison');
s.fullName(); //"Simon Willison"

var fullName = s.fullName;
fullName(); // undefined undefined

var first = "ss", last = "park";
fullName(); // ss park
```
 

```javascript
function Person(first, last) {
  this.first = first;
  this.last = last;
  this.fullName = function() {
    return this.first + ' ' + this.last;
  };
  this.fullNameReversed = function() {
    return this.last + ', ' + this.first;
  };
}
var s = new Person('Simon', 'Willison');
```
> 여기서 new라는 또다른 키워드를 도입했습니다. new는 this와 깊게 연관되어 있습니다. 새로운 빈 객체를 만든 다음 지정된 함수를 불러 새로운 객체를 this 에 설정합니다. this로 지정된 함수는 값을 반환하지 않고 단지 this 객체를 수정한다는 것을 명심하세요. this 객체를 호출하는 곳으로 반환하는 것은  new 입니다. 'new' 에 의해 호출되도록 설계된 함수는 컨스트럭터 함수라고 불립니다. 일반적으로 이러한 함수의 첫자를 대문자로 써서 new로 불릴 컨스트럭터 함수임을 나타냅니다.
> 매번 person 계열의 객체를 만들 때마다 내부에서 2개의 새로운 함수 객체를 만들고 있습니다

 

```javascript
function Person(first, last) {
  this.first = first;
  this.last = last;
}
Person.prototype.fullName = function() {
  return this.first + ' ' + this.last;
};
Person.prototype.fullNameReversed = function() {
  return this.last + ', ' + this.first;
};
```


> JavaScript의 빌트인 객체의 prototype에도 뭔가를 더 추가할 수 있습니다
```javascript
var s = "Simon";
s.reversed(); // TypeError on line 1: s.reversed is not a function

String.prototype.reversed = function() {
    var r = "";
    for (var i = this.length - 1; i >= 0; i--) {
        r += this[i];
    }
    return r;
};

s.reversed(); // nomiS

"This can now be reversed".reversed(); // desrever eb won nac sihT
```

> Object.prototype 이며 toString() 메소드의 프로토타입 체인
```javascript
var s = new Person("Simon", "Willison");
s.toString(); // [object Object]

Person.prototype.toString = function() {
  return '<Person: ' + this.fullName() + '>';
}

s.toString(); // "<Person: Simon Willison>"
```

> apply(). 함수 호출
```javascript
function trivialNew(constructor, ...args) {
    var o = {}; // 빈 객체를 생성
    constructor.apply(o, args);
    return o;
}
var bill = trivialNew(Person, 'William', 'Orange');
// === var bill = new Person('William', 'Orange');
```

> call() : this 재지정
```javascript
function lastNameCaps() {
  return this.last.toUpperCase();
}
var s = new Person('Simon', 'Willison');
lastNameCaps.call(s);
// 위의 구문은 다음과 같습니다:
s.lastNameCaps = lastNameCaps;
s.lastNameCaps();
```


### 내장 함수

```javascript
function parentFunc() {
    var a = 1;

    function nestedFunc() {
        var b = 4; // parentFunc은 사용할 수 없는 변수
        return a + b;
    }
    return nestedFunc();  // 5
}

```
> 좀 더 유지관리가 쉬운 코드를 작성하고자 할때 이 특성이 굉장히 유용합니다. 한개 혹은 두개의 정도의 함수에서만 호출되며 전체 코드중 다른 부분에서는 사용처가 없는 함수라면 그 함수내에 해당 함수를 중첩시키는 것이 좋습니다. 이렇게 전역 범위 함수의 갯수를 늘리지 않도록 하는 것은 언제나 좋은 습관입니다.



### 클로져 (Closures)

* 클로져는 함수와 함수에 의해 생성되는 범위 객체를 함께 지칭하는 용어입니다.
* 클로저는 독립적인 (자유) 변수를 가리키는 함수이다. 또는, 클로저 안에 정의된 함수는 만들어진 환경을 ‘기억한다’.

```javascript
function makeAdder(a) {
  return function(b) {
    return a + b;
  };
}
var add5 = makeAdder(5);
var add20 = makeAdder(20);
add5(6); // 11
add20(7); // 27
```

> Closures 잘못 사용하면 메모리 누수 발생(특히 IE). --> 참조 제거 필요(ex : add5 = null)





출처 : https://developer.mozilla.org/ko/docs/A_re-introduction_to_JavaScript
