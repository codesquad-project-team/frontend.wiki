## 클래스명
  - 하이픈으로 단어를 연결하는 표기법을 사용한다. (ex: detail-page)
  - Wrapper div의 클래스명은 리액트 컴포넌트의 이름을 해당표기법으로 사용한다.
  - Wrapper div 하위의 엘리먼트는 wrapper의 클래스명 뒤에 데이터타입을 하이픈으로 연결한 네이밍을 사용한다.(ex: detail-page-title)

## css 속성 우선순위
  - scss 파일에서 수많은 css 속성을 사용하는데, 속성을 선언하는 순서가 매번 달라서 협업시에 통일감 있는 코드를 작성하고 싶었다. 
  - 따라서 css 속성에 우선순위를 정해서 우선순위가 높은 속성부터 위에 선언하기로 했다.
    - 레이아웃 관련 속성 > 엘리먼트 크기 속성 > 엘리먼트 보더 속성 > 컬러 관련 속성
      - 레이아웃 관련 속성 : position, display, top, left, right, bottom, transform
      - 엘리먼트 크기 속성 : width, height, margin, padding, font-size, line-height
      - 엘리먼트 보더 속성 : border, border-radius, box-shadow, outline
      - 컬러 관련 속성 : background-color, color, 