# 🔐 Firebase 실시간 데이터베이스 보안 규칙

이 문서는 `chess-ai-game` 프로젝트의 Firebase Realtime Database 보안 규칙(`database.rules.json`)과
그 적용 방법을 설명합니다.

---

## 1. 왜 필요한가

이 프로젝트의 실시간 DB(`chess-ai-game-98cf7-default-rtdb`)는 **모든 사용자가 DB 전체를 읽고 쓸 수 있는
상태**였습니다. Firebase에서 같은 경고 메일이 반복 발송되었고(2026-11-09, 11-10, 11-11), 다음과 같은
위험이 있었습니다.

- 주소만 알면 **학생 이름·비밀번호·전략 프롬프트 전체를 내려받을 수 있음**
- 누구나 **다른 학생의 데이터를 수정·삭제**할 수 있음
- 대량 읽기/쓰기로 **과금이 늘어날 수 있음** (Blaze 요금제 사용 시)

`database.rules.json`은 이 구멍을 막으면서, 수업 중 학생 화면과 교사 화면이 지금처럼 동작하도록
**앱 코드가 실제로 사용하는 경로와 동작만** 허용하도록 작성했습니다.

---

## 2. 데이터 구조와 접근 권한

| 경로 | 읽기 | 쓰기 | 사용하는 화면 |
| --- | --- | --- | --- |
| `/` (루트) | ❌ 차단 | ❌ 차단 | 전체 DB 일괄 다운로드·덮어쓰기 차단 |
| `/bots` | ✅ 누구나 | — | 학생·교사 모두 봇 목록 구독 (아레나 중계) |
| `/bots/{botId}` | ✅ 누구나 | 교사: 자유 / 학생: `student_` 로 시작하는 **본인 봇 등록·갱신만** | 토너먼트 참가 등록, 교사 봇 삭제 |
| `/students` (목록) | 🔑 교사만 | — | 교사 관제 대시보드(전체 학생 목록) |
| `/students/{이름}` | ✅ (이름을 아는 경우) | 교사: 자유 / 신규: **최초 1회 가입 시에만** | 학생 로그인, 추방 상태 확인 |
| `/students/{이름}/draftBot`, `savedBot` | ✅ | ✅ (추방되지 않은 경우) | 학생 AI 실시간 자동 저장 |
| `/students/{이름}/isKicked`, `kickedAt` | ✅ | 🔑 교사만 | 교사의 학생 추방/해제 |
| `/students/{이름}/isTournamentRegistered`, `tournamentRegisteredAt` | ✅ | ✅ (추방되지 않은 경우) | 토너먼트 참가 등록 표시 |
| `/activeRpsSession` | ✅ 누구나 | 🔑 교사만 (세션 시작·판정·종료) | 흑/백 결정 가위바위보 |
| `/activeRpsSession/p1Choice`, `p2Choice` | ✅ | ✅ (학생 선택 제출) | 학생 가위바위보 선택 |
| `/teachers/{UID}` | ❌ | ❌ (콘솔에서만 입력) | 교사 허용 목록(선택 사항, 아래 5-3 참고) |

🔑 = Google 로그인한 교사 계정. 단, `/teachers` 허용 목록이 비어 있는 동안은 **로그인한 Google 계정이면
누구나** 교사 권한을 가집니다(현재 앱 동작과 동일). 허용 목록을 채우면 그때부터 목록에 있는 계정만
교사 권한을 갖습니다.

---

## 3. 규칙 파일 설명

`database.rules.json`의 각 부분이 하는 일입니다.

- **`.read` / `.write`: `false` (루트)**
  `https://…firebaseio.com/.json` 처럼 DB 전체를 한 번에 읽거나 쓰는 요청을 차단합니다.
  (경로를 지정한 요청은 아래 규칙에 따라 개별 허용)

