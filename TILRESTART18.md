TILRESTART18
오늘의 공부 노트: Git 브랜치와 Next.js 검색 페이지1. Git 브랜치 이해하기브랜치란?브랜치(Branch)는 프로젝트의 작업 공간을 나누는 기능이다.

예를 들어 여러 사람이 함께 프로젝트를 만든다고 생각해 보자.

main: 완성된 코드를 관리하는 브랜치
feature/02-product: 상품 기능을 개발하는 브랜치

각자 작업한 내용을 별도의 브랜치에 저장하면 다른 사람의 작업에 영향을 주지 않고 개발할 수 있다.
오늘 발생한 상황처음에는 main 브랜치에서 피자앱 작업을 하고 커밋했다.
git log --oneline결과:
54d4102 feat: 피자앱
9767613 feat: 피자앱
888ada4 기존 작업여기서 중요한 점은 피자앱 커밋 2개가 아직 GitHub의 main에 올라가지 않았다는 것이다.
올바른 브랜치로 이동하기git switch -c feature/02-product이 명령어는 두 가지 일을 한다.

feature/02-product라는 새 브랜치를 만든다.
새 브랜치로 이동한다.
GitHub에 올리기git push -u origin feature/02-product각 부분의 의미:

git push: 원격 저장소에 코드를 올린다.
-u: 다음부터 원격 브랜치를 기본 연결 대상으로 설정한다.
origin: GitHub 원격 저장소 이름이다.
feature/02-product: 올릴 브랜치 이름이다.
자주 사용하는 Git 명령어
명령어 기능
git status 현재 작업 상태 확인
git branch 브랜치 목록 확인
git branch -a 로컬 및 원격 브랜치 확인
git switch main main으로 이동
git switch feature/02-product feature 브랜치로 이동
git switch -c 브랜치명 브랜치 생성 및 이동
git add . 변경 파일 추가
git commit -m "메시지" 변경 내용 저장
git push GitHub에 올리기
주의해야 할 명령어git reset --hard origin/main이 명령어는 현재 브랜치의 작업 내용을 원격 main의 상태로 강제로 맞춘다.

커밋이나 수정 사항이 사라질 수 있으므로 내용을 확인하지 않고 실행하면 안 된다.

오늘은 다행히 피자앱 커밋이 feature/02-product에 안전하게 남아 있었다.

기억하기: 브랜치를 옮기는 것과 커밋을 삭제하는 것은 완전히 다른 작업이다. 2. Git의 로컬 저장소와 원격 저장소Git에는 두 가지 저장 공간이 있다.
로컬 저장소내 컴퓨터에 있는 프로젝트의 Git 기록이다.
원격 저장소GitHub에 있는 프로젝트의 Git 기록이다.

예를 들어 다음과 같은 상태가 있을 수 있다.
내 컴퓨터 main
└── 피자앱 커밋 2개 추가

GitHub main
└── 기존 커밋만 존재이때 git push를 실행하면 로컬에서 만든 커밋을 GitHub로 전송한다.
오늘 확인한 로그54d4102 (HEAD -> feature/02-product,
origin/feature/02-product) feat: 피자앱의미:

HEAD: 현재 내가 작업하고 있는 위치
feature/02-product: 현재 브랜치
origin/feature/02-product: GitHub에 있는 브랜치

로컬 브랜치와 원격 브랜치가 같은 커밋을 가리키고 있으므로 정상적으로 푸시된 상태다. 3. Next.js의 페이지와 컴포넌트오늘 수정한 파일은 다음과 같다.
app/
├── components/
│ └── HomePage.tsx
│
└── search/
├── page.tsx
└── SearchResults.tsx각 파일의 역할을 이해해 보자.
page.tsx페이지의 시작점 역할을 한다.
import SearchResults from "./SearchResults";

type SearchPageProps = {
searchParams: Promise<{
q?: string;
}>;
};

export default async function SearchPage({
searchParams,
}: SearchPageProps) {
const { q = "" } = await searchParams;

return <SearchResults initialQuery={q} />;
}여기서 중요한 개념은 다음과 같다.

import: 다른 파일의 기능을 가져온다.
searchParams: URL의 검색 매개변수를 가져온다.
q: 검색어를 담는 변수다.
await: 비동기 작업이 완료될 때까지 기다린다.
return: 화면에 보여줄 내용을 반환한다.

예를 들어 다음 주소로 접속하면
/search?q=페퍼로니q에는 페퍼로니가 들어간다.

그리고 다음 코드로 검색 컴포넌트에 전달한다.
<SearchResults initialQuery={q} />SearchResults.tsx실제로 검색 결과 화면을 만드는 컴포넌트다.

즉, 역할을 나누면 다음과 같다.

page.tsx: URL에서 검색어를 가져온다.
SearchResults.tsx: 검색어를 이용해 상품을 찾고 화면에 표시한다. 4. React의 useState 이해하기오늘 검색 기능에서 사용한 코드다.
const [searchInput, setSearchInput] = useState(initialQuery);
const [search, setSearch] = useState(initialQuery);useState는 화면에서 변경되는 값을 기억하는 기능이다.

