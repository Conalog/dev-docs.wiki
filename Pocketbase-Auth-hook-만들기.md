> svelte: 5.17.1, sveltekit: 2.15.2, pocketbase: 0.23.0

`src/hooks.server.js`
```javascript
import { handleAuth, validateAuth } from '$lib/hooks/server/pocketbase';
import { sequence } from '@sveltejs/kit/hooks';

export const handle = sequence(handleAuth);
```

`$lib/hooks/server/pocketbase.js`

```javascript
import { createPocketBase } from '$lib/db/pocketbase/server';
import { isValidUser } from '$src/lib/user/auth/server';
import { RequestEvent } from '@sveltejs/kit';
import PocketBase from 'pocketbase';

/** @type {import('@sveltejs/kit').Handle} */
export async function handleAuth({ event, resolve }) {
  const { pathname } = event.url;
  const pb = createPocketBase();

  initAuthStore(pb, event);

  const user = pb.authStore.record;
  event.locals.user = user;
  event.locals.pb = pb;

  return setAuthCookie(pb, await resolve(event));
}

/** @type {(pb: PocketBase, event: RequestEvent) => void} */
const initAuthStore = (pb, event) => {
  pb.authStore.loadFromCookie(event.request.headers.get('cookie') || '');
  try {
    if (pb.authStore.isValid) {
      pb.collection(pb.authStore.record.collectionName).authRefresh();
    }
  } catch (error) {
    console.error('Auth refresh failed:', error);
    pb.authStore.clear();
  }
};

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