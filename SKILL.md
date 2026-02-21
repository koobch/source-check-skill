---
name: source-check
description: AI 응답의 URL 출처를 검증한다. URL만 또는 AI 응답 전체 텍스트를 입력하면 L1(접근성) + L2(관련성)를 판정한다. "/source-check" 요청에 사용.
---

# Source Check

AI가 생성한 응답에 포함된 URL 출처의 유효성과 관련성을 검증하는 스킬.
Firecrawl API를 사용하여 URL 콘텐츠를 수집하고, Claude가 직접 L2(관련성)를 판정한다.

---

## 사전 요구사항

**Firecrawl API 키**가 필요하다. 아래 파일에서 읽어온다:

```
~/.claude/skills/source-check/.env
```

파일 형식:
```
FIRECRAWL_API_KEY=fc-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

키가 없으면 사용자에게 안내:
> Firecrawl API 키가 필요합니다. https://firecrawl.dev 에서 발급 후, `/source-check` 명령에 키를 함께 전달하거나, `~/.claude/skills/source-check/.env` 파일에 저장해주세요.

---

## 입력 처리

사용자 입력을 분석하여 아래 두 가지 모드 중 하나로 동작한다.

### Mode A: URL 직접 입력
- 입력이 URL 1개 이상으로만 구성된 경우
- 각 URL에 대해 L1(접근성) + 페이지 요약 제공
- claim(주장)이 없으므로 L2는 `N/A`로 표시

### Mode B: 텍스트 + URL 입력
- AI 응답 전체 텍스트가 입력된 경우
- 텍스트에서 claim-URL 쌍을 추출
- 각 URL에 대해 L1 + L2 통합 검증 수행

---

## 검증 워크플로우

### Step 1: 입력 분석

입력 텍스트를 파싱하여:
1. URL 패턴(`https?://...`)을 모두 추출 (중복 제거, utm 파라미터 제거)
2. URL이 0개면 → "URL이 발견되지 않았습니다. 검증할 URL이 포함된 텍스트를 붙여넣어 주세요." 출력 후 종료
3. URL이 30개 초과면 → AskUserQuestion으로 진행 여부 확인
4. 각 URL 주변 문맥에서 해당 URL이 뒷받침하는 claim(주장)을 추출

### Step 2: Firecrawl 배치 스크래핑 (L1 + 콘텐츠 수집)

**핵심 원칙: Firecrawl API 배치 호출 1회로 모든 URL의 L1 상태와 마크다운 콘텐츠를 한번에 확보한다.**

아래 Python 스크립트를 Bash로 실행한다:

```bash
python3 << 'PYEOF'
import subprocess, json, sys, time

API_KEY = "FIRECRAWL_API_KEY_HERE"  # .env 파일에서 읽은 키로 치환
urls = ["URL1", "URL2", ...]  # 추출된 URL 목록으로 치환

# 1) 배치 스크래핑 요청
result = subprocess.run(
    ["curl", "-s", "-X", "POST", "https://api.firecrawl.dev/v1/batch/scrape",
     "-H", "Content-Type: application/json",
     "-H", f"Authorization: Bearer {API_KEY}",
     "-d", json.dumps({"urls": urls, "formats": ["markdown"], "onlyMainContent": True}),
     "--max-time", "30"],
    capture_output=True, text=True
)
batch = json.loads(result.stdout)
batch_id = batch.get("id", "")
print(f"BATCH_ID: {batch_id}")

# 2) 결과 폴링 (최대 60초)
for attempt in range(12):
    time.sleep(5)
    poll = subprocess.run(
        ["curl", "-s", "-X", "GET", f"https://api.firecrawl.dev/v1/batch/scrape/{batch_id}",
         "-H", f"Authorization: Bearer {API_KEY}",
         "--max-time", "15"],
        capture_output=True, text=True
    )
    data = json.loads(poll.stdout)
    status = data.get("status", "")
    completed = data.get("completed", 0)
    total = data.get("total", 0)
    if status == "completed" or completed == total:
        break

# 3) 결과 출력
results = data.get("data", [])
for item in results:
    meta = item.get("metadata", {}) or {}
    src = meta.get("sourceURL", "")
    title = meta.get("title", "N/A")
    status_code = meta.get("statusCode", 0)
    md = item.get("markdown", "") or ""
    print(f"=== URL: {src} ===")
    print(f"HTTP_STATUS: {status_code}")
    print(f"TITLE: {title}")
    print(f"CONTENT_LENGTH: {len(md)}")
    print(md[:3000])
    print(f"=== END ===\n")
PYEOF
```

**Bash 실행 시 timeout은 120초 이상으로 설정한다** (배치 처리 대기 시간 포함).

**L1 판정 로직:**

| Firecrawl 결과 | L1 판정 | 비고 |
|---------------|---------|------|
| statusCode 200 + 콘텐츠 있음 | `OK` | 정상 |
| statusCode 200 + 콘텐츠 < 500자 | `OK` | 페이월 가능성. Step 3 curl 폴백 대상 |
| statusCode 403 + 콘텐츠 없음 | `restricted` | 인증 필요 / 봇 차단 |
| statusCode 404 + 콘텐츠 있음 | `OK (soft-404)` | 서버 설정 오류, 콘텐츠는 정상 |
| statusCode 404 + 콘텐츠 없음 | `FAIL` | 실제 페이지 없음 |
| 타임아웃 / 에러 | - | Step 3 curl 폴백 대상 |

### Step 3: curl 폴백 (Firecrawl 콘텐츠 부족 시)

