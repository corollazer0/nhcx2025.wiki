# Figma MVP 화면 → Vue 3 애플리케이션 변환 템플릿 프롬프트

## 목표

현재 Figma에서 선택된 MVP 화면(Frame)을 **정확히 동일한 디자인과 기능**을 가진 Vue 3 페이지 컴포넌트로 구현해주세요.

## 필수 요구사항

### 1. Figma 정보 수집 및 분석

- **REQUIRED**: 먼저 다음 MCP 도구들을 사용하여 Figma 정보를 수집하세요:
  - `mcp__figma-dev-mode-mcp-server__get_metadata`: Frame의 전체 구조 파악
  - `mcp__figma-dev-mode-mcp-server__get_code`: Frame의 코드 생성 정보
  - `mcp__figma-dev-mode-mcp-server__get_screenshot`: 화면 스크린샷 확인
  - `mcp__figma-dev-mode-mcp-server__get_variable_defs`: 디자인 토큰 정보 수집
  - `mcp__figma-dev-mode-mcp-server__get_code_connect_map`: 연결된 컴포넌트 매핑 확인

- Frame 내의 모든 인스턴스(instance)와 컴포넌트 구조 분석
- Figma의 레이아웃, 색상, 폰트, 간격을 **100% 정확하게** 구현

### 2. 기존 Vue 컴포넌트 활용

- **CRITICAL**: Frame 내의 모든 instance는 이미 구현된 Vue 컴포넌트를 사용해야 함
- Figma의 instance 이름을 기반으로 해당하는 Vue 컴포넌트를 import
- 각 instance의 properties를 Vue 컴포넌트의 props로 정확히 매핑
- 새로운 컴포넌트를 만들지 말고, 기존 컴포넌트를 조합하여 구현

### 3. Vue 3 페이지 컴포넌트 구현

```vue
// 페이지 컴포넌트 구조 예시
<template>
  <div class="page-name" data-testid="page-name">
    <!-- Figma Frame 구조와 정확히 일치하는 레이아웃 -->
    <!-- 기존 Vue 컴포넌트들을 import하여 사용 -->
    <TopProcessMall />
    <Progress :value="progressValue" />
    <PageTitle :title="pageTitle" />
    <InfoBox :data="infoData" />
    <!-- ... 기타 컴포넌트들 -->
  </div>
</template>

<script setup lang="ts">
// 1. 기존 Vue 컴포넌트들 import
import TopProcessMall from '@/components/TopProcessMall.vue';
import Progress from '@/components/Progress.vue';
import PageTitle from '@/components/PageTitle.vue';
import InfoBox from '@/components/InfoBox.vue';
// ... 기타 필요한 컴포넌트들

// 2. 페이지 상태 관리
import { ref, computed } from 'vue';

// 3. 페이지 데이터 정의
interface PageData {
  // MVP 화면에 필요한 데이터 구조
}

// 4. 상태 및 데이터
const pageData = ref<PageData>({
  // 초기 데이터
});

// 5. 이벤트 핸들러
const handleClick = () => {
  // 상호작용 로직
};

// 6. 라이프사이클 훅
onMounted(() => {
  // 초기화 로직
});
</script>

<style scoped>
/* Figma Frame의 레이아웃을 정확히 재현 */
.page-name {
  /* Frame의 크기, 배경색 등 */
  width: 360px;
  height: 1241px;
  /* Figma와 정확히 일치하는 레이아웃 스타일 */
}

/* 각 컴포넌트의 위치와 간격 */
</style>
```

### 4. 컴포넌트 매핑 전략

- Figma instance 이름 → Vue 컴포넌트 파일명 매핑 규칙 수립
- 예시:
  - `top/process-mall` → `TopProcessMall.vue`
  - `page-title` → `PageTitle.vue`
  - `cta/cta` → `CtaCta.vue` 또는 `Cta.vue`
