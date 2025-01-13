> svelte: 5.17.1, sveltekit: 2.15.2, pocketbase: 0.23.0

# 설명

Sveltekit hooks에서 pocketbase 인스턴스를 생성하여 locals에 넣고 이를 필요한 곳까지 전달하여 사용하므로서, 인증된 pocketbase 인스턴스를 유지하는 방식

> obj, object, ObjectRecord는 임의로 정한 도메인 이름이며, @type은 ts 없이 IDE에서 인식시키기 위한 것이고 옵셔널임


# 사용법

`$lib/obj/server.js`

```javascript
import PocketBase from 'pocketbase';

const collectionName = 'object';

/** @type {(pb: PocketBase, id: string) => Promise<'ObjectRecord'>} */
export const objectGetOne = async (pb, id) => {
  return await pb.collection(collectionName).getOne(id).catch(() => null);
};

```

`+server.js`

```javascript
import { plantGetOne } from '$src/lib/obj/server';
import { json } from '@sveltejs/kit';

/** @type {import('./$types').RequestHandler} */
export async function GET({ locals, params }) {
  const obj = await objectGetOne(locals.pb, params.id);
  return obj ? json(obj) : json({ error: 'Object not found' }, { status: 404 });
}
```

# 코드

`src/hooks.server.js`

```javascript
import { handleAuth } from '$lib/hooks/server/pocketbase';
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
  const pb = createPocketBase();
  initAuthStore(pb, event);
  event.locals.user = pb.authStore.record;
  event.locals.pb = pb;
  response.headers.append('set-cookie', pb.authStore.exportToCookie());
  return response;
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
```

`$lib/db/pocketbase/server/index.js`

```javascript
import { privateConfig } from '$config/private';
import PocketBase from 'pocketbase';

const config = privateConfig.pocketBase.patchData;

export const createPocketBase = (url = config.url) => new PocketBase(url);
```

