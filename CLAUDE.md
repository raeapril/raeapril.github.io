# CLAUDE.md

AI 코딩 도구(Claude Code)가 이 저장소에서 작업할 때 따르는 안내서입니다.
프로젝트 소개는 [README.md](./README.md)를 참고하세요.

## 프로젝트 개요

- React 19와 Vite 7로 만든 개인 포트폴리오 사이트입니다. GitHub Pages(https://raeapril.github.io)에 배포됩니다.
- 화면 전체에 고정된 Three.js 캔버스 위에 3D 유리 클로버가 있고, 스크롤에 따라 움직입니다. 스크롤은 Lenis로 처리합니다.
- 엔트리는 두 개입니다.
  - `index.html` → `src/main.jsx`: 메인 페이지
  - `project.html` → `src/project.jsx`: 프로젝트 상세 페이지. 해시(`#rz`)를 프로젝트 id로 씁니다.

## 명령어

```bash
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드 (dist/)
npm run lint     # ESLint 검사
npm run preview  # 빌드 결과 확인
```

- 테스트 코드는 없습니다. 수정한 뒤에는 `npm run lint`와 `npm run build`가 통과하는지 확인합니다.
- 화면이 바뀌는 작업은 브라우저에서 데스크톱과 모바일(900px 미만) 두 크기로 직접 확인합니다.

## 폴더 구조

| 경로 | 역할 |
|------|------|
| `src/components/` | 섹션 컴포넌트 (Intro, Nav, Hero, Work, About, Skills, Contact, Scene) |
| `src/pages/ProjectDetail.jsx` | 프로젝트 상세 페이지 |
| `src/three/` | Three.js 코드. `cloverScene.js`는 메인 배경, `followClover.js`는 상세 페이지의 따라다니는 클로버 |
| `src/hooks/` | `useLenis`(스무스 스크롤), `useNarrow`(900px 미만 여부), `useFrame` |
| `src/data/work.js` | 프로젝트 목록과 상세 내용 |
| `src/data/content.js` | 소개·스킬 등 텍스트 |
| `src/lib/` | `math.js`(clamp, lerp, ease), `motion.js`(동작 줄이기 판단), `workPreview.js` |
| `src/styles/site.css` | 전역 스타일과 공통 클래스 |

## 코드 규칙

### 스타일
- 스타일은 Tailwind 클래스로 작성합니다. 색은 `tailwind.config.js`에 정의된 토큰만 씁니다.
  - `night`(배경), `cream`(본문), `point`(포인트 핑크), `sub`(보조 텍스트), `dim`(캡션)
- 폰트: `font-sans`(Pretendard), `font-display`(Bricolage Grotesque), `font-mono`(JetBrains Mono)
- 여백과 타이포는 `site.css`의 공통 클래스를 먼저 씁니다: `site-x`, `site-y`, `site-head-gap`, `site-display`, `type-title`, `type-body`, `site-caption`, `glass`
- 반응형 기준은 900px입니다. JS에서는 `useNarrow()`를 쓰고, 새 기준점을 따로 만들지 않습니다.

### 접근성과 모션
- 애니메이션을 추가할 때는 `prefersReducedMotion()`을 확인해서, 동작 줄이기 설정이면 애니메이션을 생략합니다.
- 이미지에는 의미 있는 `alt`를 넣고, 시맨틱 태그를 사용합니다.

### 3D와 스크롤
- 3D 장면은 `window.scrollY`를 매 프레임 직접 읽습니다. Lenis와 따로 동기화할 필요가 없습니다.
- React 상태를 3D로 넘길 때는 리렌더를 피하려고 `workPreview` 같은 공유 객체를 씁니다. 3D 쪽에 props나 state를 새로 연결하지 않습니다.
- 클로버의 섹션별 위치(`cloverScene.js`의 `KEYFRAMES`)와 기준 섹션(`Scene.jsx`의 `ANCHOR_IDS`)은 순서가 서로 맞아야 합니다. 섹션을 추가하거나 순서를 바꾸면 둘 다 고칩니다.
- Lenis는 `body`의 `overflow: hidden`을 무시합니다. 스크롤을 막아야 할 때는 `useLenis(paused)`를 씁니다.

### 프로젝트 추가
1. 이미지를 `src/assets/`에 넣습니다. 목록용 `이름.jpg`, 클로버 안에 들어갈 1:1 `이름_sq.jpg`, 상세용 `이름_detail_01.jpg` 형식입니다.
2. `src/data/work.js`의 `PROJECTS` 배열에 항목을 추가합니다. 상세 이미지의 `ratio`는 가로/세로로 적습니다.

### 주석
- 주석은 한국어로 씁니다. 무엇을 하는지보다 **왜** 그렇게 했는지를 적습니다.

## Git

- 커밋 메시지는 `feat: [섹션] 내용` 형식으로 한국어로 씁니다.
  - 예: `feat: [프로젝트] 상세 모바일 레이아웃 수정`, `feat: [인트로] 속도 및 효과 수정`
  - 섹션 이름: 인트로, 헤더, 메인, 프로젝트, 컨텍트, 전체, 셋팅
- `main`에 push하면 GitHub Actions(`.github/workflows/deploy.yml`)가 바로 배포합니다. 사용자가 요청할 때만 커밋하고 push합니다.
- `dist/`는 빌드 결과물이라 커밋하지 않습니다.
