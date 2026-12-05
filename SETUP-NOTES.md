# Metaculus 봇 세팅 기록 (neo-agent) — 2026-11-27

$0(무료 모델) 연습 참가 세팅. 비밀값(토큰·API 키)은 여기 적지 않는다.

## 계정

| 대상 | 값 |
| --- | --- |
| Metaculus 사람 계정 | user_id 314114 · davidok7@naver.com · 로그인 방식: 이메일 매직링크(비밀번호 없음) · 표시 이름 JudiciousMathematician |
| Metaculus 봇 계정 | `🤖 neo-agent` · user_id 314115 · primary bot(상금 대상) · API 키는 Metaculus 설정 → My Forecasting Bots → Reveal API Key |
| OpenRouter | oring9@naver.com(Google 로그인) · 잔액 $0 · 키 이름 `metaculus-neo-agent`(키 상한 $1) — 2026-12-06부터 봇은 쓰지 않음 |
| Google Vertex AI | 프로젝트 `project-829f447f-c997-4beb-9f5`(번호 848298983341) · 서비스 계정 `gemini-api-sa@project-829f447f-c997-4beb-9f5.iam.gserviceaccount.com` · 결제는 프로젝트의 Google Cloud 무료 크레딧 차감 · 모델은 regional이 아니라 **global 엔드포인트**에서만 제공 |

Metaculus API 토큰, OpenRouter 키, Vertex AI 서비스 계정 JSON은 GitHub 저장소 시크릿(`METACULUS_TOKEN`, `OPENROUTER_API_KEY`, `GCP_VERTEX_SA_JSON`)에만 있다.

## 저장소

https://github.com/davidok7/metac-bot-template (Metaculus/metac-bot-template 공개 포크)

커밋:
- `f5cdb4f` 무료 모델 고정(default/researcher/parser), 문항당 예측 1회
- `495b131` researcher를 명시적 GeneralLlm으로 (템플릿 기본 `openai/gpt-4o-search-preview`가 OpenRouter에서 404)
- `800666a` parser를 `nvidia/nemotron-3.5-lightning:free`로 교체, 부분 실패 시 워크플로 유지(green)
- `e3f5e4f` summarizer를 무료 `nvidia/nemotron-3.5-lightning:free`로 명시 (기본값 `openrouter/openai/gpt-4o-mini` 경고 제거)
- `c40444b` (2026-12-06) 무료 OpenRouter → **Vertex AI Gemini** 전환, 앙상블 5회, `google-auth` 의존성 추가
- `aac3142` (2026-12-06) 세 워크플로가 `GCP_VERTEX_SA_JSON` 시크릿으로 서비스 계정 파일을 만들고 `GOOGLE_APPLICATION_CREDENTIALS`·`VERTEXAI_PROJECT`·`VERTEXAI_LOCATION`을 설정

모델 설정(main.py `llms=`, 2026-12-06):
- default: `vertex_ai/gemini-3.1-pro-preview`, `reasoning_effort="high"`
- researcher: `vertex_ai/gemini-3.1-pro-preview`, `reasoning_effort="low"` (웹 검색 없는 일반 LLM 리서처)
- parser / summarizer: `vertex_ai/gemini-3.8-flash`, `reasoning_effort="low"`
- `predictions_per_research_report=5` (문항당 5개 예측을 중앙값으로 앙상블), `research_reports_per_question=1`
- Gemini 4 계열(`gemini-4-carbon`/`-neon`/`-hydrogen`)은 이 프로젝트에서 `429 RESOURCE_EXHAUSTED`(쿼터 0)라 호출되지 않는다. 3.1 Pro preview가 실제로 응답하는 가장 강한 모델이다.

가격(2026-12-06 확인, global 엔드포인트, USD/1M 토큰):
- gemini-3.1-pro-preview: 입력 $2.00 / 출력 $12.00 (사고 토큰 포함, 200k 초과 구간 $4/$18)
- gemini-3.8-flash: 입력 $0.75 / 출력 $3.75 (2026-12-31까지 프로모션, 2027-01-01부터 $1.50/$7.50)
- 실측 1회: 입력 1,007 토큰 → 사고 2,801 + 답변 437 출력, 31초(HIGH) / 25초(MEDIUM)
- 문항 1개(예측 5 + 리서치 1 + 파싱) ≈ **$0.25** ≈ ₩330 (환율 ₩1,318.71/$)
- 남은 크레딧 ₩315,749 ≈ **$239** → 32일간 하루 29문항까지 소화 가능. 실제 신규 문항은 하루 몇 개 수준이라 여유가 크다.

워크플로:
- `Test Bot` (수동): `uv run python main.py --mode test_questions`, 봇 테스트 영역에서 스모크 테스트
- `Forecast on new AI tournament questions` (활성화됨): 20분마다(`7,27,47 * * * *`) Fall 2026 토너먼트 + MiniBench 예측
- `Forecast on Metaculus Cup` (2026-12-06 **비활성화**): 이 워크플로는 `--mode metaculus_cup`으로 넘어가면서 `skip_previously_forecasted_questions=False`가 되기 때문에, 열려 있는 컵 문항을 이틀마다 전부 다시 예측한다. 무료 모델 때는 $0이었지만 지금은 문항당 약 $0.25라 크레딧을 그쪽으로 쓰게 된다. 봇은 AI 토너먼트로 채점되므로 껐고, 필요하면 GitHub Actions에서 `Enable workflow`로 되살리면 된다.

