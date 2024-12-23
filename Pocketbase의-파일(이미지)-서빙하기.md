> svelte: 5.14.4, sveltekit: 2.12.1, pocketbase: 0.23.0

# 개요

- pocketbase storage API: `Pocketbase의 원본 URL`
- SvelteKit Server: `Pocketbase의 원본 URL`를 읽은 응답을 `images/[pocketbaseFileId]?[optionQueryparams]`로 바이패스
- Front: `images/[pocketbaseFileId]?[optionQueryparams]` 호출

# 예시 구현

`src/routes/iamges/[id]/+server.js`

```javascript
import pb from '$lib/db/pocketbase/server';
import { json } from '@sveltejs/kit';

export async function GET({ url, params }) {
  const { id } = params;
  const thumb = url.searchParams.get('thumb');

  try {
    const image = await pb.collection('images').getOne(id);
    const url = pb.files.getURL(image, image.image, { thumb });
    const response = await fetch(url);
    return new Response(response.body, {
      headers: { 'Content-Type': response.headers.get('Content-Type') },
    });
  } catch (e) {
    return json('fail', { status: 400 });
  }
}
```