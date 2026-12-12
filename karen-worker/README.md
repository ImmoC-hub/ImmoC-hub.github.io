# Karen 중계 서버 (Cloudflare Worker)

사이트(정적)에 API 키를 넣으면 누구나 볼 수 있으므로, 키는 이 Worker에만 비밀값으로 둔다.

## 배포 (대시보드, 5분)
1. https://dash.cloudflare.com 가입/로그인 → **Workers & Pages** → **Create** → **Create Worker**
2. 이름을 `karen`으로 → **Deploy** → **Edit code**
3. 기본 코드를 지우고 `worker.js` 전체를 붙여넣기 → **Deploy**
4. Worker 화면 → **Settings → Variables and Secrets**
   - `API_KEY` : LLM API 키 → 반드시 **Secret** 타입으로
   - `PROVIDER` : `anthropic` / `openai` / `gemini` 중 하나 (Text)
   - (선택) `MODEL` : 모델 이름을 바꾸고 싶을 때
   - (충남대 API 키 사용 시) `PROVIDER`=`anthropic`, `MESSAGES_URL`=`https://factchat-cloud.mindlogic.ai/v1/gateway/claude/v1/messages/`
5. Worker 주소(예: `https://karen.<계정>.workers.dev`)를 `_config.yml`의 `karen_endpoint`에 넣기

## 안전장치
- 허용 출처: `https://immoc-hub.github.io`만 응답
- IP당 분당 12회, 대화 최근 10턴·메시지 800자 제한, 답변 최대 400토큰
- **LLM 콘솔에서 월 사용 한도(spend limit)를 꼭 설정할 것**

## Karen이 아는 내용 수정
`worker.js`의 `PROFILE` 부분을 고치고 다시 Deploy.

## 방명록 (Guestbook)
- Worker에 KV 바인딩 `GB`가 연결되어 있어야 함 (Settings → Bindings → KV namespace, 변수 이름 `GB`)
- 글 삭제: Cloudflare → Storage & databases → Workers KV → `karen-guestbook` → `gb:`로 시작하는 키 삭제
- 스팸 방지: 숨은 입력칸(봇 차단), 작성 3초 미만 차단, 링크 금지, IP당 10분에 3개