## 무료 등급 한도 (2026-11-27 확인) — OpenRouter 시대 기록

- OpenRouter 무료 모델: **하루 50요청**(`X-RateLimit-Limit: 50`), 리셋은 UTC 00:00 = **한국시간 09:00**
- 분당 20요청, 문항 하나당 대략 4~6요청 소모 → 하루 8~12문항 수준
- 크레딧 $10 이상 충전 시 하루 1,000요청으로 늘어남(현재는 지출 $0 유지가 목적이라 충전 안 함)

## Vertex AI 할당·인증 (2026-12-06 확인)

- 인증: 서비스 계정 JSON → 워크플로가 `$RUNNER_TEMP/gcp-vertex-sa.json`으로 써 두고 `GOOGLE_APPLICATION_CREDENTIALS`로 넘긴다. `google-auth`(pyproject에 추가)가 그 파일을 읽어 토큰을 만든다.
- 엔드포인트: `VERTEXAI_LOCATION=global` (호스트 `aiplatform.googleapis.com`). 같은 모델을 `asia-northeast3`나 `us-central1`으로 부르면 404다.
- 레이트리밋: 이 프로젝트에서 문서상 분당 5건 선에서 429가 떴고, 몇 초 뒤에는 통과했다. 봇은 문항을 하나씩 순차 처리하고 `allowed_tries=4`로 재시도하므로 실사용에는 문제가 없었다. 동시성을 올리지 말 것.
- Gemini 4 계열은 프로젝트 쿼터가 0이라 429만 돌아온다(3.1 Pro preview·3.8 Flash는 정상). 쿼터가 열리면 `main.py` 모델명만 버꿔 된다.

## 검증 이력

### 2026-12-06 Vertex AI Gemini 전환 후 최종 검증
- 로컬: `.venv`에서 `GeneralLlm("vertex_ai/gemini-3.1-pro-preview", reasoning_effort="high")` 호출 성공(53초), `structure_output`을 `gemini-3.8-flash` 파서로 통과, `_run_forecast_on_binary` 단일 문항 스모크 통과(23초, 0.22 예측).
- **Test Bot #4(47573444998)** `workflow_dispatch`, head `aac3142`: `conclusion=success`, 21:50:33~21:57:59(Z) 실행
  - `Retrieved 10 questions from tournament bot-testing-area` → **10문항 전부 예측 제출**(`🎉 Bot submitted 10 forecast(s).`), 실패·429·Traceback 0건
  - 요약의 `*LLMs*` 행에 `default: gemini-3.1-pro-preview (reasoning_effort=high)`, `researcher: gemini-3.1-pro-preview (low)`, `parser/summarizer: vertex_ai/gemini-3.8-flash`가 그대로 찍혔다
  - 문항당 5회 예측이 개별로 로그에 남고 중앙값으로 합쳐졌다(예: 43323 10/50/90 = -21/-13/-4)
  - 전체 소요 7분 26초(10문항 합산, 문항당 약 45초)
u200b

### 과거(OpenRouter 무료 모델 시찰)
- Test #1(45893285390): 실패 — researcher 기본 모델 404
- Test #2(45893673718): 부분 성공 — 6문항 예측 게시, 4문항 parser 429
- Test #3(45895835365): 성공 — 2문항 추가 게시(46450, 46451), 나머지는 일일 50요청 한도
- 봇 프로필(https://www.metaculus.com/accounts/profile/314115/)에 Predictions 6 → 8로 확인
- Run #3 수동 실행(45990830949, 2026-11-27 20:29 KST, head `e3f5e4f`): 성공(green, 6분 32초)
  - `Retrieving questions from tournament 33121` → `Retrieved 1 questions`, minibench는 0문항
  - `Posted prediction on question 47014` / `Posted comment on post 46757`, `🎉 Bot submitted 1 forecast(s)` (「Who will have the #1 lab rank on Arena AI's overall Text Arena leaderboard on December 27, 2026?」, OpenAI 0.75 중심 6지선다)
  - `summarizer` 경고(`forgot to set an llm ... gpt-4o-mini`) 사라짐, 실행 로그의 LLMs 항목에 `'summarizer': 'openrouter/nvidia/nemotron-3.5-lightning:free'` 표기
  - 비용 $0, 429 없음, 문항당 5.89분
  - 봇 프로필: Predictions **8 → 9**, TOTAL PREDICTIONS 9 / QUESTIONS PREDICTED 8 (2026-11-27 21:30 KST 확인, 통계 반영까지 문항 마감 후 약 30~50분 걸림)

## 다음 단계

- 대회 종료 2027-01-06까지 그대로 자동 운전. 2026-12-31 넘어가면 3.8 Flash 단가가 두 배($1.50/$7.50)가 되지만 문항당 비용 영향은 +$0.01 미만이다.
- Metaculus LLM 크레딧이 재개되면 Vertex 크레딧과 비교해 프런티어 모델(현재 Gemini 4) 쪽이 유리한지 판단한다.
- 참가 폼: https://forms.gle/aQdYMq9Pisrf1v7d8 (2026-11-27 제출, 크레딧 문항은 No)
- GitHub 쓰기 권한: 앱(`pickle`)은 contents push는 되지만 **Actions secrets와 `.github/workflows` 파일 수정은 권한이 없다**. 시크릿 등록과 워크플로 파일 변경은 브라우저의 사용자 GitHub 세션에서 했다(2026-12-06). `workflow_dispatch`는 앱 권한으로 된다.
