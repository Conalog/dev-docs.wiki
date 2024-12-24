> svelte: 5.14.4, sveltekit: 2.12.1

# 개요

SvelteKit에서 외부 데이터 소스(데이터베이스 등)를 읽어서, 내부에서 사용하기 쉽게 정리하는 레이어 코드 만들기

`@lib/[domain]/services.js` 같은 형태의 레이아웃 파일을 만들고 필요한 로직 넣기 

domain 이름은 단수형을 추천, 내부 파일은 복수형을 추천

# 코드

`src/routes/[필요한곳]/+page.svelte`
```svelte
<script>
import { getUser } from '@lib/user/services';

let user = getUser(id);
console.log(user);
</script>
```

`@lib/user/services.js`
```javascript
// 필요한 DB 설정 읽기 

export const getUser = async (id) => {
  try {
    const user = '' // 필요한 사용자 가져오는 로직
    return user;
  } catch(e) {
    return null;
  }
};

export const userList = async (filters) => {
  // 유저 목록 구현
}

export const createUser = async (params) => {} // 필요한 로직 계속해서 구현