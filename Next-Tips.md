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