# Pamuk

요리별 레시피와 필요한 재료를 찾아보는 Vue 웹 앱입니다. [레시피 화면](src/views/recipe/Recipe.vue)과 [레시피 API 모듈](src/services/api/recipe/)에서 화면과 데이터 연결을 관리합니다.

## 실행과 검사

Node.js 22.13 이상인 22.x 또는 Node.js 24 이상을 사용합니다. API 주소는 기존 환경 변수 `VUE_APP_BASE_URL`로 설정합니다.

```sh
npm ci
npm run serve
```

```sh
npm run lint
npm run build
npx playwright install chromium
npm test
```

[브라우저 테스트](tests/recipe.spec.mjs)는 레시피 화면 동작을 검증합니다. 환경별 설정은 [Vite 설정](vite.config.mjs)에서 확인할 수 있습니다.
