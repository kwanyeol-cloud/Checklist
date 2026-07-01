# 문서 검수 체크리스트 (Park Systems)

기술문서 발행 전 최종 검수를 위한 웹 체크리스트입니다.
사이트에서 항목을 **추가·수정·삭제**하면 **실시간으로 모든 팀원에게** 반영됩니다. (토큰·로그인 불필요)

🔗 **사이트:** https://kwanyeol-cloud.github.io/Checklist/

## 어떻게 동작하나요?

- 항목 데이터는 **Firebase Realtime Database**에 저장됩니다.
- 한 명이 편집하면 **열려 있는 모든 화면에 즉시** 반영됩니다. (별도 저장 버튼 없음)
- 팀원은 아무 설정 없이 접속해서 편집만 하면 됩니다.

> **체크 상태(진행률)** 는 공유되지 않고 각자 브라우저에만 저장됩니다. 공유되는 것은 **항목 목록**입니다.

## 사용법

1. 오른쪽 위 **✏️ 편집 모드** 클릭
2. 항목 **수정 / 삭제 / 순서 이동**, 맨 아래 **＋ 항목 추가**
3. 변경 즉시 저장·공유됩니다. 끝나면 **편집 완료** 클릭

## ⚙️ 최초 1회 설정 (관리자만, 약 5분)

실시간 공유를 켜려면 무료 Firebase 프로젝트를 한 번 연결해야 합니다.

### 1) Firebase 프로젝트 + Realtime Database 만들기

1. https://console.firebase.google.com 접속 → **프로젝트 추가** (이름 예: `checklist`)
2. 왼쪽 메뉴 **빌드 → Realtime Database** → **데이터베이스 만들기**
3. 위치 선택(예: `asia-southeast1`) → 보안 규칙은 **테스트 모드로 시작** 선택

### 2) 보안 규칙 설정 (누구나 편집 허용)

Realtime Database → **규칙** 탭에서 아래로 저장:

```json
{
  "rules": {
    "checklist": {
      ".read": true,
      ".write": true
    }
  }
}
```

> 링크를 아는 누구나 읽기·쓰기가 가능합니다. 사내에서만 쓰는 체크리스트에 적합합니다.

### 3) 웹 앱 등록 후 설정값 복사

1. 프로젝트 개요 옆 **⚙️ → 프로젝트 설정** → 아래 **내 앱**에서 **웹(`</>`)** 아이콘 클릭
2. 앱 닉네임 입력 후 등록 → 표시되는 `firebaseConfig` 값 복사
3. [`index.html`](index.html) 상단의 `const firebaseConfig = { ... }` 를 복사한 값으로 교체
   - `databaseURL` 이 포함돼 있는지 꼭 확인 (`https://<...>-default-rtdb.firebaseio.com`)
4. 커밋 & 푸시

```bash
git add index.html && git commit -m "Firebase 설정 연결" && git push
```

푸시 후 사이트가 자동 갱신되고, 배너에 **● 실시간 공유 중** 이 표시되면 완료입니다.

> `firebaseConfig` 값은 비밀이 아니라 공개돼도 안전한 값입니다. (접근 제어는 위 보안 규칙이 담당)
> 설정 전에는 사이트가 **로컬 모드**(내 브라우저에만 저장, 공유 안 됨)로 동작합니다.

## GitHub Pages 배포 (최초 1회)

1. GitHub에 `Checklist` 저장소 생성 후 push
2. **Settings → Pages → Source: Deploy from a branch → `main` / `/(root)` → Save**
3. 잠시 후 https://kwanyeol-cloud.github.io/Checklist/ 접속

> 저장소/계정 이름이 다르면 접속 URL만 달라집니다. Firebase는 URL과 무관하게 동작합니다.

## 파일 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 체크리스트 화면 + 편집 + 실시간 공유 (단일 파일, Firebase 설정 포함) |
| `checklist.json` | 최초 실행 시 시드로 쓰이는 기본 항목 (이후엔 Firebase가 원본) |
| `assets/park_systems_logo.png` | 로고 |
| `README.md` | 이 문서 |

## 참고

- 두 명이 거의 동시에 항목을 바꾸면 나중 저장이 우선됩니다(last-write-wins). 소규모 팀 사용에는 충분합니다.
- 완전한 문장 단위 동시편집(구글독스급)은 범위를 벗어납니다.
