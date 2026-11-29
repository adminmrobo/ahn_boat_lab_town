**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — 업데이트 방법

## 2026-11-11 개편 요약
- **분위기**: 홈페이지(ahnboat.xyz)와 같은 하얀 툰(흰 종이 · 검은 외곽선 · 딱딱한 그림자)으로 바꿨다. 지하 1층 서버실만 예전 픽셀 밤 분위기를 유지한다.
- **1층 연구실**: 배경을 코드로 다시 그려 1120×720으로 줄였다(예전 1376×1100). 기본은 '전체 보기'이고, 지도 오른쪽에 대화창·안내판이 따로 붙어 지도를 가리지 않는다.
- **새 식구**: 인턴 시아(No.005, 데이터 세척장)·인턴 모아(No.006, 인턴 라운지)가 돌아다니고, 미공개 X1~X3(No.007~009)는 오른쪽 아래 '??? 대기석'에 실루엣으로만 앉아 있다(이름은 ???, 대사는 몸짓뿐 — 캐릭터 팩 C9 예고 규칙).
- **인턴 안내**: 상단 **🙋 인턴 안내** 버튼 또는 시작 안내판에서 고른다. 시아는 1층 연구 구역 8곳을 차분하게, 모아는 라운지·박사 소개·콘솔·엘리베이터(B1 서버실, B2 체력단련실)·대기석·출구 7곳을 상냥하게 걸어 다니며 소개한다. 문구는 `index.html`의 `TOURS`.
- **만화 컷**: 실험 사고 컷 6장을 식구 전원이 나오게 다시 그렸고(`assets/cuts/e1~e6_acc.webp`), 새 실험 3개와 컷을 더했다 — e7 배치 서빙 티타임(모아), e8 결측치 대청소(시아), e9 미확인 신호 수신(X1~X3). 대박 컷도 `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`으로 바뀌었다. 원래 컷(거대 초파리 홀로그램 `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, 단체 사진 `group_large`)도 그대로 쓴다 — 같은 실험을 할 때마다 원래 컷과 새 컷이 번갈아 나온다(순서는 브라우저에 기억). 컷 13장은 2026-11-11 Genspark로 다시 그린 정식 그림으로 교체했다(1440×810). 바꿀 때는 같은 이름으로 덮어쓰기만 하면 된다. 컷별 생성 프롬프트는 `assets/cuts/PROMPTS.md`.
- **지하 2층 체력단련실**: 엘리베이터에서 B2가 열렸다. 링에서 대진을 고르면 심판(시아·모아, 시아 대 모아 경기는 초파리)이 시작 신호를 보내고, 주판봇이 점수판을 맡고, X1~X3가 관중석에서 응원한다. 선수는 박사·하루·시아·모아이고 각자 필살기 2개 + 역전파 카운터를 쓴다. 전적은 브라우저에 쌓이고 '전적판'에서 본다. 샌드백도 칠 수 있다.

## 2026-11-26 2층 · 조수 하루의 3차원 실험실
- 엘리베이터의 **2F**가 열렸다(예전 '접근 금지 구역'). 2층을 고르면 엘리베이터 연출 뒤 `haru3d.html`로 들어간다. 돌아갈 때는 화면 위 **🛗 엘리베이터 · 1층으로**.
- `haru3d.html` — 바닥·벽이 모두 x·y·z 좌표 격자인 거대한 방(20 × 10 × 20). 실험대 5곳이 좌표 위에 있고(공중 실험대 포함), 하루가 실험대 사이를 걸어 다니며 실험한다. 방은 끌어서 돌리고, 실험대를 누르면 하루 대사·좌표·결과 숫자·**실험 들어가기**가 나온다. 바닥을 누르면 하루가 그 좌표로 걸어간다.
- 처음 들어오면 하루의 안내 영상(`assets/haru3d/guide.mp4`, 34초 무음)이 한 번 나오고, 이후에는 **▶ 안내 영상** 버튼으로 다시 본다(`haru3d.html#guide`로 들어오면 항상 나옴).
- 실험대 추가·공개: `haru3d.html` 맨 위 `STATIONS`에서 그 줄의 `open:true`와 제목·설명·숫자·주소를 채운다. 홈페이지의 '조수 하루의 3차원 실험실' 카드(ahnboat_lab_cover_status `data/haru_lab.json`)와 같은 회차 번호를 쓴다.
- 3D는 three.js r128(cdnjs)과 OrbitControls(jsdelivr)를 불러 쓴다. 지금은 한국어만 있다.

## 2026-11-14 서버실 당직
- 상단 메뉴 **🛡 서버실 당직 보기**를 누르면 지하 1층 서버실로 바로 내려간다.
- 서버실 지도 왼쪽 아래에 **당직 한 명**의 12초 무음 루프 영상이 뜬다. 서버실에 들어올 때마다 하루 → 시아 → 모아 순서로 바뀌고, 순서는 브라우저에 기억된다. 1층·지하 2층에서는 숨는다.
- 영상 파일은 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 저장소(GitHub Pages)에서 불러온다. 영상을 바꿀 때는 그 저장소의 `loops/` 파일만 같은 이름으로 덮어쓰면 된다. 주소는 `index.html`의 `GUARD_BASE` 한 줄.

## 폴더 구성
- `index.html` — 연구실 페이지 (코드는 건드리지 않아도 됩니다)
- `projects.csv` — 완료 / 진행중 / 예정 작업 목록 (엑셀로 수정)
- `projects.html` — 작업 진행 페이지
- `ost/` — 공간별 OST 음악과 순서표 `ost/ost.csv`
- `servers.csv` — 지하 1층 서버실 랙 내용 (별도 repo 주소를 넣으면 그쪽 파일을 우선 읽음). 지금은 콘텐츠 현황판(ahnboat_lab_cover_status)의 `data/servers.csv`를 읽는다. 랙 = 현황판 대분류. 예전 목록은 ahnboat_lab_town_floor_b01에 그대로 있어 config.json 주소만 되돌리면 복구된다.
- `research.json` — 박사 연구실적 (GitHub 페이지, 논문, 특허, 저서)
- `config.json` — 공유 카운터 주소, 텔레그램 봇 주소, 박사 소개 링크 2개
- `assets/` — 캐릭터 포즈(`pose/`, 새 식구 25종 추가), 표정(`expr/`, 9명 × 24종), 만화 컷(`cuts/`), 대전 동작 줄그림(`fight/`, 8프레임씩 40장) — 모두 fruitfly-lab-expressions 저장소 기준. 예전 픽셀 맵(`map@2x.webp` 등)은 더 이상 쓰지 않는다
- `counter_apps_script.gs` — 방문자 전체 누적 집계용 구글 시트 코드

## 연구실적 추가하기 (research.json)
GitHub에서 `research.json`을 열고 연필(편집) 아이콘을 누른 뒤, 같은 묶음 안의 항목 한 줄을 복사해 붙이고 내용만 바꾸면 됩니다.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

논문은 `papers` 묶음에 `date`, `title`, `venue`, `url`을 넣습니다. 쉼표(,)를 빠뜨리면 페이지가 내장된 예전 목록을 보여 주니, 저장 전에 항목 사이 쉼표를 확인하세요. 맨 위 `updated` 날짜도 바꿔 주세요.

## 작업 진행 현황 바꾸기 (projects.csv)
랩타운과 작업 진행 페이지(projects.html)는 모두 `projects.csv` 하나를 읽습니다. 엑셀에서 열어 고치고 **CSV로 저장**한 뒤 GitHub에 올리면(같은 이름으로 덮어쓰기) 바로 반영됩니다. 엑셀 기본 저장 방식(한글 ANSI)과 UTF-8 둘 다 읽습니다.

| 열 | 쓰는 법 |
|---|---|
| 상태 | `완료` / `진행중` / `예정`. 비우면 날짜로 자동 판단 (완료일 지남 → 완료, 시작일 전 → 예정, 그 사이 → 진행중) |
| 카테고리 | 자유롭게. 페이지 위 필터 버튼이 자동으로 생깁니다 |
| 프로젝트명 | 필수. 비어 있는 줄은 건너뜁니다 |
| 프로젝트링크 | 있으면 제목이 링크가 됩니다 |
| 시작일 / 완료일 | `2026-11-01`, `2026.11.01`, `2026/11/01` 모두 가능. 예정일이어도 됩니다 |
| 담당 | `박사` / `조수` / `초파리 연구원` / `주판봇` / `시아` / `모아`. 랩타운에서 그 캐릭터가 이 작업을 말합니다 (비우면 박사) |
| 진행률 | 0~100. 비우면 진행중 작업은 시작일·완료일로 자동 계산 |
| 비고 | 자유 메모 |
| 프로젝트명_en, _zh, _ja, _uz, _ru | 선택. 비우면 그 언어에서도 한국어 제목이 보입니다 |

## 텔레그램 조교 봇
지금은 "준비 중"으로 보입니다. 봇이 열리면 `config.json`의 `TELEGRAM_BOT_URL`에 `https://t.me/봇아이디`를 넣으세요. 랩타운 상단 버튼, 조수 자리, 작업 진행 페이지의 버튼이 모두 바로 연결로 바뀝니다.

## 방문자 전체 클릭·사고 건수 누적하기
지금은 방문자 각자의 브라우저 안에서만 누적됩니다. 모든 방문자의 합계를 쌓으려면:
1. 구글 시트를 새로 만들고 [확장 프로그램] → [Apps Script]를 엽니다.
2. `counter_apps_script.gs` 내용을 붙여넣고 저장합니다.
3. [배포] → [새 배포] → 웹 앱 / 실행 사용자: 나 / 액세스: 모든 사용자 → 배포.
4. 나온 주소(…/exec)를 `config.json`의 `COUNTER_URL`에 넣습니다.

시트의 `log` 탭에 실험 시각·종류·출력 레벨·결과(성공/사고/대박)가 한 줄씩 쌓입니다. 이미 배포한 스크립트가 있다면 새 코드로 바꿔 붙이고 [배포 관리]에서 새 버전으로 다시 배포하세요.

## 언어
한국어가 기본이며 위·아래 언어 선택창에서 English, 中文, 日本語, Oʻzbekcha, Русский로 바꿀 수 있습니다. 주소 끝에 `#en`, `#ja`처럼 붙이면 그 언어로 바로 열립니다.

## 엘리베이터 · 지하 1층 서버실
연구실 출입문(아래쪽 양문)으로 나가면 엘리베이터 홀이 있습니다. 엘리베이터는 1층 연구실 오른쪽 위 벽에 있습니다. 고를 수 있는 층은 1층(연구실)·지하 1층(서버실)·지하 2층(체력단련실)이고, 옥상·3층·2층·지하 3~4층은 "접근 금지 구역"으로 표시됩니다. 서버실의 "이세계 던전" 입구도 접근 불가입니다.

서버실의 랙 10개는 CSV의 **카테고리 순서대로** 이름이 붙고, 같은 카테고리의 줄이 그 랙의 내용물이 됩니다. 카테고리가 10개보다 적으면 남는 랙은 "빈 랙"으로, 11번째부터는 표시되지 않습니다.

| 열 | 쓰는 법 |
|---|---|
| 카테고리 | 랙 이름. 처음 나온 순서대로 RACK 01~10에 배정 |
| 제목 | 필수 |
| 내용소개 | 한두 문장. 주소(https://…)를 넣으면 자동으로 링크가 됩니다 |
| 해시태그 | `#머신러닝 #회귀`처럼 띄어쓰기로 구분 (# 없이 써도 붙여 줍니다) |
| 생성일 | `2025-07`, `2025-07-01`, `2025` 등 자유 |
| 비고 | 자유. 주소를 넣으면 링크가 됩니다 |

### 서버실 내용 번역 (선택)
언어별 열을 추가하면 그 언어로 볼 때 해당 칸이 표시되고, 비어 있으면 한국어가 그대로 보입니다. 열 이름은 `원래 열 이름_언어코드` 형식입니다.

- 언어코드: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 예: `카테고리_en`, `제목_en`, `내용소개_en`, `해시태그_en`, `비고_en`, `제목_ja` …
- 카테고리 번역은 그 카테고리의 첫 줄에만 적어도 랙 이름에 적용됩니다.
- 순서는 상관없지만, 기본 6개 열(카테고리~비고) 뒤에 붙이는 것을 권장합니다.

지금 들어 있는 27건은 5개 언어 번역이 모두 채워져 있습니다. 새 항목을 추가할 때 번역 칸을 비워 두면 그 항목만 한국어로 보입니다.

### 별도 repo로 관리하기
1. 새 저장소(예: `floor_b01`)를 Public으로 만들고 `servers.csv`를 올립니다.
2. 저장소에서 servers.csv를 열고 **Raw** 버튼을 눌러 나온 주소를 복사합니다. 예: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 랩타운 저장소의 `config.json`에서 `SERVER_CSV_URL`에 그 주소를 넣습니다.
이후에는 서버실 저장소의 servers.csv만 고치면 랩타운에 반영됩니다(GitHub 캐시 때문에 최대 5분 정도 걸릴 수 있음). 주소를 비워 두거나 읽기에 실패하면 랩타운 폴더의 servers.csv를 대신 읽습니다.

## OST (공간별 배경음악)
1층 연구실, 지하 1층 서버실, 지하 2층 체력단련실(`B2`)은 각자 재생 목록을 가지며, 순서대로 재생하고 마지막 곡이 끝나면 처음으로 돌아갑니다. 엘리베이터로 층을 옮기면 음악이 부드럽게 바뀝니다. 브라우저 규칙상 방문자가 **♪ OST 켜기**를 눌러야 소리가 나며, 한 번 켜면 다음 방문 때 첫 클릭과 함께 다시 재생됩니다.

1. 음악 파일(mp3 권장, 곡당 5MB 이하)을 `ost/` 폴더에 올립니다.
2. `ost/ost.csv`에 한 줄씩 적습니다.

| 열 | 쓰는 법 |
|---|---|
| 공간 | `1F`(연구실) · `B1`(서버실) · `B2`(체력단련실). 나중에 층이 열리면 그 층 코드를 쓰면 됩니다 |
| 순서 | 1, 2, 3… 작은 수부터 재생 |
| 제목 | 화면에 "지금 재생"으로 보일 이름 |
| 파일 | `ost/` 안의 파일 이름. 다른 곳의 전체 주소(https://…)도 가능 |
| 비고 | 자유 메모 |

지금 들어 있는 5곡(Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble)은 시험용으로 직접 만든 짧은 칩튠이라 자유롭게 바꾸셔도 됩니다. 다른 저장소에 음악을 두려면 `config.json`의 `OST_PLAYLIST_URL`에 그 저장소 ost.csv 주소를 넣으면 되고, 파일 이름은 그 ost.csv 위치를 기준으로 찾습니다.

## 표정 (fruitfly-lab-expressions)
캐릭터 9명(박사·하루·초파리·주판봇·시아·모아·X1~X3) × 표정 24종(E01~E24)을 대화창과 머리 위 말풍선에 씁니다. X1~X3는 그려진 표정이 9종뿐이라 나머지 15종은 가까운 표정을 빌려 쓴다.
- 대화할 때마다 대사에 맞는 표정으로 초상이 바뀌고, 머리 위에 같은 표정 말풍선이 뜹니다.
- 대화창의 **😀 표정 24종** 버튼으로 표정 전체를 보고, 누르면 그 표정의 대사를 말합니다(6개 언어).
- 연구원을 **빠르게 세 번** 누르면 뿔남·삐짐·당황·멍·폭포 눈물 중 하나로 반응합니다.
- 실험 카운트다운 중에는 긴장한 표정, 사고 때는 충격·폭포 눈물, 대박 때는 반짝눈, 성공 때는 기쁨 표정이 뜹니다.
- 가만히 있어도 가끔 연구원 머리 위에 생각·졸림·멍 같은 표정이 떠오릅니다.

표정 저장소의 그림을 바꾸면 `assets/expr/{캐릭터}_{E번호}.webp`(초상)와 `{캐릭터}_{E번호}_f.webp`(얼굴)를 같은 이름으로 교체하면 됩니다. 캐릭터 키: doc(박사) · asst(조수 하루) · fly(초파리) · robo(주판봇 · AbaBot) · sia(시아) · moa(모아) · x1~x3(미공개).

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

서버실의 랙 10개는 CSV의 **카테고리 순서대로** 이름이 붙고, 같은 카테고리의 줄이 그 랙의 내용물이 됩니다. 카테고리가 10개보다 적으면 남는 랙은 "빈 랙"으로, 11번째부터는 표시되지 않습니다.

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

서버실의 랙 10개는 CSV의 **카테고리 순서대로** 이름이 붙고, 같은 카테고리의 줄이 그 랙의 내용물이 됩니다. 카테고리가 10개보다 적으면 남는 랙은 "빈 랙"으로, 11번째부터는 표시되지 않습니다.

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

서버실의 랙 10개는 CSV의 **카테고리 순서대로** 이름이 붙고, 같은 카테고리의 줄이 그 랙의 내용물이 됩니다. 카테고리가 10개보다 적으면 남는 랙은 "빈 랙"으로, 11번째부터는 표시되지 않습니다.

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

서버실의 랙 10개는 CSV의 **카테고리 순서대로** 이름이 붙고, 같은 카테고리의 줄이 그 랙의 내용물이 됩니다. 카테고리가 10개보다 적으면 남는 랙은 "빈 랙"으로, 11번째부터는 표시되지 않습니다.

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `완료` / `진행중` / `예정`. 비우면 날짜로 자동 판단 (완료일 지남 → 완료, 시작일 전 → 예정, 그 사이 → 진행중) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `박사` / `조수` / `초파리 연구원` / `주판봇` / `시아` / `모아`. 랩타운에서 그 캐릭터가 이 작업을 말합니다 (비우면 박사) |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

서버실의 랙 10개는 CSV의 **카테고리 순서대로** 이름이 붙고, 같은 카테고리의 줄이 그 랙의 내용물이 됩니다. 카테고리가 10개보다 적으면 남는 랙은 "빈 랙"으로, 11번째부터는 표시되지 않습니다.

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 예: `카테고리_en`, `제목_en`, `내용소개_en`, `해시태그_en`, `비고_en`, `제목_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

The 10 racks in the server room are named in the **category order** from the CSV, and rows from the same category become that rack's contents. If there are fewer than 10 categories, the remaining racks are left as "empty racks," and anything from the 11th onward is not shown.

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

The 10 racks in the server room are named in the **category order** from the CSV, and rows from the same category become that rack's contents. If there are fewer than 10 categories, the remaining racks are left as "empty racks," and anything from the 11th onward is not shown.

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

The 10 racks in the server room are named in the **category order** from the CSV, and rows from the same category become that rack's contents. If there are fewer than 10 categories, the remaining racks are left as "empty racks," and anything from the 11th onward is not shown.

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

The 10 racks in the server room are named in the **category order** from the CSV, and rows from the same category become that rack's contents. If there are fewer than 10 categories, the remaining racks are left as "empty racks," and anything from the 11th onward is not shown.

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

The 10 racks in the server room are named in the **category order** from the CSV, and rows from the same category become that rack's contents. If there are fewer than 10 categories, the remaining racks are left as "empty racks," and anything from the 11th onward is not shown.

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

The 10 racks in the server room are named in the **category order** from the CSV, and rows from the same category become that rack's contents. If there are fewer than 10 categories, the remaining racks are left as "empty racks," and anything from the 11th onward is not shown.

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

机房里的 10 个机柜会**按 CSV 中的类别顺序**依次命名，同一类别的行即为该机柜的内容。如果类别不足 10 个，剩余的机柜将标为“空机柜”，第 11 个起不会显示。

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

机房里的 10 个机柜会**按 CSV 中的类别顺序**依次命名，同一类别的行即为该机柜的内容。如果类别不足 10 个，剩余的机柜将标为“空机柜”，第 11 个起不会显示。

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

机房里的 10 个机柜会**按 CSV 中的类别顺序**依次命名，同一类别的行即为该机柜的内容。如果类别不足 10 个，剩余的机柜将标为“空机柜”，第 11 个起不会显示。

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

机房里的 10 个机柜会**按 CSV 中的类别顺序**依次命名，同一类别的行即为该机柜的内容。如果类别不足 10 个，剩余的机柜将标为“空机柜”，第 11 个起不会显示。

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

机房里的 10 个机柜会**按 CSV 中的类别顺序**依次命名，同一类别的行即为该机柜的内容。如果类别不足 10 个，剩余的机柜将标为“空机柜”，第 11 个起不会显示。

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

机房里的 10 个机柜会**按 CSV 中的类别顺序**依次命名，同一类别的行即为该机柜的内容。如果类别不足 10 个，剩余的机柜将标为“空机柜”，第 11 个起不会显示。

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

サーバー室のラック10本は、CSVの**カテゴリの並び順**に名前が付けられ、同じカテゴリの行がそのラックの中身になります。カテゴリが10個より少ない場合、余ったラックは「空ラック」となり、11番目以降は表示されません。

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

サーバー室のラック10本は、CSVの**カテゴリの並び順**に名前が付けられ、同じカテゴリの行がそのラックの中身になります。カテゴリが10個より少ない場合、余ったラックは「空ラック」となり、11番目以降は表示されません。

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

サーバー室のラック10本は、CSVの**カテゴリの並び順**に名前が付けられ、同じカテゴリの行がそのラックの中身になります。カテゴリが10個より少ない場合、余ったラックは「空ラック」となり、11番目以降は表示されません。

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

サーバー室のラック10本は、CSVの**カテゴリの並び順**に名前が付けられ、同じカテゴリの行がそのラックの中身になります。カテゴリが10個より少ない場合、余ったラックは「空ラック」となり、11番目以降は表示されません。

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

サーバー室のラック10本は、CSVの**カテゴリの並び順**に名前が付けられ、同じカテゴリの行がそのラックの中身になります。カテゴリが10個より少ない場合、余ったラックは「空ラック」となり、11番目以降は表示されません。

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

サーバー室のラック10本は、CSVの**カテゴリの並び順**に名前が付けられ、同じカテゴリの行がそのラックの中身になります。カテゴリが10個より少ない場合、余ったラックは「空ラック」となり、11番目以降は表示されません。

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

Serverxonadagi 10 ta racka CSVdagi **kategoriya tartibida** nom beriladi, bir xil kategoriyadagi qatorlar o'sha rack tarkibiga kiradi. Agar kategoriyalar 10 tadan kam bo'lsa, ortib qolgan racklar "bo'sh rack" deb ataladi; 11-chidan boshlab esa ko'rsatilmaydi.

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

Serverxonadagi 10 ta racka CSVdagi **kategoriya tartibida** nom beriladi, bir xil kategoriyadagi qatorlar o'sha rack tarkibiga kiradi. Agar kategoriyalar 10 tadan kam bo'lsa, ortib qolgan racklar "bo'sh rack" deb ataladi; 11-chidan boshlab esa ko'rsatilmaydi.

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

Serverxonadagi 10 ta racka CSVdagi **kategoriya tartibida** nom beriladi, bir xil kategoriyadagi qatorlar o'sha rack tarkibiga kiradi. Agar kategoriyalar 10 tadan kam bo'lsa, ortib qolgan racklar "bo'sh rack" deb ataladi; 11-chidan boshlab esa ko'rsatilmaydi.

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

Serverxonadagi 10 ta racka CSVdagi **kategoriya tartibida** nom beriladi, bir xil kategoriyadagi qatorlar o'sha rack tarkibiga kiradi. Agar kategoriyalar 10 tadan kam bo'lsa, ortib qolgan racklar "bo'sh rack" deb ataladi; 11-chidan boshlab esa ko'rsatilmaydi.

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

Serverxonadagi 10 ta racka CSVdagi **kategoriya tartibida** nom beriladi, bir xil kategoriyadagi qatorlar o'sha rack tarkibiga kiradi. Agar kategoriyalar 10 tadan kam bo'lsa, ortib qolgan racklar "bo'sh rack" deb ataladi; 11-chidan boshlab esa ko'rsatilmaydi.

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

Serverxonadagi 10 ta racka CSVdagi **kategoriya tartibida** nom beriladi, bir xil kategoriyadagi qatorlar o'sha rack tarkibiga kiradi. Agar kategoriyalar 10 tadan kam bo'lsa, ortib qolgan racklar "bo'sh rack" deb ataladi; 11-chidan boshlab esa ko'rsatilmaydi.

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `완료` / `진행중` / `예정`. 비우면 날짜로 자동 판단 (완료일 지남 → 완료, 시작일 전 → 예정, 그 사이 → 진행중) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `Tiến sĩ` / `trợ lý` / `Nhà nghiên cứu Ruồi giấm` / `AbaBot` / `Sia` / `Moa`. Nhân vật đó sẽ nói về công việc này trong Lab Town (để trống thì mặc định là Tiến sĩ). |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

Các giá đỡ máy chủ (10 giá) được đặt tên theo **thứ tự danh mục trong CSV**, và các dòng cùng danh mục sẽ trở thành nội dung của giá đó. Nếu có ít hơn 10 danh mục thì các giá còn lại sẽ là "giá trống", và từ giá thứ 11 trở đi sẽ không được hiển thị.

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 예: `카테고리_en`, `제목_en`, `내용소개_en`, `해시태그_en`, `비고_en`, `제목_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).

---

<a id="en"></a>

# Ahn-boat Lab Town — how to update

## Summary of the 2026-11-11 revamp
- **Mood**: Switched to the same white toon style as the homepage (ahnboat.xyz) — white paper, black outlines, hard shadows. Only the B1 server room keeps the old pixel night mood.
- **First-floor lab**: The background was redrawn in code and reduced to 1120×720 (previously 1376×1100). The default is 'View all', and the chat window and sign attach to the right side of the map so they don't cover it.
- **New members**: Intern Sia (No.005, data cleaning room) and Intern Moa (No.006, intern lounge) walk around, while the secret X1–X3 (No.007–009) sit only as silhouettes in the '??? waiting seats' at the bottom right (name ???, lines only as gestures — following the character pack C9 teaser rule).
- **Intern tours**: Choose from the **🙋 Intern tour** button at the top or the start sign. Sia calmly walks through 8 first-floor research zones, and Moa cheerfully introduces 7 places: lounge, About the Doctor, console, elevator (B1 server room, B2 gym), waiting seats, and exit. Text is in `TOURS` in `index.html`.
- **Comic panels**: The six experiment-accident panels were redrawn with the whole family in them (`assets/cuts/e1~e6_acc.webp`), and three new experiments with their panels were added: e7 batch-serving teatime (Moa), e8 missing-value cleanup (Sia), and e9 unidentified signal reception (X1~X3). The jackpot panels were also renamed to `jack_all`, `e7_jack`, `e8_jack`, and `e9_jack`. The original panels (the giant fruit fly hologram `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, and the group photo `group_large`) are still used as-is, so each time the same experiment runs, original and new panels alternate (the order is remembered in the browser). The 13 panels were replaced on 2026-11-11 with final artwork redrawn in Genspark (1440×810). To swap one, just overwrite the file with the same name. Per-panel generation prompts are in `assets/cuts/PROMPTS.md`.
- **B2 gym**: When you pick B2 in the elevator, the ring opens. Choose a matchup in the ring and the referee (Sia and Moa; the Sia vs. Moa match is a fruit fly bout) gives the start signal, AbaBot keeps the scoreboard, and X1~X3 cheer from the stands. Fighters are the Doctor, Haru, Sia, and Moa, each with two signature moves and a backpropagation counter. Records accumulate in the browser and can be viewed on the 'record board'. You can also hit the punching bag.

## 2026-11-26 2nd floor · Assistant Haru's 3D Lab
- The elevator's **2F** is now open (formerly the 'restricted area'). Select 2F and, after the elevator sequence, you enter `haru3d.html`. To go back, use **🛗 Elevator · back to 1F** at the top of the screen.
- `haru3d.html`: a giant room whose floor and walls are all x, y, z coordinate grids (20 × 10 × 20). Five lab benches sit on the coordinates (including an aerial bench), and Haru walks between them to run experiments. You can drag to rotate the room. Pressing a bench shows Haru's dialogue, coordinates, result numbers, and **Enter experiment**. Pressing the floor makes Haru walk to those coordinates.
- On first entry, Haru's guide video (`assets/haru3d/guide.mp4`, 34 seconds, no sound) plays once. After that, you can watch it again with the **▶ Guide video** button (it always plays when you enter via `haru3d.html#guide`).
- Adding or publishing benches: at the top of `haru3d.html`, in `STATIONS`, set `open:true` on that line and fill in the title, description, numbers, and link. Use the same episode number as the homepage card 'Assistant Haru's 3D laboratory' (ahnboat_lab_cover_status `data/haru_lab.json`).
- 3D loads three.js r128 (cdnjs) and OrbitControls (jsdelivr). Currently only Korean is available.

## 2026-11-14 Server room night duty
- Press **🛡 View server room duty** in the top menu to go straight down to the B1 server room.
- A 12-second silent looping video of **one guard on duty** appears at the lower left of the server room map. Each time you enter the server room, it rotates in the order Haru → Sia → Moa, and the order is remembered in the browser. It hides on 1F and B2.
- The video files are loaded from the [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) repository (GitHub Pages). To change the videos, just overwrite the files in that repository's `loops/` folder with the same names. The address is the single `GUARD_BASE` line in `index.html`.

## Folder structure
- `index.html`: the lab page (you don't need to touch the code)
- `projects.csv`: list of completed / in-progress / planned work (edit in Excel)
- `projects.html`: work progress page
- `ost/`: OST music for each space and the track list `ost/ost.csv`
- `servers.csv`: contents of the B1 server room racks (if you put another repo's address here, that file is read first). It currently reads `data/servers.csv` from the content status board (ahnboat_lab_cover_status). Racks = top-level categories on the status board. The old list is still in ahnboat_lab_town_floor_b01, so restoring the config.json address brings it back.
- `research.json`: the Doctor's research record (GitHub pages, papers, patents, books)
- `config.json`: shared counter address, Telegram bot address, and two links for the Doctor's introduction
- `assets/`: character poses (`pose/`, 25 new family poses added), expressions (`expr/`, 9 characters × 24), comic panels (`cuts/`), and battle motion line art (`fight/`, 40 images of 8 frames each), all based on the fruitfly-lab-expressions repository. The old pixel maps (`map@2x.webp` etc.) are no longer used.
- `counter_apps_script.gs`: Google Sheets code for the total visitor counter

## Adding research records (research.json)
Open `research.json` on GitHub, click the pencil (edit) icon, copy one item line from the same group, paste it, and just change the content.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Papers go in the `papers` group with `date`, `title`, `venue`, and `url`. If you forget a comma, the page shows the old built-in list, so check the commas between items before saving. Also update the `updated` date at the top.

## Changing work progress status (projects.csv)
Both the lab town and the work progress page (projects.html) read the single `projects.csv` file. Open it in Excel, edit, and **save as CSV**, then upload to GitHub (overwrite with the same name) and it takes effect right away. Both Excel's default save format (Korean ANSI) and UTF-8 can be read.

| Column | How to use |
|---|---|
| Status | `Completed` / `In progress` / `Planned`. If left blank, it is judged automatically by date (past completion date → completed, before start date → planned, otherwise → in progress) |
| Category | Free text. Filter buttons are generated automatically above the page |
| Project name | Required. Blank lines are skipped |
| Project link | If present, the title becomes a link |
| Start date / completion date | `2026-11-01`, `2026.11.01`, and `2026/11/01` all work. A planned date is fine too |
| Owner | `Doctor` / `Assistant` / `Fruit Fly Researcher` / `AbaBot` / `Sia` / `Moa`. In the lab town, that character announces this work (if blank, the Doctor) |
| Progress | 0~100. If blank, in-progress work is calculated automatically from start and completion dates |
| Notes | Free memo |
| Project name_en, _zh, _ja, _uz, _ru | Optional. If blank, the Korean title is shown in that language too |

## Telegram teaching-assistant bot
It currently shows as "coming soon." When the bot opens, put `https://t.me/botID` into `TELEGRAM_BOT_URL` in `config.json`. The top button in the lab town, the assistant slot, and the button on the work progress page all switch to live links immediately.

## Accumulating total visitor clicks and accident counts
Right now it accumulates only in each visitor's own browser. To accumulate the total of all visitors:
1. Create a new Google Sheet and open [Extensions] → [Apps Script].
2. Paste the contents of `counter_apps_script.gs` and save.
3. [Deploy] → [New deployment] → Web app / Execute as: Me / Who has access: Anyone → Deploy.
4. Put the resulting address (…/exec) into `COUNTER_URL` in `config.json`.

The sheet's `log` tab adds one row for each experiment's time, type, output level, and result (success/accident/jackpot). If you have already deployed a script, replace it with the new code and redeploy as a new version from [Manage deployments].

## Language
Korean is the default. You can switch to English, 中文, 日本語, Oʻzbekcha, or Русский from the language selector at the top or bottom. Adding `#en`, `#ja`, and so on to the end of the address opens that language directly.

## Elevator · B1 server room
Exit the lab through the entrance at the bottom (the double doors) to reach the elevator hall. The elevator is on the wall at the upper right of the 1F lab. The floors you can select are 1F (lab), B1 (server room), and B2 (gym); the roof, 3F, 2F, and B3–B4 are marked as "restricted area." The "isekai dungeon" entrance in the server room is also off limits.

Các giá đỡ máy chủ (10 giá) được đặt tên theo **thứ tự danh mục trong CSV**, và các dòng cùng danh mục sẽ trở thành nội dung của giá đó. Nếu có ít hơn 10 danh mục thì các giá còn lại sẽ là "giá trống", và từ giá thứ 11 trở đi sẽ không được hiển thị.

| Column | How to use |
|---|---|
| Category | Rack name. Assigned to RACK 01–10 in order of first appearance |
| Title | Required |
| Description | One or two sentences. Including an address (https://…) turns it into a link automatically |
| Hashtags | Separate with spaces, like `#machinelearning #regression` (you can omit the #; it will be added) |
| Created date | Free format, e.g. `2025-07`, `2025-07-01`, `2025` |
| Notes | Free. Including an address turns it into a link |

### Translations of server room contents (optional)
If you add a column for a language, that cell is shown when viewing in that language. If blank, the Korean text is shown as-is. Column names use the format `original column name_language code`.

- Language codes: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- e.g. `category_en`, `title_en`, `summary_en`, `hashtags_en`, `notes_en`, `title_ja` …
- You only need to write the category translation on the first line of that category; it applies to the rack name.
- Order doesn't matter, but it's recommended to put them after the six default columns (category through notes).

The 27 items currently included all have translations filled in for the five languages. If you leave the translation cells blank for a new item, only that item shows in Korean.

### Managing it in a separate repository
1. Create a new repository (for example `floor_b01`) as Public and upload `servers.csv`.
2. Open servers.csv in the repository and press the **Raw** button, then copy the resulting address. Example: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. In the lab town repository's `config.json`, put that address into `SERVER_CSV_URL`.
From then on, editing servers.csv in the server room repository is reflected in the lab town (it may take up to about 5 minutes due to GitHub caching). If the address is left blank or reading fails, the servers.csv in the lab town folder is read instead.

## OST (background music for each space)
The 1F lab, the B1 server room, and the B2 gym (`B2`) each have their own playlist, which plays in order and returns to the first track after the last one ends. When you move floors by elevator, the music changes smoothly. Due to browser rules, sound plays only after the visitor presses **♪ Turn on OST**; once turned on, it resumes with the first click on the next visit.

1. Upload music files (mp3 recommended, 5 MB or less per track) into the `ost/` folder.
2. Write one line per track in `ost/ost.csv`.

| Column | How to use |
|---|---|
| Space | `1F` (lab) · `B1` (server room) · `B2` (gym). When more floors open later, just use that floor's code |
| Order | 1, 2, 3… plays from the smallest number |
| Title | The name shown as "now playing" on screen |
| Files | File name inside `ost/`. A full address elsewhere (https://…) also works |
| Notes | Free memo |

The 5 tracks currently included (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) are short chiptunes I made for testing, so feel free to replace them. To keep music in another repository, put that repository's ost.csv address into `OST_PLAYLIST_URL` in `config.json`; file names are then resolved relative to the location of that ost.csv.

## Expressions (fruitfly-lab-expressions)
Nine characters (Doctor, Haru, Fruit Fly, AbaBot, Sia, Moa, X1~X3) × 24 expressions (E01–E24) are used in the dialogue window and in speech bubbles above their heads. X1~X3 have only 9 drawn expressions, so the remaining 15 borrow the closest expression.
- Each time they speak, the portrait changes to an expression matching the line, and a speech bubble with the same expression appears above their head.
- With the **😀 24 expressions** button in the dialogue window, you can view all expressions; pressing one makes them say that expression's line (in 6 languages).
- Tap the researcher **three times quickly** and they react with one of: a horn-tipped ​angry look, a sulk, flustered, dazed, or a waterfall of tears.
- During the experiment countdown a tense expression shows; on an accident, a shocked expression or waterfall tears; on a jackpot, sparkling eyes; and on success, a joyful expression.
- Even when idle, occasionally a thought, sleepy, or dazed expression floats above the researcher's head.

To change the artwork in the expression repository, replace `assets/expr/{character}_{E number}.webp` (portrait) and `{character}_{E number}_f.webp` (face) with the same names. Character keys: doc (Doctor) · asst (assistant Haru) · fly (fruit fly) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Secret).

---

<a id="zh"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改版摘要
- **氛围**：改为与主页（ahnboat.xyz）相同的白色漫画风（白纸 · 黑色轮廓 · 硬阴影）。只有地下一层服务器室保留以前的像素夜晚氛围。
- **一层研究室**：用代码重绘背景并缩小为 1120×720（以前为 1376×1100）。默认为“查看全部”，对话框和告示牌单独附在地图右侧，不遮挡地图。
- **新成员**：实习生西娅（No.005，数据清洗室）和实习生茉雅（No.006，实习生休息室）在四处走动；未公开的 X1~X3（No.007~009）在右下角的“??? 等候席”上只以剪影形式坐着（名字为 ???，台词只有动作——角色包 C9 预告规则）。
- **实习生导览**：从顶部的 **🙋 实习生导览** 按钮或开始指示牌中选择。西娅会平静地介绍一层研究区域的 8 处，茉雅会亲切地介绍休息室、博士介绍、控制台、电梯（B1 服务器室、B2 体能训练室）、等候席、出口共 7 处。文案在 `index.html` 的 `TOURS` 中。
- **漫画分镜**：6张实验事故分镜已全部重绘，加入所有角色（`assets/cuts/e1~e6_acc.webp`），并新增3个实验与分镜——e7 批量茶会（茉雅）、e8 缺失值大扫除（西娅）、e9 未确认信号接收（X1~X3）。大成功分镜也换成了 `jack_all`、`e7_jack`、`e8_jack`、`e9_jack`。原有分镜（巨型果蝇全息图 `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、合影 `group_large`）保留——每次做同一实验时，原分镜与新分镜交替出现（顺序记录在浏览器中）。13张分镜已于2026-11-11用Genspark重绘为正式版（1440×810）。替换时只需用相同文件名覆盖。各分镜的生成提示词见 `assets/cuts/PROMPTS.md`。
- **地下二层健身房**：电梯已开放B2。在擂台选择对阵后，裁判（西娅与茉雅；西娅对茉雅的比赛由果蝇担任）发出开始信号，算盘宝负责记分板，X1~X3在看台助威。选手为博士、Haru、西娅、茉雅，每人有2个必杀技和反向传播反击。战绩记录在浏览器中，可在“战绩板”查看。也可以打沙袋。

## 2026-11-26 二层 · 助手Haru的三维实验室
- 电梯的 **2F** 已开放（原“禁止进入区域”）。选择二层后，播放电梯演出，然后进入 `haru3d.html`。返回时点击屏幕上方的 **🛗 电梯 · 返回一层**。
- `haru3d.html` ——地板和墙壁都是 x·y·z 坐标网格的巨大房间（20 × 10 × 20）。5个实验台位于坐标上（包括空中实验台），Haru在实验台之间走动进行实验。拖动可旋转房间；点击实验台可看到Haru的台词、坐标、结果数字和**进入实验**按钮。点击地板，Haru会走到该坐标。
- 首次进入时会播放一次Haru的引导视频（`assets/haru3d/guide.mp4`，34秒，无声）；之后可通过 **▶ 引导视频** 按钮再次观看（通过 `haru3d.html#guide` 进入时总会播放）。
- 新增或开放实验台：在 `haru3d.html` 顶部的 `STATIONS` 中，将对应行设为 `open:true` 并填写标题、说明、数字与链接。请使用与首页“助手Haru的三维实验室”卡片（ahnboat_lab_cover_status 的 `data/haru_lab.json`）相同的期数编号。
- 3D部分加载 three.js r128（cdnjs）与 OrbitControls（jsdelivr）。目前仅提供韩文。

## 2026-11-14 服务器机房值班
- 点击顶部菜单 **🛡 查看服务器机房值班**，即可直接下到地下一层服务器机房。
- 服务器机房地图左下角会显示 **一位值班员** 的12秒无声循环视频。每次进入机房，顺序依次为 Haru → 西娅 → 茉雅，顺序记录在浏览器中。在一层与地下二层时会隐藏。
- 视频文件从 [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) 仓库（GitHub Pages）加载。更换视频时，只需用相同文件名覆盖该仓库 `loops/` 中的文件即可。地址位于 `index.html` 中的 `GUARD_BASE` 一行。

## 文件夹结构
- `index.html` —— 实验室页面（无需修改代码）
- `projects.csv` —— 已完成 / 进行中 / 计划中的工作列表（用 Excel 编辑）
- `projects.html` —— 工作进度页面
- `ost/` —— 各空间的 OST 音乐与播放列表 `ost/ost.csv`
- `servers.csv` —— 地下一层服务器机房的机架内容（若填写了其他仓库地址，则优先读取该处文件）。目前读取内容现况看板（ahnboat_lab_cover_status）中的 `data/servers.csv`。机架 = 看板的大分类。旧列表仍保存在 ahnboat_lab_town_floor_b01 中，只需将 config.json 中的地址改回即可恢复。
- `research.json` —— 博士的研究业绩（GitHub 页面、论文、专利、著作）
- `config.json` —— 共享计数器地址、Telegram 机器人地址、博士介绍的2个链接
- `assets/` —— 角色姿势（`pose/`，新增25种新成员）、表情（`expr/`，9人 × 24种）、漫画分镜（`cuts/`）、对战动作线稿（`fight/`，每组8帧，共40张）——均以 fruitfly-lab-expressions 仓库为准。旧像素地图（`map@2x.webp` 等）已不再使用。
- `counter_apps_script.gs` —— 用于访客总计的 Google 表格代码

## 添加研究业绩（research.json）
在 GitHub 中打开 `research.json`，点击铅笔（编辑）图标，复制同一组中的一行条目粘贴后修改内容即可。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

论文在 `papers` 组中填写 `date`、`title`、`venue`、`url`。若漏掉逗号（,），页面会显示内置的旧列表，因此保存前请检查条目之间的逗号。也请更新最上方的 `updated` 日期。

## 更新工作进度（projects.csv）
实验室地图（projects.html）与工作进度页面都只读取 `projects.csv` 这一个文件。在 Excel 中打开修改后 **另存为 CSV**，再上传到 GitHub（同名覆盖）即可立即生效。Excel 默认保存格式（韩文 ANSI）与 UTF-8 均可读取。

| 列 | 用法 |
|---|---|
| 状态 | `完成` / `进行中` / `计划中`。留空则按日期自动判断（超过完成日 → 完成；早于开始日 → 计划中；介于两者之间 → 进行中） |
| 类别 | 自由填写。页面上方的筛选按钮会自动生成 |
| 项目名 | 必填。空行会被跳过 |
| 项目链接 | 填写后，标题会成为链接 |
| 开始日 / 完成日 | `2026-11-01`、`2026.11.01`、`2026/11/01` 均可。也可以是预定日期 |
| 负责 | `博士` / `助手` / `果蝇研究员` / `算盘宝` / `西娅` / `茉雅`。在实验室地图中，该角色会对此工作发言（留空则为博士） |
| 进度率 | 0~100。留空时，进行中的工作会根据开始日与完成日自动计算 |
| 备注 | 自由备注 |
| 项目名称_en、_zh、_ja、_uz、_ru | 可选。留空时，该语言下也会显示韩文标题 |

## Telegram 助教机器人
目前显示为“筹备中”。机器人开放后，请在 `config.json` 的 `TELEGRAM_BOT_URL` 中填入 `https://t.me/机器人ID`。实验室地图顶部按钮、助手位置以及工作进度页的按钮都会直接连接到该地址。

## 累计全部访客的点击与事故次数
目前只会在每位访客各自的浏览器中累计。要汇总所有访客的合计，请执行：
1. 新建一个 Google 表格，打开 [扩展程序] → [Apps Script]。
2. 粘贴 `counter_apps_script.gs` 的内容并保存。
3. [部署] → [新建部署] → 网络应用 / 执行身份：我 / 访问权限：所有人 → 部署。
4. 将得到的地址（…/exec）填入 `config.json` 的 `COUNTER_URL`。

表格的 `log` 工作表会逐行记录实验时间、类型、输出等级与结果（成功/事故/大成功）。若已部署过脚本，请替换为新代码，并在 [管理部署] 中以新版本重新部署。

## 语言
默认为韩语，可通过上下语言选择框切换为 English、中文、日本語、Oʻzbekcha、Русский。在网址末尾加上 `#en`、`#ja` 等即可直接以该语言打开。

## 电梯 · 地下一层服务器机房
从实验室的出入口（下方的双开门）出去即可到达电梯厅。电梯位于一层实验室右上方的墙上。可选择的楼层为一层（实验室）、地下一层（服务器机房）、地下二层（健身房）；屋顶、三层、二层、地下三至四层则显示为“禁止进入区域”。服务器机房中“异世界地下城”的入口同样无法进入。

Các giá đỡ máy chủ (10 giá) được đặt tên theo **thứ tự danh mục trong CSV**, và các dòng cùng danh mục sẽ trở thành nội dung của giá đó. Nếu có ít hơn 10 danh mục thì các giá còn lại sẽ là "giá trống", và từ giá thứ 11 trở đi sẽ không được hiển thị.

| 列 | 用法 |
|---|---|
| 类别 | 机架名称。按首次出现的顺序分配给 RACK 01~10 |
| 标题 | 必填 |
| 内容简介 | 一两句话。填入网址（https://…）会自动变为链接 |
| 标签 | 以空格分隔，如 `#机器学习 #回归`（不写 # 也会自动补上） |
| 创建日期 | `2025-07`、`2025-07-01`、`2025` 等皆可 |
| 备注 | 备注。填入网址会变为链接 |

### 服务器机房内容翻译（可选）
添加各语言的列后，用该语言查看时会显示对应栏位；留空则显示韩文原文。列名格式为 `原列名_语言代码`。

- 语言代码：`en`（English）· `zh`（中文）· `ja`（日本語）· `uz`（Oʻzbekcha）· `ru`（Русский）
- 例如：`分类_en`、`标题_en`、`内容简介_en`、`标签_en`、`备注_en`、`标题_ja`……
- 分类的翻译只需填在该分类的第一行，即可应用到机架名称上。
- 列的顺序无关紧要，但建议放在默认6列（分类~备注）之后。

目前已有的27条数据均已填写5种语言的翻译。新增条目时若翻译栏留空，该条目将以韩文显示。

### 以独立仓库管理
1. 新建一个仓库（如 `floor_b01`）并设为 Public，然后上传 `servers.csv`。
2. 在仓库中打开 servers.csv，点击 **Raw** 按钮，复制得到的地址。例如：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. 在实验室地图仓库的 `config.json` 中，将该地址填入 `SERVER_CSV_URL`。
此后只需修改服务器机房仓库中的 servers.csv，即可同步到实验室地图（因 GitHub 缓存，最多可能需要约5分钟）。若地址留空或读取失败，则会改为读取实验室地图文件夹中的 servers.csv。

## OST（各空间背景音乐）
一层实验室、地下一层服务器机房、地下二层健身房（`B2`）各自拥有播放列表，按顺序播放，最后一首结束后回到第一首。乘电梯换层时，音乐会平滑切换。依照浏览器规则，访客需点击 **♪ 开启OST** 后才会出声；一旦开启，下次访问时首次点击即会再次播放。

1. 将音乐文件（建议 mp3，单首5MB以下）上传到 `ost/` 文件夹。
2. 在 `ost/ost.csv` 中逐行填写。

| 列 | 用法 |
|---|---|
| 空间 | `1F`（实验室）· `B1`（服务器机房）· `B2`（健身房）。将来开放新楼层时，使用该楼层代码即可 |
| 顺序 | 1、2、3…… 按从小到大的数字顺序播放 |
| 标题 | 在页面上显示为“正在播放”的名称 |
| 文件 | `ost/` 中的文件名。也可以使用其他位置的完整地址（https://…） |
| 备注 | 自由备注 |

目前收录的5首曲目（Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble）是为测试而亲自制作的短小 chiptune，可自由替换。若要将音乐放在其他仓库，请在 `config.json` 的 `OST_PLAYLIST_URL` 中填入该仓库 ost.csv 的地址，文件名将以该 ost.csv 的位置为基准查找。

## 表情（fruitfly-lab-expressions）
9位角色（博士·Haru·果蝇·算盘宝·西娅·茉雅·X1~X3）× 24种表情（E01~E24），用于对话框与头顶气泡。X1~X3仅绘制了9种表情，其余15种借用相近的表情。
- 每次对话时，头像会根据台词切换为相应表情，头顶也会出现同样表情的气泡。
- 点击对话框中的 **😀 表情24种** 按钮可查看全部表情，点击后角色会以该表情说出台词（6种语言）。
- 快速连续点击研究员三次，他会以生气、闹别扭、慌张、发呆或瀑布泪等之一作出反应。
- 实验倒计时期间会显示紧张的表情；事故时显示震惊或瀑布泪；大成功时显示闪亮的眼睛；成功时显示喜悦的表情。
- 即使不操作，研究员头顶偶尔也会浮现思考、困倦、发呆等表情。

若要更换表情素材，只需用相同文件名覆盖 `assets/expr/{角色}_{E编号}.webp`（头像）与 `{角色}_{E编号}_f.webp`（脸部）即可。角色键：doc（博士）· asst（助手Haru）· fly（果蝇）· robo（算盘宝 · AbaBot）· sia（西娅）· moa（茉雅）· x1~x3（未公开）。

---

<a id="ja"></a>

# Ahn-boat Lab Town — 更新方法

## 2026-11-11 改編の概要
- **雰囲気**: ホームページ(ahnboat.xyz)と同じ白いトゥーン（白い紙・黒い輪郭・硬い影）に変えた。地下1階のサーバールームだけ、以前のピクセルの夜の雰囲気を残している。
- **1階の研究室**: 背景をコードで描き直し1120×720に縮めた（以前は1376×1100）。基本は「全体を見る」で、地図の右側に会話窓と案内板が別に付き、地図を隠さない。
- **新しい仲間**: インターンのシア（No.005、データ洗浄室）とインターンのモア（No.006、インターンラウンジ）が歩き回り、未公開のX1〜X3（No.007〜009）は右下の「??? 待機席」にシルエットだけで座っている（名前は ???、台詞は身振りだけ — キャラクターパックC9の予告ルール）。
- **インターン案内**: 上部の **🙋 インターン案内** ボタンか、スタートの案内板から選ぶ。シアは1階の研究エリア8か所を落ち着いて、モアはラウンジ・博士紹介・コンソール・エレベーター（B1サーバールーム、B2トレーニングルーム）・待機席・出口の7か所を優しく歩いて紹介する。文言は `index.html` の `TOURS`。
- **マンガのコマ**：実験事故のコマ6枚を全員が出るように描き直し(`assets/cuts/e1~e6_acc.webp`)、新しい実験を3つ追加した — e7 バッチ配膳のティータイム(モア)、e8 欠損値の大掃除(シア)、e9 未確認信号の受信(X1~X3)。大当たりのコマも `jack_all`・`e7_jack`・`e8_jack`・`e9_jack` に変わった。元のコマ(巨大ショウジョウバエのホログラム `cut4_fly`、`cut1_panic`、`cut2_robot`、`cut3_gpu`、集合写真 `group_large`)もそのまま使う — 同じ実験をするたびに元のコマと新しいコマが交互に出る(順番はブラウザに記憶)。コマ13枚は2026-11-11にGenspark で描き直した正式版に差し替えた(1440×810)。差し替えるときは同じ名前で上書きするだけでよい。コマ別の生成プロンプトは `assets/cuts/PROMPTS.md`。
- **地下2階 トレーニング室**：エレベーターで B2 が開く。リングで対戦カードを選ぶと審判(シア・モア、シア対モアの試合はショウジョウバエ)が開始の合図を送り、アバボットが得点板を担当し、X1~X3 が観客席で応援する。選手は博士・ハル・シア・モアで、それぞれ必殺技2つ + 誤差逆伝播法のカウンターを使う。戦績はブラウザに積み上がり、「戦績板」で見られる。サンドバッグも打てる。

## 2026-11-26 2階 · 助手ハルの3次元実験室
- エレベーターの **2F** が開いた(以前の「立ち入り禁止区域」)。2階を選ぶとエレベーターの演出の後、`haru3d.html` に入る。戻るときは画面上の **🛗 エレベーター · 1階へ**。
- `haru3d.html` — 床と壁がすべて x・y・z 座標のグリッドになった巨大な部屋(20 × 10 × 20)。実験台が座標上に5か所あり(空中の実験台を含む)、ハルが実験台の間を歩き回って実験する。部屋はドラッグで回せ、実験台を押すとハルのセリフ・座標・結果の数字・**実験に入る**が出る。床を押すと、ハルがその座標まで歩いていく。
- 初めて入ると、ハルの案内動画(`assets/haru3d/guide.mp4`、34秒無音)が一度流れ、その後は **▶ 案内動画** ボタンで再生できる(`haru3d.html#guide` で入ると毎回流れる)。
- 実験台の追加・公開：`haru3d.html` 上部の `STATIONS` で、その行の `open:true` と、タイトル・説明・数字・アドレスを記入する。ホームページの「助手ハルの3次元実験室」カード(ahnboat_lab_cover_status の `data/haru_lab.json`)と同じ回数番号を使う。
- 3D は three.js r128(cdnjs)と OrbitControls(jsdelivr)を読み込んで使う。今は韓国語のみ。

## 2026-11-14 サーバー室の当直
- 上部メニューの **🛡 サーバー室の当直を見る** を押すと、地下1階のサーバー室にすぐ降りる。
- サーバー室の地図の左下に、**当直一人**の12秒無音ループ動画が出る。サーバー室に入るたびにハル → シア → モアの順に変わり、順番はブラウザに記憶される。1階・地下2階では隠れる。
- 動画ファイルは [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) リポジトリ(GitHub Pages)から読み込む。動画を変えるときは、そのリポジトリの `loops/` のファイルを同じ名前で上書きするだけでよい。アドレスは `index.html` の `GUARD_BASE` の1行。

## フォルダ構成
- `index.html` — 研究室ページ(コードは触らなくてもよい)
- `projects.csv` — 完了 / 進行中 / 予定の作業一覧(エクセルで編集)
- `projects.html` — 作業進行ページ
- `ost/` — 空間ごとのOSTの音楽と順番表 `ost/ost.csv`
- `servers.csv` — 地下1階サーバー室のラック内容(別のrepoのアドレスを入れるとそちらのファイルを優先して読む)。今はコンテンツ現況ボード(ahnboat_lab_cover_status)の `data/servers.csv` を読む。ラック = 現況ボードの大分類。以前のリストは ahnboat_lab_town_floor_b01 にそのまま残っており、config.json のアドレスを戻せば復旧する。
- `research.json` — 博士の研究業績(GitHubページ、論文、特許、著書)
- `config.json` — 共有カウンターのアドレス、テレグラムボットのアドレス、博士の紹介リンク2つ
- `assets/` — キャラクターのポーズ(`pose/`、新メンバー25種を追加)、表情(`expr/`、9人 × 24種)、マンガのコマ(`cuts/`)、対戦の動作の線画(`fight/`、8コマずつ40枚) — すべて fruitfly-lab-expressions リポジトリ基準。以前のピクセルマップ(`map@2x.webp` など)はもう使わない
- `counter_apps_script.gs` — 訪問者の累計集計用のGoogleスプレッドシートのコード

## 研究業績を追加する (research.json)
GitHubで `research.json` を開き、鉛筆(編集)アイコンを押してから、同じグループ内の項目の1行をコピーして貼り付け、内容だけを変えればよい。

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

論文は `papers` グループに `date`・`title`・`venue`・`url` を入れる。カンマ(,)を忘れると、ページは組み込みの古いリストを表示するので、保存前に項目間のカンマを確認すること。一番上の `updated` の日付も変えてほしい。

## 作業の進行状況を変える (projects.csv)
ラボタウンと作業進行ページ(projects.html)はどちらも `projects.csv` 1つを読む。エクセルで開いて直し、**CSVで保存**してから GitHub にアップロードする(同じ名前で上書き)と、すぐに反映される。エクセルの標準の保存形式(韓国語ANSI)と UTF-8 の両方を読める。

| 列 | 使い方 |
|---|---|
| 状態 | `完了` / `進行中` / `予定`。空欄なら日付で自動判定(完了日を過ぎた → 完了、開始日より前 → 予定、その間 → 進行中) |
| カテゴリ | 自由に。ページ上のフィルターボタンが自動で作られる |
| プロジェクト名 | 必須。空の行はスキップされる |
| プロジェクトのリンク | あればタイトルがリンクになる |
| 開始日 / 完了日 | `2026-11-01`、`2026.11.01`、`2026/11/01` いずれも可。予定日でもよい |
| 担当 | `博士` / `助手` / `ショウジョウバエ研究員` / `アバボット` / `シア` / `モア`。ラボタウンでそのキャラクターがこの作業について話す(空欄なら博士) |
| 進捗率 | 0~100。空欄なら進行中の作業は開始日・完了日から自動計算 |
| 備考 | 自由メモ |
| プロジェクト名_en、_zh、_ja、_uz、_ru | 任意。空欄ならその言語でも韓国語のタイトルが表示される |

## テレグラムの助手ボット
今は「準備中」と表示される。ボットが開いたら `config.json` の `TELEGRAM_BOT_URL` に `https://t.me/ボットID` を入れる。ラボタウン上部のボタン、助手の場所、作業進行ページのボタンがすべてすぐつながるようになる。

## 訪問者全体のクリック・事故件数を累計する
今は訪問者それぞれのブラウザの中だけで累計される。全訪問者の合計を積み上げるには：
1. Googleスプレッドシートを新規作成し、[拡張機能] → [Apps Script] を開く。
2. `counter_apps_script.gs` の内容を貼り付けて保存する。
3. [デプロイ] → [新しいデプロイ] → ウェブアプリ / 実行ユーザー: 自分 / アクセス: 全員 → デプロイ。
4. 出てきたアドレス(…/exec)を `config.json` の `COUNTER_URL` に入れる。

シートの `log` タブに、実験の時刻・種類・出力レベル・結果(成功/事故/大当たり)が1行ずつたまっていく。すでにデプロイしたスクリプトがある場合は、新しいコードに差し替えてから [デプロイを管理] で新しいバージョンとして再デプロイすること。

## 言語
韓国語が基本で、上・下の言語選択欄から English、中文、日本語、Oʻzbekcha、Русский に変えられる。アドレスの末尾に `#en`、`#ja` のように付けると、その言語で直接開く。

## エレベーター · 地下1階 サーバー室
研究室の出入口(下側の両開きのドア)から出ると、エレベーターホールがある。エレベーターは1階研究室の右上の壁にある。選べる階は1階(研究室)・地下1階(サーバー室)・地下2階(トレーニング室)で、屋上・3階・2階・地下3~4階は「立ち入り禁止区域」と表示される。サーバー室の「異世界ダンジョン」の入口も立ち入り禁止。

Các giá đỡ máy chủ (10 giá) được đặt tên theo **thứ tự danh mục trong CSV**, và các dòng cùng danh mục sẽ trở thành nội dung của giá đó. Nếu có ít hơn 10 danh mục thì các giá còn lại sẽ là "giá trống", và từ giá thứ 11 trở đi sẽ không được hiển thị.

| 列 | 使い方 |
|---|---|
| カテゴリ | ラックの名前。最初に出てきた順にRACK 01~10に割り当てられる |
| タイトル | 必須 |
| 内容紹介 | 1~2文。アドレス(https://…)を入れると自動でリンクになる |
| ハッシュタグ | `#機械学習 #回帰` のようにスペースで区切る(# を付けなくても付けてくれる) |
| 作成日 | `2025-07`、`2025-07-01`、`2025` など自由 |
| 備考 | 自由。アドレスを入れるとリンクになる |

### サーバー室の内容の翻訳(任意)
言語ごとの列を追加すると、その言語で見たときにその欄が表示され、空欄なら韓国語がそのまま見える。列名は `元の列名_言語コード` の形式。

- 言語コード：`en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 例：`カテゴリ_en`、`タイトル_en`、`内容紹介_en`、`ハッシュタグ_en`、`備考_en`、`タイトル_ja` …
- カテゴリの翻訳は、そのカテゴリの最初の行だけに書いてもラック名に適用される。
- 順番は関係ないが、基本の6列(カテゴリ~備考)の後ろに付けることを勧める。

今入っている27件は、5言語すべての翻訳が埋まっている。新しい項目を追加するとき翻訳欄を空けておくと、その項目だけ韓国語で表示される。

### 別のrepoで管理する
1. 新しいリポジトリ(例：`floor_b01`)を Public で作り、`servers.csv` をアップロードする。
2. リポジトリで servers.csv を開き、**Raw** ボタンを押して出てきたアドレスをコピーする。例：`https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. ラボタウンのリポジトリの `config.json` で、`SERVER_CSV_URL` にそのアドレスを入れる。
以後はサーバー室のリポジトリの servers.csv を直すだけでラボタウンに反映される(GitHubのキャッシュのため最大5分ほどかかることがある)。アドレスを空にしておく、または読み込みに失敗すると、ラボタウンのフォルダの servers.csv が代わりに読まれる。

## OST（空間ごとのBGM）
1階の研究室、地下1階のサーバー室、地下2階のトレーニング室(`B2`)はそれぞれ再生リストを持ち、順番に再生して最後の曲が終わると最初に戻る。エレベーターで階を移ると音楽がなめらかに切り替わる。ブラウザの規則上、訪問者が **♪ OSTをつける** を押すまで音は鳴らず、一度つけると次の訪問で最初のクリックと一緒にまた再生される。

1. 音楽ファイル(mp3推奨、1曲5MB以下)を `ost/` フォルダにアップロードする。
2. `ost/ost.csv` に1行ずつ書く。

| 列 | 使い方 |
|---|---|
| 空間 | `1F`(研究室) · `B1`(サーバー室) · `B2`(トレーニング室)。後で階が開いたら、その階のコードを使えばよい |
| 順番 | 1, 2, 3… 小さい数から再生 |
| タイトル | 画面に「再生中」として表示される名前 |
| ファイル | `ost/` の中のファイル名。ほかの場所のフルアドレス(https://…)も可 |
| 備考 | 自由メモ |

今入っている5曲(Night Lab Shift、Coffee Break Loop、Server Hum、Rack Lights、Ring Bell Rumble)は試験用に自作した短いチップチューンなので、自由に変えてよい。別のリポジトリに音楽を置くには、`config.json` の `OST_PLAYLIST_URL` にそのリポジトリの ost.csv のアドレスを入れればよく、ファイル名はその ost.csv の場所を基準に探される。

## 表情 (fruitfly-lab-expressions)
キャラクター9人(博士・ハル・ショウジョウバエ・アバボット・シア・モア・X1~X3)× 表情24種(E01~E24)を、会話ウィンドウと頭上の吹き出しで使う。X1~X3は描かれた表情が9種だけなので、残り15種は近い表情を借りて使う。
- 会話するたびに、セリフに合った表情に肖像が変わり、頭の上に同じ表情の吹き出しが出る。
- 会話ウィンドウの **😀 表情24種** ボタンで表情すべてを見られ、押すとその表情のセリフを言う(6言語)。
- 研究員を **素早く3回** 押すと、角・すねた・うろたえ・ぼー然・滝の涙のいずれかで反応する。
- 実験のカウントダウン中は緊張の表情、事故のときは衝撃・滝の涙、大当たりのときはキラキラ目、成功のときは喜びの表情が出る。
- じっとしていても、ときどき研究員の頭の上に、考え中・眠い・ぼー然などの表情が浮かぶ。

表情リポジトリの絵を変えるには、`assets/expr/{キャラクター}_{E番号}.webp`(肖像)と `{キャラクター}_{E番号}_f.webp`(顔)を同じ名前で差し替えればよい。キャラクターのキー：doc(博士) · asst(助手ハル) · fly(ショウジョウバエ) · robo(アバボット · AbaBot) · sia(シア) · moa(モア) · x1~x3(未公開)。

---

<a id="uz"></a>

# Ahn-boat Lab Town — yangilash usuli

## 2026-11-11 qayta tuzilishi xulosasi
- **Muhit**: uy sahifasi (ahnboat.xyz) bilan bir xil oq komiks uslubi (oq qogʻoz · qora kontur · qattiq soya) ga oʻtkazildi. Faqat B1 server xonasi eski piksel tungi muhitini saqlaydi.
- **1-qavat laboratoriya**: fonni kod bilan qaytadan chizib, 1120×720 ga kichraytirdik (avval 1376×1100 edi). Odatiy holat — «butun koʻrinish»; xaritaning oʻng tomoniga suhbat oynasi va yoʻriqnoma taxtasi alohida qoʻshilgan, shuning uchun xaritani yopmaydi.
- **Yangi aʼzolar**: stajyor Sia (No.005, maʼlumot yuvish xonasi) va stajyor Moa (No.006, stajyorlar xonasi) aylanib yuradi, nomaʼlum X1–X3 (No.007–009) oʻng pastdagi “??? kutish joyi”da faqat siluet boʻlib oʻtiradi (ismi ???, nutqi faqat imo-ishora — C9 oldindan xabar qoidasi).
- **Stajyor yoʻriqnomasi**: yuqoridagi **🙋 Stajyor yoʻriqnomasi** tugmasi yoki boshlangʻich axborot taxtasidan tanlanadi. Sia 1-qavatdagi 8 ta tadqiqot zonasini xotirjam, Moa xonalar, doktor haqida, konsol, lift (B1 server xonasi, B2 mashgʻulot xonasi), kutish joyi va chiqish — 7 ta joyni mehr bilan aylanib tushuntiradi. Matnlar `index.html` dagi `TOURS` da.
- **Komik kadrlar**: 6 ta eksperiment falokat kadrlari butun oila ishtirokida qayta chizildi (`assets/cuts/e1~e6_acc.webp`), va 3 ta yangi eksperiment hamda kadr qoʻshildi — e7 guruh xizmati choyi (Moa), e8 yoʻqolgan maʼlumotlarni tozalash (Sia), e9 nomaʼlum signal qabul qilish (X1~X3). Jackpot kadrlari ham `jack_all`, `e7_jack`, `e8_jack`, `e9_jack` boʻldi. Asl kadrlar (katta meva pashshasi golografiyasi `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, guruh surati `group_large`) ham saqlanadi — har gal oʻsha eksperiment oʻtkazilganda asl va yangi kadrlar navbatma-navbat chiqadi (tartib brauzerda eslab qolinadi). 13 kadr 2026-11-11 kuni Genspark bilan qayta chizilgan rasmiy tasvirlarga almashtirildi (1440×810). Almashtirish uchun bir xil nom bilan ustiga yozish kifoya. Kadrlar boʻyicha yaratish promptlari: `assets/cuts/PROMPTS.md`.
- **Yer osti 2-qavat mashgʻulot zali**: liftda B2 ochildi. Ringda jangchilarni tanlaganda hakam (Sia va Moa; Sia va Moa oʻrtasidagi jang meva pashshasi bilan) start belgisini beradi, AbaBot hisob taxtasini boshqaradi, X1~X3 tomoshabinlar oʻrindigʻida qoʻllab-quvvatlaydi. Ishtirokchilar — Doktor, Haru, Sia va Moa; har biri 2 ta maxsus zarba va teskari tarqalish qarshi hujumidan foydalanadi. Natijalar brauzerda yigʻiladi va «Natijalar taxtasi»da koʻriladi. Qopchali sport yuklamasini ham bajarish mumkin.

## 2026-11-26 2-qavat · yordamchi Haruning 3D laboratoriyasi
- Liftdagi **2F** ochildi (avval «Kirish taqiqlangan hudud» edi). 2-qavatni tanlasangiz, lift animatsiyasidan soʻng `haru3d.html` ochiladi. Orqaga qaytish uchun ekran tepasidagi **🛗 Lift · 1-qavatga**.
- `haru3d.html` — pol va devorlari toʻliq x·y·z koordinata panjarasidan iborat katta xona (20 × 10 × 20). Koordinatalarda 5 ta laboratoriya stoli bor (havodagisi ham kiradi), Haru stollar orasida yurib tajriba oʻtkazadi. Xonani sudrab aylantirish mumkin; stolni bosganda Haruning replikasi, koordinatalari, natija raqamlari va **Tajribaga kirish** tugmasi chiqadi. Polni bosganda Haru oʻsha koordinataga boradi.
- Birinchi kirganda Haruning qoʻllanma videosi (`assets/haru3d/guide.mp4`, 34 soniya, ovozsiz) bir marta chiqadi; keyin **▶ Qoʻllanma videosi** tugmasi bilan qayta koʻriladi (`haru3d.html#guide` manzili bilan kirilsa, har doim chiqadi).
- Laboratoriya stolini qoʻshish va ochish: `haru3d.html` boshidagi `STATIONS` roʻyxatida shu qatorda `open:true` ni qoʻying va sarlavha, tavsif, raqamlar hamda manzilni toʻldiring. Bosh sahifadagi «Yordamchi Haruning 3D laboratoriyasi» kartochkasi (ahnboat_lab_cover_status `data/haru_lab.json`) bilan bir xil raqamni ishlating.
- 3D uchun three.js r128 (cdnjs) va OrbitControls (jsdelivr) yuklanadi. Hozircha faqat koreys tilida.

## 2026-11-14 serverxona navbatchiligi
- Yuqori menyudagi **🛡 Serverxona navbatchiligini koʻrish** tugmasini bossangiz, yer osti 1-qavatdagi serverxonaga darhol tushasiz.
- Serverxona xaritasining chap pastki burchagida **navbatchilardan birining** 12 soniyali ovozsiz takrorlanuvchi videosi chiqadi. Serverxonaga har kirganda Haru → Sia → Moa tartibida almashadi; tartib brauzerda eslab qolinadi. 1-qavat va 2-qavat yer osti zalida esa yashirinadi.
- Video fayllari [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) omboridan (GitHub Pages) yuklanadi. Videoni almashtirish uchun shu ombordagi `loops/` fayllarini bir xil nom bilan ustiga yozing. Manzil — `index.html` dagi `GUARD_BASE` qatori.

## Papka tuzilishi
- `index.html` — laboratoriya sahifasi (kodga tegish shart emas)
- `projects.csv` — tugallangan / jarayondagi / rejalashtirilgan ishlar roʻyxati (Excelda tahrirlanadi)
- `projects.html` — ishlar jarayoni sahifasi
- `ost/` — joylar boʻyicha OST musiqalari va tartib jadvali `ost/ost.csv`
- `servers.csv` — 1-qavat yer osti serverxonasidagi rak mazmuni (alohida ombor manzili kiritilsa, oʻsha fayl ustun oʻqiladi). Hozir maʼlumot holati jadvali (ahnboat_lab_cover_status) dagi `data/servers.csv` oʻqiladi. Rak = jadvaldagi katta kategoriya. Eski roʻyxat ahnboat_lab_town_floor_b01 da saqlangan, config.json manzilini qaytarsangiz tiklanadi.
- `research.json` — doktorning ilmiy natijalari (GitHub sahifalari, maqolalar, patentlar, kitoblar)
- `config.json` — umumiy hisoblagich manzili, Telegram bot manzili, doktor haqida 2 ta havola
- `assets/` — personajlar pozalari (`pose/`, 25 ta yangi oila aʼzosi qoʻshildi), ifodalar (`expr/`, 9 kishi × 24 ta), komik kadrlar (`cuts/`), jang harakat chizgilari (`fight/`, har biri 8 kadrdan 40 ta rasm) — hammasi fruitfly-lab-expressions ombori asosida. Eski piksel xaritasi (`map@2x.webp` va boshqalar) endi ishlatilmaydi
- `counter_apps_script.gs` — tashrif buyuruvchilarning umumiy hisobi uchun Google Sheets kodi

## Ilmiy natija qoʻshish (research.json)
GitHubda `research.json` ni oching, qalam (tahrirlash) belgisini bosing, bir guruhdagi yozuv satrini nusxalab qoʻying va faqat mazmunini oʻzgartiring.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Maqola `papers` guruhiga `date`, `title`, `venue`, `url` bilan qoʻshiladi. Vergulni (,) unutsangiz, sahifa ichki eski roʻyxatni koʻrsatadi — saqlashdan oldin yozuvlar orasidagi vergulni tekshiring. Yuqoridagi `updated` sanasini ham yangilang.

## Ishlar jarayoni holatini oʻzgartirish (projects.csv)
Laboratoriya xaritasi va ishlar jarayoni sahifasi (projects.html) ikkalasi ham bitta `projects.csv` faylini oʻqiydi. Uni Excelda oching, tahrirlang va **CSV sifatida saqlang**, soʻng GitHubga yuklang (bir xil nom bilan ustiga yozing) — darhol aks etadi. Excelning standart saqlash turi (koreys ANSI) va UTF-8 ikkalasi ham oʻqiladi.

| Ustun | Qanday toʻldirish |
|---|---|
| Holat | `Tugallangan` / `Jarayonda` / `Rejalashtirilgan`. Bo'sh qoldirilsa sanaga qarab avtomatik aniqlanadi (tugash sanasi o'tgan → Tugallangan, boshlanishdan oldin → Rejalashtirilgan, oraliqda → Jarayonda) |
| Kategoriya | Erkin. Sahifa tepasida filtr tugmalari avtomatik paydo boʻladi |
| Loyiha nomi | Majburiy. Boʻsh satrlar oʻtkazib yuboriladi |
| Loyiha havolasi | Boʻlsa, sarlavha havolaga aylanadi |
| Boshlanish / tugash sanasi | `2026-11-01`, `2026.11.01`, `2026/11/01` — hammasi mumkin. Rejalashtirilgan sana boʻlsa ham boʻladi |
| Masʼul | `Doktor` / `Yordamchi` / `Meva pashshasi tadqiqotchisi` / `AbaBot` / `Sia` / `Moa`. Labtaunda shu personaj bu ishni aytadi (bo'sh bo'lsa Doktor) |
| Bajarilishi | 0–100. Boʻsh qoldirilsa, jarayondagi ishlar uchun boshlanish va tugash sanasidan hisoblanadi |
| Izoh | Erkin eslatma |
| Loyiha nomi_en, _zh, _ja, _uz, _ru | Ixtiyoriy. Boʻsh boʻlsa, oʻsha tilda ham koreyscha sarlavha koʻrinadi |

## Telegram yordamchi boti
Hozircha «Tayyorlanmoqda» deb koʻrinadi. Bot ochilganda `config.json` dagi `TELEGRAM_BOT_URL` ga `https://t.me/bot_id` ni qoʻying. Laboratoriya tepasidagi tugma, yordamchi oʻrni va ishlar sahifasidagi tugmalar darhol bogʻlanadi.

## Tashrif buyuruvchilarning umumiy bosish va falokat sonini yigʻish
Hozir har bir tashrif buyuruvchining oʻz brauzerida yigʻiladi. Barcha tashrif buyuruvchilarning yigʻindisini saqlash uchun:
1. Yangi Google Sheets yarating va [Kengaytmalar] → [Apps Script] ni oching.
2. `counter_apps_script.gs` mazmunini qoʻyib, saqlang.
3. [Joylashtirish] → [Yangi joylashtirish] → Veb ilova / Ijrochi: men / Kirish: hamma → Joylashtirish.
4. Chiqqan manzilni (…/exec) `config.json` dagi `COUNTER_URL` ga qoʻying.

Sheets dagi `log` varaqida eksperiment vaqti, turi, chiqish darajasi va natija (muvaffaqiyat / falokat / jackpot) har bir qator boʻlib yigʻiladi. Agar skript oldin joylashtirilgan boʻlsa, yangi kod bilan almashtirib, [Joylashtirishni boshqarish] da yangi versiyani qayta joylashtiring.

## Til
Asosiy til koreyscha. Yuqori va pastki til tanlovidan English, 中文, 日本語, Oʻzbekcha, Русский ni tanlash mumkin. Manzil oxiriga `#en`, `#ja` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.

## Lift · yer osti 1-qavat serverxonasi
Laboratoriya chiqish eshiklaridan (pastki qoʻsh eshik) chiqsangiz, lift holi bor. Lift 1-qavat laboratoriyasining oʻng yuqori devorida. Tanlash mumkin boʻlgan qavatlar: 1-qavat (laboratoriya), yer osti 1-qavat (serverxona), yer osti 2-qavat (mashgʻulot zali); tom, 3-qavat, 2-qavat, yer osti 3–4 qavatlar «Kirish taqiqlangan hudud» sifatida koʻrsatiladi. Serverxonadagi «Boshqa olam zindoni» kirish joyi ham taqiqlangan.

Các giá đỡ máy chủ (10 giá) được đặt tên theo **thứ tự danh mục trong CSV**, và các dòng cùng danh mục sẽ trở thành nội dung của giá đó. Nếu có ít hơn 10 danh mục thì các giá còn lại sẽ là "giá trống", và từ giá thứ 11 trở đi sẽ không được hiển thị.

| Ustun | Qanday toʻldirish |
|---|---|
| Kategoriya | Rak nomi. Birinchi uchragan tartibda RACK 01–10 ga beriladi |
| Sarlavha | Majburiy |
| Mazmun tavsifi | Bir-ikki gap. Manzil (https://…) yozsangiz, avtomatik havolaga aylanadi |
| Xeshteglar | `#mashinaviy_o'rganish #regressiya` kabi bo'shliq bilan ajrating (# siz yozsangiz ham ulab beriladi) |
| Yaratilgan sana | `2025-07`, `2025-07-01`, `2025` va hokazo — erkin |
| Izoh | Erkin. Manzil yozsangiz, havolaga aylanadi |

### Serverxona mazmuni tarjimasi (ixtiyoriy)
Har bir til uchun ustun qoʻshsangiz, oʻsha tilda koʻrilganda shu katak koʻrsatiladi; boʻsh boʻlsa, koreyscha asl matn koʻrinadi. Ustun nomi `asl ustun nomi_tilkodi` shaklida.

- Til kodlari: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Masalan: `kategoriya_en`, `sarlavha_en`, `tavsif_en`, `teglar_en`, `izoh_en`, `sarlavha_ja` …
- Kategoriya tarjimasini oʻsha kategoriyaning faqat birinchi satriga yozsangiz ham, rak nomiga qoʻllanadi.
- Tartibi ahamiyatsiz, lekin asosiy 6 ustun (kategoriya–izoh) dan keyin qoʻshish tavsiya etiladi.

Hozirgi 27 ta yozuvning barchasi 5 tilda tarjima qilingan. Yangi yozuv qoʻshganda tarjima katakchasini boʻsh qoldirsangiz, faqat oʻsha yozuv koreyscha koʻrinadi.

### Alohida omborda boshqarish
1. Yangi ombor yarating (masalan, `floor_b01`), Public qilib `servers.csv` ni yuklang.
2. Omborda servers.csv ni oching va **Raw** tugmasini bosib chiqqan manzilni nusxalang. Masalan: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Laboratoriya ombori `config.json` dagi `SERVER_CSV_URL` ga shu manzilni qoʻying.
Shundan keyin faqat serverxona omboridagi servers.csv ni tahrirlasangiz, laboratoriyada aks etadi (GitHub keshi tufayli 5 daqiqagacha kechikishi mumkin). Manzilni boʻsh qoldirsangiz yoki oʻqib boʻlmasa, laboratoriya papkasidagi servers.csv oʻqiladi.

## OST (joylar boʻyicha fon musiqasi)
1-qavat laboratoriyasi, yer osti 1-qavat serverxonasi va yer osti 2-qavat mashgʻulot zali (`B2`) har biri oʻz ijro roʻyxatiga ega; tartib bilan ijro etiladi, oxirgi qoʻshiq tugagach boshidan boshlanadi. Liftda qavat almashganda musiqa silliq almashadi. Brauzer qoidasiga koʻra, ovoz chiqishi uchun tashrif buyuruvchi **♪ OST ni yoqish** tugmasini bosishi kerak; bir marta yoqilgan boʻlsa, keyingi tashrifda birinchi bosish bilan qayta ijro etiladi.

1. Musiqa fayllarini (mp3 tavsiya etiladi, har bir qoʻshiq 5MB dan oshmasin) `ost/` papkasiga yuklang.
2. `ost/ost.csv` ga har bir qatorni yozing.

| Ustun | Qanday toʻldirish |
|---|---|
| Joy | `1F` (laboratoriya) · `B1` (serverxona) · `B2` (mashgʻulot zali). Keyinchalik yangi qavat ochilsa, oʻsha qavat kodini ishlating |
| Tartib | 1, 2, 3… kichik raqamdan boshlab ijro etiladi |
| Sarlavha | Ekranda «Hozir ijro etilmoqda» sifatida koʻrinadigan nom |
| Fayllar | `ost/` papkasidagi fayl nomi. Boshqa joydagi toʻliq manzil (https://…) ham mumkin |
| Izoh | Erkin eslatma |

Hozirgi 5 ta qoʻshiq (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) sinov uchun oʻzimiz yasagan qisqa chiptyun — istalgancha almashtirishingiz mumkin. Musiqani boshqa omborda saqlash uchun `config.json` dagi `OST_PLAYLIST_URL` ga oʻsha omborning ost.csv manzilini qoʻying; fayl nomlari shu ost.csv joyiga nisbatan topiladi.

## Ifodalar (fruitfly-lab-expressions)
9 ta personaj (doktor, Haru, meva pashshasi, AbaBot, Sia, Moa, X1~X3) × 24 ta ifoda (E01~E24) suhbat oynasida va bosh ustidagi nutq pufakchalarida ishlatiladi. X1~X3 uchun faqat 9 ta ifoda chizilgan, qolgan 15 tasi yaqin ifodalardan olinadi.
- Har bir suhbatda replikaga mos ifoda bilan portret almashadi va bosh ustida ham shu ifodali pufakcha chiqadi.
- Suhbat oynasidagi **😀 24 ta ifoda** tugmasi bilan barcha ifodalarni koʻrasiz; bosganda oʻsha ifodaning replikasi aytiladi (6 tilda).
- Tadqiqotchini **tez uch marta** bossangiz, shoxli / gʻazablangan / hayron / bemor / sharsharali koʻz tomchisi ifodalaridan biri bilan javob beradi.
- Eksperiment sanashida keskin ifoda, falokatda zarba va sharsharali koʻz yoshi, jackpotda yorqin koʻz, muvaffaqiyatda xursand ifoda chiqadi.
- Hech narsa qilmasangiz ham, tadqiqotchi bosh ustida ba'zan fikr, uyquchanlik yoki hayron ifodali pufakcha paydo boʻladi.

Ifodalar omboridagi rasmni almashtirish uchun `assets/expr/{personaj}_{E raqami}.webp` (portret) va `{personaj}_{E raqami}_f.webp` (yuz) ni bir xil nom bilan almashtiring. Personaj kalitlari: doc (doktor) · asst (yordamchi Haru) · fly (meva pashshasi) · robo (AbaBot) · sia (Sia) · moa (Moa) · x1~x3 (Sir).

---

<a id="ru"></a>

# Ahn-boat Lab Town — как обновлять

## Сводка переделки от 2026-11-11
- **Атмосфера**: переведено в белый комикс как на главной странице ahnboat.xyz (белая бумага · чёрный контур · резкие тени). Только серверная на цокольном 1 этаже сохраняет старую пиксельную ночную атмосферу.
- **Лаборатория на 1 этаже**: фон перерисован кодом и уменьшен до 1120×720 (было 1376×1100). По умолчанию «весь обзор»; окно диалога и табличка справа от карты, карта не закрывается.
- **Новые члены**: стажёрка Сия (№005, комната очистки данных) и стажёрка Моа (№006, стажёрский лаунж) ходят по лаборатории; скрытые X1–X3 (№007–009) сидят силуэтами в «??? зоне ожидания» справа внизу (имя ???, реплики только жесты — правило предварительного показа персонажа C9).
- **Экскурсия стажёров**: кнопка **🙋 Экскурсия** вверху или табличка на старте. Сия спокойно проводит по 8 местам исследовательской зоны 1 этажа, Моа дружелюбно — по 7 местам: лаунж, о докторе, консоль, лифт (B1 серверная, B2 спортзал), зона ожидания и выход. Тексты — `TOURS` в `index.html`.
- **Комикс-кадры**: шесть кадров аварийных экспериментов перерисованы так, чтобы в них участвовали все обитатели (`assets/cuts/e1~e6_acc.webp`), а также добавлены три новых эксперимента с кадрами — e7 чаепитие с пакетным сервингом (Моа), e8 генеральная уборка пропущенных значений (Сия), e9 приём неопознанного сигнала (X1~X3). Кадры джекпота тоже заменены на `jack_all`, `e7_jack`, `e8_jack`, `e9_jack`. Прежние кадры (голограмма гигантской дрозофилы `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, групповое фото `group_large`) тоже остаются в деле: при каждом запуске одного и того же эксперимента старый и новый кадры чередуются (порядок запоминается в браузере). 13 кадров 2026-11-11 заменены окончательными рисунками, перерисованными в Genspark (1440×810). Чтобы заменить, достаточно перезаписать файл с тем же именем. Промпты генерации по каждому кадру — в `assets/cuts/PROMPTS.md`.
- **Спортзал, 2-й подвал B2**: при открытии лифта появляется B2. Выберите пару на ринге: судьи (Сия и Моа; матч Сия против Моа — дрозофила) дают старт, АбаБот ведёт табло, X1~X3 болеют с трибун. Бойцы — Доктор, Хару, Сия и Моа, у каждого по 2 коронных приёма и контрудар обратного распространения ошибки. Результаты копятся в браузере и смотрятся на «Табло результатов». Можно бить и грушу.

## 2026-11-26 2-й этаж · трёхмерная лаборатория ассистента Хару
- В лифте открылся **2F** (раньше — «зона доступа запрещена»). Выберите 2-й этаж: после анимации лифта откроется `haru3d.html`. Чтобы вернуться, нажмите наверху **🛗 Лифт · на 1 этаж**.
- `haru3d.html` — огромная комната (20 × 10 × 20), где пол и стены — координатная сетка x·y·z. На координатах расположены 5 лабораторных столов (включая висящий в воздухе), и Хару ходит между ними, проводя эксперименты. Комнату можно вращать мышью, нажатие на стол показывает метаболизм Хару, координаты, числовые результаты и кнопку **Начать эксперимент**. Нажатие на пол отправляет Хару к этим координатам.
- При первом входе один раз показывается обучающее видео Хару (`assets/haru3d/guide.mp4`, 34 секунды без звука), потом его можно пересмотреть кнопкой **▶ Обучающее видео** (при входе через `haru3d.html#guide` оно показывается всегда).
- Добавление и открытие столов: в `STATIONS` в начале `haru3d.html` укажите `open:true` для нужной строки и заполните название, описание, цифры и адрес. Используйте тот же номер выпуска, что на карточке «3D-лаборатория ассистента Хару» на главной (`data/haru_lab.json` статуса контента).
- Для 3D используются three.js r128 (cdnjs) и OrbitControls (jsdelivr). Пока доступен только корейский язык.

## 2026-11-14 дежурство в серверной
- Нажмите в верхнем меню **🛡 Смотреть дежурство в серверной**, и вы сразу спуститесь в серверную на 1-м подвальном этаже.
- В левом нижнем углу карты серверной появляется 12-секундное беззвучное зацикленное видео **одного дежурного**. Каждый раз при входе в серверную очередь меняется: Хару → Сия → Моа, порядок запоминается в браузере. На 1-м этаже и в спортзале B2 видео скрыто.
- Видеофайлы загружаются из репозитория [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Чтобы заменить видео, перезапишите файлы в папке `loops/` того репозитория под теми же именами. Адрес задаётся одной строкой `GUARD_BASE` в `index.html`.

## Структура папок
- `index.html` — страница лаборатории (код трогать не обязательно)
- `projects.csv` — список завершённых / текущих / запланированных работ (редактируется в Excel)
- `projects.html` — страница хода работ
- `ost/` — музыка по зонам и список `ost/ost.csv`
- `servers.csv` — содержимое стоек серверной на 1-м подвальном этаже (если указать адрес другого repo, файл будет читаться оттуда в первую очередь). Сейчас читается `data/servers.csv` из табло статуса контента (ahnboat_lab_cover_status). Стойка = крупная категория табло. Старый список остаётся в ahnboat_lab_town_floor_b01; чтобы вернуть его, достаточно вернуть адрес в config.json.
- `research.json` — научные достижения доктора (страницы GitHub, статьи, патенты, книги)
- `config.json` — адреса общего счётчика, адрес Telegram-бота и две ссылки на биографию доктора
- `assets/` — позы персонажей (`pose/`, добавлено 25 новых членов семьи), выражения (`expr/`, 9 человек × 24), комиксы (`cuts/`), линейные рисунки боя (`fight/`, по 8 кадров, всего 40) — все по репозиторию fruitfly-lab-expressions. Старые пиксельные карты (`map@2x.webp` и др.) больше не используются
- `counter_apps_script.gs` — код Google Таблицы для общего подсчёта посетителей

## Как добавить научное достижение (research.json)
Откройте `research.json` на GitHub, нажмите значок карандаша (редактирование), скопируйте строку одной записи из того же блока, вставьте и поменяйте только содержимое.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Статьи добавляются в блок `papers` с полями `date`, `title`, `venue`, `url`. Если пропустить запятую (,), страница покажет старый встроенный список, поэтому перед сохранением проверьте запятые между записями. Не забудьте обновить дату `updated` вверху.

## Как изменить ход работ (projects.csv)
И лабораторный город, и страница хода работ (projects.html) читают один файл `projects.csv`. Откройте его в Excel, отредактируйте, **сохраните как CSV** и загрузите на GitHub (перезаписав файл под тем же именем) — изменения сразу появятся. Читаются оба варианта сохранения: ANSI (по умолчанию в Excel) и UTF-8.

| Столбец | Как заполнять |
|---|---|
| Статус | `Завершено` / `В процессе` / `Запланировано`. Если оставить пустым, статус определяется по датам (дата окончания прошла → Завершено, до даты начала → Запланировано, между ними → В процессе) |
| Категория | Свободный текст. Кнопки фильтров над страницей создаются автоматически |
| Название проекта | Обязательно. Пустые строки пропускаются |
| Ссылка проекта | Если указана, название становится ссылкой |
| дата начала / завершения | Подходят `2026-11-01`, `2026.11.01`, `2026/11/01`. Можно указывать и плановую дату |
| Исполнитель | `Доктор` / `Ассистент` / `Исследователь-дрозофила` / `АбаБот` / `Сия` / `Моа`. В Lab Town этот персонаж говорит об этой работе (если пусто, по умолчанию Доктор) |
| Прогресс | 0–100. Если пусто, для текущих работ считается автоматически по датам начала и завершения |
| Примечание | Свободная заметка |
| название_en, _zh, _ja, _uz, _ru | Необязательно. Если пусто, на этом языке показывается корейское название |

## Telegram-бот-помощник
Пока отображается «В разработке». Когда бот откроется, укажите в `config.json` в `TELEGRAM_BOT_URL` адрес `https://t.me/имя_бота`. Кнопки в верхней части лабоуголка, место ассистента и кнопки на странице хода работ сразу станут рабочими ссылками.

## Как накапливать общее число кликов и происшествий по всем посетителям
Сейчас данные копятся только в браузере каждого посетителя. Чтобы собрать сумму по всем посетителям:
1. Создайте новую Google Таблицу и откройте [Расширения] → [Apps Script].
2. Вставьте содержимое `counter_apps_script.gs` и сохраните.
3. [Развернуть] → [Новое развертывание] → веб-приложение / выполнять от имени: я / доступ: все → развернуть.
4. Полученный адрес (…/exec) вставьте в `COUNTER_URL` в `config.json`.

На вкладке `log` таблицы построчно записываются время опыта, тип, уровень вывода и результат (успех / происшествие / джекпот). Если скрипт уже развёрнут, вставьте новый код и переразверните, выбрав новую версию в [Управление развертываниями].

## Язык
По умолчанию — корейский, язык можно выбрать в верхнем и нижнем меню: English, 中文, 日本語, Oʻzbekcha, Русский. Если добавить к адресу `#en`, `#ja` и т. п., страница откроется сразу на этом языке.

## Лифт · серверная на 1-м подвальном этаже
Выйдя из лаборатории через нижние двойные двери, вы попадёте в лифтовый холл. Лифт находится на верхней правой стене лаборатории на 1-м этаже. Доступные этажи: 1-й (лаборатория), 1-й подвальный (серверная), 2-й подвальный (спортзал). Крыша, 3-й, 2-й этажи и подвалы 3–4 отмечены как «зона доступа запрещена». Вход в «изекайский подземелье» в серверной тоже закрыт.

Десять стоек в серверной получают названия **в порядке категорий из CSV**, а строки той же категории становятся содержимым этой стойки. Если категорий меньше десяти, лишние стойки остаются «пустыми», а начиная с одиннадцатой не отображаются.

| Столбец | Как заполнять |
|---|---|
| Категория | Название стойки. Назначается в порядке первого появления: RACK 01–10 |
| название | обязательно |
| описание | Одно-два предложения. Если указать адрес (https://…), он станет ссылкой автоматически |
| теги | Разделяйте пробелами, например `#машинное_обучение #регрессия` (можно писать без #, он добавится автоматически) |
| Дата создания | Свободный формат: `2025-07`, `2025-07-01`, `2025` и т. п. |
| Примечание | Свободный текст. Если указать адрес, он станет ссылкой |

### Перевод содержимого серверной (необязательно)
Если добавить столбцы для каждого языка, на этом языке покажется соответствующее значение; если пусто — останется корейский текст. Название столбца имеет вид `исходное_название_код_языка`.

- Коды языков: `en` (English) · `zh` (中文) · `ja` (日本語) · `uz` (Oʻzbekcha) · `ru` (Русский)
- Например: `Категория_en`, `Название_en`, `Описание_en`, `Хэштег_en`, `Примечание_en`, `Название_ja` …
- Перевод категории достаточно указать в первой строке этой категории — он применится к названию стойки.
- Порядок столбцов не важен, но желательно добавлять их после базовых шести (категория … примечание).

В текущих 27 записях переводы на все 5 языков заполнены. Если при добавлении новой записи оставить поля перевода пустыми, эта запись будет показана только по-корейски.

### Как вести в отдельном репозитории
1. Создайте новый репозиторий (например, `floor_b01`) как Public и загрузите туда `servers.csv`.
2. Откройте servers.csv в репозитории и нажмите **Raw**, затем скопируйте полученный адрес. Например: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. В `config.json` репозитория лаборатории в `SERVER_CSV_URL` вставьте этот адрес.
После этого достаточно редактировать servers.csv в репозитории серверной — изменения появятся в лабоуголке (из-за кэша GitHub это может занять до 5 минут). Если адрес пуст или файл не читается, вместо него будет читаться servers.csv из папки лабоуголка.

## OST (фоновая музыка по зонам)
У 1-го этажа (лаборатория), подвала 1 (серверная) и подвала 2 (спортзал, `B2`) есть свои плейлисты: треки играют по порядку, а после последнего всё начинается сначала. При переходе между этажами на лифте музыка плавно меняется. По правилам браузера звук появляется только после того, как посетитель нажмёт **♪ Включить OST**; один раз включив, при следующем визите он снова заиграет с первым же кликом.

1. Загрузите музыкальные файлы (рекомендуется mp3, не более 5 МБ на трек) в папку `ost/`.
2. Добавьте по одной строке в `ost/ost.csv`.

| Столбец | Как заполнять |
|---|---|
| зона | `1F` (лаборатория) · `B1` (серверная) · `B2` (спортзал). Когда откроется новый этаж, используйте его код |
| порядок | 1, 2, 3… воспроизводятся от меньшего к большему |
| название | название, которое будет показано как «Сейчас играет» |
| Файлы | Имя файла в папке `ost/`. Можно указать и полный адрес (https://…) из другого места |
| Примечание | Свободная заметка |

Сейчас в списке 5 треков (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) — это короткие чиптюны для теста, их можно свободно заменить. Чтобы хранить музыку в другом репозитории, укажите в `OST_PLAYLIST_URL` в `config.json` адрес ost.csv из того репозитория; имена файлов ищутся относительно расположения этого ost.csv.

## Выражения (fruitfly-lab-expressions)
9 персонажей (доктор, Хару, дрозофила, АбаБот, Сия, Моа, X1–X3) × 24 выражения (E01–E24) используются в окне диалога и в облачках над головами. У X1–X3 нарисовано только 9 выражений, поэтому остальные 15 заменяются ближайшими.
- При каждой реплике портрет меняется на выражение, соответствующее тексту, и над головой появляется облачко с тем же выражением.
- Кнопка **😀 24 выражения** в окне диалога показывает все выражения; при нажатии персонаж произносит реплику этого выражения (на 6 языках).
- Если быстро нажать на исследователя **три раза**, он отреагирует одним из выражений: рога, обида, растерянность, оцепенение или водопад слёз.
- Во время обратного отсчёта эксперимента появляется напряжённое выражение, при происшествии — шок или водопад слёз, при джекпоте — блестящие глаза, при успехе — радость.
- Даже когда ничего не происходит, иногда над головой исследователя появляются выражения задумчивости, сонливости или растерянности.

Чтобы заменить картинки выражений, замените файлы с тем же именем: `assets/expr/{персонаж}_{номер E}.webp` (портрет) и `{персонаж}_{номер E}_f.webp` (лицо). Ключи персонажей: doc (доктор) · asst (ассистент Хару) · fly (дрозофила) · robo (АбаБот / AbaBot) · sia (Сия) · moa (Моа) · x1~x3 (Секрет).

---

<a id="vi"></a>

# Ahn-boat Lab Town — Cách cập nhật

## Tóm tắt cải tổ ngày 2026-11-11
- **Không khí**: Đã đổi sang phong cách truyện tranh trắng (giấy trắng · viền đen · bóng đổ cứng) giống trang chủ ahnboat.xyz. Chỉ phòng máy chủ tầng hầm B1 giữ không khí đêm pixel cũ.
- **Phòng thí nghiệm tầng 1**: Vẽ lại nền bằng code và thu nhỏ còn 1120×720 (trước là 1376×1100). Mặc định là “Xem toàn bộ”, khung hội thoại và bảng thông tin được gắn riêng ở bên phải bản đồ nên không che bản đồ.
- **Thành viên mới**: Thực tập sinh Sia (No.005, phòng rửa dữ liệu) và thực tập sinh Moa (No.006, phòng nghỉ thực tập) đi lại trong phòng. Các X1–X3 chưa công bố (No.007–009) ngồi ở “ghế chờ ???” phía dưới bên phải chỉ bằng bóng hình (tên là ???, lời thoại chỉ có cử chỉ — quy tắc C9 trong bộ nhân vật).
- **Hướng dẫn thực tập**: Chọn từ nút **🙋 Hướng dẫn thực tập** phía trên hoặc bảng chào mừng khi bắt đầu. Sia điềm tĩnh giới thiệu 8 khu nghiên cứu tầng 1; Moa thân thiện đi tham quan 7 điểm gồm phòng nghỉ, giới thiệu Tiến sĩ, bảng điều khiển, thang máy (B1 phòng máy chủ, B2 phòng tập thể lực), ghế chờ và lối ra. Nội dung nằm trong `TOURS` của `index.html`.
- **Truyện tranh**: Đã vẽ lại 6 khung cảnh thí nghiệm sự cố với đầy đủ mọi người trong nhà (`assets/cuts/e1~e6_acc.webp`), và thêm 3 thí nghiệm mới cùng khung cảnh — e7 trà chiều phục vụ theo lô (Moa), e8 dọn dẹp dữ liệu thiếu (Sia), e9 nhận tín hiệu chưa xác nhận (X1~X3). Các khung cảnh đại thắng cũng đổi thành `jack_all`·`e7_jack`·`e8_jack`·`e9_jack`. Các khung cảnh gốc (hình ruồi giấm khổng lồ `cut4_fly`, `cut1_panic`, `cut2_robot`, `cut3_gpu`, ảnh nhóm `group_large`) vẫn được dùng — mỗi lần làm cùng thí nghiệm, khung cảnh gốc và khung cảnh mới luân phiên xuất hiện (thứ tự được ghi nhớ trên trình duyệt). 13 khung cảnh đã được thay bằng tranh chính thức vẽ lại bằng Genspark vào 2026-11-11 (1440×810). Khi thay thế, chỉ cần ghi đè lên tệp cùng tên. Prompt tạo từng khung cảnh nằm ở `assets/cuts/PROMPTS.md`.
- **Phòng tập thể lực tầng hầm 2**: thang máy mở ra ở B2. Chọn trận đấu trên võ đài, trọng tài (Sia·Moa; trận Sia đấu Moa thì là Ruồi giấm) ra hiệu bắt đầu, AbaBot giữ bảng điểm, còn X1~X3 cổ vũ trên khán đài. Các võ sĩ là Tiến sĩ·Haru·Sia·Moa, mỗi người dùng 2 tuyệt chiêu + đòn phản công lan truyền ngược. Thành tích được lưu trong trình duyệt và xem ở 'Bảng thành tích'. Bạn cũng có thể đấm bao cát.

## 2026-11-26 Tầng 2 · Phòng thí nghiệm 3 chiều của trợ lý Haru
- **2F** trong thang máy đã mở (trước đây là 'khu vực cấm vào'). Chọn tầng 2, sau hiệu ứng thang máy bạn sẽ vào `haru3d.html`. Khi quay lại, bấm **🛗 Thang máy · Về tầng 1** trên màn hình.
- `haru3d.html` — một căn phòng khổng lồ (20 × 10 × 20) có sàn và tường đều là lưới tọa độ x·y·z. 5 bàn thí nghiệm nằm trên tọa độ (gồm cả bàn lơ lửng giữa không trung), và Haru đi lại giữa các bàn để làm thí nghiệm. Kéo để xoay căn phòng, bấm vào bàn thí nghiệm sẽ hiện lời thoại của Haru, tọa độ, các con số kết quả và nút **Vào thí nghiệm**. Bấm lên sàn thì Haru sẽ đi đến tọa độ đó.
- Lần đầu vào, video hướng dẫn của Haru (`assets/haru3d/guide.mp4`, 34 giây, không tiếng) sẽ chiếu một lần; sau đó xem lại bằng nút **▶ Video hướng dẫn** (vào bằng `haru3d.html#guide` thì video luôn hiện).
- Thêm·mở bàn thí nghiệm: trong `STATIONS` ở đầu `haru3d.html`, điền `open:true` của dòng đó cùng tiêu đề, mô tả, con số và địa chỉ. Dùng cùng số tập với thẻ 'Phòng thí nghiệm 3 chiều của trợ lý Haru' trên trang chủ (ahnboat_lab_cover_status `data/haru_lab.json`).
- Phần 3D dùng three.js r128 (cdnjs) và OrbitControls (jsdelivr). Hiện chỉ có tiếng Hàn.

## 2026-11-14 Trực phòng máy chủ
- Bấm **🛡 Xem ca trực phòng máy chủ** ở menu trên cùng để xuống thẳng phòng máy chủ tầng hầm 1.
- Ở góc dưới bên trái bản đồ phòng máy chủ sẽ hiện video lặp 12 giây không tiếng của **một người trực**. Mỗi lần vào phòng máy chủ, thứ tự đổi theo Haru → Sia → Moa, và thứ tự này được trình duyệt ghi nhớ. Video bị ẩn ở tầng 1 và tầng hầm 2.
- Tệp video được tải từ kho [ahnboat_server_room_guards](https://github.com/adminmrobo/ahnboat_server_room_guards) (GitHub Pages). Khi muốn đổi video, chỉ cần ghi đè tệp trong `loops/` của kho đó bằng cùng tên. Địa chỉ nằm ở một dòng `GUARD_BASE` trong `index.html`.

## Cấu trúc thư mục
- `index.html` — trang phòng thí nghiệm (không cần động vào mã)
- `projects.csv` — danh sách công việc đã xong / đang làm / dự kiến (sửa bằng Excel)
- `projects.html` — trang tiến độ công việc
- `ost/` — nhạc OST theo từng không gian và bảng thứ tự `ost/ost.csv`
- `servers.csv` — nội dung các giá máy chủ ở phòng máy chủ tầng hầm 1 (nếu điền địa chỉ kho riêng thì ưu tiên đọc tệp ở đó). Hiện đọc `data/servers.csv` của bảng tình trạng nội dung (ahnboat_lab_cover_status). Giá = mục lớn của bảng tình trạng. Danh sách cũ vẫn còn nguyên trong ahnboat_lab_town_floor_b01, chỉ cần trả địa chỉ trong config.json về là khôi phục được.
- `research.json` — thành tích nghiên cứu của Tiến sĩ (trang GitHub, bài báo, bằng sáng chế, sách)
- `config.json` — địa chỉ bộ đếm dùng chung, địa chỉ bot Telegram, 2 liên kết giới thiệu Tiến sĩ
- `assets/` — dáng nhân vật (`pose/`, thêm 25 thành viên mới), biểu cảm (`expr/`, 9 người × 24 loại), khung truyện tranh (`cuts/`), nét vẽ động tác đối kháng (`fight/`, 8 khung × 40 ảnh) — tất cả theo kho fruitfly-lab-expressions. Bản đồ pixel cũ (`map@2x.webp` v.v.) không còn được dùng
- `counter_apps_script.gs` — mã Google Sheets để tổng hợp lũy kế toàn bộ khách truy cập

## Thêm thành tích nghiên cứu (research.json)
Mở `research.json` trên GitHub, bấm biểu tượng bút chì (chỉnh sửa), sao chép một dòng mục trong cùng nhóm rồi dán vào và chỉ đổi nội dung.

```json
{"title": "새 강의 페이지 제목", "url": "https://adminmrobo.github.io/새저장소/", "desc": "시리즈 이름"},
```

Với bài báo, điền `date`, `title`, `venue`, `url` vào nhóm `papers`. Nếu thiếu dấu phẩy (,) thì trang sẽ hiện danh sách cũ được nhúng sẵn, nên hãy kiểm tra dấu phẩy giữa các mục trước khi lưu. Cũng nhớ đổi ngày `updated` ở trên cùng.

## Thay đổi tiến độ công việc (projects.csv)
Cả Lab Town lẫn trang tiến độ công việc (projects.html) đều đọc duy nhất một tệp `projects.csv`. Mở bằng Excel, sửa rồi **lưu thành CSV** và tải lên GitHub (ghi đè cùng tên) là có hiệu lực ngay. Cả cách lưu mặc định của Excel (ANSI tiếng Hàn) lẫn UTF-8 đều đọc được.

| Cột | Cách dùng |
|---|---|
| Trạng thái | `완료` / `진행중` / `예정`. 비우면 날짜로 자동 판단 (완료일 지남 → 완료, 시작일 전 → 예정, 그 사이 → 진행중) |
| Danh mục | Tùy ý. Các nút lọc ở đầu trang sẽ tự được tạo |
| Tên dự án | Bắt buộc. Dòng trống sẽ bị bỏ qua |
| Liên kết dự án | Nếu có thì tiêu đề trở thành liên kết |
| Ngày bắt đầu / Ngày hoàn thành | `2026-11-01`, `2026.11.01`, `2026/11/01` đều được. Có thể là ngày dự kiến |
| Phụ trách | `Tiến sĩ` / `trợ lý` / `Nhà nghiên cứu Ruồi giấm` / `AbaBot` / `Sia` / `Moa`. Nhân vật đó sẽ nói về công việc này trong Lab Town (để trống thì mặc định là Tiến sĩ). |
| Tiến độ | 0~100. Nếu để trống, công việc đang làm sẽ tự tính theo ngày bắt đầu·hoàn thành |
| Ghi chú | Ghi chú tự do |
| Tên dự án_en, _zh, _ja, _uz, _ru | Tùy chọn. Nếu để trống thì ở ngôn ngữ đó vẫn hiện tiêu đề tiếng Hàn |

## Bot trợ giảng Telegram
Hiện hiển thị là "Đang chuẩn bị". Khi bot mở, hãy điền `https://t.me/ID_của_bot` vào `TELEGRAM_BOT_URL` trong `config.json`. Nút trên cùng của Lab Town, chỗ của trợ lý và nút ở trang tiến độ công việc đều sẽ chuyển thành liên kết trực tiếp.

## Cộng dồn số lượt nhấp·sự cố của toàn bộ khách truy cập
Hiện tại chỉ cộng dồn trong trình duyệt của từng khách. Để cộng tổng của mọi khách truy cập:
1. Tạo một Google Sheet mới rồi mở [Tiện ích mở rộng] → [Apps Script].
2. Dán nội dung `counter_apps_script.gs` vào và lưu.
3. [Triển khai] → [Triển khai mới] → Ứng dụng web / Thực thi bằng: tôi / Quyền truy cập: mọi người → Triển khai.
4. Điền địa chỉ hiện ra (…/exec) vào `COUNTER_URL` trong `config.json`.

Ở tab `log` của sheet, thời điểm thí nghiệm, loại, mức đầu ra và kết quả (thành công/sự cố/trúng lớn) sẽ được ghi từng dòng. Nếu đã triển khai script từ trước, hãy thay bằng mã mới rồi triển khai lại thành phiên bản mới trong [Quản lý triển khai].

## Ngôn ngữ
Mặc định là tiếng Hàn, và có thể đổi sang English, 中文, 日本語, Oʻzbekcha, Русский bằng ô chọn ngôn ngữ ở trên·dưới. Thêm `#en`, `#ja` vào cuối địa chỉ thì sẽ mở thẳng bằng ngôn ngữ đó.

## Thang máy · Phòng máy chủ tầng hầm 1
Đi ra cửa ra vào phòng thí nghiệm (cửa đôi phía dưới) sẽ thấy sảnh thang máy. Thang máy nằm trên tường phía trên bên phải của phòng thí nghiệm tầng 1. Các tầng có thể chọn là tầng 1 (phòng thí nghiệm)·tầng hầm 1 (phòng máy chủ)·tầng hầm 2 (phòng tập thể lực), còn sân thượng·tầng 3·tầng 2·tầng hầm 3~4 hiển thị là "khu vực cấm vào". Lối vào "hầm ngục dị giới" ở phòng máy chủ cũng không vào được.

Các giá đỡ máy chủ (10 giá) được đặt tên theo **thứ tự danh mục trong CSV**, và các dòng cùng danh mục sẽ trở thành nội dung của giá đó. Nếu có ít hơn 10 danh mục thì các giá còn lại sẽ là "giá trống", và từ giá thứ 11 trở đi sẽ không được hiển thị.

| Cột | Cách dùng |
|---|---|
| Danh mục | Tên giá. Được gán cho RACK 01~10 theo thứ tự xuất hiện lần đầu |
| Tiêu đề | Bắt buộc |
| Giới thiệu nội dung | Một hai câu. Nếu điền địa chỉ (https://…) thì tự thành liên kết |
| Hashtag | Phân cách bằng dấu cách như `#học máy #hồi quy` (không có # cũng được, hệ thống sẽ tự thêm) |
| Ngày tạo | Tự do như `2025-07`, `2025-07-01`, `2025` |
| Ghi chú | Tự do. Điền địa chỉ thì thành liên kết |

### Dịch nội dung phòng máy chủ (tùy chọn)
Nếu thêm cột theo từng ngôn ngữ thì khi xem bằng ngôn ngữ đó ô tương ứng sẽ hiển thị; nếu để trống thì vẫn hiện tiếng Hàn. Tên cột có dạng `tên cột gốc_mã ngôn ngữ`.

- Mã ngôn ngữ: `en`(English) · `zh`(中文) · `ja`(日本語) · `uz`(Oʻzbekcha) · `ru`(Русский)
- 예: `카테고리_en`, `제목_en`, `내용소개_en`, `해시태그_en`, `비고_en`, `제목_ja` …
- Bản dịch danh mục chỉ cần ghi ở dòng đầu của danh mục đó là sẽ áp dụng cho tên giá.
- Thứ tự không quan trọng, nhưng nên đặt sau 6 cột mặc định (danh mục~ghi chú).

27 mục hiện có đã điền đủ bản dịch cho 5 ngôn ngữ. Khi thêm mục mới mà để trống ô dịch thì chỉ mục đó hiện bằng tiếng Hàn.

### Quản lý bằng kho riêng
1. Tạo một kho mới (ví dụ: `floor_b01`) ở chế độ Public và tải `servers.csv` lên.
2. Mở servers.csv trong kho, bấm nút **Raw** rồi sao chép địa chỉ hiện ra. Ví dụ: `https://raw.githubusercontent.com/adminmrobo/floor_b01/main/servers.csv`
3. Trong `config.json` của kho Lab Town, điền địa chỉ đó vào `SERVER_CSV_URL`.
Từ đó chỉ cần sửa servers.csv trong kho phòng máy chủ là Lab Town sẽ cập nhật (do bộ nhớ đệm của GitHub nên có thể mất tối đa khoảng 5 phút). Nếu để trống địa chỉ hoặc đọc thất bại thì sẽ đọc servers.csv trong thư mục Lab Town thay thế.

## OST (nhạc nền theo không gian)
Phòng thí nghiệm tầng 1, phòng máy chủ tầng hầm 1, phòng tập thể lực tầng hầm 2 (`B2`) đều có danh sách phát riêng, phát lần lượt và khi bài cuối kết thúc thì quay lại từ đầu. Khi đổi tầng bằng thang máy, nhạc chuyển mượt mà. Theo quy tắc của trình duyệt, khách phải bấm **♪ Bật OST** thì mới có tiếng, và một khi đã bật thì lần truy cập sau sẽ phát lại cùng với cú nhấp đầu tiên.

1. Tải tệp nhạc (khuyên dùng mp3, mỗi bài dưới 5MB) vào thư mục `ost/`.
2. Ghi từng dòng vào `ost/ost.csv`.

| Cột | Cách dùng |
|---|---|
| Không gian | `1F`(phòng thí nghiệm) · `B1`(phòng máy chủ) · `B2`(phòng tập thể lực). Sau này khi tầng nào mở thì dùng mã của tầng đó |
| Thứ tự | 1, 2, 3… phát từ số nhỏ trước |
| Tiêu đề | Tên sẽ hiện trên màn hình ở mục "Đang phát" |
| Tệp | Tên tệp trong `ost/`. Cũng có thể dùng địa chỉ đầy đủ (https://…) ở nơi khác |
| Ghi chú | Ghi chú tự do |

5 bài hiện có (Night Lab Shift, Coffee Break Loop, Server Hum, Rack Lights, Ring Bell Rumble) là những bản chiptune ngắn tự làm để thử nghiệm nên bạn có thể thoải mái thay đổi. Nếu muốn để nhạc ở kho khác, điền địa chỉ ost.csv của kho đó vào `OST_PLAYLIST_URL` trong `config.json`, và tên tệp sẽ được tìm theo vị trí của ost.csv đó.

## Biểu cảm (fruitfly-lab-expressions)
9 nhân vật (Tiến sĩ·Haru·Ruồi giấm·AbaBot·Sia·Moa·X1~X3) × 24 loại biểu cảm (E01~E24) được dùng ở khung hội thoại và bong bóng trên đầu. X1~X3 chỉ có 9 biểu cảm được vẽ, nên 15 loại còn lại mượn biểu cảm gần giống.
- Mỗi khi trò chuyện, chân dung đổi thành biểu cảm hợp với lời thoại, và bong bóng cùng biểu cảm hiện trên đầu.
- Bấm nút **😀 24 biểu cảm** ở khung hội thoại để xem toàn bộ biểu cảm, bấm vào một biểu cảm thì nhân vật nói lời thoại của biểu cảm đó (6 ngôn ngữ).
- Bấm vào nhà nghiên cứu **nhanh ba lần** thì sẽ phản ứng bằng một trong các kiểu: giận dỗi, hờn dỗi, bối rối, ngơ ngác, khóc như mưa.
- Khi đếm ngược thí nghiệm hiện nét mặt căng thẳng, khi có sự cố hiện sốc·khóc như mưa, khi trúng lớn hiện mắt lấp lánh, khi thành công hiện nét mặt vui mừng.
- Dù đứng yên, thỉnh thoảng trên đầu nhà nghiên cứu vẫn hiện các biểu cảm như suy nghĩ·buồn ngủ·ngơ ngác.

Nếu đổi hình trong kho biểu cảm, chỉ cần thay `assets/expr/{nhân vật}_{số E}.webp` (chân dung) và `{nhân vật}_{số E}_f.webp` (khuôn mặt) bằng cùng tên. Khóa nhân vật: doc(Tiến sĩ) · asst(trợ lý Haru) · fly(Ruồi giấm) · robo(AbaBot) · sia(Sia) · moa(Moa) · x1~x3(Bí mật).
