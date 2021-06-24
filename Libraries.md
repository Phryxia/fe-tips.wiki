# 개요

프론트엔드 개발을 할 때 사용할 수 있는 라이브러리나 프레임워크를 간단히 정리한 페이지.

# [Classnames](https://github.com/JedWatson/classnames)

CSS 클래스를 js에서 제어할 때, 매번 문자열 연결을 안해줘도 되도록 편리한 문자열 유틸. 개발을 하다보면, 특정 조건을 만족할 때 CSS 클래스를 추가하여 하이라이팅을 하는 등의 작업을 많이 하게 되는데, 이 라이브러리를 쓰면 코드가 정말 깔끔해진다.

- css-module을 위한 대응(`cx`)도 제공

Before

```js
const $dom = document.getElementById('babo')

let classNames = ['container', 'babo']
if (isActive) classNames.push('active')
if (isHighlighted) classNames.push('highlighted')

$dom.className = classNames.join(' ')
```

After

```js
import classNames from 'classnames'

const $dom = document.getElementById('babo')
$dom.className = classNames('container', 'babo', { active: isActive, highlighted: isHighlighted })
```

# [css-modules](https://github.com/css-modules/css-modules)

CSS를 모듈화하여 서로 격리시키는 플러그인. 클래스명 충돌같은 귀찮은 문제를 해결해준다.

Webpack, Angular, React 등을 위한 구현체가 있다. 엔드유저가 직접 사용하기보단 기존의 툴이나 프레임워크에서 기능으로 제공하는 경우가 많다. (가령 Next.js에서는 `*.module.css` 형식의 파일을 CSS 모듈로 간주하여 처리한다)

# [dayjs](https://day.js.org/)

바닐라 JS의 X같은 `Date` 객체를 훨씬 편리하게 쓸 수 있는 날짜&시간 라이브러리. 특히 날짜 간의 간격을 계산한다던가, 특정 시각이 다른 시각에 비해 빠른지 느린지 등의 유틸리티 기능이 강력하다.

# [gray-matter](https://github.com/jonschlinkert/gray-matter)

YAML 형식의 데이터를 파싱하는 라이브러리. 마크다운 등에 결합하여 메타 정보를 읽어오는데 쓸 수 있다.

# [highlight.js](https://highlightjs.org/)

코드 블록을 구문에 맞게 색칠해주는 라이브러리. HTML의 `code` 태그 안에 있는 문자열을 구문 분석한 뒤 스타일을 입힐 수 있다. 지원하는 언어와 스타일이 정말 많다. 일반적으로 사용하는 방법은 HTML 렌더링이 끝난 뒤에, 라이브러리가 DOM을 조작하는 방식이다.

# [PostCSS](https://postcss.org/)

CSS에 몇 가지 간단한 전처리를 해주는 플러그인. Next.js에서는 아예 기본으로 내장이 돼 있다.

# [React](https://reactjs.org/)

2020년 기준 FE 개발에서 가장 널리 사용하는 라이브러리. 그 자체로는 라이브러리지만 일반적으로는 Webpack, Babel 등의 도구와 결합해서 편리하게 개발한다.

- 단일 페이지 어플리케이션(SPA) 개발에 적합
- 컴포넌트 프로그래밍 패러다임
- JSX라는 강력한 문법적 설탕을 제공
- 가상 DOM 개념의 도입으로 최적화 제공

React를 맛보기로 보여주면 대충 다음과 같다. 버튼을 누르면 이름 표시를 토글한다.

```jsx
import { useState } from 'react'

const myName = 'phryxia'

function NameHolder({ name }) {
  return <span>{name}</span>
}

function App() {
  const [isNameShown, setIsNameShown] = useState(false)

  function handleButtonClick() {
    setIsNameShown(!isNameShown)
  }

  return (
    <>
      <h1>Hello World!</h1>
      {isNameShown && <NameHolder name={myName} />}
      <button onClick={handleButtonClick}>Click Me!</button>
    </>
  )
}
```

# [Next.js](https://nextjs.org/)

React 기반의 서버사이드렌더링(SSR) 전문 프레임워크.

- [Isomorphic Javascript](https://en.wikipedia.org/wiki/Isomorphic_JavaScript)를 실현
- 정적/동적 페이지 기반 랜딩
- 자체 라우팅 모듈(`next/link`) 제공

# [markdown-it](https://github.com/markdown-it/markdown-it)

마크다운 형식의 문자열을 HTML로 렌더링 해주는 라이브러리.

# [query-string](https://github.com/sindresorhus/query-string#readme)

URI 파라미터에 접근하고 조작하는 것을 매우 쉽게 도와주는 라이브러리. URI로 뭔가를 받아서 처리해야 할 때 필수다.

```js
import queryString from 'query-string'

// location.search === 'a=1&b=2&c=3'
const queries = queryString.parse(location.search)

queries.d = 4
delete queries.b

// location.search === 'a=1&c=3&d=4'
location.search = queryString.stringify(queries)
```