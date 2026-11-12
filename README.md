# ♟️ Checkmate AI Lab (체스 AI 교육 & 토너먼트 플랫폼)

> **학생이 직접 프롬프트와 전략 파라미터를 설계하는 체스 AI & 교사용 라이브 토너먼트 플랫폼**

---

## 🌟 주요 기능

### 1. 학생 AI 스튜디오 (Student Studio)
- **100포인트 밸런스 스탯 시스템**: 공격(Attack), 방어(Defense), 중앙 지배(Control), 기동성(Mobility)에 100포인트를 배분하여 나만의 체스 스타일 창출.
- **기물별 성향 & 가치 설정**: 폰, 나이트, 비숍, 룩, 퀸, 킹의 역할(돌파, 포크 사냥꾼, 스나이퍼 등), 공격성(0~100), 가중치 점수 커스텀.
- **초·중·후반 흐름 프롬프트**: 오프닝(중앙 장악/전개/캐슬링), 미들게임(전술 공격/진형 압박), 엔드게임(프로모션/스피드 메이트) 국면별 전략 및 자연어 지침 부여.
- **페르소나 & 대사 시스템**: 상황별(시작, 기물 포획, 체크, 승리, 위기) 대사 및 시그니처 전술(포크 마스터, 퀸 배터리, 폰 쓰나미 등) 설정.
- **자체 테스트 샌드박스 (Self-Play)**:
  - 학생 vs 내 AI 실시간 대결
  - AI vs 미러 AI 자동 대결
  - AI가 왜 이 수를 선택했는지 실시간 해설(Thinking Log) 제공
  - 수 무르기(Undo), 진영(흑/백) 전환, 보드 리셋

### 2. 교사 아레나 & 라이브 중계 (Teacher Arena)
- **8강 토너먼트 브래킷 (Bracket)**: 자동 대진표 및 승자 자동 진출.
- **대형 스크린 전용 중계 체스판**:
  - 실시간 형세/승률 게이지 (Eval Bar)
  - 양측 AI 아바타 카드, 잡은 기물 트레이, 실시간 말풍선 배틀
  - 재생, 일시정지, 1수씩 넘기기, 속도 조절(0.4초/0.9초/1.6초), 즉시 판정
- **우승 세리머니**: Confetti 폭죽 효과 및 챔피언 트로피 수여식.
- **학생 AI 추가 등록**: JSON 코드를 통해 학생이 제작한 AI를 아레나에 즉시 출전 가능.

---

## 🛠️ 기술 스택
- **Frontend**: React 19, Vite, Vanilla CSS (Modern Dark Mode & Glassmorphism)
- **Chess Logic**: `chess.js` (규칙 및 판정) + 커스텀 Minimax with Alpha-Beta Pruning 휴리스틱 엔진
- **Effects**: Web Audio API (내장 효과음), `canvas-confetti`, `lucide-react`

---

## 🚀 실행 방법

```bash
# 1. 의존성 설치
npm install

# 2. 환경변수 설정 (.env.example 복사 후 Firebase 웹 앱 구성값 입력)
cp .env.example .env

# 3. 로컬 개발 서버 실행
npm run dev

# 4. 배포 빌드
npm run build
```

---

## 🔐 보안 규칙 (Firebase Realtime Database)

실시간 DB는 저장소의 `database.rules.json` 규칙으로 보호합니다.
서버에는 자동 적용되지 않으므로, **Firebase 콘솔에 한 번 게시**해야 효력이 생깁니다.

1. <https://console.firebase.google.com> → 프로젝트 `chess-ai-game`
2. **빌드 → Realtime Database → 규칙(Rules)** 탭
3. `database.rules.json` 전체 내용을 붙여넣고 **게시(Publish)**

경로별 권한, 적용 후 확인 절차, 남은 위험과 다음 단계는 [`docs/FIREBASE_RULES.md`](docs/FIREBASE_RULES.md)에 정리되어 있습니다.
