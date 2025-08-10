● vitest에서 특정 spec.ts 파일만 테스트하는 명령어들입니다:

  기본 명령어

  # 특정 파일 테스트
  npx vitest Button.spec.ts

  # 또는 상대 경로로
  npx vitest src/components/Button.spec.ts

  # 패턴 매칭으로
  npx vitest Button

  # 여러 파일 동시에
  npx vitest Button.spec.ts Cta.spec.ts

  옵션과 함께 사용

  # 한 번만 실행 (watch 모드 비활성화)
  npx vitest run Button.spec.ts

  # 상세한 출력
  npx vitest Button.spec.ts --reporter=verbose

  # 커버리지와 함께
  npx vitest Button.spec.ts --coverage

  # 특정 테스트 케이스만 실행 (-t 옵션)
  npx vitest Button.spec.ts -t "기본 렌더링"