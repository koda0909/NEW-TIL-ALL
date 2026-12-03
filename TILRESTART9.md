TILRESTART9
Hoisting (호이스팅)
호이스팅은 변수나 함수의 선언을 코드 실행 전에 미리 끌어올린 것처럼 동작하는 현상
쉽게 말하면 코드가 위에서 아래로 실행되기 전에 선언을 먼저 처리하는 것
console.log(name);

var name = "고다형";

결과: undefined
이유: var name 선언이 먼저 처리됨
아직 값이 들어가지 않았으므로 undefined가 출력되는것
이후 "고다형"이라는 값이 저장되서 그런것

Function (함수)
함수는 특정 작업을 수행하도록 코드를 묶어 놓은 것
한 번 만들어 놓으면 필요할 때 여러 번 사용할 수 있다

function hello() {
console.log("안녕하세요");
}

hello();
출력값: 안녕하세요

function : 함수를 만드는 키워드
hello : 함수 이름
{ } : 함수가 실행할 코드
hello() : 함수를 호출하는 코드
=================================
(매개변수)
function add(a, b) {
console.log(a + b);
}

# add(10, 20);

a, b : 매개변수
10, 20 : 전달하는 인수
a + b : 두 숫자를 더하는 작업
=======================================
(return함수)
function add(a, b) {
return a + b;
}

const result = add(10, 20);

console.log(result);
출력결과: 30
return은 함수의 결과값을 돌려주는 역할을 함
=================================

const(상수)
const는 한 번 값을 지정하면 다른 값으로 재할당할 수 없는 변수 선언 키워드

const name = "고다형";

console.log(name);

출력결과: 고다형
