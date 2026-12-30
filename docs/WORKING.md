# JG 마케팅 에이전트 세부 작업 규칙

[루트 지침](../AGENTS.md)과 함께 작업에 해당하는 절을 읽는다.

## 단계와 댓글

- [실행 계획 2절](PLAYBOOK.md)의 기본 순서는 2 마무리 → 3 → P → 6 → 4 → 5 → 7 → 8 → 9 → 10 → 11 → 12다. 12단계를 앞당긴 R5 등 실제 진행은 [단계별 상태](STAGES.md)에서 확인한다.
- [설계 6.1절](DESIGN.md)의 실제 게시가 기본이다. 선택한 크롬 프로필로 해당 영상에 한 글자씩 입력하고 게시 결과를 확인한다. 연습도 같은 승인·제한을 적용한다.
- [댓글 지시서](COMMENT_REFACTOR.md)에 따라 시청자가 장면 하나에 반응하고 본인의 연애 고민을 짧게 말한다. 연애 사주로 알려진 운명원에 가려는 다짐과 알고 싶은 점을 쓴다. 이용한 척하거나 애인 이야기·평판을 지어내거나 효능을 단정하지 않는다(V8~V10).
- ②칸 ‘광고 표기 붙이기’의 초깃값은 `comment.disclose_default`다. 켜면 `comment.disclosure`(`[광고]`)로 시작하고 끄면 V4가 ‘표기 끔’으로 통과한다. 이유는 [제작 의도](INTENT.md)를 본다.

## 키 처리와 커밋

- 대표가 개발용 키를 직접 넣는 곳은 `.env`뿐이다. 코드에서는 환경 변수·설정 모듈로만 읽고 기본값도 넣지 않는다. `.env.example`에는 이름만 둔다. 앱 설정에서 입력한 키는 [사용자 설정 모듈](../app/user_settings.py)이 Windows DPAPI로 암호화한다.
- 실제 키는 설정·저장한 응답·오류 문구·API 응답 본문·README·커밋 메시지·스크린샷·시연 영상에도 남기지 않는다. YouTube 주소의 `key=` 값은 로그·오류에 쓰기 전에 가린다. `GET /api/status`에는 키 유무만 표시한다.
- 시험 자료로 쓸 응답은 요청 주소·헤더를 뺀 본문만 저장한다. AI 공급자용을 포함한 가짜 키는 실행 중에 조립한다.
- 단계가 끝나면 커밋할 수 있다. [커밋 훅](../.githooks/pre-commit)이 `scripts/check_secrets.py --staged`를 실행한다. `--no-verify`는 금지한다. 공개된 키는 삭제해도 복사된 것으로 보고 해당 공급자(YouTube는 Google Cloud 콘솔)에서 먼저 폐기·재발급한다.

## 시험과 창

