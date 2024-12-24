> svelte: 5.14.4, sveltekit: 2.12.1, pocketbase: 0.23.0

# 사용법
```javascript
import pb from '$lib/db/pocketbase/server';

const collection = pb.collection('collection_name');
const result = await collection.getOne('[pocketbaseId]')
```

# 코드

`$lib/db/pocketbase/server/index.js`

```javascript
import pb from './instance';

export { pb as default };
```

`$lib/db/pocketbase/server/instance.js`

```javascript
import { privateConfig } from '$config/private';
import PocketBase from 'pocketbase';

const config = privateConfig.pocketBase.patchData;

/** @type {PocketBase} */
const pb = new PocketBase(config.url);
/** @type {PocketBase} */

export default pb;
```