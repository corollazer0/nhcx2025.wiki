1. npm 설치
```
npm i -D vite-tsconfig-paths
npm i -D @vue/tsconfig
npm i -D typescript vue-tsc @types/node
```
2. vite.cofnig.js -> ts 변환

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tsconfigPaths from 'vite-tsconfig-paths'

// https://vite.dev/config/
export default defineConfig({
  plugins: [vue(),tsconfigPaths()],
  resolve: {
    alias: {
      // 'vue'를 'vue/dist/vue.esm-bundler.js'로 별칭 설정하여
      // 런타임 컴파일러가 포함된 버전을 사용하도록 합니다.
      'vue': 'vue/dist/vue.esm-bundler.js'
    }
  }
})
```

3. tsconfig.json 추가

4. env.d.ts 추가

5. Vetur 삭제 Volar 설치