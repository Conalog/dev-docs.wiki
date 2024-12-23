`src/hooks.server.js`
```javascript
import { pocketBaseAuthUser } from '$lib/hooks/server/pocketbase';
import { sequence } from '@sveltejs/kit/hooks';

export const handle = sequence(pocketBaseAuthUser);
```

`$lib/hooks/server/pocketbase.js`
```javascript
import pb from '$lib/db/pocketbase/server';

/** @type {import('@sveltejs/kit').Handle} */
export async function pocketBaseAuthUser({ event, resolve }) {
  const { pathname } = event.url;
  // 특수 경로 처리
  if (isAuthPath(pathname)) return addAuthCookie(await resolve(event));
  if (isBypass(pathname)) return await resolve(event);
  // 인증 정보 쿠키에서 가져오기
  pb.authStore.loadFromCookie(event.request.headers.get('cookie') || '');
  try {
    // 인증 유효성 검사 및 갱신
    pb.authStore.isValid && (await pb.collection(pb.authStore.record.collectionName).authRefresh());
  } catch (error) {
    // 실패시 인증 정보 초기화
    pb.authStore.clear();
  }
  // 인증 성공시
  const user = pb.authStore.record;
  event.locals.user = user; // PocketBase 인증 정보 로컬 변수에 저장

  return addAuthCookie(await resolve(event));
}

const addAuthCookie = (response) => {
  response.headers.append('set-cookie', pb.authStore.exportToCookie());
  return response;
};
```