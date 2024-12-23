> svelte: 5.14.4, sveltekit: 2.12.1, zod: 3.24.1, sveltekit-superforms: 2.22.1

# 개요

- [Zod](https://zod.dev/)를 이용한 프론트,서버의 스키마 관리 일원화
- [Superforms](https://superforms.rocks/)를 사용하여 명시적 폼 동작 정리

# 코드
`schema.js`
```javascript
import { z } from 'zod';

export const formSchema = z.object({
  id: z.string().min(3, '3자 이상 입력해주세요').max(40, '40자 이하로 입력해주세요'),
  password: z.string().min(6, '6자 이상 입력해주세요'),
});
```

`+page.server.js`
```javascript
import { message, superValidate } from 'sveltekit-superforms';
import { formSchema } from './schema';

/** @type {import('../$types').PageServerLoad} */
export const load = async ({ locals, cookies }) => {
  return { form: await superValidate(zod(formSchema)) };
};

/** @satisfies {import('./$types').Actions} */
export const actions = {
  default: async ({ request, cookies }) => {
    const form = await superValidate(request, zod(formSchema));
    if (!form.valid) return fail(400, { form });
    const { id, password } = form.data;
    // 필요한 인증 처리 및 성공시 리다이렉트
    return message(form, '아이디 또는 비밀번호가 일치하지 않습니다.');
  },
};
```

`+page.svelte`
```svelte
<script>
import { superForm } from 'sveltekit-superforms';
import { zodClient } from 'sveltekit-superforms/adapters';
import { formSchema } from './schema';

let { data } = $props();

const { form, message, errors, enhance, delayed } = superForm(data.form, {
  validators: zodClient(formSchema),
  delayMs: 0,
  multipleSubmits: 'prevent',
});
</script>

<form method="POST" use:enhance>
  <div>
    <label for="id">아이디</label>
    <input name="id" id="id" type="text" bind:value={$form.id} />
    {#if $errors.id}{$errors.id}{/if}
  </div>
  <div>
    <label for="password">암호</label>
    <input name="password" id="password" type="password" bind:value={$form.password} />
    {#if $errors.id}{$errors.id}{/if}
  <div>
  {#if $message}<div>{$message}</div>{/if}
  <button type="submit" disabled={$delayed}>
    {#if ($delayed)}
      로그인 중 ...
    {:else}
      로그인
    {/if}
  </button>
</form>
```