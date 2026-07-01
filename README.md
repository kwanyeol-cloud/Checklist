# 문서 검수 체크리스트 (Park Systems)

기술문서 발행 전 최종 검수를 위한 웹 체크리스트입니다.
사이트에서 항목을 **추가·수정·삭제**하면 GitHub에 자동 저장되어 **모든 팀원에게 공유**됩니다.

🔗 **사이트:** https://kwanyeol-cloud.github.io/Checklist/

## 어떻게 동작하나요?

- 항목의 원본 데이터는 [`checklist.json`](checklist.json) 파일 하나입니다.
- 사이트는 GitHub에서 이 파일을 직접 읽고, **1분마다 / 탭을 다시 열 때마다 자동으로 최신 내용**을 가져옵니다.
- 편집 모드에서 항목을 바꾸고 **GitHub에 저장**을 누르면 `checklist.json`이 커밋됩니다.
- 저장 후 GitHub Pages 갱신까지 수 초~1분 정도 걸릴 수 있습니다. (완전 동시 편집은 아니며, "거의 실시간"입니다.)

> **체크 상태(진행률)** 는 공유되지 않고 각자 브라우저에만 저장됩니다. 공유되는 것은 **항목 목록**입니다.

## 항목을 편집하려면 (사이트에서)

1. 오른쪽 위 **✏️ 편집 모드** 클릭
2. 항목별 **수정 / 삭제 / 순서 이동**, 맨 아래 **＋ 항목 추가**
3. **GitHub에 저장** 클릭 → 커밋 완료. 잠시 후 모든 팀원에게 반영

### 최초 1회: GitHub 토큰 설정

보안상 공개 사이트에 쓰기 권한을 심을 수 없어, **저장하는 사람만** 토큰을 한 번 등록합니다.
(토큰은 저장소가 아니라 **본인 브라우저에만** 저장됩니다. 팀 내부에서 토큰 하나를 공유해도 됩니다.)

1. 오른쪽 위 **🔑 설정** 클릭 → **토큰 만들기** 링크
2. GitHub → **Fine-grained personal access token** 생성
   - **Repository access:** Only select repositories → `Checklist`
   - **Permissions → Contents:** **Read and write**
   - Expiration은 조직 정책에 맞게 (예: 90일)
3. 생성된 토큰(`github_pat_...`)을 설정 창에 붙여넣고 **저장**

이후에는 편집 → GitHub에 저장만 하면 됩니다. (🔑 아이콘에 초록 점이 있으면 토큰이 등록된 상태)

## 항목을 편집하려면 (파일 직접 · 개발자)

`checklist.json`을 직접 수정하고 커밋해도 됩니다.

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

- `id`: 항목 고유값. 체크 상태 저장 기준이므로 **한 번 정하면 바꾸지 마세요.**
- `title`: 화면에 보이는 내용 (필수)
- `hint`: 아래 회색 부가 설명 (선택, 없으면 `""`)

```bash
git pull
# checklist.json 수정
git add checklist.json && git commit -m "체크리스트: 항목 수정" && git push
```

## GitHub Pages 배포 (최초 1회)

1. GitHub에 `Checklist` 저장소 생성 후 push
2. **Settings → Pages → Source: Deploy from a branch → `main` / `/(root)` → Save**
3. 잠시 후 https://kwanyeol-cloud.github.io/Checklist/ 접속

> 저장소나 계정 이름이 다르면 `index.html` 상단의 `const GH = { owner, repo, branch }` 값을 맞춰 주세요.

## 파일 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 체크리스트 화면 + 편집 + GitHub 저장 기능 (단일 파일) |
| `checklist.json` | 체크리스트 항목 원본 데이터 |
| `assets/park_systems_logo.png` | 로고 |
| `README.md` | 이 문서 |

## 보안 메모

- 토큰은 저장소에 커밋하지 마세요. (GitHub가 자동 폐기하며 위험합니다.) 이 앱은 토큰을 브라우저 `localStorage`에만 보관합니다.
- 토큰 권한은 `Checklist` 저장소의 **Contents** 로만 최소화하세요.
