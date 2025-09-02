# Git 브랜치 및 PR 컨벤션

## 1. 브랜치 명명 규칙

브랜치는 **기능, 버그, 개선** 단위로 나누어 관리하며, 브랜치 이름에 관련 **Issue 번호**를 포함합니다.

### 1-1. 브랜치 접두사

| 종류     | 접두사      | 예시                         |
| ------ | -------- | -------------------------- |
| 기능 개발  | feat     | `feat/#1`    |
| 버그 수정  | fix      | `fix/#42` |
| 문서 수정  | docs     | `docs/#7`    |
| 스타일 수정 | style    | `style/#5`        |
| 리팩토링   | refactor | `refactor/#10` |
| 테스트    | test     | `test/#15`   |
| CI/CD  | ci       | `ci/#20`   |
| 기타 | chore       | `chore/#21`   |

> [!TIP]
> 브랜치 이름에는 #21과 같은 숫자는 issue number 를 기준으로 합니다.

### 1-2. 브랜치 파는 방법 예시

```bash
# develop 브랜치 기준으로 기능 브랜치 생성
git checkout develop
git pull origin develop
git checkout -b feat/#1
```

> [!WARNING]
> 직접 `main` 브랜치에서 브랜치를 만들지 마세요. 항상 `develop` 또는 팀 기준 브랜치를 기준으로 생성해야 합니다.
> 브랜치를 새로 만들기 전, pull을 통해 반드시 브랜치를 최신 버전으로 만들고 진행해주세요
---

## 2. 커밋 컨벤션 (Angular 스타일)

커밋 메시지는 **한글/영문 혼용 가능**, Google 코드 스타일 기준으로 작성합니다.

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### 2-1. 타입

| 타입       | 설명                      |
| -------- | ----------------------- |
| feat     | 새로운 기능 추가               |
| fix      | 버그 수정                   |
| docs     | 문서 수정                   |
| style    | 코드 포맷, 세미콜론 누락 등 스타일 수정 |
| refactor | 코드 리팩토링                 |
| test     | 테스트 코드 추가/수정            |
| perf     | 성능 개선                   |
| ci       | CI/CD 관련                |

### 2-2. 커밋 예시

```
feat(login): 로그인 API 추가

- POST /login
- JWT 발급 로직 구현
- Google code style 기반 리팩토링 적용
```

> [!TIP]
> 커밋 메시지는 현재 시제로 작성하고, Subject는 50자 이내로 간결하게 작성하세요.

> Subject가 없다면 생략해도 되요

> [!WARNING]
> Subject 끝에 마침표(.)를 붙이지 마세요.

---

## 3. PR 작성 컨벤션

PR 제목과 내용은 다음과 같이 구성합니다.

### 3-1. PR 제목

* `feat/#1 - 내용` 의 형태로 구성, 앞에 prefix 는 branch name을 기준으로 합니다.

### 3-2. PR 내용
```markdown
## Ref Issue
- resolve #1 

## Content
- .env 를 통해서 실제 데이터베이스와 연결 가능
```

> [!TIP]
> PR을 작성할 때 `Ref Issue`는 필수 기입, `Etc`는 선택 사항으로 팀 공유나 리뷰에 필요한 추가 정보를 작성하세요.
> **Warning:** PR에 관련 없는 파일 변경은 포함하지 마세요. 커밋 단위로 분리하세요.

> [!WARNING]
> **Pull Request와 프로젝트(Project) 연결 시 반드시 주의하세요.**
> 이는 업무 효율도를 위해서 사용하는 것이지 때문에 협조 부탁드립니다

---

## 4. 추가 가이드

* 커밋과 PR 모두 **Issue 번호를 명시**하여 추적 가능하도록 합니다.
* 브랜치, 커밋, PR 컨벤션을 **일관되게 유지**하면 코드 리뷰와 협업 효율이 크게 향상됩니다.

> **Note:** 팀 내에서 예외적인 브랜치/커밋 규칙이 필요한 경우 반드시 Wiki에 기록하고 공유하세요.
