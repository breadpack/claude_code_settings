---
name: create-skill
description: Claude Code skill(슬래시 커맨드) 생성을 도와줍니다. 새로운 skill 작성, skill 템플릿 생성 요청 시 사용하세요.
argument-hint: [skill-name]
disable-model-invocation: true
allowed-tools: Read, Write, Glob, Grep, Bash(mkdir *)
---

# Skill 생성 도우미

새로운 Claude Code skill을 생성합니다. 아래 워크플로우에 따라 사용자에게 질문하고, 답변을 기반으로 SKILL.md를 생성하세요.

## 1단계: 정보 수집

AskUserQuestion 도구를 사용하여 아래 질문들을 순서대로 진행하세요. 한 번에 최대 4개씩 질문할 수 있습니다.

### 질문 그룹 1

**Q1. Skill 이름**
- `$ARGUMENTS`가 전달되었으면 해당 값을 기본값으로 제안
- 검증: kebab-case, 소문자, `[a-z0-9-]`만 허용, 2~4단어 권장
- 예시: `fix-issue`, `review-pr`, `create-component`

**Q2. Skill 목적/설명**
- 이 skill이 무엇을 하는지 한 문장으로 설명
- frontmatter `description` 필드에 사용됨

**Q3. Skill 유형**
- **참조형(reference)**: 문서, 가이드라인, 코딩 규칙 등 정보 제공
- **작업형(task)**: 파일 생성, 코드 수정, 빌드 실행 등 작업 수행
- **시각화(visual)**: Mermaid 다이어그램, 표 등 시각적 출력 생성

**Q4. 호출 방식**
- **사용자 전용**: 사용자만 `/skill-name`으로 호출 (`disable-model-invocation: true`)
- **Claude 전용**: Claude만 자동 호출 (`user-invocable: false`)
- **양쪽 모두**: 사용자와 Claude 모두 호출 가능 (기본값)

### 질문 그룹 2

**Q5. 배치 위치**
- **개인용**: `~/.claude/skills/<name>/` - 모든 프로젝트에서 사용
- **프로젝트용**: `.claude/skills/<name>/` - 현재 프로젝트에서만 사용

**Q6. 필요한 도구 (allowed-tools)**
- 쉼표로 구분하여 입력
- 사용 가능한 도구 목록 안내:
  - 파일: `Read`, `Write`, `Edit`, `Glob`, `Grep`
  - 실행: `Bash(command *)` 형태로 명시 (예: `Bash(python *)`, `Bash(git *)`)
  - 네트워크: `WebSearch`, `WebFetch`
  - 기타: `Task`, `Skill`, `NotebookEdit`
- **주의**: `Bash` 단독 사용 금지. 반드시 `Bash(command *)` 형태로 제한

**Q7. 서브에이전트 실행 여부**
- **아니오**: 현재 대화 컨텍스트에서 실행 (기본값)
- **예**: 격리된 서브에이전트에서 실행 (`context: fork`)
  - 에이전트 타입 선택: `Explore`, `Plan`, `general-purpose`

## 2단계: 검증

정보 수집 후 다음을 검증하세요:

### 이름 충돌 확인
```
Glob으로 다음 경로들을 검색:
- ~/.claude/skills/<name>/SKILL.md
- .claude/skills/<name>/SKILL.md
- .claude/commands/<name>.md
```

충돌 발견 시 사용자에게 알리고 다른 이름을 제안하세요.

### Frontmatter 검증 규칙
- `name`: 소문자, 숫자, 하이픈만 허용. 64자 이하
- `description`: 필수 권장. 15,000자 전체 예산 고려하여 간결하게
- `allowed-tools`: `Bash` 단독 사용 불가, `Bash(command *)` 형태 필수
- `disable-model-invocation`과 `user-invocable: false`는 동시 사용 불가

## 3단계: SKILL.md 생성

수집한 정보를 바탕으로 SKILL.md 파일을 생성하세요.

### Frontmatter 템플릿

```yaml
---
name: {skill-name}
description: {description}
argument-hint: {hint}              # 인자가 필요한 경우만
disable-model-invocation: true     # 사용자 전용인 경우만
user-invocable: false              # Claude 전용인 경우만
allowed-tools: {tools}             # 필요한 도구 목록
context: fork                      # 서브에이전트 실행 시만
agent: {agent-type}                # context: fork일 때만
---
```

### 본문 작성 가이드

skill 유형에 따라 적절한 본문 구조를 사용하세요:

#### 참조형(Reference) 패턴
```markdown
# {Skill 제목}

## 개요
{skill의 목적과 사용 시나리오}

## 가이드라인
{규칙, 패턴, 모범 사례 등}

## 예시
{구체적인 코드/설정 예시}
```

#### 작업형(Task) 패턴
```markdown
# {Skill 제목}

## 목표
{이 skill이 수행하는 작업}

## 입력
- `$ARGUMENTS`: {인자 설명}

## 워크플로우
1. {단계 1}
2. {단계 2}
3. ...

## 출력
{생성되는 결과물 설명}
```

#### 시각화(Visual) 패턴
```markdown
# {Skill 제목}

## 목적
{시각화 대상과 목적}

## 데이터 수집
{필요한 데이터를 어떻게 수집하는지}

## 출력 형식
{Mermaid, 표, 트리 등 출력 형식 지정}
```

### 변수 치환 레퍼런스

skill 본문에서 사용 가능한 변수:

| 변수 | 설명 | 예시 |
|------|------|------|
| `$ARGUMENTS` | 전달된 전체 인자 | `/fix 123` -> `123` |
| `$ARGUMENTS[N]` | N번째 인자 (0-based) | `$ARGUMENTS[0]` = 첫 번째 |
| `$N` | `$ARGUMENTS[N]`의 축약형 | `$0` = 첫 번째 인자 |

### 동적 컨텍스트 주입

실행 시점에 명령어 결과를 주입하려면 `` !`command` `` 구문을 사용:

```markdown
현재 브랜치: !`git branch --show-current`
변경된 파일: !`git diff --name-only`
```

## 4단계: 파일 생성 및 안내

### 디렉토리 생성
```
mkdir -p {배치경로}/skills/{skill-name}
```

### 파일 작성
Write 도구로 `{배치경로}/skills/{skill-name}/SKILL.md` 생성

### 지원 파일 (필요 시)
skill이 복잡하거나 참조 문서가 필요한 경우, 같은 디렉토리에 지원 파일을 생성:
```
{skill-name}/
├── SKILL.md          # 메인 skill 파일
├── reference.md      # 상세 참조 문서
├── examples.md       # 사용 예시
└── templates/        # 템플릿 파일
```

### 완료 메시지

생성 완료 후 다음을 안내:

1. **생성된 파일 경로** 표시
2. **테스트 방법**: `/{skill-name}` 으로 호출하여 동작 확인
3. **수정 방법**: 생성된 SKILL.md 파일을 직접 편집
4. **주의사항**: skill 설명이 너무 길면 다른 skill의 컨텍스트 예산을 차지할 수 있음