- **`bots`**
  아레나 중계와 학생 화면이 봇 목록을 실시간으로 읽으므로 `".read": true`.
  쓰기는 두 갈래입니다.
  - 교사(로그인) → 자유롭게 등록·삭제
  - 학생(비로그인) → **`student_`로 시작하는 봇 ID**에 한해, `creator` 필드가 비어 있지 않고 40자 이하일 때,
    그리고 이미 있는 봇이면 **처음 만든 `creator`와 같은 경우에만** 덮어쓸 수 있습니다.
  - `.indexOn: ["registeredAt"]` — `orderByChild('registeredAt')` 정렬 조회를 나중에 쓸 때를 위한 인덱스입니다.

- **`students` (목록 읽기)**
  교사 관제 대시보드만 전체 목록을 읽습니다. 목록 읽기를 막아 두면 외부인이 **이름 목록을 통째로**
  가져갈 수 없습니다.

- **`students/{이름}`**
  - 읽기: 이름을 아는 사람은 읽을 수 있습니다(학생 로그인이 이름으로 자기 노드를 조회하는 구조).
  - 쓰기: 교사는 자유. **비로그인 사용자는 `data.exists()`가 거짓일 때, 즉 최초 가입 1회에만** 쓸 수 있고,
    `name`이 키와 같고 `password`·`createdAt`이 올바른 형식이어야 합니다.
  - 결과적으로 외부인이 **기존 학생의 비밀번호를 바꾸거나, 계정을 삭제하거나, 추방 상태를 되돌릴 수 없습니다.**

- **`students/{이름}/draftBot`, `savedBot`, `lastActiveAt`, `isTournamentRegistered`, `tournamentRegisteredAt`**
  학생 브라우저가 로그인 없이 저장하는 필드만 따로 허용했습니다.
  단, `isKicked`가 `true`인 학생(추방된 학생)은 저장이 거부됩니다.

- **`activeRpsSession`**
  학생 화면이 세션을 읽고 자기 선택(`p1Choice` / `p2Choice`)만 제출합니다.
  세션 **생성·판정·종료는 교사만** 가능합니다. 선택 값은 `rock` / `paper` / `scissors`만 허용합니다.

- **`teachers`**
  교사 허용 목록입니다. 규칙에서만 참조하고 클라이언트는 읽고 쓸 수 없습니다(`false` / `false`).
  콘솔에서 직접 값을 넣어 관리합니다(보안 규칙은 콘솔 편집에 적용되지 않습니다).

---

## 4. 적용 방법 (Firebase 콘솔)

1. <https://console.firebase.google.com> → 프로젝트 **chess-ai-game** 선택
2. 왼쪽 메뉴 **빌드 → Realtime Database** → 상단 **규칙(Rules)** 탭
3. 이 저장소의 `database.rules.json` **전체 내용을 복사해 붙여넣기** → **게시(Publish)**

> 게시 후 "규칙이 저장되었습니다" 메시지가 나오면 적용 완료입니다.
> 규칙을 게시하지 않으면 저장소에 파일만 추가된 상태이며, DB는 지금처럼 전체 공개로 남습니다.

### CLI로 배포하려면 (선택)

`firebase.json`이 함께 추가되어 있어 아래 명령으로도 배포할 수 있습니다.

```bash
npm install -g firebase-tools
firebase login
firebase use chess-ai-game-98cf7     # 프로젝트 ID 확인 후
firebase deploy --only database
```

---

## 5. 적용 후 확인

게시 직후 아래 순서로 확인하면 수업 중 문제를 미리 막을 수 있습니다.

1. **전체 읽기 차단 확인** — 브라우저 주소창에
   `https://chess-ai-game-98cf7-default-rtdb.asia-southeast1.firebasedatabase.app/.json`
   → `Permission denied`가 나오면 정상입니다.
2. **학생 화면** — 시크릿 창에서 앱 접속 → 학생 로그인 → AI 저장(자동 저장) → 토너먼트 참가 등록
   → 가위바위보 선택까지 그대로 되는지 확인.
3. **교사 화면** — Google 로그인 → 관제 대시보드에 학생 목록이 보이는지, 봇 삭제·학생 추방·추방 해제가
   되는지 확인.

문제가 생기면 **6. 되돌리기**를 참고해 즉시 이전 규칙으로 되돌릴 수 있습니다.

---

## 6. 되돌리기

콘솔 **규칙** 탭에서 이전 내용을 다시 붙여넣고 게시하면 됩니다. 적용 전 상태(전체 허용)로 되돌리려면:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

