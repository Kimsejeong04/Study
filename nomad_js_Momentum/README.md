# 📒 노마드코더 바닐라 JS 강의 노트

## 1. 변수 (Variables)

- **`const`**: 상수. 값을 변경할 수 없음. (기본적으로 이걸 사용!)
- **`let`**: 값을 업데이트(재할당) 가능.
  - _주의:_ 재할당할 때 `let` 키워드를 다시 붙이지 않음.
  ```javascript
  let myName = "sejung";
  myName = "sj"; // 가능!
  // let myName = "sj"; // 에러! (재선언 불가)
  ```

<br>

## 2. Boolean(불리언)

- **`Boolean`** 은 참(True)과 거짓(False)을 나타내는 데이터 타입이다.
  주로 어떤 조건이 참인지 거짓인지 판단할 때 사용함 - true: 참, 켜져있는 상태 - false: 거짓, 꺼져있는 상태

##### _참고로 JavaScript에서 숫자로 변환하면 다음과 같은 결과가 나온다._

```JavaScript
Number(true);  // 1
Number(false); // 0
```

<br>

### **null과 undefined의 차이**

두 가지 모두 값이 없다는 의미와 관련 있지만 발생하는 상황은 다름.

- `null`: **의도적으로 값이 없음**을 나타내는 상태
  개발자가 변수에 값이 없다는 것을 명시적으로 표현하기 위해 사용한다.

  ```JavaScript
  let something = null;
  console.log(something);  //null
  ```

  <br>

- `undefined`: 변수를 선언했지만 **초기값을 지정하지 않았을 때**, JavaScript가 자동으로 부여한다.

  ```JavaScript
  let something;
  console.log(something);   // undefiend
  console.log(typeof something);   // "undefiend"
  ```

  변수 자체는 선언되어 있지만 아직 **값이 할당되지 않은 상태** 라고 이해하면 된다.

<br>

#### _null은 일반적으로 개발자가 명시적으로 할당하지만, nudefined는 초기화되지 않은 변수 등을 통해 자연스럽게 발생할 수 있다_

<br>

## 3. Array(배열)

Array(배열)는 여러 개의 데이터를 하나의 변수에 순서대로 저장하는 방법<br>
대괄호 []를 사용하며, 각 데이터는 쉼표(,)로 구분한다.

```JavaScript
const daysOfWeek = ["mon", "tue", "wed", "thu", "fri", "sat"];
```

<br><br>

**1. 배열의 요소에 접근하기:**

- 배열에 저장된 데이터는 인덱스(index)를 이용해 접근 가능하고 인덱스는 **0부터 시작**한다.
  ```JavaScript
  console.log(daysOfWeek[0]);  // "mon"
  console.log(daysOfWeek[1]);  // "tue"
  console.log(daysOfWeek[5]);  // "sat"
  ```
  <br>

**2. 배열에 요소 추가하기:**

- `push()` 메서드를 사용하면 배열의 **마지막에 새로운 요소를 추가**할 수 있다.

  ```JavaScript
    daysOfWeek.push("sun");

    console.log(daysOfWeek);  // ["mon", "tue", "wed", "thu", "fri", "sat", "sun"]
  ```

  <br>

**_3. cosnt로 선언한 배열에 요소를 추가할 수 있는 이유_**

- const는 변수를 재할당할 수 없도록 만드는 키워드이다. 그런데 const로 선언한 배열은 왜 `push()`를 사용해 요소를 추가할 수 있을까?
  - 배열이나 객체처럼 참조 타입의 데이터는 변수가 데이터 자체가 아닌 데이터가 저장된 위치를 참조하기 때문에 내부의 데이터를 변경하는 것은 가능하다.

<br>

**3-1. 변수의 재할당**

```JavaScript
const daysOfWeek = ["mon", "tue", "wed"];

daysOfWeek = ["fri", "sat"]; // 오류 발생
```

daysOfWeek는 처음 할당된 배열을 참조하고 있다.

새로운 배열을 할당하려고 하면 변수에 새로운 참조를 할당하는 것이므로 const의 재할당 제한에 의해 오류가 발생한다.

