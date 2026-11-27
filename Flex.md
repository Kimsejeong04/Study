# **Flexbox**
<br>
Flexbox는 인터페이스 내의 아이템 간 공간 배분과 정렬 기능을 제공하기 위한 **1차원** 레이아웃 모델로 설계되었다.

<br>

>~~_Flexbox는 레이아웃을 다룰 때 한 번에 하나의 차원(행이나 열)만 다룬다는 의미이다._~~

<br><br>

## **1. Flex 레이아웃을 구성하는 HTML 구조**
```HTML
<div class="container">
    <div class="item">flex_1</div>
    <div class="item">flex_flex</div>
    <div class="item">flex_2</div>
</div>
```
![Flexbox](./assets/flex-container.jpg)

부모 요소인 `div.container`를 `Flex container`라고 부르고,<br> 
자식 요소인 `div.item`들을 `Flex Item`이라 부른다.

<br>

Flex의 속성은
- 컨테이너에 적용하는 속성
- 아이템에 적용하는 속성

이렇게 두 가지로 나누어 볼 수 있다.

<br><br>

## **2. Flex 컨테이너에 적용하는 속성들**

### display: flex;
```css
.container{
    display: flex;
    /* display: inline-flex;*/   /*컨테이너가 주변 요소들과 어떻게 어우러질지 결정*/
}
```
<br>

`flex` 아이템들은 가로방향으로 배치되고, 자신이 가진 내용물의 `width`만큼 차지한다. <br>
또한, `height`는 컨테이너의 높이만큼 늘어난다.

<br>
아이템들이 배치된 방향의 축을 메인축(Main Axis),<br>
메인축과 수직인 축을 수직축 또는 교차축(Cross Axis)이라 한다.

![Flexbox](./assets/flex-axis.jpg)


<hr><br>

### 배치 방향 설정 (flex-direction)
```css
.container{
    flex-direction: row;
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    /* flex-direction: column-reverse; */
}
```
![Flexbox](./assets/flex-direction.jpg)

<br>

아이템들이 배치되는 축의 방향을 결정한다. (메인축의 방향을 가로로 할건지 세로로 할건지 정하는 것)

- `row`(기본값): 아이템들을 행(가로) 방향으로 배치
- `row-reverse`: 아이템들을 역순으로 가로 배치 

<br>

- `column`: 아이템들을 열(세로) 방향으로 배치
- `column-reverse`: 아이템들을 역순으로 세로 배치


<br><hr><br>

### 줄넘김 처리 설정 
<br>

**1. flex-wrap**

```css
.container{
    flex-wrap: nowrap;
    /* flex-wrap: wrap; */
    /* flex-wrap: wrap-reverse; */
}
```
<br>

![Flexbox](./assets/flex-wrap.jpg)
<br>

컨테이너가 더 이상 아이템들을 한 줄에 담을 여유 공간이 없을 때 아이템 줄바꿈을 어떻게 할지 결정하는 속성

- `nowrap`(기본값): 줄바꿈을 하지않는다. 넘치면 아이템이 밖으로 나간다.

- `wrap`: 줄바꿈 한다. (float, inline-block으로 배치한 요소들과 비슷하게 동작)

- `wrap-reverse`: 줄바꿈을 하고, 아이템을 역순으로 배치한다.
<br><br><br>

**2. flex-flow**
```css
.container{
    flex-flow: row wrap;
}
```

`flex-direction`과 `flex-wrap`을 한번에 지정할 수 있는 단축 속성

<br><hr><br>

### 메인축 방향 설정 (justify-content)

```css
.container {
	justify-content: flex-start;
	/* justify-content: flex-end; */
	/* justify-content: center; */
	/* justify-content: space-between; */
	/* justify-content: space-around; */
	/* justify-content: space-evenly; */
}
```

<br>

