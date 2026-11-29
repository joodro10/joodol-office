# 주돌 오피스

도리 본부 대시보드 — iPhone Safari '홈 화면에 추가'로 앱처럼 사용하는 1인용 화면입니다.
GitHub Pages로 서빙되며, 화면 내용은 같은 폴더의 `data.json` 하나로 갱신됩니다.

## 구조

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면(애플 감성 글래스모피즘 UI). 실행 시 `data.json`을 읽어 렌더링하고, 실패하면 내장 스냅샷을 표시합니다. |
| `data.json` | 실제 표시 데이터 (`updatedAt`, `snapshotLabel`, `summaryChips`, `rooms`, `deadlines`). |
| `apple-touch-icon.png` | 홈 화면 아이콘 (180×180). |
| `robots.txt` | 검색엔진 수집 차단. |

## 갱신 방법 (정기 작업에서)

1. `data.json`만 수정합니다. (`updatedAt`을 ISO 8601 +09:00 형식으로 갱신)
2. 커밋 후 `main`에 push하면 30~60초 뒤 화면에 반영됩니다.

```bash
git add data.json && git commit -m "chore: update dashboard data" && git push
```

`index.html`의 내장 스냅샷은 네트워크·fetch 실패 시의 예비 데이터입니다.
장기간 갱신하지 않으면 예비 데이터가 낡으므로, 필요할 때 `index.html`의 `FALLBACK` 블록도 함께 갱신합니다.

## data.json 스키마

```json
{
  "updatedAt": "2026-11-29T16:40:00+09:00",
  "snapshotLabel": "11.29",
  "summaryChips": [{ "text": "가동 5파트", "tone": "normal" }],
  "rooms": {
    "trial": {
      "emoji": "🛍️", "name": "체험단실", "meta": "무신사 · 네이버 · 블로그 3사 · 카카오",
      "groups": [{ "label": "신청 · 발표 대기",
        "items": [{ "ic": "👕", "t": "제목", "s": "설명", "b": "배지", "tone": "red" }] }]
    }
  },
  "deadlines": [{ "d": "D-1", "date": "11.30", "title": "제목", "sub": "설명", "badge": "내일", "tone": "red" }]
}
```

- 방 키는 `trial`, `event`, `blog`, `career`, `memo` 5개이며 탭·핀과 1:1로 연결됩니다.
- `tone`은 `red` `amber` `blue` `green` `gray` `yellow` 중 하나입니다.
- `summaryChips.tone`은 `normal` `red` `blue` 중 하나입니다.

## 보안 원칙

공개 사이트이므로 실명, 전화번호, 상세 주소, 로그인 계정 ID, 병원·회사명 등 식별 가능한 정보는 넣지 않습니다.
