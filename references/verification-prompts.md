# Verification Prompts Reference

Source Check 스킬에서 사용하는 검증 로직 및 폴백 전략.

---

## Firecrawl API 엔드포인트

### 단건 스크래핑
```
POST https://api.firecrawl.dev/v1/scrape
Headers:
  Content-Type: application/json
  Authorization: Bearer {API_KEY}
Body:
  {"url": "...", "formats": ["markdown"], "onlyMainContent": true}
```

### 배치 스크래핑 (권장)
```
POST https://api.firecrawl.dev/v1/batch/scrape
Headers:
  Content-Type: application/json
  Authorization: Bearer {API_KEY}
Body:
  {"urls": ["url1", "url2", ...], "formats": ["markdown"], "onlyMainContent": true}
Response:
  {"success": true, "id": "batch-id", "url": "polling-url"}
```

### 배치 결과 폴링
```
GET https://api.firecrawl.dev/v1/batch/scrape/{batch-id}
Headers:
  Authorization: Bearer {API_KEY}
Response:
  {"status": "completed", "total": N, "completed": N, "data": [...]}
```

### 폴링 전략
- 첫 폴링: 제출 후 10초 대기
- 이후: 5초 간격으로 재폴링
- 최대 대기: 60초 (12회)
- `status == "completed"` 또는 `completed == total`이면 종료

---

## L2 판정 기준 (Claude 직접 판정)

Claude가 수집된 콘텐츠를 직접 읽고 claim과 대조하여 판정한다.

### 판정 등급

| 등급 | 기준 | 예시 |
|------|------|------|
| **relevant** | 페이지 내용이 주장을 직접적으로 뒷받침하는 증거/데이터를 포함 | 기사에 "2024년 8월 20일 출시" 명시 → "출시일 발표" 주장 relevant |
| **partial** | 주제가 관련되어 있으나, 주장을 완전히 뒷받침하는 직접적 증거는 부족 | 기사가 게임 전반을 다루나 특정 이벤트 언급 없음 |
| **irrelevant** | 페이지 내용과 주장 사이에 의미 있는 연관성 없음 | 완전히 다른 게임/주제의 기사 |

### 판정 시 주의사항

1. **제목만으로 판정할 경우** 반드시 `검증 방법: 제목 메타데이터`로 명시
2. **주장의 범위가 콘텐츠보다 넓은 경우** partial 판정 (예: "여러 매체가 보도" vs 단일 매체 기사)
3. **날짜/수치 불일치** 발견 시 상세 결과에 명시 (예: "주장: 2024 → 실제: 2023")
4. **claim이 200자 초과** 시 핵심 부분만 발췌하여 판정

---

## curl 폴백 스크립트 템플릿

Firecrawl에서 콘텐츠가 500자 미만인 URL에 대해 실행:

```bash
python3 << 'PYEOF'
import subprocess, re

urls_to_fallback = ["URL1", "URL2"]  # 콘텐츠 부족 URL 목록

for url in urls_to_fallback:
    result = subprocess.run(
        ["curl", "-sL", "--max-time", "15",
         "-H", "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
         "-w", "\nHTTP_STATUS:%{http_code}",
         url],
        capture_output=True, text=True, timeout=20
    )
    output = result.stdout
    status_match = re.search(r'HTTP_STATUS:(\d+)', output)
    http_status = status_match.group(1) if status_match else "000"
    html = re.sub(r'HTTP_STATUS:\d+', '', output)
    html = re.sub(r'<(script|style|noscript)[^>]*>.*?</\1>', '', html, flags=re.DOTALL)
    text = re.sub(r'<[^>]+>', ' ', html)
    text = re.sub(r'\s+', ' ', text).strip()
    print(f"=== URL: {url} ===")
    print(f"HTTP_STATUS: {http_status}")
    print(text[:3000])
    print(f"=== END ===\n")
PYEOF
```

---

## L1 판정 기준 통합

| 출처 | HTTP 상태 | 콘텐츠 | L1 판정 |
|------|-----------|--------|---------|
| Firecrawl | 200 | 있음 | `OK` |
| Firecrawl | 200 | < 500자 | `OK` (페이월 표기) |
| Firecrawl | 403 | 없음 | `restricted` |
| Firecrawl | 404 | 없음 | `FAIL` |
| curl 폴백 | 200 | 있음 | `OK` |
| curl 폴백 | 404 | 있음 | `OK (soft-404)` |
| curl 폴백 | 404 | 없음 | `FAIL` |
| curl 폴백 | 403 | 있음 | `OK` (WAF 우회) |
| 모두 실패 | - | - | `FAIL` |
