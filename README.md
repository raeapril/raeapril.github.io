# raeapril Portfolio

3D 유리 클로버가 스크롤을 따라 움직이는 인터랙티브 포트폴리오 사이트입니다.

🔗 **https://raeapril.github.io**

<br>

## 기술 스택

| 구분 | 사용 기술 |
|------|-----------|
| 프레임워크 | React 19, Vite 7 |
| 3D | Three.js |
| 스크롤 | Lenis (스무스 스크롤) |
| 스타일 | Tailwind CSS, PostCSS |
| 배포 | GitHub Actions → GitHub Pages |

<br>

## 주요 기능

- **인트로 로더**: 카운트가 끝나면 3D 클로버가 나타나고 본문이 페이드인됩니다.
- **스크롤 연동 3D 배경**: 섹션(Hero → Work → About → Contact)마다 클로버의 위치와 크기가 바뀝니다.
- **프로젝트 호버 미리보기**: 데스크톱에서 프로젝트에 마우스를 올리면 썸네일이 유리 클로버 안에 비칩니다.
- **프로젝트 상세 페이지**: `project.html`을 별도 엔트리로 빌드하는 멀티 페이지 구성입니다.
- **반응형**: 900px 미만에서는 모바일 레이아웃으로 전환됩니다.
- **접근성**: OS의 '동작 줄이기(prefers-reduced-motion)' 설정을 켜면 인트로와 스무스 스크롤을 생략합니다.

<br>

## 폴더 구조

```
src/
├── components/   # 섹션 단위 컴포넌트 (Intro, Hero, Work, About, Skills, Contact)
├── pages/        # 프로젝트 상세 페이지
├── three/        # Three.js 씬 (클로버 모델, 유리 재질, 따라다니는 클로버)
├── hooks/        # useLenis, useNarrow, useFrame
├── lib/          # 수학 유틸, 모션 설정
├── data/         # 프로젝트·소개 텍스트 데이터
├── assets/       # 썸네일, 상세 이미지
└── styles/       # 전역 CSS
```

<br>

## 실행 방법

```bash
npm install     # 패키지 설치
npm run dev     # 개발 서버 실행
npm run build   # dist/ 폴더로 빌드
npm run preview # 빌드 결과 미리보기
```

`main` 브랜치에 push하면 GitHub Actions가 자동으로 빌드하고 GitHub Pages에 배포합니다.

<br>

## 구현하며 고민한 점

### 1. 새로고침하면 3D 배경이 엉뚱한 위치에서 시작되는 문제
브라우저는 새로고침할 때 이전 스크롤 위치를 복원합니다. 3D 배경은 스크롤 값으로 그려지기 때문에, 복원된 위치의 프레임이 순간적으로 보였습니다.
→ React가 마운트되기 전에 `history.scrollRestoration = 'manual'`로 설정하고 항상 맨 위에서 시작하게 했습니다.

### 2. 인트로 중에도 스크롤이 되는 문제
인트로 동안 `body`에 `overflow: hidden`을 줘도, Lenis는 이 잠금을 무시하고 스크롤합니다.
→ `useLenis` 훅에 `paused` 옵션을 만들어 인트로 동안에는 `lenis.stop()`으로 직접 멈췄습니다.

### 3. 상세 페이지에서 목록으로 돌아올 때 위치 복귀
상세 페이지의 "← Work" 링크로 돌아오면 `#work` 섹션으로 이동해야 합니다. 하지만 인트로가 끝나기 전에는 스크롤이 멈춰 있습니다.
→ 스크롤 멈춤이 처음 풀리는 순간에 주소의 해시를 읽어 해당 섹션으로 이동하게 했습니다.

### 4. WebGL 로딩 전 빈 화면
3D 씬이 그려지기 전까지 헤드라인이 비어 보였습니다.
→ HTML로 된 대체 헤드라인을 먼저 보여주고, WebGL 첫 프레임이 그려지면 페이드아웃시켰습니다.