<br>

**3-2. 배열 내부의 데이터 변경**

```JavaScript
const daysOfWeek = ["mon", "tue", "wed"];

daysOfWeek.push("thu"); // 가능
daysOfWeek[0] = "sun"; // 가능
daysOfWeek.pop(); // 가능
```

배열의 요소를 추가하거나 수정하거나 제거하는 것은 변수 자체를 재할당하는 것이 아니다.

기존에 참조하고 있던 배열 내부의 데이터를 변경하는 작업이므로 const로 선언한 상태에서도 가능하다.
<br><br><br>

**_핵심 정리_**

- const는 변수 자체의 재할당을 제한한다.

- 배열이나 객체는 변수에 저장된 참조를 통해 내부 데이터를 변경할 수 있다.

- 배열의 요소를 추가·수정·제거하는 것은 변수 자체의 재할당이 아니므로 가능하다.

즉, 변수가 참조하는 대상은 그대로 유지하면서 해당 대상의 내부 데이터만 변경하는 것은 가능하다.

<br><br>

## 4. Object(객체)

Object(객체)는 여러 개의 데이터를 `Property(프로퍼티)`라는 형태로 저장하는 자료형이다.

- `Key`: 데이터의 이름
- `Value`: 해당 이름에 해당하는 데이터

```JavaScript
const player = {
  name: "tomato",
  color: "red",
  food: "true",
}
```

<br><br>

**4-1. 객체의 Property에 접근하기**

- 점표기법

```JavaScript
console.log(player.name);  // "tomato"
console.log(player.color);  // "red"
```

- 대괄호 표기법

```JavaScript
console.log(player["name"]);  // "tomato"
console.log(player["color"]);  // "red"
```

<br>

**4-2. 객체의 Property 수정하기**
객체의 기존 Property에 새로운 값을 할당하면 해당 값이 변경된다.

```JavaScript
player.color = "blue";
console.log(player.color); // "blue"
```

<br>

**4-3. 객체에 새로운 Property 추가하기**
존재하지 않는 Property에 값을 할당하면 새로운 Property가 추가됨

```JavaScript
player.points = 100;
console.log(player.points);  // 100
```

<br>

**4-4. Array와 Object의 차이점**
어떤 데이터를 저장하느냐에 따라 적절한 자료형을 선택해야 한다.

- Array: 순서가 있는 데이터 목록을 저장할 때 사용
- Object: 하나의 대상에 대한 여러 가지 정보를 `Key`와 `Value` 형태로 저장할 때 사용한다.

예를 들어, 요일 목록처럼 **순서대로 나열하는 데이터**는 `Array`를 사용하고, 한 명의 사용자에 대한 이름, 나이, 주소 등의 정보를 저장할 떄는 `Object`를 사용하는 것이 적절하다.

<br><br>

## 5. Function(함수)

Function(함수)은 특정 작업을 수행하는 코드의 묶음으로, 필요할 때 반복해서 사용할 수 있다. 즉, 동일한 코드를 여러번 작성하지 않도록 하는 역할을 한다.
<br><br>

**5-1. 함수 선언하기**

function 키워드를 사용하여 함수를 선언한다.

```JavaScript
function sayHello(){  // sayHello(): 함수의 이름
  console.log("Hello!");  // 함수가 실행할 코드
}
```

함수는 선언했다고 바로 실행되지 않는다. 함수를 실행하려면 함수 이름 뒤에 괄호 ()를 붙여 호출해야 한다.

```JavaScript
sayHello();  // "Hello" 출력
```

함수가 호출될 때 마다 중괄호{} 안에 작성한 코드가 실행된다

<br><br>

**5-2. Argument(인수)**

Argument(인수)는 함수를 호출할 때 **함수에 전달하는 실제 값 또는 정보**이다.
함수에 필요한 데이터를 전달할 때 사용하며, 함수 호출 시 괄호() 안에 작성한다.

<br><br>

**5-3. Parameter(매개변수) 선언하기**

