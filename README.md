# 배성원 · 풀스택 개발자

서비스를 기획부터 개발, 배포, 운영까지 직접 합니다. 주로 Java/Spring, Node.js, Python으로 서버를 만들고 React로 화면을 만듭니다.

- **운영 중인 서비스**: 아래 HELLGATER, realtier, MindMatch는 지금 접속할 수 있습니다.
- **장애와 데이터에 신경 씁니다**: 응답이 끊기거나 요청이 겹쳐도 기록이 틀어지지 않게 설계하고, 그 상황을 재현해 시험합니다.
- **AI를 도구로 씁니다**: Claude Code와 Codex로 개발하고, 결과는 테스트와 실제 화면으로 확인합니다.

| 프로젝트 | 무엇인가 |
|---|---|
| [HELLGATER](#hellgater) | 운동 기록을 RPG 성장으로 바꾼 피트니스 서비스<br>TypeScript, React, Express, PostgreSQL |
| [realtier](#realtier) | 평가를 바꾼 이력까지 공개하는 티어표 서비스<br>Java 25, Spring Boot 4, PostgreSQL |
| [MindMatch](#mindmatch) | 성향 분석으로 잘 맞는 사람을 찾는 매칭 서비스<br>TypeScript, React, Express, WebSocket |
| [Unified Blog AI](#unified-blog-ai) | 자료 조사부터 발행까지 잇는 글쓰기 자동화 도구<br>Python, FastAPI, React, LLM |
| [AI Video Builder](#ai-video-builder) | 아이디어를 적으면 대본부터 완성 영상까지 만드는 제작 도구<br>Python, FastAPI, ffmpeg, LLM |

다섯 프로젝트의 저장소는 비공개입니다. 코드는 요청하시면 보여드립니다.

---

<a id="hellgater"></a>
## HELLGATER

**운동을 기록하면 캐릭터가 성장하는 피트니스 서비스** · 1인 개발 · 2025.10 ~ 현재 · [접속하기](https://hellgater-web-kr.fly.dev) (한동안 접속이 없었으면 첫 로그인에 20초쯤 걸립니다)

<img src="assets/hellgater-app.webp" alt="HELLGATER 운동 기록, 레벨 업, 맵 화면" width="760">

**풀었던 문제**

- **훔친 로그인 토큰을 계속 쓸 수 있던 문제**: 토큰을 쓸 때마다 새것으로 바꾸고, 이미 바뀐 토큰이 다시 쓰이면 그 로그인을 모두 끊습니다. 응답을 못 받은 휴대폰이나 탭을 여러 개 연 회원이 함께 로그아웃되지 않도록, 이전 토큰은 새 토큰이 처음 쓰일 때 무효로 만들었습니다. API 시나리오 21개와 브라우저 상황 11개로 확인했습니다.
- **무거운 무게를 드는 사람만 빨리 크는 문제**: 든 무게가 아니라 본인 최고 기록 대비 강도로 경험치를 계산해, 초보자도 자기 수준에서 성장합니다. 최고 기록을 크게 넘는 기록은 영상 인증을 거칩니다.
- **배포 사고**: 타입 검사와 빌드를 통과해야 배포되고, DB 마이그레이션이 실패하면 새 서버가 켜지지 않습니다. DB는 매일 자동으로 백업합니다.

**기술**: TypeScript, React, Redux Toolkit, React Query, Three.js, Express, Prisma, PostgreSQL, Docker, GitHub Actions, Fly.io · 서버 테스트 261개

---

<a id="realtier"></a>
## realtier

**누가 언제 평가를 바꿨는지까지 공개하는 티어표 서비스** · 1인 개발 · 2026.11 ~ 현재 · [접속하기](https://realtier.ggoomter.online)

<img src="assets/realtier-board.webp" alt="realtier 공개 티어표 화면" width="760">

**풀었던 문제**

- **평가 이력을 몰래 고칠 수 있는 문제**: 이력 한 줄마다 앞줄의 해시를 넣어 SHA-256으로 잇습니다. 중간을 고치면 매일 도는 검증 작업에서 드러납니다.
- **요청이 겹칠 때 순서가 뒤섞이는 문제**: 같은 계정의 초안, 게시, 확정은 행 잠금으로 한 줄로 처리하고, 다른 계정은 기다리지 않습니다. 같은 주제를 동시에 만드는 경우는 advisory lock으로 막습니다.
- **저장됐는지 알 수 없는 응답**: 통신이 끊기면 서버의 실제 상태를 다시 조회하고, 확인될 때까지 중복 게시를 막습니다. 입력하던 내용은 기기에 남아 복구할 수 있습니다.
- **API와 화면이 어긋나는 문제**: API 명세가 바뀌면 테스트가 실패하게 했습니다.

**기술**: Java 25, Spring Boot 4, PostgreSQL 17, Flyway, Testcontainers, Google OAuth(PKCE), JavaScript, Docker, GitHub Actions · 백엔드 테스트 352개, 프런트 테스트 259개. 테스트를 통과해야 배포됩니다.

---

<a id="mindmatch"></a>
## MindMatch

**성향 분석으로 잘 맞는 사람을 찾아 주는 매칭 서비스** · 주도 개발(커밋의 약 90%) · 2025.07 ~ 현재 · [접속하기](https://mindmatch.vision)

<img src="assets/mindmatch-landing.webp" alt="MindMatch 첫 화면" width="760">

**풀었던 문제**

- **분석 항목이 늘 때마다 매칭 코드를 고치는 문제**: Big Five, MBTI, 사주, 별자리 같은 항목을 따로 등록하는 구조로 나눴습니다. 새 항목은 계산기만 추가하면 되고, 사용자가 항목별 비중도 조절할 수 있습니다.
- **성향이 바뀌면 매칭 점수를 모두 다시 계산해야 하는 문제**: 서로 연결된 상대는 바로, 나머지는 새벽 배치로, 화면을 열 때는 그 자리에서 계산하도록 셋으로 나눴습니다.
- **청소년 보호**(공개 전 기능): 서버가 같은 연령대만 후보로 내보내고, 하루에 새로 시작할 수 있는 대화를 3개로 제한합니다. 신고 처리 화면과 조치 기록도 만들었습니다.

**기술**: TypeScript, React, Express, WebSocket, PostgreSQL, Drizzle ORM, Docker, Nginx, Prometheus, Grafana · 테스트 205개

---

<a id="unified-blog-ai"></a>
## Unified Blog AI

**자료 조사, 글쓰기, 이미지, 발행, 성과 분석을 잇는 글쓰기 자동화 도구** · 1인 개발 · 2026.06 ~ 현재 · 매일 직접 쓰는 도구

**성과**: 이 도구로 운영하는 네이버 블로그 3개가 블로그 지수 조회 서비스 블라이(blai) 기준 상위 2% 안에 듭니다(2026년 12월). 체험단 플랫폼 슈퍼멤버스에서는 블랙 등급을 받았습니다.

**풀었던 문제**

- **AI 서비스 하나가 막히면 전체가 멈추는 문제**: 한 AI의 사용 한도가 끝나 19시간 동안 새 주제가 0건이던 일이 있었습니다. 지금은 사용자에게 알리고 다음 AI로 넘어갑니다. Claude, Codex, Gemini, OpenRouter, 로컬 모델을 같은 방식으로 부릅니다.
- **PC 두 대의 데이터가 서로를 덮어쓰는 문제**: 30분마다 DB를 행 단위로 합쳐 양쪽 글을 모두 살립니다. 삭제한 글이 되살아나지 않게 삭제 기록도 함께 맞춥니다.
- **사진 속 다른 손님의 얼굴**: 로컬 모델이 얼굴을 찾아 가리고, 비전 모델이 얼굴이 아닌 것을 골라냅니다. 판단이 애매하면 가리는 쪽을 택합니다.
- **서버를 다시 켜면 작업이 사라지는 문제**: 진행 상태를 DB에 함께 남겨 재시작 뒤에도 이어서 보여줍니다.

**기술**: Python, FastAPI, SQLAlchemy, SQLite, React, TypeScript, Selenium, OpenCV, Claude·OpenAI·Gemini API · 자동화 실행 860여 회, 테스트 6,400여 개

---

<a id="ai-video-builder"></a>
## AI Video Builder

**아이디어를 적으면 대본, 목소리, 화면, 자막, 편집까지 이어서 만드는 영상 제작 도구** · 1인 개발 · 2026.07 ~ 현재 · 직접 쓰는 도구

<img src="assets/ai-video-builder.webp" alt="AI Video Builder로 만든 세로 영상 네 편" width="760">

이 도구로 만든 영상의 일부입니다. 화면은 AI가 코드로 그렸습니다.

**풀었던 문제**

- **AI가 만든 화면을 그대로 믿을 수 없는 문제**: AI가 장면 코드를 쓴 뒤 직접 렌더링해 보고 고칩니다. 휴대폰에서 읽기 어려운 작은 글자는 프로그램이 찾아내고, 화면을 만들지 않은 별도의 AI 세션이 결과를 다시 검토합니다.
- **조금 고치려고 처음부터 다시 만드는 문제**: 대본, 장면 구성, 초안, 최종 단계마다 사람이 확인하고, 마음에 안 드는 장면만 다시 만듭니다. 목소리만 바꿀 때는 화면을 다시 생성하지 않습니다.
- **유료 AI에 같은 요청이 두 번 들어가는 문제**: 접수됐는지 확인할 수 없으면 자동으로 다시 보내지 않습니다. 같은 요청 번호는 한 번만 처리합니다.
- **오래 걸리는 작업이 중간에 끊기는 문제**: 만드는 동안 PC가 절전에 들어가지 않게 하고, 비정상 종료로 멈춘 작업은 찾아서 이어서 처리합니다.

**기술**: Python, FastAPI, SQLite, Node.js, Puppeteer, ffmpeg, Whisper, OpenCV, ComfyUI, Claude Code, Gemini API · 테스트 1,700여 개

---

## 그 밖의 프로젝트

- **Unified Shorts AI** (2026.12 ~ 현재): 블로그 글과 사진을 짧은 영상 초안으로 만들고, 사람이 승인하면 올리는 도구 · Python, FastAPI, React
- **동기 모임 서비스** (2026.11 ~ 현재): 명부, 사진첩, 일정, 이벤트를 관리하는 회원 전용 서비스. 운영 중 · Node.js, PostgreSQL
- **Financial Research Copilot** (2025.10 ~ 2026.10): 투자 전략을 과거 시세로 시험하는 백테스트 도구. 가격대별 호가 단위까지 반영 · Python, FastAPI, React
- **[SwimSeoul](https://korea-swim.onrender.com)** (2025.10 ~ 2026.03): 서울 수영장을 지도에서 찾는 서비스 · Python, FastAPI, JavaScript · [코드](https://github.com/ggoomter/korea_swim)
