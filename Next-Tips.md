# 개요

`Next.js`를 사용하면서 얻은 팁들을 기록한다.

# `getStaticPaths`와 `catch-all route`

동적 페이지 라우팅을 적용한 SSG 페이지를 짤 때는 반드시 `getStaticPaths`를 사용하여 렌더링할 페이지의 목록을 제공해야한다.

단일 깊이만 매핑하는 경우(`[id].tsx`), `getStaticPaths`의 리턴 값은 다음과 같은 형식이면 충분하다.

```tsx
{
  paths: [
    { params: { id: '1' } },
    { params: { id: '2' } },
    ...
  ],
  fallback: false,
}
```

전체 경로를 매핑할 때(`[...id].tsx`)는 파라미터가 배열로 바뀌어야 한다. 이때, 경로의 길이가 1개인 것도 배열로 잡아줘야 한다. 내가 이걸 헷갈려서 경로가 1일 때는 문자열로 줬더니 Next.js가 인식을 아예 못하더라.

```tsx
{
  paths: [
    { params: { id: ['welcome'] } },
    { params: { id: ['folder', 'file'] } },
    ...
  ],
  fallback: false,
}
```

# SSG를 할 때 페이지 URL 인코딩에 관하여

예를 들어서 `/한글폴더/한글 문서` 페이지를 생성해야 한다고 가정하자. 편리하게도 Next.js는 `getStaticPaths`에서 넘겨준 `path` 변수를 알아서 인코딩하여 문서를 생성한다. 따라서 인코딩 걱정을 할 필요가 없다.

# 서버사이드 코드에서 프로젝트 내의 파일에 접근할 때

마크다운 기반의 정적 블로그를 만든다던가, 특정 json 파일을 빌드 타임에 불러와야 하는 등의 작업을 할 때 주의사항이 있다.

기본적으로 Next.js는 node.js 기반이므로, node.js가 제공하는 `fs` 따위의 모듈을 쓰면 된다.

이때 필연적으로 소스코드 경로를 참조하게 되는데, 습관적으로 `__dirname`을 쓰면 문제가 생긴다.

```tsx
import path from 'path'
import { readdir } from 'fs/promises'

const path = path.join(__dirname, 'babo')
const result = readdir(path)
```

위처럼 코드를 작성해서 실행해보면 그런 경로가 없다고 나올 것이다.

이는 Next.js가 코드를 번들링한 뒤 .next라는 폴더 안에 빌드 결과물을 옮기기 때문이다.

`__dirname`은 빌드된 소스코드의 위치를 의미하게 되므로, 빌드되기 전의 경로를 생각한 개발자의 의도와 맞지 않는다.

해결책은 간단한데, `process.cwd()`를 쓰면 된다. Next.js 서버도 결국 node.js 기반으로 돌고, 프로젝트의 루트에서 실행하기 때문이다.