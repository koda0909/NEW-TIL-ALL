TILRESTART8

CSS Grid는 웹페이지를 행(Row)과 열(Column)로 나누어 원하는 위치에 요소를 배치하는 레이아웃 방식이다.

- `display: grid` : Grid 레이아웃을 사용한다.
- `grid-template-columns` : 열(Column)의 크기를 지정한다.
- `grid-template-rows` : 행(Row)의 크기를 지정한다.
- `grid-template-areas` : 각 영역의 배치 구조를 지정한다.

- `1fr` : 남은 공간을 비율에 따라 나눈다.
- `auto` : 콘텐츠 크기에 맞게 자동으로 설정한다.
- `gap` : 각 영역 사이의 간격을 설정한다.
- `min-height: 100dvh` : 화면 높이만큼 최소 높이를 설정한다.

- `grid-area` : HTML 요소를 지정된 Grid 영역에 배치한다.
- `header` : 웹페이지 상단 영역
- `nav` : 메뉴 영역
- `main` : 주요 콘텐츠 영역
- `aside` : 광고 및 보조 콘텐츠 영역
- `footer` : 저작권 및 하단 정보 영역

- `background` : 배경색을 설정한다.
- `padding` : 요소 내부 여백을 설정한다.
- `border-radius` : 모서리를 둥글게 만든다.

CSS Grid는 웹페이지의 전체 구조를 행과 열로 나누어 배치하는 기능이다. `grid-template-areas`로 영역의 위치를 정하고, `grid-area`로 HTML 요소를 해당 영역에 연결한다. 이를 활용하면 헤더, 메뉴, 콘텐츠, 광고, 푸터
