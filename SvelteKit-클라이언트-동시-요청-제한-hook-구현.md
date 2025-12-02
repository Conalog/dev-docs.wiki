> svelte: 5.40.1, sveltekit: 2.47.0

# 설명

Lazy-load 등을 적극적으로 활용할 경우, 단일 클라이언트에서도 서버로 동시에 순식간에 많은 요청을 보내면서 서버에 부하를 걸 수 있음. 
이를 방지하기 위해 서버로 보내는 fetch를 client hook으로 제한하는 방법을 소개함.
이는 sveltekit 최신에서 지원하는 remote functions에도 동작함.

# 코드 

## src/hooks.server.js

```javascript
import { setupFetchLimiter } from '$lib/hooks/client/fetch-limiter.js';

if (typeof window !== 'undefined') {
  setupFetchLimiter(window);
}
```

## src/lib/hooks/client/fetch-limiter.js

```javascript
const MAX_FETCH_CONCURRENCY = 4;  // 공용 설정을 활용 할 경우 여기를 변경
const FETCH_LIMITER_FLAG = Symbol.for('fetchLimiter.applied');

export const setupFetchLimiter = (win, max = MAX_FETCH_CONCURRENCY) => {
  if (!win || win.fetch[FETCH_LIMITER_FLAG]) return;

  let active = 0;
  const queue = [];
  const originalFetch = win.fetch.bind(win);

  const pump = () => {
    if (active >= max || !queue.length) return;
    const { run, resolve, reject } = queue.shift();
    active++;
    run()
      .then(resolve, reject)
      .finally(() => {
        active--;
        pump();
      });
  };

  const enqueue = (run) =>
    new Promise((resolve, reject) => {
      queue.push({ run, resolve, reject });
      pump();
    });

  const limitedFetch = (...args) => enqueue(() => originalFetch(...args));
  limitedFetch[FETCH_LIMITER_FLAG] = true;

  win.fetch = limitedFetch;
};

```
