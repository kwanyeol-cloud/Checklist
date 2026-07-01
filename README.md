# 문서 검수 체크리스트 (Park Systems)

기술문서 발행 전 최종 검수를 위한 웹 체크리스트입니다.
브라우저에서 바로 열어 사용하며, 팀원 누구나 항목을 **추가·수정·삭제**한 뒤 git으로 공유할 수 있습니다.

## 바로 쓰기

- **웹(권장):** GitHub Pages 주소로 접속 → 항목 체크. 체크 상태는 브라우저에 자동 저장됩니다.
- **로컬:** `index.html`을 더블클릭해서 열어도 동작합니다.

## 체크리스트 항목 편집하기

항목의 원본 데이터는 [`checklist.json`](checklist.json) 파일 하나에 들어 있습니다. 두 가지 방법으로 편집할 수 있습니다.

### 방법 A — 웹 화면에서 편집 (비개발자 추천)

1. 페이지 오른쪽 위 **연필 아이콘(편집 모드)** 클릭
2. 항목별 **수정 / 삭제 / 순서 이동**, 아래 **＋ 항목 추가** 버튼으로 추가
3. **JSON 내보내기** 버튼 클릭 → `checklist.json` 파일이 내려받아집니다
4. 내려받은 `checklist.json`을 저장소의 것과 교체하고 git에 커밋 (아래 참고)

> 편집 내용은 우선 내 브라우저에만 저장됩니다. **팀과 공유하려면 반드시 JSON을 내보내 커밋**해야 합니다.

### 방법 B — 파일 직접 편집 (개발자)

`checklist.json`을 직접 수정합니다. 항목 형식:

```json
{
  "title": "문서 검수 체크리스트",
  "subtitle": "설명 문구",
  "items": [
    { "id": "typo", "title": "오타, 문법 확인", "hint": "" },
    { "id": "miswrite", "title": "내용 오기재 확인", "hint": "Ctrl + C, Ctrl + V 흔적 제거" }
  ]
}
```

- `id`: 항목 고유값(영문·숫자 권장). 체크 상태 저장 기준이므로 **한 번 정하면 바꾸지 않는 것이 좋습니다.**
- `title`: 화면에 보이는 항목 내용 (필수)
- `hint`: 아래 회색으로 표시되는 부가 설명 (선택, 없으면 `""`)

## git으로 공유하는 법

```bash
git pull                 # 최신 상태 받기
# checklist.json 수정 또는 교체
git add checklist.json
git commit -m "체크리스트: 항목 추가/수정"
git push
```

push 후 GitHub Pages가 자동 갱신되어 팀원 모두에게 반영됩니다.

## GitHub Pages 배포 (최초 1회)

1. GitHub에 저장소 생성 후 push
2. 저장소 **Settings → Pages**
3. **Source: Deploy from a branch**, Branch: `main` / `/ (root)` 선택 후 저장
4. 잠시 후 `https://<계정>.github.io/<저장소명>/` 으로 접속

## 파일 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 체크리스트 화면 + 편집 기능 (단일 파일) |
| `checklist.json` | 체크리스트 항목 원본 데이터 (여기를 수정) |
| `assets/park_systems_logo.png` | 로고 |
| `README.md` | 이 문서 |
