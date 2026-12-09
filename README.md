# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

### 1. 준비물

| 도구    | 버전      | 확인 명령        |
| ------- | --------- | ---------------- |
| Git     | 아무 버전 | `git --version`  |
| Node.js | 20.9 이상 | `node --version` |
| bun     | 1.3 이상  | `bun --version`  |

Next.js 16은 Node.js 20.9 이상이 필요합니다. bun이 없다면 먼저 설치합니다.

```bash
curl -fsSL https://bun.sh/install | bash
```

macOS에서 Homebrew를 쓴다면 `brew install oven-sh/bun/bun` 으로 설치해도 됩니다. 설치한 뒤 터미널을 새로 열고 `bun --version` 으로 확인하세요.

### 2. 저장소 받기

```bash
git clone https://github.com/JoonhoJeong/todo-tutorial.git
```

```bash
cd todo-tutorial
```

### 3. 의존성 설치

```bash
bun install
```

`bun.lock` 에 적힌 버전 그대로 설치됩니다. 따로 만들어야 할 `.env` 파일은 없습니다.

### 4. 개발 서버 실행

```bash
bun dev
```

터미널에 `Ready` 가 보이면 브라우저에서 [http://localhost:3000](http://localhost:3000) 을 엽니다. "오늘의 할 일" 화면이 보이면 성공입니다. 서버는 `Ctrl + C` 로 멈춥니다.

폰트(Nunito Sans)를 Google Fonts에서 받아 오므로 `bun dev` 와 `bun run build` 는 인터넷에 연결된 상태에서 실행하세요.

3000번 포트를 이미 쓰고 있으면 Next.js가 다른 포트(예: 3001)를 골라 터미널에 알려 줍니다. 그 주소로 열면 됩니다.

### 5. 제대로 설치됐는지 확인 (선택)

```bash
bun run test
```

모든 테스트가 통과하면 준비가 끝난 것입니다. `bun test` 가 아니라 `bun run test` 로 실행해야 프로젝트의 Vitest 설정이 적용됩니다.

## 자주 쓰는 스크립트

```bash
bun run test       # Vitest 테스트 한 번 실행
bun run test:watch # 파일이 바뀔 때마다 테스트 다시 실행
bun run lint       # ESLint 검사
bun run typecheck  # 타입 검사 (tsc --noEmit)
bun run format     # Prettier로 코드 정리
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (build 먼저 실행)
```

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요.

```shell
git checkout lesson/claude-md
```

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
