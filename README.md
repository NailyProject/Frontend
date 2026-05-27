# Naily Frontend

React + TypeScript + Vite + Tailwind CSS 기반 프론트엔드 프로젝트입니다.

## 기술 스택

- React 19
- TypeScript
- Vite
- Tailwind CSS v4
- React Router
- Pretendard (기본 폰트)

## 프로젝트 구조

```
.github/          # GitHub 이슈·PR 템플릿, CI 워크플로
public/           # 정적 에셋
src/
  apis/           # API 요청
  assets/         # 이미지, 아이콘 등
  components/     # 공통 UI 컴포넌트
  data/           # 정적 데이터
  hooks/          # 커스텀 훅
  layout/         # 레이아웃 컴포넌트
  pages/          # 페이지 컴포넌트
  types/          # TypeScript 타입
  utils/          # 유틸리티
```

## 시작하기

```bash
npm install
npm run dev
```

## 스크립트

| 명령어 | 설명 |
|--------|------|
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 프로덕션 빌드 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

## 경로 별칭

`@/`는 `src/`를 가리킵니다. 예: `import HomePage from '@/pages/HomePage'`
