> svelte: 5.17.1, sveltekit: 2.15.2, pocketbase: 0.21.5

`src/hooks.server.js`
```javascript
import { handleAuth, validateAuth } from '$lib/hooks/server/pocketbase';
import { sequence } from '@sveltejs/kit/hooks';

export const handle = sequence(handleAuth);
```

`$lib/hooks/server/pocketbase.js`

```javascript
import { createPocketBase } from '$lib/db/pocketbase/server';
import { RequestEvent } from '@sveltejs/kit';
import PocketBase from 'pocketbase';

/** @type {import('@sveltejs/kit').Handle} */
export async function handleAuth({ event, resolve }) {
  const { pathname } = event.url;
  const pb = createPocketBase();

  pb.authStore.loadFromCookie(event.request.headers.get('cookie') || '');
  try {
    if (pb.authStore.isValid) await pb.collection(pb.authStore.baseModel.collectionName).authRefresh();
  } catch (error) {
    logger.error('Auth refresh failed:', error);
    pb.authStore.clear();
  }

  const user = pb.authStore.model; // pocketbase sdk 22 이상일 경우 record를 써야 읽어옴
  event.locals.user = user;
  event.locals.pb = pb;

  return setAuthCookie(pb, await resolve(event));
}

/** @type {(pb: PocketBase, response: Response) => Response} */
const setAuthCookie = (pb, response) => {
  const cookie = pb.authStore.exportToCookie();
  response.headers.append('set-cookie', cookie);
  return response;
};
```

`$lib/db/pocketbase/server/index.js`

```javascript
import { privateConfig } from '$config/private';
import PocketBase from 'pocketbase';

const config = privateConfig.pocketBase.patchData;

export const createPocketBase = (url = config.url) => new PocketBase(url);

```