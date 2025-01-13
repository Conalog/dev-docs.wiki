> svelte: 5.14.4, sveltekit: 2.12.1

# 개요

SvelteKit에서 데이터 계층별 코드를 나누어, 일관된 규칙으로 정리하기 위한 방법 제안

- `$lib/[domain]/store.js` : 클라이언트 레이어를 통해 프론트에서 사용할 값의 상태 관리
- `$lib/[domain]/client.js` : 서버 API와 연결하는 클라이언트 레이어
- `$lib/[domain]/server.js` : 외부 데이터 소스를 읽어 정리하는 서버 레이어

> domain 이름과 내부 파일 모두 단수형 추천

# 사용 예

`src/routes/[필요한곳]/+page.svelte`
```svelte
<script>
import { plant, setPlant } from '@lib/plant/store';

console.log($plant);
await setPlant('[plantId]');
</script>
```

# 코드

> plant 는 예시 도메인임

`$lib/plant/store.js`

```javascript
import { createAsyncState } from '$lib/helpers/stores';
import { get, writable } from 'svelte/store';
import { fetchPlant } from './client';

export const plant = writable(null);

const { run, error, isLoading } = createAsyncState();
export { error, isLoading };

export const setPlant = async (plantId) => {
  const current = get(plant);
  if (current && current.id === plantId) return;
  plant.set(await run(() => fetchPlant(plantId)));
};
```

`$lib/plant/client.js`

```javascript
export const fetchPlant = async (id) => {
  const response = await fetch(`/api/plants/${id}`);
  if (!response.ok) throw new Error('Failed to fetch plant');
  return await response.json();
};
```

`$lib/plant/server.js`

```javascript
import { integrateExpand } from '$lib/db/pocketbase/utils';
import PocketBase from 'pocketbase';

const collectionName = 'plants_viewer';

/** @type {(pb: PocketBase, id: string) => Promise<'PlantRecord'>} */
export const plantGetOne = async (pb, id) => {
  return await pb.collection(collectionName).getOne(id).catch(() => null);
};
```

`$lib/helpers/stores.js`

```javascript
import { writable } from 'svelte/store';

export const createAsyncState = () => {
  const isLoading = writable(false);
  const error = writable(null);

  const run = async (task) => {
    isLoading.set(true);
    error.set(null);
    try {
      return await task();
    } catch (err) {
      error.set(err.message || 'An unexpected error occurred');
    } finally {
      isLoading.set(false);
    }
  };

  return { run, error, isLoading };
};
```
