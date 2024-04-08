## 네이밍

- 변수와 함수 이름은 카멜케이스로 작성한다.
    - 변수
        - 정규표현식은 ‘r’로 시작하도록 작성한다.
        - 배열은 ‘List’로 끝나도록 작성한다.
    - 함수
        - boolean 의 경우 `is`, `has` 를 사용한다.(eg. `isReady`, `hasError`)
        - 반환하는 순수 함수의 경우 `get` 을 사용한다.(eg. `getCustomer`, `getProduct`)
        - 스토어 상태 및 React 상태의 경우 `set` 을 사용한다.(eg. `setCustomer`, `setProduct`)
        - 서버로부터 데이터를 가져오는 함수의 경우 `fetch` 를 사용한다.(eg. `fetchCustomer`, `fetchProduct`)
        - 데이터를 특정 타입으로 변환하는 함수의 경우 `to` 를 사용한다.(eg. `toString`, `hexToRgb`)
        - 이벤트 및 핸들러의 경우 `on`과 `handle` 을 사용한다.(eg. `onSubmit`, `handleClick`)
- 상수는 대문자 스네이크 표기법을 사용한다.
- 인터페이스, 타입, enum은 파스칼케이스로 작성한다.
    - 헝가리안 표기법을 사용하지 않는다.
- 생성자는 대문자 카멜케이스로 작성한다.
- 지역 변수 또는 private 변수 이름은 ‘_’ 으로 시작한다.
- 범용적인 대문자 약어는 그대로 사용한다.

```jsx
let foo = 'hi';
const numberList = [1,2,3];
const bar = () => {};
const MAX_LENGTH = 10;
const rDesc = /.*/;
let _privateFunctionName;
interface StudentID { ... }
```

<br>


## **함수 선언 방식**

함수와 컴포넌트 선언 모두 화살표 함수를 이용하여 선언한다.

```tsx
const getName = (id: string) => { return ... };
const Component = () => { return ... };
```

- 함수 선언 코드 작성의 일관성 유지한다.
- `this`바인딩 관련 문제가 발생하지 않는다.
- 함수는 한 가지만 하도록 작성한다.
    - 함수가 한 가지 이상의 역할을 수행할 때 작성하고 테스트하고 추론하기 어려워진다.
    - 함수를 하나의 행동으로 정의할 수 있을 때, 쉽게 리팩토링할 수 있으며 코드를 더욱 명료하게 읽을 수 있다.

<br>

## 타입 선언

타입 선언시 `type alias`를 사용한다.

- `interface`의 선언적 확장(선언 병합)은 의도치 않은 실수를 발생할 수 있다.
- `type`은 모든 타입을 선언할 때 사용할 수 있지만, `interface`는 객체에 대한 타입을 선언할 때만 사용할 수 있다.

<br>
<br>

    

## 타입 추론

- 원시 타입의 경우 초기값을 명시하고, 타입 추론을 활용한다.

```tsx
const [count, setCount] = useState(0);
const [userName, setUserName] = useState('');
```

- 커스텀 타입의 경우 타입과 초기값을 명시한다.

```tsx
import type { Position } from '...';

const [position, setPosition] = useState<Position>({
	row: 0,
	column: 0,
});
```

<br>

## 분해 할당 (Destructuring)

- 하나의 객체에서 여러 속성에 접근할 때는 객체 비구조화를 사용한다.
    
    ```tsx
    // bad
    function getFullName(user) {
      const firstName = user.firstName;
      const lastName = user.lastName;
    
      return `${firstName} ${lastName}`;
    }
    
    // good
    function getFullName(user) {
      const { firstName, lastName } = user;
      return `${firstName} ${lastName}`;
    }
    
    // best
    function getFullName({ firstName, lastName }) {
      return `${firstName} ${lastName}`;
    }
    ```
    

- 여러 값을 반환하는 경우 배열 비구조화가 아닌 객체 비구조화를 사용한다.
    
    ```tsx
    // bad
    function processInput(input) {
      return [left, right, top, bottom];
    }
    
    const [left, __, top] = processInput(input); // 반환되는 데이터의 순서를 생각해야 함
    
    // good
    function processInput(input) {
      return { left, right, top, bottom };
    }
    
    const { left, top } = processInput(input);
    ```

<br>


## 조건문

조건문의 경우, 캡슐화하여 사용하여 의도하는 바를 명확히 한다.

```tsx
// bad
if (subscription.isTrial || account.balance > 0) {
  // ...
}

// good
function canActivateService(subscription: Subscription, account: Account) {
  return subscription.isTrial || account.balance > 0;
}

if (canActivateService(subscription, account)) {
  // ...
}
```

<br>


## **Null vs. Undefined**

타입스크립트에서 타입으로 구조를 암시해야 하므로 명백히 값이 없을 때에도 사용하지 않도록 한다.

```tsx
// bad
let foo = { x: 123, y: undefined };

// good
let foo: { x: number, y?: number } = { x:123 };
```

- 일반적으로 `null`이 아닌 `undefined` 를 사용한다.
- 원시적으로 `null` / `undefined` 를 체크할 때 `== undefined` 또는 `!= undefined`를 사용한다.
    - `===` / `!==` 사용하지 않는다.
    - `null` / `undefined` 에는 작동하지만, 다른 fasly 값들(`''`,`0`,`false`) 에는 작동하지 않는다.

```tsx
//bad
if (error !== null) // does not rule out undefined

// good
if (error != null) // rules out both null and undefined
```

<br>


## **배열**

배열은 `foos:Array<Foo>` 같은 형식이 아닌 `foos:Foo[]` 처럼 명시한다.

- 가독성이 좋다.
- 이 형식은 타입스크립트 팀에 의해서 사용되고 있으므로, 배열임을 알아차리기 더 쉬워진다.

<br>


## 문자열

- 문자열에는 작은 따옴표 `''`를 사용한다.

<br>


## **템플릿 문자열**

변수 등을 조합해서 문자열을 생성하는 경우 템플릿 문자열을 이용한다.문자열을 보다 쉽고 명확하게 다룰 수 있어 코드 복잡도가 낮아진다.

```tsx
// Bad
function sayHi(name) {
  return 'How are you, ' + name + '?';
}
// Good
function sayHi(name) {
  return `How are you, ${name}?`;
}
```

<br>


## 주석

- 주석은 설명하려는 구문에 맞춰 들여쓰기 한다.
- 문장 끝에 주석을 작성할 경우, `한 줄 주석`을 사용하며 공백을 추가한다.
- `여러 줄 주석`을 작성할 때는 `*`의 들여쓰기를 맞춘다. 주석의 첫 줄과 마지막 줄은 비워둔다.
- 코드의 위치를 설명하는 주석을 달지 않는다.
    - 함수와 변수 이름을 적절한 들여쓰기와 서식을 통하여 코드에 시각적인 구조가 보이도록 한다.

```tsx
const someValue = data; // 주석 표시 전후 공백
/*
 * 주석내용 
 */
```