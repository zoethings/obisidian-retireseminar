# Claude Code 사용법

## 개요
Claude Code는 Anthropic에서 제공하는 CLI 기반 AI 코딩 어시스턴트입니다.

## 설치
```bash
npm install -g @anthropic-ai/claude-code
```

## 기본 명령어

### 실행
```bash
claude          # Claude Code 시작
claude "질문"   # 질문과 함께 시작
```

### 주요 슬래시 명령어
| 명령어 | 설명 |
|--------|------|
| `/help` | 도움말 보기 |
| `/clear` | 대화 내용 초기화 |
| `/compact` | 대화 요약하여 컨텍스트 절약 |
| `/init` | 프로젝트 초기화 (CLAUDE.md 생성) |

## 주요 기능

### 1. 파일 작업
- 파일 읽기/쓰기/수정
- 코드 분석 및 리팩토링
- 버그 수정

### 2. Git 연동
- 커밋 메시지 자동 생성
- PR 생성 지원
- 코드 리뷰

### 3. 터미널 명령 실행
- 빌드, 테스트 실행
- 패키지 설치
- 스크립트 실행

## 팁

### 효과적인 사용법
1. **구체적으로 요청하기**: "버그 수정해줘" 보다 "로그인 실패 시 에러 메시지가 안 나오는 버그 수정해줘"
2. **컨텍스트 제공하기**: 관련 파일이나 에러 메시지 공유
3. **단계별 진행**: 복잡한 작업은 나눠서 요청

### CLAUDE.md 활용
프로젝트 루트에 `CLAUDE.md` 파일을 만들어 프로젝트 규칙을 정의하면 Claude Code가 참고합니다.

```markdown
# CLAUDE.md 예시
- 코드 스타일: TypeScript 사용
- 테스트: Jest 사용
- 커밋 메시지: 한글로 작성
```

## 관련 링크
- [공식 문서](https://docs.anthropic.com/claude-code)
- [GitHub](https://github.com/anthropics/claude-code)

## 관련 노트
- [[AI 도구모음]]
