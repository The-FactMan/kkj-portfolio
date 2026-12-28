# KKJ Portfolio

개발자 **김기정**의 개인 포트폴리오 웹사이트입니다.
React + TypeScript + Tailwind CSS 로 제작되었으며, GitHub Pages 에 배포되어 있습니다.

**라이브 데모**: [https://the-factman.github.io/kkj-portfolio](https://the-factman.github.io/kkj-portfolio)

---

## 목차

- [사용 기술](#사용-기술)
- [프로젝트 구조](#프로젝트-구조)
- [로컬 실행 방법](#로컬-실행-방법)
- [빌드 및 배포](#빌드-및-배포)
- [컴포넌트 설명](#컴포넌트-설명)
- [데이터 수정 방법](#데이터-수정-방법)

---

## 사용 기술

| 분류 | 기술 |
|------|------|
| UI 프레임워크 | React 19 |
| 언어 | TypeScript |
| 빌드 도구 | Vite |
| 스타일링 | Tailwind CSS 4 |
| 애니메이션 | Framer Motion |
| 아이콘 | lucide-react, react-icons |
| 배포 | GitHub Pages |

---

## 프로젝트 구조

```
kkj-portfolio/
│
├── public/                     # 정적 파일 (이미지, 영상 등)
│   ├── 이력서사진.jpg           # 프로필 사진
│   ├── *.png                   # 스킬 아이콘, 프로젝트 썸네일
│   ├── github.svg              # GitHub 아이콘
│   ├── Haksavideo.mp4          # 학사관리 프로그램 시연 영상
│   ├── hyundai/                # 현대자동차 데모 HTML 페이지 (학습용, 비공식)
│   ├── company/                # 글로벌IT 데모 HTML 페이지 (학습용, 비공식)
│   └── swf/                    # SWF 홍보페이지 HTML (학습용, 비공식)
│
├── src/
│   ├── components/             # 화면을 구성하는 컴포넌트들
│   │   ├── Header.tsx          # 상단 내비게이션 바
│   │   ├── AboutMe.tsx         # 자기소개 섹션
│   │   ├── Skill.tsx           # 기술 스택 섹션
│   │   ├── ProjectFrame.tsx    # 프로젝트 탭 컨테이너
│   │   ├── ToyProject.tsx      # 개인 프로젝트 목록
│   │   ├── TeamProject.tsx     # 팀 프로젝트 목록
│   │   ├── Career.tsx          # 경력/학력 타임라인
│   │   └── Footer.tsx          # 하단 푸터 (이메일, GitHub 링크)
│   │
│   ├── constants/              # 화면에 표시할 실제 데이터
│   │   ├── projects.ts         # 프로젝트 목록 데이터
│   │   └── career.ts           # 경력/학력 데이터
│   │
│   ├── App.tsx                 # 최상위 컴포넌트 (레이아웃 조립)
│   ├── main.tsx                # React 앱 진입점
│   └── index.css               # 전역 스타일 (Tailwind 포함)
│
├── index.html                  # HTML 진입점
├── vite.config.ts              # Vite 설정 (base 경로 등)
├── tsconfig.json               # TypeScript 설정
└── package.json                # 패키지 및 스크립트 목록
```

> **public/ vs src/ 차이**
> - `public/` 에 넣은 파일은 그대로 배포됩니다. 이미지, 영상처럼 코드에서 가공하지 않는 파일을 여기에 둡니다.
> - `src/` 에 넣은 파일은 Vite가 번들링하여 최적화합니다. 컴포넌트, 스타일, 데이터 등 코드 파일을 여기에 둡니다.

---

## 로컬 실행 방법

> Node.js 20.19 이상이 설치되어 있어야 합니다.
> Node.js 설치 확인: 터미널에서 `node -v` 입력

### 1. 저장소 클론

```bash
git clone https://github.com/The-FactMan/kkj-portfolio.git
cd kkj-portfolio
```

### 2. 의존성 설치

```bash
npm install
```

> `node_modules/` 폴더가 생성되며, 프로젝트에 필요한 라이브러리가 모두 설치됩니다.

### 3. 개발 서버 실행

```bash
npm run dev
```

터미널에 표시된 주소(보통 `http://localhost:5173`)를 브라우저에서 열면 됩니다.
파일을 수정하면 브라우저가 **자동으로 새로고침**됩니다 (Hot Module Replacement).

### 기타 명령어

| 명령어 | 설명 |
|--------|------|
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 배포용 파일 생성 (`dist/` 폴더) |
| `npm run preview` | 빌드된 결과물 로컬 미리보기 |
| `npm run lint` | 코드 품질 검사 (ESLint) |

---

## 빌드 및 배포

이 프로젝트는 **GitHub Pages** 에 배포됩니다.
`vite.config.ts` 의 `base` 옵션이 `/kkj-portfolio/` 로 설정되어, 해당 서브 경로에서 정상 동작합니다.

```ts
// vite.config.ts
export default defineConfig({
  base: "/kkj-portfolio/", // GitHub Pages 배포 경로
  ...
})
```

### 배포 절차

`main` 브랜치에 push하면 GitHub Actions([deploy.yml](.github/workflows/deploy.yml))가 자동으로 빌드해 배포합니다. 따로 실행할 명령은 없습니다.
배포 결과는 저장소의 **Actions** 탭에서 확인합니다.

---

## 컴포넌트 설명

### Header (`src/components/Header.tsx`)
- 페이지 상단에 **고정(sticky)**되는 내비게이션 바입니다.
- 스크롤하면 반투명 유리 효과(glassmorphism)가 적용됩니다.
- 모바일에서는 **햄버거 메뉴 버튼**으로 전환되며, Framer Motion 애니메이션이 적용됩니다.
- 메뉴 클릭 시 헤더 높이를 고려하여 해당 섹션으로 **부드럽게 스크롤** 이동합니다.

### AboutMe (`src/components/AboutMe.tsx`)
- 페이지 진입 시 **3초간 인트로 문구**가 표시된 후, 프로필 카드로 전환됩니다.
- Framer Motion의 `AnimatePresence`를 활용한 페이드+블러 전환 효과를 사용합니다.
- 프로필 사진은 `public/이력서사진.jpg` 파일을 사용합니다.
  - 이미지 로드 실패 시 회색 배경이 대신 표시됩니다.

### Skill (`src/components/Skill.tsx`)
- Backend / Frontend / Database / Dev Tools **4개 카테고리**로 구성됩니다.
- 각 기술 카드는 호버 시 **위로 떠오르는 애니메이션**이 적용됩니다.
- 아이콘 이미지는 모두 `public/` 폴더의 PNG/SVG 파일을 사용합니다.
- 기술 추가/삭제는 파일 상단의 `SKILL_DATA` 배열을 수정하면 됩니다.

### ProjectFrame (`src/components/ProjectFrame.tsx`)
- **Toy Projects** 와 **Team Projects** 두 탭으로 구성된 컨테이너입니다.
- 탭 클릭 시 Framer Motion `layoutId` 애니메이션으로 밑줄이 이동하며, 내용이 페이드 전환됩니다.

### ToyProject (`src/components/ToyProject.tsx`)
- `src/constants/projects.ts` 의 `TOY_PROJECTS` 배열 데이터를 가져와 그리드로 렌더링합니다.
- `GIT_URL`, `PAGE_URL`, `VIDEO_URL` 이 있는 경우에만 해당 아이콘 링크가 표시됩니다.

### TeamProject (`src/components/TeamProject.tsx`)
- `src/constants/projects.ts` 의 `TEAM_PROJECTS` 배열 데이터를 가져와 세로 목록으로 렌더링합니다.
- 썸네일 이미지(`imgSrc`)와 기술 스택 태그, 링크 아이콘이 함께 표시됩니다.

### Career (`src/components/Career.tsx`)
- **타임라인 형태**의 경력/학력/스터디 이력을 표시합니다.
- `src/constants/career.ts` 의 `CAREER_DATA` 배열에서 데이터를 가져옵니다.
- 각 항목은 스크롤 시 `whileInView` 애니메이션으로 아래에서 올라오며 나타납니다.
- `TYPE` 필드에 따라 `WORK` / `EDUCATION` / `STUDY` 뱃지가 표시됩니다.

### Footer (`src/components/Footer.tsx`)
- GitHub 프로필 링크와 **이메일 복사 버튼**이 있습니다.
- 이메일 클릭 시 클립보드에 복사되고, 하단에 **토스트 알림**이 2초간 표시됩니다.
- 우측 상단의 화살표(↑) 버튼으로 페이지 최상단으로 이동합니다.

---

## 데이터 수정 방법

포트폴리오의 내용(프로젝트, 경력 등)을 변경하려면 코드 로직이 아닌 **데이터 파일**만 수정하면 됩니다.

### 프로젝트 추가/수정 — `src/constants/projects.ts`

```ts
export const TOY_PROJECTS: ProjectData[] = [
  {
    TITLE: "새 프로젝트",            // 프로젝트 이름 (필수)
    SUBTITLE: "한 줄 설명",          // 부제목 (필수)
    DATE: "2025.06",                // 날짜 (필수)
    DESCRIPTION: "프로젝트 설명",    // 상세 설명 (필수)
    DETAILS: [                      // 주요 구현 내용 목록 (필수)
      "기능 1 설명",
      "기능 2 설명",
    ],
    TECH: ["React", "Node.js"],     // 사용 기술 태그 (필수)
    GIT_URL: "https://github.com/...",    // GitHub 링크 (없으면 항목 자체 제거)
    PAGE_URL: "https://...",              // 배포 링크 (없으면 항목 자체 제거)
    VIDEO_URL: "https://youtube.com/...", // 영상 링크 (없으면 항목 자체 제거)
  },
  // ... 기존 항목들
];
```

> 팀 프로젝트는 `TEAM_PROJECTS` 배열을 수정합니다. `TEAMSIZE` 필드가 추가로 있습니다.

### 경력/학력 추가/수정 — `src/constants/career.ts`

```ts
export const CAREER_DATA: CareerItem[] = [
  {
    PERIOD: "2025.01 - 현재",        // 기간 (필수)
    COMPANY: "회사명 또는 기관명",    // 이름 (필수)
    ROLE: "직무 또는 과정명",         // 역할 (필수)
    DESCRIPTION: "주요 업무 설명",   // 한 단락 설명 (필수)
    ACHIEVEMENTS: [                  // 주요 성과 목록 (필수)
      "성과 또는 업무 1",
      "성과 또는 업무 2",
    ],
    TECH: ["Java", "Spring"],        // 사용 기술 태그 (선택 — 없으면 항목 제거)
    TYPE: "WORK",                    // 분류: "WORK" | "EDUCATION" | "STUDY"
  },
  // ... 기존 항목들
];
```

### 스킬 아이콘 추가 — `src/components/Skill.tsx`

1. 아이콘 이미지 파일(PNG 권장, 약 64×64px)을 `public/` 폴더에 추가합니다.
2. `Skill.tsx` 파일 상단의 `SKILL_DATA` 배열에 항목을 추가합니다.

```ts
// 예시: Docker 추가
{ name: "Docker", icon: "docker.png" },
```

---

## 라이선스

개인 포트폴리오 프로젝트입니다. 코드 구조나 레이아웃은 참고 목적으로 활용 가능하나,
콘텐츠(프로필 정보, 프로젝트 내용 등)는 본인의 것으로 교체하여 사용하시기 바랍니다.