- Wrapper Frame은 일반 `<div>` 또는 레이아웃 컴포넌트로 구현

### 5. Vue Router 통합 (필요시)

```typescript
// router/index.ts
{
  path: '/page-name',
  name: 'PageName',
  component: () => import('@/views/PageName.vue')
}
```

### 6. 상태 관리 (필요시)

- Pinia 스토어를 사용한 페이지 상태 관리
- API 호출 로직 분리
- 컴포넌트 간 데이터 공유

### 7. 개발자 친화적 개선사항

- **동적 데이터**: 하드코딩 최소화, props/composables로 데이터 주입
- **로딩 상태**: 비동기 데이터 로딩 시 로딩 UI 표시
- **에러 처리**: 에러 발생 시 적절한 fallback UI
- **반응형**: 필요시 모바일/태블릿/데스크톱 대응
- **접근성**: 페이지 제목, 랜드마크, 키보드 내비게이션
- **타입 안전성**: 모든 데이터와 props에 TypeScript 타입 정의

### 8. 테스트 파일 생성

**Integration Test (PageName.spec.ts)**

```typescript
// 다음 테스트 케이스들을 포함:
// - 페이지 렌더링 테스트
// - 모든 하위 컴포넌트 렌더링 확인
// - 사용자 플로우 테스트
// - 라우팅 테스트
// - API 통신 mocking 테스트
// - 접근성 테스트
```

### 9. 프로젝트 구조 준수

```
src/
├── views/
│   └── PageName.vue          # MVP 페이지 (Figma Frame 구현)
├── components/
│   ├── TopProcessMall.vue    # 기존 컴포넌트들
│   ├── Progress.vue
│   ├── PageTitle.vue
│   └── ...
├── composables/
│   └── usePageName.ts        # 페이지 로직 분리 (필요시)
├── stores/
│   └── pageNameStore.ts      # 상태 관리 (필요시)
└── types/
    └── pageNameTypes.ts      # 타입 정의
```

### 10. 문서화

**README 또는 컴포넌트 상단에 다음 정보 포함:**

- Figma Frame 링크
- 사용된 컴포넌트 목록
- 페이지 목적 및 사용자 플로우
- 필요한 props/데이터 구조
- API 엔드포인트 (필요시)

## 제약사항

- ❌ Figma 디자인에서 절대 벗어나지 않기
- ❌ 기존에 구현된 Vue 컴포넌트를 재구현하지 않기
- ❌ 임의로 기능 추가하거나 디자인 변경 금지
- ❌ Figma의 레이아웃과 간격을 임의로 수정 금지
- ✅ 모든 instance는 기존 Vue 컴포넌트를 import하여 사용
- ✅ Figma Frame의 구조를 Vue 템플릿으로 정확히 매핑
- ✅ 프로젝트의 기존 패턴과 일관성 유지

## 구현 프로세스

1. **Figma 분석**: Frame 구조와 instance 목록 파악
2. **컴포넌트 매핑**: 각 instance에 해당하는 Vue 컴포넌트 확인
3. **레이아웃 구현**: Frame의 레이아웃을 Vue 템플릿으로 작성
4. **데이터 연결**: 각 컴포넌트에 필요한 props 전달
5. **상호작용 구현**: 버튼 클릭, 폼 제출 등 이벤트 처리
6. **테스트 작성**: Integration 테스트 작성
7. **문서화**: 사용법과 구조 문서화

## 결과물

1. **PageName.vue** - 메인 페이지 컴포넌트
2. **PageName.spec.ts** - 통합 테스트
3. **usePageName.ts** - Composable (필요시)
4. **pageNameStore.ts** - Pinia 스토어 (필요시)
5. **pageNameTypes.ts** - TypeScript 타입 정의

모든 파일은 프로젝트 구조에 맞게 배치하고, 기존 페이지 컴포넌트들과 동일한 품질과 구조를 유지해주세요.
