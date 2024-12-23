> svelte: 5.14.4, sveltekit: 2.12.1

# 환경 변수 관리 방법

- 로컬은 `.env` 파일 사용
- `.env.example` 파일에, 마스킹된 값으로 필요한 환경변수 명시

## 설정 사용법
```javascript
import { privateConfig } from '$lib/config/private';

console.log(privateConfig.someone)
```

# 환경를 포함한 설정 다루는 코드 코드

## 비공개 환경 변수, 서버에서만 사용 가능

`$lib/config/private.js`

```javascript
import { env } from '$env/dynamic/private';  // build시 에러 방지를 위해 env를 사용

export const privateConfig = {
  someone: env.SOMEONE,
};
```

## 공개 환경 변수, 클라이언트에 노출 가능, 서버도 사용 가능

환경 변수명에 `PUBLIC_` 프리픽스가 있어야 인식함.

`$lib/config/public.js`

```javascript
import { env } from '$env/static/public'; 

export const publicConfig = {
  someone: env.PUBLIC_SOMEONE,
};
```