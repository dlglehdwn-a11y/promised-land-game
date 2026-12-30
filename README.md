# 약속의 땅으로 — 유초등부 성경 부루마블

유초등부 성경 부루마블 게임을 GitHub Pages로 배포하는 저장소입니다.
게임 전체가 `index.html` 파일 하나에 들어 있는 단일 HTML(외부 라이브러리·CDN·웹폰트 없음)입니다.

## 기본 실시간 연결 완료 — 링크만 열거나 QR만 찍으면 바로 참여

- 이 주소(`https://dlglehdwn-a11y.github.io/promised-land-game/`)를 여는 것만으로 **약속의 땅 전용 Firebase Realtime Database에 자동 연결**됩니다(상단 배지 `🟢 온라인(실시간)`). 설정을 따로 건드리지 않아도 됩니다.
- 상단 **🌐 (멀티 기기 설정)** → 팀별 **QR**을 팀장 스마트폰으로 찍으면 그 팀 화면(`#team=0~3&room=방코드`)으로 바로 들어옵니다. 기본 서버는 링크에 주소를 넣지 않아 QR이 아주 짧습니다.
- 방 코드는 숫자 4~6자리입니다. 여러 반이 동시에 할 때는 🌐 설정에서 방 코드를 바꾸세요(기본 7421).
- `file://`로 파일을 직접 열었을 때만 로컬 모드(같은 기기 탭끼리 동기화)로 동작합니다.

## 접속 화면 (주소 뒤 `#` 해시)

| 해시 | 화면 | 용도 |
|---|---|---|
| `#board` (기본) | 말판 | 교회 LED·프로젝터에 띄우는 20칸 말판 |
| `#host` | 사회자 | 주사위 굴리기, 퀴즈 출제, 점수 보정, 되돌리기, 시상식 |
| `#team=0` | 유다 팀장 | 팀장 스마트폰 화면 |
| `#team=1` | 르우벤 팀장 | 팀장 스마트폰 화면 |
| `#team=2` | 에브라임 팀장 | 팀장 스마트폰 화면 |
| `#team=3` | 단 팀장 | 팀장 스마트폰 화면 |

- 방 코드가 붙은 `#team=1&room=5555` 링크(또는 QR)로 열면 자동으로 그 방에 입장합니다.

## 사용하는 Firebase (이 게임 전용)

- 프로젝트 `promised-land-game` (Spark 무료 · asia-southeast1)
- RTDB URL: `https://promised-land-game-default-rtdb.asia-southeast1.firebasedatabase.app`
- 저장 경로는 `{RTDB URL}/promised-land-game-v1/rooms/{방 코드}.json` 하나뿐이며, 루트(`/.json`)는 잠겨 있습니다.
- 규칙: `{"rules":{"promised-land-game-v1":{"rooms":{"$room":{".read":true,".write":true}}}}}`
- 교회 관리 앱(`church-manager-*`)·AI팀룸 등 다른 앱의 Firebase는 사용하지 않습니다.

## 주의

- 방 코드만 알면 누구나 그 방을 읽고 쓸 수 있습니다. 행사 때만 링크·QR을 나누고, 끝나면 🌐 설정에서 방 코드를 바꾸세요.
- 설정에서 다른 RTDB 주소를 직접 넣으면 링크에 `&db=...`가 함께 붙습니다(기본 주소일 때는 생략).
