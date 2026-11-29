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
2. 커밋 후 push하면 30~60초 뒤 화면에 반영됩니다.

```bash
git add data.json && git commit -m "chore: update dashboard data" && git push
```

### 브랜치 구성 (중요)

GitHub Pages는 **`gh-pages` 브랜치 루트**를 서빙합니다. `main`이 원본이고 `gh-pages`가 배포본이며,
이 저장소 체크아웃에는 `git push` 한 번에 두 브랜치가 함께 올라가도록 설정돼 있습니다
(`remote.origin.push` = `main:main`, `main:gh-pages`).
새로 클론한 곳에서 push할 때는 두 브랜치를 명시합니다.

```bash
git push origin main:main main:gh-pages
```

(Pickle의 GitHub 연결은 GitHub App 설치 토큰이라 Pages 설정을 API로 바꿀 권한이 없어,
`gh-pages` 브랜치 push로 Pages가 활성화된 상태입니다. GitHub 설정에서 Pages 소스를
`main` / `(root)`로 바꾸면 `main`만 push해도 됩니다.)

`index.html`의 내장 스냅샷은 네트워크·fetch 실패 시의 예비 데이터입니다.
장기간 갱신하지 않으면 예비 데이터가 낡으므로, 필요할 때 `index.html`의 `FALLBACK` 블록도 함께 갱신합니다.
(작성 스크립트: `work/build_office.py` — `data.json`을 읽어 `index.html`을 다시 만듭니다.)

## data.json 스키마

```json
{
  "updatedAt": "2026-11-29T16:22:00+09:00",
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

## 캠퍼스 일러스트와 핀 좌표 (2026-11-29 갱신)

- 지도 그림은 `index.html`의 `img src="data:image/jpeg;base64,…"`에 직접 들어 있습니다(외부 파일 아님). 원본은 워크스페이스 `downloads/joodol-office-campus.png`이고, 1080×1080 JPEG q90으로 줄여 base64로 넣었습니다.
- 그림을 바꾸면 핀 좌표(`.pin`의 `style="left:…%;top:…%"`)도 함께 다시 맞춰야 합니다. 아래는 현재 그림 기준 위치입니다.

| 방 키 | 라벨 | left | top | 구역 |
| --- | --- | --- | --- | --- |
| `event` | 🎁 이벤트실 | 86% | 26% | 우상단 대시보드 상황실 |
| `memo` | 📝 메모·마감 | 53% | 26% | 상단 유리 회의실 |
| `blog` | ✍️ 블로그실 | 23% | 49% | 좌측 iMac 워크스테이션 |
| `trial` | 🛍️ 체험단실 | 84% | 57% | 우측 물류·검수 존 |
| `career` | ☕ 카페·커리어 | 22% | 67% | 좌하단 에스프레소 바 |

- 좌표는 카드 안 지도 영역(정사각형) 기준 백분율이며, 핀 중심이 그 지점에 오도록 `translate(-50%,-50%)`로 그려집니다. 글자 폭 때문에 핀 폭은 약 20~26%이므로, 같은 높이의 핀은 좌우로 30% 이상 떨어뜨려 겹치지 않게 둡니다.
- `tone`은 `red` `amber` `blue` `green` `gray` `yellow` 중 하나입니다.
- `summaryChips.tone`은 `normal` `red` `blue` 중 하나입니다.

## 보안 원칙

공개 사이트이므로 실명, 전화번호, 상세 주소, 로그인 계정 ID, 병원·회사명 등 식별 가능한 정보는 넣지 않습니다.