- `flex-start`(기본값): 아이템들을 시작점으로 정렬. **`flex-direction`이 row(가로) 배치일 때 왼쪽, column(세로) 배치일 때 위**
<br><br>
![Flex](./assets/justify-content(flex-start).jpg)

<br><br>

- `flex-end`: 아이템들을 끝점으로 정렬. **`flex-direction`이 row(가로) 배치일 때 오른쪽, column(세로) 배치일 때 아래**
<br><br>
![Flex](./assets/justify-content(flex-end).jpg)
<br><br>

- `center`: 아이템들을 가운데 정렬
<br><br>
![Flex](./assets/justify-content(center).jpg)
<br><br>

- `space-between`: 아이템들의 **사이(between)** 에 균일한 간격을 만듦
<br><br>
![Flex](./assets/justify-content(space-between).jpg)
<br><br>

- `space-around`: 아이템들의 **둘레(around)** 에 균일한 간격을 만듦
<br><br>
![Flex](./assets/justify-content(space-around).jpg)
<br><br>

- `space-evenly`: 아이템들의 **사이와 양 끝에** 균일한 간격을 만듦 <br>
*IE와 엣지(Edge)에서는 지원되지 않는다*
![Flex](./assets/justify-content(space-evenly).jpg)

<br><hr><br>

### 수식축 방향 정렬 (align-items)
```css
.container {
	align-items: stretch;
	/* align-items: flex-start; */
	/* align-items: flex-end; */
	/* align-items: center; */
	/* align-items: baseline; */
}
```

<br>

- `stretch`(기본값): 아이템들이 수직축 방향으로 끝까지 늘어난다.
<br><br>
![Flex](./assets/align-items(stretch).jpg)
<br><br>

- `flex-start`: 아이템들을 시작점으로 정렬한다. `flex-direction`이 **row(가로)일 때 위, column(세로)일 때 왼쪽.**
<br><br>
![Flex](./assets/align-items(flex-start).jpg)
<br><br>

- `center`: 아이템들을 가운데 정렬
<br><br>
![Flex](./assets/align-items(center).jpg)
<br><br>

- `baseline`: 아이템들을 텍스트 베이스라인 (글자가 놓이는 가상의 기준선에 맞춰 인라인 요소를 정렬하는 방식) 기준으로 정렬
<br><br>
![Flex](./assets/align-items(baseline).jpg)
<br><br>

<br><hr><br>

### 여러 행 정렬 (align-content)
`flex-wrap: wrap;`이 **설정된 상태에서** 아이템들의 행이 2줄 이상 될 때, 수직축 방향 정렬을 결정

```css
.container {
	flex-wrap: wrap;
	align-content: stretch;
	/* align-content: flex-start; */
	/* align-content: flex-end; */
	/* align-content: center; */
	/* align-content: space-between; */
	/* align-content: space-around; */
	/* align-content: space-evenly; */
}
```
<br>

![Flex](./assets/align-content.jpg)
![Flex](./assets/align-content_.jpg)
<br><hr><br>

## **3. Flex 아이템에 적용하는 속성들**

### 우연한 박스의 기본 영역 (flex-basis)
Flex 아이템의 기본 크기를 설정한다. <br>
(`flex-direction`이 `row`이면 너비, `column`이면 높이)

<br>

```css
.item {
	flex-basis: auto; /* 기본값 */
    /* flex-basis: 10rem; */
	/* flex-basis: 50%; */
	/* flex-basis: content; */
}
```

`width`, `height` 등에서 사용하는 각종 단위의 수가 값으로 들어갈 수 있다.<br>
- 기본값으로는 auto를 사용하고, 해당 아이템의 `width`값을 사용한다(`width` 값을 설정하지 않으면 컨텐츠의 크기가 됨)
- `content`는 컨텐츠의 크기만큼 설정되고, `width`를 설정하지 않은 경우와 같다.

<br>

```css
.item {
	flex-basis: 100px;
}
```

![Flex](./assets/flex-basis_1.jpg) 
<br>

