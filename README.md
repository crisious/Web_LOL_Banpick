# LoL Replay Coach

**Riot Match-V5 기반 듀얼 AI 경기 코칭 대시보드 및 Fearless Draft 패널**

리그 오브 레전드 경기 데이터를 Riot API로 수집·정규화하고, **Claude(코칭 분석)**와 **Codex(레드팀 비판)** 두 에이전트가 병렬로 해석한 뒤 동의·불일치 지점까지 대조해 주는 웹 애플리케이션입니다. 주력 화면인 **Replay Coach 대시보드(`/`)**와 함께 방송용 **Fearless Draft 관리자 패널(`/admin.html`)** 프로토타입을 한 저장소에 담고 있습니다.

[핵심 기능](#핵심-기능) · [분석 파이프라인](#분석-파이프라인) · [로컬 실행](#로컬-실행) · [API 및 프로젝트 구조](#api-및-프로젝트-구조)

![LoL Replay Coach 시작 화면. 저장된 27개 경기 샘플 열기 버튼과 Riot ID 최근 10게임 조회 입력 폼이 나란히 배치되어 있습니다.](docs/images/dashboard-overview.png)

## 핵심 기능

1. **Riot ID 조회와 시즌 챔피언 히스토리 집계**: `gameName + tagLine + region`을 입력하면 최근 10경기 요약(챔피언·포지션·승패·KDA·분당 CS·패치)과 솔로/자유 랭크 티어를 즉시 불러옵니다. 챔피언 탭에서는 현재 시즌 랭크 전적을 SSE 스트림으로 집계해 7컬럼 정렬 표와 24시간 로컬 캐시를 제공합니다.
2. **관찰된 사실과 AI 해석을 분리한 듀얼 에이전트 코칭**: 경기 타임라인에서 추출한 70여 개 `challenges` 지표와 와드·아이템·오브젝트 로그를 바탕으로 **Claude**는 균형 잡힌 강·약점 개선안을, **Codex**는 놓치기 쉬운 구조적 허점을 독립 분석합니다. 두 에이전트가 모두 실패할 경우에도 규칙 기반 분석기로 자동 전환됩니다.
3. **상세 코칭 대시보드 및 Fearless Draft 보조 패널**: 전투·생존·수입·시야·오브젝트 종합 점수 링, 10인 익명 플레이 스코어 코칭, 초반·중반·후반 페이즈 요약, KDA·시야·빌드·타워 타임라인을 한 화면에서 탐색합니다. `/admin.html`에서는 방송용 피어리스 드래프트 턴·타이머·픽밴 상태를 편집할 수 있습니다.

## 분석 파이프라인

```mermaid
flowchart LR
  Riot["Riot API\n(account · match-v5 · league-v4)"] --> Norm["정규화 엔진\n(normalized-match.json)"]
  Norm --> Payload["buildLlmPayload()"]
  Payload --> Claude["Claude CLI (claude --print)\n코칭 · 개선점 분석"]
  Payload --> Codex["Codex CLI (codex exec -)\n레드팀 · 구조적 비판"]
  Claude --> Comp["스키마 검증 · buildComparison()\n(동의 / 불일치 분류)"]
  Codex --> Comp
  Comp --> Store["data/samples/\n(analysis + comparison JSON)"]
```

## 로컬 실행

외부 npm 런타임 패키지를 설치하지 않고 **Node.js 내장 모듈만으로 동작**합니다(Node.js 20 이상 권장).

```bash
cp .env.example .env      # RIOT_API_KEY=RGAPI-... 및 PORT=8123 설정
node server.js            # 기본 실행 -> http://127.0.0.1:8123
```

- **Replay Coach 대시보드**: `http://127.0.0.1:8123/` (저장된 20여 개 경기 샘플은 Riot API 키 없이도 바로 열람 가능)
- **Fearless Draft 관리자 패널**: `http://127.0.0.1:8123/admin.html`

외부 공개용 데모를 띄울 때는 실시간 생성 API를 잠그는 `readonly` 모드 또는 토큰 기반 `protected` 모드를 사용합니다.

```bash
npm run start:readonly
PUBLIC_DEMO_TOKEN=replace-with-random-token TRUST_PROXY=1 npm run start:protected
```

## API 및 프로젝트 구조

| Method | Path | 설명 |
| --- | --- | --- |
| `GET` | `/healthz` | 서버 상태, 공개 데모 모드 유효성, 진행 중인 샘플 생성 집계 진단 |
| `GET` | `/api/samples` · `/api/samples/:id` | 저장된 샘플 목록 및 정규화·분석·비교 리포트 번들 조회 |
| `POST` | `/api/recent-matches` | Riot ID 기준 최근 경기 목록 페이지네이션 조회 |
| `POST` | `/api/champion-history` | 현재 시즌 랭크 챔피언별 성적 SSE 스트리밍 집계 |
| `POST` | `/api/generate-sample` | 선택한 경기의 Riot 데이터 수집 + 듀얼 AI 분석 번들 생성 |

- [`server.js`](server.js) · [`lib/`](lib/): 무의존성 HTTP 서버, Riot API 파이프라인, Claude/Codex 병렬 오케스트레이터, 매니페스트 검증기
- [`index.html`](index.html) · [`main.js`](main.js) · [`styles.css`](styles.css): Replay Coach UI 상태 머신 및 WCAG 2.1 AA 접근성·반응형 다크 테마 디자인 토큰
- [`admin.html`](admin.html) · [`admin.js`](admin.js) · [`draft-state.js`](draft-state.js): Fearless Draft 방송 관리자 패널 프로토타입
- [`data/samples/`](data/samples/): 사전 분석된 경기 샘플 번들과 `manifest.json`

<details>
<summary>단위·스모크 테스트 및 운영 보안 참고</summary>

외부 의존성 없는 순수 함수 회귀 테스트와 읽기 전용/보호 데모 스모크 검증을 내장하고 있습니다.

```bash
npm test                     # 스키마(109건) · 챔피언 집계 · LLM 페이로드(90건) 전체 실행
npm run smoke:readonly       # 로컬 read-only 데모 안전성 및 정적 파일 차단 검증
```

- **비밀키 및 경로 보호**: `RIOT_API_KEY`는 서버 내부에서만 사용하며, 업스트림 오류 발생 시에도 내부 경로나 토큰 문자열 대신 고정된 한국어 오류 코드만 반환합니다. 외부 데모 모드에서는 정적 파일 허용 목록 외 `.env`, `server.js`, `data/**` 직접 접근을 차단합니다.
- 상세 배포·스모크 규격: [`external-access-deployment-plan.md`](external-access-deployment-plan.md) · [`design-tokens.md`](design-tokens.md) · [`CHANGELOG.md`](CHANGELOG.md)
- **현재 한계 및 고지**: 개발용 Riot API 키는 24시간마다 갱신이 필요하며 `.rofl` 원본 파일 직접 파싱은 지원하지 않습니다. 본 프로젝트는 비공식 팬메이드 분석 프로토타입으로 Riot Games의 공식 제품이나 보증 대상이 아닙니다.

</details>
