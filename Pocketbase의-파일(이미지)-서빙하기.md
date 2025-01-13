> svelte: 5.17.1, sveltekit: 2.15.2, pocketbase: 0.23.0

# 개요

- pocketbase storage API: `Pocketbase의 원본 URL`
- SvelteKit Server: `Pocketbase의 원본 URL`를 읽은 응답을 `images/[pocketbaseFileId]?[optionQueryparams]`로 바이패스
- Front: `images/[pocketbaseFileId]?[optionQueryparams]` 호출

# 예시 구현

`$lib/image/server.js`

```javascript
import PocketBase from 'pocketbase';

/**
 * PocketBase에서 이미지를 가져오는 함수
 * @param {PocketBase} pb - PocketBase 인스턴스
 * @param {string} id - 이미지 ID
 * @param {string|null} thumb - 썸네일 크기 (옵션)
 * @returns {Promise<{ body: ReadableStream, contentType: string } | null>} 이미지 데이터 또는 null
 */
export const pbFetchImage = async (pb. id, thumb = null) => {
  const image = await pb.collection('images').getOne(id).catch(() => null);
  if (!image || !image.image) return null;

  const imageUrl = pb.files.getURL(image, image.image, { thumb });
  const response = await fetch(imageUrl);
  return response.ok ? { body: response.body, contentType: response.headers.get('Content-Type') } : null;
};

```

`src/routes/iamges/[id]/+server.js`

```javascript
import { pbFetchImage } from '$lib/image/server';
import { json } from '@sveltejs/kit';

/** @type {import('./$types').RequestHandler} */
export async function GET({ locals, params, url }) {
  const thumb = url.searchParams.get('thumb');
  const image = await pbFetchImage(locals.pb, params.id, thumb);
  return image
    ? new Response(image.body, { headers: { 'Content-Type': image.contentType } })
    : json({ error: 'Image not found' }, { status: 404 });
}
```