`width`가 100px이 안되는 아이템들은 100px로 늘어나고, 100px이 넘는 아이템은 크기만큼 그대로 유지된다.

<br><br>

```css
.item {
	width: 100px;
}
```
![Flex](./assets/flex-basis_2.jpg) 
<br>

`width`를 설정하면 원래 100px을 넘는 아이템도 100px로 맞춰진다.

<br><hr><br>

### 유연하게 늘리기 (flex-grow)
flex-basis의 값보다 커질 수 있는지 결정하는 속성.<br>
0보다 큰 값이 세팅되면, 해당 아이템이 유연한 박스(Flexible)로 변하고 원래 크기보다 커지면서 빈 공간을 메운다.

```css
.item {
	flex-grow: 1;
	/* flex-grow: 0; */ /* 기본값 */
}
```

![Flex](./assets/flex-grow.jpg)

`flex-grow`에 들어가는 값은 아이템들의 **`flex-basis`를 제외한 여백 부분을 `flex-grow`에 지정된 숫자의 비율**로 설정한다.

<br><br>

```css
.item:nth-child(1) { flex-grow: 1; }
.item:nth-child(2) { flex-grow: 2; }
.item:nth-child(3) { flex-grow: 1; }
```

![Flex](./assets/flex-grow_.jpg)

<br><hr><br>

### 유연하게 줄이기 (flex-shrink)
flex-basis의 값보다 작아질 수 있는지 결정하는 속성.<br>
0보다 큰 값이 세팅되면, 해당 아이템이 유연한 박스(Flexible)로 변하고 `flex-basis`보다 작아진다.


```css
.container {
	display: flex;
}
.item:nth-child(1) {
	flex-shrink: 0; /* 기본값은 1 */
	width: 100px;
}
.item:nth-child(2) {
	flex-grow: 1;
}
```

![Flex](./assets/flex-shrink.jpg)

<br>

`flex-shrink`를 0으로 세팅하면 아이템의 크기가 `flex-basis`보다 작아지지 않기 때문에 고정폭의 칼럼을 만들기 좋다.<br>
`flex-shrink: 0;` 설정으로 인해 컨테이너가 작아져도 첫번째 아이템은 폭이 100px로 유지된다.

<br><hr><br>

### flex
`flex-grow`, `flex-shrink`, `flex-basis`를 한 번에 사용할 수 있는 축약형

```css
.item {
	flex: 1;
	/* flex-grow: 1; flex-shrink: 1; flex-basis: 0%; */
	flex: 1 1 auto;
	/* flex-grow: 1; flex-shrink: 1; flex-basis: auto; */
	flex: 1 500px;
	/* flex-grow: 1; flex-shrink: 1; flex-basis: 500px; */
}
```

<br><hr><br>

### 수직축으로 아이템 정렬 (align-self)

**해당 아이템**의 수직축 방향 정렬.
기본값은 `auto`. `align-items`의 설정을 상속 받는다.
**`align-self`는 `align-items`보다 우선 설정된다.** 

<br><hr><br>

### 배치 순서 (order)
<br>

**1. order**
```css
.item:nth-child(1) { order: 2; } /* A */
.item:nth-child(2) { order: 1; } /* B */
.item:nth-child(3) { order: 3; } /* C */
```


![Flex](./assets/order.jpg)
<br>

각 아이템들의 **시각적 나열 순서** 를 결정하는 속성.<br>
작은 숫자일 수록 먼저 배치된다. **주의할 점은 시각적 순서이기 때문에 HTML 구조 자체를 바꾸는 것은 아니다.**

<br><br>

**2. z-index**
```css
.item:nth-child(2) {
	z-index: 1;
	transform: scale(2);
}
```

![Flex](./assets/z-index.jpg)
Z축 정렬을 수행한다. 숫자가 클 수록 위로 올라오고 설정을 안하면 0으로 값이 설정된다.