함수가 외부로부터 데이터를 전달받아 처리하려면 Parameter(매개변수)를 선언해야 한다.

```JavaScript
function sayHello(otherPersonName){
  console.log("Hello " + otherPersonName + " nice to meet you.");
}
```

함수를 선언할 때 함수 이름 뒤에 괄호() 안에 변수명을 작성한다. 해당 예시에서는 `otherPersonName`이 매개변수이고 **함수가 전달받은 데이터를 저장**하는 역할을 한다.

<br><br>

**5-4. Argument와 Parameter의 차이점**

- Argument(인수): 함수를 호출할 때 실제로 전달하는 값
- Parameter(매개변수): 함수를 선언할 때 괄호 안에 작성하는 변수

```JavaScript
function sayHello(otherPersonName){
  console.log("Hello " + otherPersonName + " nice to meet you.");
}

sayHello("Joy");
```

- otherPresonName: Parameter(매개변수)
- "Joy": Argument(인수)

함수를 호출하면 전달한 인수가 매개변수에 전달되어 함수 내부에서 사용된다

<br><br>

**5-5. 함수 내부의 변수와 Scope(유효 범위)**

함수의 매개변수는 **해당 함수 내부에서** 사용할 수 있다. <br>
함수 내부에서 선언된 지역 변수 역시 기본적으로 해당 함수의 바깥에서는 직접 접근할 수 없다.

```JavaScript
function sayHello(otherPersonName) {
    console.log(otherPersonName);
}

sayHello("Joy"); // "Joy" 출력

console.log(otherPersonName); // ReferenceError 발생
```

매개변수인 `otherPersonName`은 함수 내부에서만 사용할 수 있기 때문에 **함수 외부에서는 접근할 수 없다.**

<br><br>

**5-6. Object 내부에 Funtion 넣기**

객체의 Property에는 일반적인 데이터뿐만 아니라 함수도 저장할 수 있다.<br>
객체에 포함된 함수를 일반적으로 `Method(메서드)`라고 부른다.

```JavaScript
const player = {
  say = function(otherPersonName){
    console.log("Hello " + otherPersonName + " nice to meet you.");
  },
};

player.say("Joy");
```

- `player`: 객체의 이름
- `say`: 객체의 Property 이름
- `function(otherPersonName)`: Property에 저장된 함수
- `player.say("Joy")`: 객체의 say 메서드를 호출하는 코드

<br><br>

## 6. HTML과 JS의 연결 (DOM)

- 자바스크립트는 HTML을 변경하거나 읽어오기 위해 사용함.

- document: 브라우저에 존재하는 웹사이트 그 자체 (객체).

<br><br>
**Element(요소) 가져오기:**

- `getElementById("id")`: ID로 요소 하나를 가져옴.

- `querySelector("selector")`: CSS 선택자 형식으로 요소를 가져옴.
- 특징: 클래스 이름 등을 사용할 때 맨 첫 번째 요소만 가져옴.
- ID를 가져올 때는 #을 명확히 붙여야 함. (예: #login-form)

```JavaScript
document.getElementById("login-form");
```

> _궁금증: getElementById vs querySelector 차이점?_

<br><br>

## 7. Form과 이벤트 (Forms & Events)

- Input 유효성 검사: required, maxlength 등이 작동하려면 반드시 input이 <form> 태그 안에 있어야 함.

- `자동 Submit:`
  - form 안에서 엔터를 치거나 버튼을 누르면 자동으로 submit 이벤트가 발생함.

  - 굳이 click 이벤트를 신경 쓸 필요 없음! -> submit 감지하기

  - **(중요) submit 후 새로고침이 되지 않도록 막아야 함 (preventDefault).**

<br>

```JavaScript
function onLoginSubmit(event) {
  event.preventDefault(); // 새로고침 막기
}
```

<br><br>

## 8. JS로 HTML 다루기 (DOM과 이벤트)

- JS 파일이 HTML에 연결되어 있으면, JS를 통해 HTML 요소(Element)를 읽고 수정할 수 있다.