Firecrawl에서 콘텐츠가 **500자 미만**인 URL(페이월, JS 렌더링 실패 등)에 대해 curl로 보완한다:

```bash
curl -sL --max-time 15 \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
  -w "\nHTTP_STATUS:%{http_code}" \
  "$url" | python3 -c "
import sys, re
html = sys.stdin.read()
html = re.sub(r'<(script|style|noscript)[^>]*>.*?</\1>', '', html, flags=re.DOTALL)
text = re.sub(r'<[^>]+>', ' ', html)
text = re.sub(r'\s+', ' ', text).strip()
print(text[:3000])
"
```

이 단계에서도 콘텐츠를 확보하지 못하면, **Firecrawl 메타데이터(제목)**만으로 L2를 판정한다.

### Step 4: Claude 직접 L2 판정

수집된 콘텐츠(마크다운 또는 텍스트)를 읽고, **Claude가 직접** L2를 판정한다.

**L2 판정 기준:**
- **relevant**: 페이지 내용이 주장을 직접적으로 뒷받침하는 증거를 포함
- **partial**: 주제가 관련되어 있으나, 주장을 완전히 뒷받침하는 직접 증거는 부족
- **irrelevant**: 페이지 내용과 주장 사이에 의미 있는 연관성 없음

**콘텐츠별 판정 방법:**

| 콘텐츠 출처 | 판정 방법 | 상세 결과 표기 |
|------------|----------|--------------|
| Firecrawl 마크다운 (500자+) | 본문 내용 기반 직접 판정 | `검증 방법: Firecrawl` |
| curl 폴백 텍스트 (500자+) | 본문 내용 기반 직접 판정 | `검증 방법: curl 폴백` |
| 제목 메타데이터만 (본문 없음) | 제목 기반 제한적 판정 | `검증 방법: 제목 메타데이터` |
| 콘텐츠 없음 | `unchecked` | `검증 방법: N/A` |

**이 방식의 핵심 장점:**
- WebFetch 내부 소형 모델 대신 **Claude가 직접 판정** → 정확도 향상
- 콘텐츠가 있는 한 L2 = `unchecked`가 될 일이 거의 없음

### Step 5: 결과 출력

검증 완료 후 아래 형식으로 출력한다:

```
## Source Check 결과

총 URL: {N}개 | 유효: {n1} | 부분일치: {n2} | 무효/미확인: {n3}

| # | URL | L1 | L2 | 검증방법 | 설명 |
|---|-----|----|----|---------|------|
| 1 | https://example.com/article | OK | relevant | Firecrawl | 주장을 직접 뒷받침 |
| 2 | https://example.com/page | OK | partial | Firecrawl | 관련 있으나 직접 뒷받침은 아님 |
| 3 | https://broken.link/404 | FAIL | - | Firecrawl | URL 접근 불가 |
| 4 | https://paywall.example.com | OK | partial | 제목 메타데이터 | 페이월, 제목 기반 판정 |

### 상세 결과

#### 1. https://example.com/article
- **L1**: OK (HTTP 200)
- **L2**: relevant
- **검증 방법**: Firecrawl
- **페이지 제목**: Example Article Title
- **주장**: "Python은 가장 인기 있는 프로그래밍 언어이다"
- **근거**: 페이지에서 2024년 TIOBE 인덱스 기준 Python 1위 데이터를 제시

...
```

### Step 6: 파일 저장 (선택)

결과 출력 후 AskUserQuestion으로 파일 저장 여부를 묻는다:

```json
AskUserQuestion({
  "questions": [{
    "question": "결과를 .md 파일로 저장할까요?",
    "header": "저장",
    "options": [
      {"label": "저장", "description": "현재 디렉토리에 source-check-result-{timestamp}.md로 저장"},
      {"label": "저장 안 함", "description": "터미널 출력만으로 종료"}
    ],
    "multiSelect": false
  }]
})
```

저장 시 파일명: `./source-check-result-{YYYYMMDD-HHmmss}.md`

파일 내용에는 요약 테이블 + 상세 결과 + 아래 통계를 포함:

```
## 통계

- 검증 일시: {YYYY-MM-DD HH:mm:ss}
- 총 URL: {N}개
- L1 통과율: {n}% ({passed}/{total})
- L2 판정 분포: relevant {n1} / partial {n2} / irrelevant {n3} / unchecked {n4}
```

---

## Edge Case 처리

| 상황 | 처리 |
|------|------|
| URL 없는 텍스트 | "URL이 발견되지 않았습니다" 메시지 출력 |
| Firecrawl API 키 없음 | 사용자에게 키 발급 안내 |
| Firecrawl 배치 실패 | curl 폴백으로 전체 URL 재시도 |
| Firecrawl 콘텐츠 < 500자 | curl 폴백으로 해당 URL만 보완 |
| curl 폴백도 콘텐츠 없음 | Firecrawl 제목 메타데이터로 제한적 L2 판정 |
| 모든 수단 실패 | L2 = `unchecked` (최후의 수단으로만) |
| HTTP 404 + 콘텐츠 있음 (soft-404) | L1 = `OK (soft-404)`, 콘텐츠로 L2 판정 |
| 인증 필요 페이지 (403, 콘텐츠 없음) | L1 = `restricted`, L2 = `unchecked` |
| 30개 초과 URL | AskUserQuestion으로 확인 후 진행 |
| 동일 도메인 다수 URL | 정상 처리 (별도 그룹화 없음) |
| URL 형식 불완전 (http 없음 등) | `https://` 자동 보완 시도 |
