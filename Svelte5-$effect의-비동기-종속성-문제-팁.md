`$effect` 함수 내에 
- await 구문이 있고 난 뒤에 명시된 종속성은 추적되지 않음
- setTimeout 처럼 비동기 콜백 내용의 종속성은 추적되지 않음

[$effect#Understanding-dependencies](https://svelte.dev/docs/svelte/$effect#Understanding-dependencies)

예시
```javascript
let a = $state('추적됨');
let b = $state('추적되지 않음');

$effect(async () => {
  console.log(a)  // 추적되어 출력됨
  await (async () => {})
  console.log(b)  // 추적되지 않아 출력되지 않음
}
```