- 서버는 가능하면 FastAPI `TestClient`로 확인한다. [공통 도우미](../tests/conftest.py)의 `mock_http`(httpx.MockTransport)·`fake_llm`으로 외부 호출을 바꾼다. 임시 DB는 `tmp_db_path`, 설정은 `base_config`·`make_config`, 환경 정리는 `clean_env`, `tests/fixtures/` 읽기는 `fixture_json`을 쓴다.
- [설계 3.2절](DESIGN.md)에 따라 `app/analysis/validator.py`와 `app/ops/rules.py`에 특히 촘촘히 시험을 쓴다. Claude Code의 단계 진행은 [/stage](../.claude/commands/stage.md), 검증은 [/verify](../.claude/commands/verify.md)를 본다.
- 루트에서 `.\.venv\Scripts\python.exe -m pytest` 뒤에 단위는 `tests\unit -q`, 통합은 `tests\integration -q`, 화면은 `-m e2e`를 붙인다. `@pytest.mark.e2e`는 Playwright나 크롬이 없으면 건너뛴다. `browser.headless: true`를 유지한다.
- 실제 YouTube API·Ollama 호출은 `@pytest.mark.live`로 분리한다. 명시적으로 실호출을 시험할 때만 `RUN_LIVE=1`로 `-m live`를 실행한 뒤 바로 환경 변수를 해제한다. 실제 댓글 입력·게시는 시험하지 않는다.
- R5의 Codex·Claude Code는 설치 탐색과 실행을 막고 가짜 실행기를 넣는다. 실제 실행은 `tests/integration/test_live_cli.py`에서만 짧은 문장으로 프로그램당 1~2회 허용한다. 로그인 파일은 읽지 않는다.
- 시험·녹화·캡처를 다른 세션에 맡길 때도 창 제한을 전달한다. 창이 꼭 필요하면 `[System.Windows.Forms.Screen]::AllScreens`로 보조 모니터 좌표를 먼저 확인하고 띄운 뒤 실제 위치도 잰다. 위쪽이면 `--window-position=60,-1060`, 왼쪽이면 `-1860,60` 등 배치에 맞춘다. 앱 확인은 `JG_DESKTOP_WINDOW_POS="x,y"`로 지정한다. 비우면 주 모니터 중앙에 뜬다.
- 게시·로그인·유튜브 열기의 `browser.window_screen: auto`는 앱 창이 없는 모니터를 쓰고 하나뿐이면 왼쪽 60%를 쓴다. `browser.window_position`은 예전 저장값만 읽는다. 확인용은 [배치 모듈](../app/browser/placement.py)의 `plan_window(read_monitors())`로 계산해 주 모니터가 아닐 때만 연다.

## 기록

- 프로젝트 문맥 폴더에서 [[00. JG 마케팅 에이전트 MAIN|프로젝트 MAIN]] → [[06. 개발 관리/06. 개발 로드맵|개발 로드맵]] → MAIN의 ‘문서 읽는 조건’에 맞는 노트 → `90. 아카이브`의 최신 날짜 작업 기록 순으로 읽는다. 구조는 [[05. 기술 설계/05. 기술 설계|기술 설계]], 결정은 [[06. 개발 관리/06_1. 주요 결정과 변경 이력|주요 결정과 변경 이력]]을 본다.
- 기록 방식은 전역 지침이 우선한다. 진행 중 파일 하나만 쓰도록 지정된 동안에는 아래 일지·MAIN·로드맵 갱신을 그 파일로 대신한다.
- 기본 절차는 `project-worklog`를 따른다. 코드·설정·설계·검증·Git·운영·전달 상태나 다음 순서가 바뀌면 요청이 없어도 보고 전에 기록한다. 단순 질문·조회는 제외한다. 별도 백업을 만들지 않는다.
- 기본 일지는 `90. 아카이브/YYYY-MM-DD JG 마케팅 에이전트 작업 기록.md`에 날짜별로 만들거나 이어 쓴다. 이유·변경·검증·미완료·Git·전달 상태·다음 순서를 적는다.
- 기본 절차에서는 MAIN 맨 위 ‘지금 상태 (YYYY-MM-DD)’를 그날 날짜와 단계·다음 한 가지·막힌 것 세 줄로 갱신한다(없으면 ‘없음’). ‘최근 작업 기록’ 맨 위에 일지 링크와 한 줄 요약을 넣고 관련 로드맵 등도 갱신한다. Claude Code의 누락 검사가 로드맵까지 확인하지 않으므로 다른 도구에서도 직접 점검한다.
- `LLM WIKI/index.md`·`log.md`와 지식 폴더(10~50)를 수정하지 않는다. 예외로 새 최상위 MAIN을 만들 때만 index의 ‘프로젝트 입구’에 링크와 한 줄 요약을 추가한다. 하위 프로젝트는 상위 MAIN에만 링크 한 줄을 둔다.
- 재사용할 일반 지식은 기록 끝 ‘재사용 지식’에 각각 한두 줄로 적고 프로젝트 고유 결정·상태·주소는 뺀다. 노트 이름에 `#`, `|`, `[`, `]`, `^`를 쓰지 않는다. 운영 로그·DB·백업 원문도 적지 않는다. 접근·저장 실패 시 누락 범위와 이유를 최종 보고한다.
