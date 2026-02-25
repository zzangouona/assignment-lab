# Assignment Lab

과제 및 기술 테스트 연습을 위한 개인 실험 레포지토리입니다.
`npx create-turbo@latest -e with-tailwind` 기반으로 생성되었으며,
실무에서 사용하는 설정을 반영했습니다.

---

## Project Structure

```text
apps/
  web/            # Next.js assignment playground

packages/
  ui/             # Shared UI components
  config/         # Shared configs (eslint, tsconfig, tailwind)
  utils/          # Shared utility functions
```

---

## Getting Started

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Run Development Server

```bash
pnpm dev
```

### 3. Build

```bash
pnpm build
```

### 4. Lint

```bash
pnpm lint
```

---

## Branch Strategy

- `main` : base template 유지
- `feature/*` : 과제별 작업 브랜치
- `refactor/*` : 리팩터링 전용 브랜치

---