- `console.dir(element)`를 사용하면 HTML요소를 JS의 객체 형태로 자세히 볼 수 있다.
- 요소 찾기 (추천 순위):
  1. `querySelector`, `querySelectorAll`
  2. `getElementById`
  3. `getElementsByClassName`, `getElementsByTagName`

<br><br>

## 9. 이벤트(Event) 리스너

- 이벤트는 클릭, 마우스 오버, 화면 크기 조절 등 브라우저에서 일어나는 모든 사건을 의미. JS는 이벤트를 Listen(대기) 하다가, 이벤트가 발생하면 지정된 함수를 실행한다.

<br>

```JavaScript
// 이벤트 핸들러(함수) 선언
function handleTitleClick() {
    console.log("clicked!");
}

// 이벤트 리스너 부착: "click" 이벤트가 발생하면 handleTitleClick 실행
title.addEventListener("click", handleTitleClick);
```

<br><br>

**`addEventListener` vs `on 이벤트`**

1. `title.addEventListener("click", handleTitleClick)` (권장)
2. `title.onclick = handleTitleClick`

-> `addEventListener`를 사용하면 나중에 `title.removeEventListener("click", handleTitleClick)`을 통해 이벤트를 지울 수 있고, 같은 클릭 이벤트에 여러 개의 함수를 동시에 실행시킬 수 있기 때문에 훨씬 유연하게 동작 가능

<br><br>

## 10. JS와 CSS의 역할 분리

- JS에서 style을 직접 수정하는 것은 좋지 않음

- 디자인(스타일)은 CSS가 담당하고, JS는 HTML 요소에 CSS클래스를 추가하거나 빼는 역할만 하는 것이 이상적인 구조

**1.단게: className 사용하기**
CSS에 미리 `.active`라는 클래스를 만들어 두고, JS에는 이벤트가 발생할 때마다 해당 요소의 클래스 이름을 바꿔준다.

```CSS
/* CSS 파일 */
h1 {
  color: cornflowerblue;
}
.active {
  color: tomato;
}
```

```JavaScript
/* JS 파일 */
function handleTitleClick() {
    const clickedClass = "active"; // 오타 방지를 위해 변수(상수)로 저장

    if (h1.className === clickedClass) {
        h1.className = "";
    } else {
        h1.className = clickedClass;
    }
}
```

- className을 일반 문자열로 설정하면 철자 하나가 일치하지 않다면 의도한대로 동작하지 않는다. 이 현상을 raw String이라 하는데 raw String이 반복되면 상수변수를 만들어서 저장하여 사용하는 것이 더 안전하다

<br><br>

## 11. classList와 toggle

`className`은 **기존에 있던 클래스를 싹 다 지워버리고 통째로 교체**한다는 단점이 존재한다 이를 방지 하기 위해 `classList`를 사용

<br>

**2단계: classList 사용하기(add, remove, contains)**

```JavaScript
function handleTitleClick() {
    const clickedClass = "clicked";

    // classList에 "clicked"가 포함되어(contains) 있다면?
    if (h1.classList.contains(clickedClass)) {
        h1.classList.remove(clickedClass); // 제거
    } else {
        h1.classList.add(clickedClass);    // 추가
    }
}
```

<br>

**3단계: toggle**

- toggle은 **클래스가 존재하면 제거하고, 존재하지 않으면 추가해 주는 작업**을 단 한 줄로 끝낸다. 위에서 작성한 `if-else`문과 똑같이 동작한다.

```JavaScript
function handleTitleClick() {
    h1.classList.toggle("clicked");
}

h1.addEventListener("click", handleTitleClick);
```

<br><br>

## 12. 로그인 폼 다루기(Input Values & Form)

**12-1 .HTML의 기본 기능(Validation) 활용하기**

JS에서 `if`문을 사용하여 "값이 비어있는지", "글자 수가 너무 긴지" 일일이 확인하는 대신, **HTML5의 내장 속성**을 사용할 수 있다.

##### _이 속성들이 정상적으로 작동하기 위해서는 `<input>`요소가 반드시 `<form>`태그 안에 있어야 한다_