> ⚠️ 위 규칙은 경고 메일이 오던 원래 상태입니다. 확인이 끝나면 다시 이 저장소의 규칙으로 되돌려 주세요.

---

## 7. 남은 위험과 다음 단계 (권장)

규칙만으로 막을 수 없는 부분을 정확히 적어 둡니다.

### 7-1. 학생 비밀번호가 평문으로 저장됩니다
`students/{이름}/password`에 입력값이 그대로 저장되고, 앱이 **브라우저에서 값을 비교**해 로그인합니다.
그래서 이름을 아는 사람은 그 학생 노드를 읽어 비밀번호를 볼 수 있습니다(목록 통째로 가져가기는 차단됨).
해결하려면 코드 변경이 필요합니다.

- **권장 순서**
  1. Firebase Authentication에서 **익명 로그인(Anonymous)** 사용 설정
  2. 앱 시작 시 `signInAnonymously(auth)` 호출 → 규칙에서 `auth != null` 요구
  3. 비밀번호는 `crypto.subtle.digest('SHA-256', …)`로 해시해 저장하고 해시끼리 비교
  4. (선택) 로그인 검증을 Cloud Function으로 옮기면 비밀번호를 아예 내려보내지 않을 수 있습니다

### 7-2. 교사 권한이 "Google 로그인 = 관리자"입니다
현재 앱은 어떤 Google 계정으로 로그인해도 교사(관리자) 권한을 줍니다. 학교 계정이 아닌 사람도
학생 추방·삭제를 할 수 있다는 뜻입니다. 규칙의 `teachers` 허용 목록으로 막을 수 있습니다.

1. 교사 계정으로 앱에 로그인한 뒤 브라우저 콘솔에서 현재 UID 확인
   (Firebase Authentication → Users 탭에서도 확인 가능)
2. 콘솔 → Realtime Database → **데이터** 탭 → `teachers` 아래에 `{UID}: true` 추가
3. 그 순간부터 **목록에 있는 UID만** 교사 권한을 가집니다 (본인 UID를 반드시 포함하세요)

### 7-3. 학생 봇 위·변조 가능성
학생은 Firebase 로그인을 하지 않으므로, 이름을 아는 사람이 그 학생의 봇(`bots/student_이름`)을
덮어쓸 수 있습니다. 익명 로그인(7-1)을 도입하면 `auth.uid` 기준으로 막을 수 있습니다.

### 7-4. 학생 화면 콘솔에 권한 오류 한 줄이 보일 수 있습니다
`App.jsx`는 로그인 역할과 상관없이 교사용 학생 목록(`students`) 구독을 시작합니다.
이제 그 목록은 교사만 읽을 수 있으므로, 학생 화면의 개발자 도구 콘솔에 `PERMISSION_DENIED`가
한 번 찍힐 수 있습니다. **화면 동작에는 영향이 없습니다**(학생 화면은 이 목록을 쓰지 않음).
없애려면 `App.jsx`의 구독 부분을 교사일 때만 실행하도록 바꾸면 됩니다.

```js
// App.jsx (구독 useEffect 안)
let unsubStudents = () => {};
if (currentUser?.role === 'teacher') {
  unsubStudents = subscribeToStudents((students) => setStudentList(students));
}
// useEffect 의존성 배열에 currentUser?.role 추가
```

### 7-5. 환경변수와 배포
- `VITE_FIREBASE_*` 값은 Firebase **웹 앱 구성값**으로, 원래 공개되어도 되는 식별자입니다.
  (실제 접근 통제는 이 보안 규칙이 담당합니다.)
- 이 저장소의 `.env`는 Vercel 빌드(`npm run build`)가 읽어 가기 때문에 **일부러 저장소에 남겨 두었습니다.**
  `.env`를 저장소에서 빼려면 먼저 Vercel 프로젝트 → Settings → Environment Variables에 같은 값을
  등록한 뒤 `git rm --cached .env`로 추적만 해제하세요. (등록 전에 빼면 다음 배포에서 Firebase 설정이
  비어 앱이 "Firebase 설정 필요" 상태가 됩니다.)
