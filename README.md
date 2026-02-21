# source-check

Claude Code 스킬: AI 응답에 포함된 URL 출처의 유효성과 관련성을 검증합니다.

## 문제

ChatGPT, Gemini 등 AI 모델이 생성한 응답에는 URL 출처가 포함되지만, 해당 URL이 실제로 접근 가능한지(L1), 주장을 뒷받침하는지(L2) 확인이 필요합니다.

## 해결

[Firecrawl](https://firecrawl.dev) API로 URL 콘텐츠를 수집하고, Claude가 직접 주장과 대조하여 판정합니다.

```
AI 응답 (텍스트 + URL) → Firecrawl 배치 스크래핑 → Claude L2 판정 → 결과 리포트
```

## 검증 레벨

| 레벨 | 검증 내용 | 판정 |
|------|----------|------|
| **L1** (접근성) | URL에 접근할 수 있는가? | `OK` / `restricted` / `FAIL` |
| **L2** (관련성) | 페이지 내용이 주장을 뒷받침하는가? | `relevant` / `partial` / `irrelevant` |

## 설치

### 1. 스킬 파일 복사

```bash
# Claude Code 스킬 디렉토리에 복사
mkdir -p ~/.claude/skills/source-check/references
cp SKILL.md ~/.claude/skills/source-check/
cp references/verification-prompts.md ~/.claude/skills/source-check/references/
```

### 2. Firecrawl API 키 설정

[firecrawl.dev](https://firecrawl.dev)에서 API 키를 발급받고 `.env` 파일을 생성합니다:

```bash
cp .env.example ~/.claude/skills/source-check/.env
# 파일을 열어 API 키를 입력
```

```
FIRECRAWL_API_KEY=fc-your-actual-api-key
```

> Firecrawl 무료 티어: 500 크레딧/월

### 3. 사용

Claude Code에서:

```
/source-check <AI 응답 텍스트 또는 URL 목록 붙여넣기>
```

## 동작 방식

```
Step 1: 입력에서 URL + claim(주장) 추출
Step 2: Firecrawl 배치 API로 전체 URL 한번에 스크래핑
Step 3: 콘텐츠 부족 URL(페이월 등)은 curl 폴백
Step 4: Claude가 수집된 콘텐츠 기반으로 L2 직접 판정
Step 5: 요약 테이블 + 상세 결과 출력
```

### 입력 모드

| 모드 | 입력 | 출력 |
|------|------|------|
| **Mode A** | URL만 | L1 접근성 + 페이지 요약 |
| **Mode B** | 텍스트 + URL | L1 접근성 + L2 관련성 판정 |

## 출력 예시

```
## Source Check 결과

총 URL: 10개 | 유효: 7 | 부분일치: 3 | 무효: 0

| # | URL              | L1 | L2       | 검증방법   | 설명                    |
|---|------------------|----|---------|-----------|-----------------------|
| 1 | example.com/news | OK | relevant | Firecrawl | 주장을 직접 뒷받침         |
| 2 | paywall.com/art  | OK | partial  | curl 폴백  | 페이월, 본문 일부만 확인    |
| 3 | broken.link/404  | FAIL | -     | Firecrawl | URL 접근 불가            |
```

## 파일 구조

```
source-check/
├── SKILL.md                          # 메인 스킬 정의
├── references/
│   └── verification-prompts.md       # API 엔드포인트, 판정 기준, 폴백 전략
├── .env.example                      # API 키 템플릿
├── .gitignore                        # .env 제외
└── README.md
```

## 라이선스

MIT