- `required`: 필수 입력 항목 지정 (값이 비어있으면 브라우저가 자체적으로 경고 띄움)
- `maxlength = "15"`: 최대 입력 글자 수를 15자로 제한
- `placeholder = "..."`: 사용자가 입력하기 전에 보여주는 힌트 텍스트

<br>

```HTML
<body>
    <form id="login-form">
        <input
            required
            maxlength="15"
            type="text"
            placeholder="What is your name?"
        />
        <input type="submit" value="Log In"/>
    </form>
    <script src="app.js"></script>
</body>
```

<br><br>

**12-2. JS로 Input값(Value) 가져오기**

사용자가 입력란에 적은 텍스트를 JS로 가져올 때는 요소의 `.value` 속성을 사용한다.

```JavaScript
//? 1. HTML에서 필요한 요소들을 선택해서 가져오기(Selector)
//? document.querySelector는 CSS 선택자처럼 요소를 찾을 수 있다 (#은 아이디 태그)
const loginInput = document.querySelector("#login-form input");
const loginButton = document.querySelector("#login-form button");

//? 2. 버튼이 클릭되었을 때 실행될 함수 정의 (이벤트 핸들러)
function onLoginBtnclick(){
    const username = loginInput.value;  //? 사용자가 input 창에 입력한 텍스트 값(value)을 변수에 저장
    console.log(username);
}

//? 3. 이벤트 리스너 추가(Event Listener)
//? loginButton을 클릭하면 onLoginBtnclick 함수를 실행하기
loginButton.addEventListener("click", onLoginBtnclick);
//? 주의: 함수 이름 뒤에 괄호()를 붙이면 클릭 안해도 바로 실행되므로 주의!
```

<br><br>

**12-3. Form의 기본 동작과 문제점**

HTML에서 `<form>` 태그 안의 `submit`이벤트가 발생하면 브라우저는 **데이터를 전송하기 위해 기본적으로 페이지를 새로고침**한다 이 새로고침이 발생하면 입력한 데이터나 화면 상태가 초기화되어 버리므로 주의해야 한다.

<br><br>

**12-4. 브라우저 기본 동작 막기: `preventDefault()`**

`preventDefault()` 함수는 브라우저의 기본 행동(새로고침, 링크 이동 등)이 발생하지 않도록 강제로 막아주는 핵심 함수이다.

- `event.preventDefault();` 를 호출하면, form을 submit해도 화면이 깜빡이지 않고 JS가 통제권을 넘겨받아 다음 로직을 처리할 수 있음

<br><br>

**12-5. 이벤트 객체 (Event Object)**

이벤트 리스너가 함수를 실행할 때, JS는 **방금 일어난 이벤트에 대한 정보(주체, 시간, 마우스 좌표 등)를 담은 '객체(Object)'를 첫 번째 인자(argument)로 채워 보내준다.**

- 보통 이 첫 번째 인자의 이름을 `event` 또는 `e`라고 관습적으로 짓는다.
- 앞서 사용한 `preventDefault()` 함수는 event객체 안에 내장된 함수다.
- `console.log(event);`를 찍어보면 JS가 어떤 정보들을 담아 보내는지 확인 할 수 있다.

<br>

```JavaScript
const loginForm = document.querySelector("#login-form");
const loginInput = document.querySelector("#login-form input");

//? JS가 첫 번째 인자(event)로 방금 발생한 이벤트 정보를 넘겨줌
function onLoginSubmit(event) {
    //? 1. 브라우저의 기본 동작(새로고침)을 막음
    event.preventDefault();

    //? 2. JS가 제공한 이벤트 정보 확인 (콘솔창에서 확인 가능)
    console.log(event);

    //? 3. 사용자가 입력한 값 확인
    console.log(loginInput.value);
}

//? "submit" 이벤트가 발생하면 onLoginSubmit 함수를 실행
//? 주의: onLoginSubmit() 처럼 괄호를 쓰면 즉시 실행되므로 이름만 전달해야 함!
loginForm.addEventListener("submit", onLoginSubmit);
```
