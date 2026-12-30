# JG 마케팅 에이전트 작업 규칙

제이지그룹 AI PM 과제 TRACK 2용 로컬 앱이다. 유튜브 영상에서 댓글 초안을 만들고 사람이 승인하면 게시한다.

## 시작과 구조
- 이 파일 → [설계 2·6.1절](docs/DESIGN.md) → [단계별 실행 계획](docs/PLAYBOOK.md) → [완료 기준](docs/STAGES.md) 순으로 읽는다. 충돌하면 앞 문서를 따르고 사용자에게 알린다.
- 화면은 [화면 명세](docs/UI_SPEC.md), 댓글은 [검사 기준 5절](docs/COMMENT_REFACTOR.md)과 [제작 의도](docs/INTENT.md)를 먼저 본다.
- `app/main.py`는 FastAPI, `app/desktop.py`는 앱 창, `app/templates/`와 `app/static/`은 화면을 담당한다.
- `app/analysis/`는 분석·검사, `app/llm/`은 생성, `app/ops/`는 게시 제한, `app/browser/`는 크롬 조작을 맡는다.
- `config.yaml`에는 공개 가능한 설정만 둔다. `scripts/`는 실행·검증, `tests/`는 단위·통합·화면 시험이다.
- [세부 작업 규칙](docs/WORKING.md)에서 해당 작업의 단계 순서, 작성 기준, 키 처리, 창 위치와 시험 방법을 확인한다.

## 실행과 검증
- 루트에서 Windows PowerShell 5.1을 쓴다. `.ps1`은 ASCII로 쓰고 `&&`, `||`, 삼항 연산자를 쓰지 않는다.
- 처음에 `py -3.12 -m venv .venv` 후 `.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt`를 실행한다.
- 커밋 전에 `git config core.hooksPath .githooks`로 비밀값 검사 훅을 연결한다.
- 앱은 `.\JG-Marketing-Agent.cmd`, 개발 서버는 `.\scripts\run.ps1`로 실행한다. 게시 작업이 끊기므로 `--reload`는 쓰지 않는다.
- 한 번에 한 단계씩 진행하고 `.\scripts\verify.ps1`(Ruff → pytest) 통과 후 넘어간다. 다음 단계의 빈 모듈도 미리 만들지 않는다.
- 새 기능은 시험을 추가한다. 기존 기능·시험(`/`, `/api/health`, `tests/test_health.py` 포함)을 허락 없이 지우지 않는다. 실패를 삭제·건너뛰기로 덮지 않는다.
- 자동 시험은 인터넷·키·Ollama 없이 실행한다. 브라우저 자동화와 녹화는 기본적으로 창 없이 진행하고 확인용 창을 주 모니터에 띄우지 않는다.

## 게시와 공개 저장소 안전
- R3에 따라 V1~V6·V8~V11을 통과하고 사람이 검토해 [댓글 달기]를 누른 초안만 서버가 받아 게시한다.
- 실제 게시는 `app/browser/youtube_driver.py`가 지정 영상 하나만 열고 이탈하면 멈춘다. 연습은 `/sandbox/watch`만 연다.
- 영상당 댓글 하나·계정 하나, 하루 상한과 동시 작업 하나를 코드와 DB에서 지킨다. 첫 실게시는 대표가 직접 로그인해 한다.
- 개발·자동 시험에서 실제 유튜브에 입력·게시하지 않는다. 시험은 가짜 페이지로만 한다.
- 모든 영상에 광고 표기를 선택할 수 있게 한다(기본 `[광고]` 켬). 허위 후기·연애 사연·평판·효능 단정은 금지한다.
- `.env`를 출력하거나 커밋하지 않는다. 키·토큰·프로필은 소스·시험 자료·로그·화면·문서·커밋에 남기지 않는다.
- 키가 공개되면 추가 업로드를 멈추고 즉시 사용자에게 알린다. 폐기·재발급 후 이력 처리를 협의한다.
- push 전 `.\.venv\Scripts\python.exe scripts\check_secrets.py --all` 통과와 `git ls-files`에서 `.env`·DB·프로필 제외를 확인한다.
- 강제 push와 훅 우회는 금지한다. push·공개 범위 변경은 사용자 요청 시에만 한다. [병합 설정](.onic/dev.toml)은 승인 방식이다.
- 사용자에게 보이는 변경은 README 또는 사용자 문서에, 단계·API 변경은 [변경 이력](docs/CHANGELOG.md)에 반영한다.
- 계획·구현·자동 검증·사람 확인·배포·공개·미실행을 구분해 보고한다.

<!-- bootstrap-project-context:start -->
## 프로젝트 기록
- 프로젝트 문맥 폴더: `knowledge:60. 프로젝트/JG 마케팅 에이전트`
- 개발 전 MAIN·로드맵·조건별 문서와 최신 작업 기록을 확인한다. [기록 절차](docs/WORKING.md#기록)를 따른다.
<!-- bootstrap-project-context:end -->
<!-- bootstrap-project-context:llm-wiki:start -->
- 이 프로젝트 폴더에만 기록한다. 비밀값·개인정보·고객 데이터와 비공개 주소는 노트에도 쓰지 않는다.
<!-- bootstrap-project-context:llm-wiki:end -->
