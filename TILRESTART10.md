TILRESTART10

# JavaScript 기초 학습 (TIL)

## 1. 변수 선언 (const, let)

- `const`: 값이 변경되지 않는 변수를 선언할 때 사용
- `let`: 값이 변경될 수 있는 변수를 선언할 때 사용
- 상품 가격은 `const`, 수량은 `let`으로 선언

```javascript
const PRICE = 4500;
let qty = 0;
```

## 2. DOM 요소 선택 및 변경

- `document.querySelector()`: CSS 선택자를 이용해 HTML 요소 선택
- `document.querySelectorAll()`: 조건에 맞는 여러 요소 선택
- `textContent`: HTML 요소의 텍스트 변경
- `classList.add()`: CSS 클래스 추가
- `classList.remove()`: CSS 클래스 제거
- `classList.toggle()`: 클래스가 있으면 제거하고 없으면 추가
- `classList.contains()`: 특정 클래스가 있는지 확인

## 3. forEach()

배열이나 여러 HTML 요소를 하나씩 반복해서 처리하는 메서드

```javascript
items.forEach((menu, index) => {
  console.log(`${index + 1}. ${menu.textContent}`);
});
```

- `menu`: 현재 선택된 요소
- `index`: 요소의 순서 (0부터 시작)
- `index + 1`: 1부터 시작하도록 변경

## 4. HTML 요소 생성 및 삭제

- `document.createElement()`: 새로운 HTML 요소 생성
- `textContent`: 요소에 텍스트 추가
- `append()`: 부모 요소의 마지막에 자식 요소 추가
- `remove()`: HTML 요소 삭제

## 5. 이벤트 처리 (addEventListener)

사용자의 클릭이나 입력 등의 동작을 감지하고 실행하는 기능

```javascript
plus.addEventListener("click", () => {
  qty += 1;
  render();
});
```

- `click`: 버튼 클릭 이벤트
- `input`: 입력 내용 변경 이벤트
- `event.target`: 이벤트가 발생한 요소
- `event.target.id`: 이벤트가 발생한 요소의 ID