두 변수의 역할은 다르다.
변수 역할
searchInput 사용자가 입력창에 작성하는 글자
search 실제 검색에 사용하는 검색어
검색어를 입력했다고 바로 검색되는 것이 아니라 검색 버튼을 눌렀을 때 검색하도록 나눈 것이다.
입력값 변경하기<input
type="text"
value={searchInput}
onChange={(e) => setSearchInput(e.target.value)}
/>
value: 입력창에 표시할 값
onChange: 입력 내용이 변경될 때 실행
e.target.value: 입력창에 작성된 실제 글자
setSearchInput: 입력값을 업데이트
검색 버튼 실행하기function handleSearch(e: React.FormEvent<HTMLFormElement>) {
e.preventDefault();
setSearch(searchInput.trim());
setPage(1);
}각 코드의 의미:

preventDefault(): 폼을 제출할 때 발생하는 기본 페이지 이동을 막는다.
trim(): 검색어 앞뒤의 공백을 제거한다.
setSearch(): 실제 검색어를 변경한다.
setPage(1): 검색 결과를 다시 1페이지부터 보여준다. 5. useMemo와 filter 이해하기오늘 사용한 검색 필터 코드다.
const filteredProducts = useMemo(() => {
let result = products.filter((pizza) => {
const matchesSearch = pizza.name
.toLowerCase()
.includes(search.toLowerCase());

    const matchesBrand = brand === "전체" || pizza.brand === brand;

    const matchesCategory =
      category === "전체" || pizza.category === category;

    return matchesSearch && matchesBrand && matchesCategory;

});

return result;
}, [products, search, brand, category]);filter()배열에서 조건에 맞는 항목만 골라내는 기능이다.

예를 들어:
const numbers = [1, 2, 3, 4, 5];

const result = numbers.filter((number) => number > 3);결과:
[4, 5]includes()문자열에 특정 글자가 포함되어 있는지 확인한다.
"페퍼로니 피자".includes("페퍼로니")결과:
truetoLowerCase()영문 대문자를 소문자로 바꾼다.
"PEPPERONI".toLowerCase()결과:
"pepperoni"useMemo()계산 결과를 기억해 두었다가 의존하는 값이 바뀔 때 다시 계산한다.
}, [products, search, brand, category, sort]);이 배열에 들어 있는 값들이 변경되면 필터링과 정렬을 다시 실행한다. 6. 상품 정렬 이해하기오늘 가격 높은순 정렬에 사용한 코드다.
result = [...result].sort((a, b) => {
return priceB - priceA;
});
sort(): 배열을 정렬한다.
a, b: 비교하는 두 상품이다.
priceB - priceA: 가격이 높은 상품을 앞에 배치한다.
[...result]: 기존 배열을 복사한다.

정렬 방향은 다음과 같다.
// 가격 높은순
priceB - priceA

// 가격 낮은순
priceA - priceB7. 검색 페이지의 로고 문제 해결오늘 마지막으로 해결한 문제다.

홈페이지에서는 다음과 같이 표시되었다.
<a href="/" className="text-3xl font-bold">
FITZA
</a>그런데 검색 페이지에서는 다음과 같이 작성되어 있었다.
<a href="/" className="text-2xl font-bold">
[FITZA]
</a>그래서 검색 페이지에서만 대괄호가 보였다.

수정한 코드:
<a href="/" className="text-2xl font-bold">
FITZA
</a>배운 점화면에 문제가 생겼을 때 무조건 CSS부터 확인하는 것이 아니다.

문제가 발생하는 페이지를 확인한다.
해당 페이지를 담당하는 파일을 찾는다.
실제 화면에 표시하는 JSX를 확인한다.
잘못된 부분만 수정한다.

이번에는 CSS 문제가 아니라 JSX에 대괄호가 직접 작성되어 있었던 것이다. 8. 오늘의 핵심 정리오늘 배운 내용을 간단히 정리하면 다음과 같다.

Git 브랜치는 작업 공간을 분리하는 기능이다.
git switch -c는 새 브랜치를 만들고 이동한다.
git push는 로컬 커밋을 GitHub에 올린다.
origin은 원격 저장소를 가리키는 이름이다.
Next.js의 page.tsx는 페이지 진입점 역할을 한다.
컴포넌트는 화면을 구성하는 단위다.
useState는 변경되는 값을 관리한다.
filter()는 조건에 맞는 데이터를 찾는다.
sort()는 데이터를 정렬한다.
JSX에 직접 작성된 글자는 화면에 그대로 표시된다.
복습 문제먼저 스스로 풀어 보고 아래 정답을 확인해 보자.
문제 1새로운 브랜치를 만들면서 동시에 이동하는 명령어는?
문제 2GitHub에 코드를 올리는 명령어는?
문제 3useState는 어떤 역할을 하는가?
문제 4배열에서 조건에 맞는 데이터만 골라내는 함수는?
문제 5다음 URL에서 q의 값은 무엇인가?
/search?q=불고기피자문제 6다음 코드에서 대괄호가 화면에 표시되는 이유는?
<a href="/">[FITZA]</a>문제 7preventDefault()는 어떤 역할을 하는가?
문제 8git reset --hard를 사용할 때 주의해야 하는 이유는?
정답
git switch -c 브랜치명
git push
화면에서 변경되는 값을 관리한다.
filter()
불고기피자
JSX에 대괄호가 직접 작성되어 있기 때문이다.
브라우저의 기본 동작을 막는다.
현재 브랜치의 변경 사항이나 커밋이 사라질 수 있기 때문이다.
