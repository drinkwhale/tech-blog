---
title: "OpenRouter 사용법과 IDE별 설정: VS Code·Cursor·JetBrains·Zed"
date: 2026-12-30T12:52:51+09:00
draft: true
description: "OpenRouter API 키 발급부터 VS Code, Cursor(현 Grok Build), JetBrains, Zed, Claude Code 설정까지. 도구별 Base URL, 자동완성 제약, 비용·프라이버시 설정을 다룹니다."
tags: ["OpenRouter", "LLM", "VS Code", "Cursor", "JetBrains", "Zed", "Claude Code"]
categories: ["AI"]
---

## TL;DR

> OpenRouter는 여러 회사의 LLM을 API 키 하나와 단일 엔드포인트로 호출하게 해주는 게이트웨이다.
> IDE 연결에서 가장 많이 틀리는 값은 Base URL이다. 같은 키를 쓰더라도 Cursor는 `/api/v1/cursor`, Claude Code는 `/api`, 나머지는 대체로 `/api/v1`이다.
> 연결되는 것은 채팅과 에이전트다. 인라인 자동완성은 대부분 IDE 자체 모델을 계속 쓴다.

| 항목 | 내용 |
| ---- | ---- |
| 기준일 | 2026-12-30 |
| 근거 | OpenRouter 및 각 IDE 공식 문서, OpenRouter 공개 모델 API |
| 다루는 도구 | VS Code(Copilot, Cline), Cursor(현 Grok Build), JetBrains, Zed, Claude Code |
| 검증 범위 | 문서 대조로 작성했으며, 모든 IDE에서 직접 실행해 본 결과는 아님 |

---

## 무엇인가 (What)

OpenRouter는 애플리케이션과 모델 제공사 사이에 놓이는 LLM 게이트웨이다. OpenAI 호환 API를 제공하므로, Base URL을 바꿀 수 있는 도구라면 대부분 연결할 수 있다.

| 구분 | 제공사 API 직접 사용 | OpenRouter 경유 |
| ---- | -------------------- | --------------- |
| API 키 | 제공사마다 발급 | 1개 |
| 결제 | 제공사마다 별도 | 크레딧 선충전으로 통합 |
| 모델 교체 | SDK·키·엔드포인트 변경 | 모델 ID만 변경 |
| 제공사 장애 | 직접 우회 구현 | 같은 모델의 다른 제공사로 자동 재시도 |
| 추론 단가 | 제공사 정가 | 정가 그대로, 크레딧 구매 시 수수료 |
| 데이터 경로 | 제공사 | OpenRouter + 제공사 |

2026-12-30에 공개 모델 API를 조회했을 때 `:batch`, `:free` 같은 변형까지 합쳐 491개 항목이 나왔다.

### 모델 ID 읽는 법

| 형태 | 예시 | 의미 |
| ---- | ---- | ---- |
| `제공사/모델` | `deepseek/deepseek-v4-flash` | 특정 모델 고정 |
| `~제공사/모델-latest` | `~anthropic/claude-sonnet-latest` | 최신 버전을 따라가는 별칭. 앞의 `~`까지가 ID |
| `:free` | `~z-ai/glm-latest:free` | 무료 버전. 목록에 있는 모델만 가능 |
| `:nitro` | `deepseek/deepseek-v4-flash:nitro` | 처리량이 높은 제공사 우선 |
| `:floor` | `deepseek/deepseek-v4-flash:floor` | 가격이 낮은 제공사 우선 |
| `openrouter/auto` | 그대로 사용 | 요청마다 OpenRouter가 모델 선택 |

---

## 왜 필요한가 (Why)

### 제공사별 직접 연결의 한계

아래는 IDE마다 제공사 키를 따로 등록했을 때의 구조다.

```mermaid
flowchart LR
  V[VS Code] --> A[Anthropic]
  V --> O[OpenAI]
  J[JetBrains] --> A
  J --> O
  Z[Zed] --> O
  Z --> D[DeepSeek]
```

- **키 관리**: IDE 수와 제공사 수를 곱한 만큼 등록할 곳이 늘어난다. 키를 교체할 때도 전부 찾아다녀야 한다.
- **비용 파악**: 청구서가 제공사별로 나뉘어 어떤 도구가 얼마나 썼는지 한눈에 보이지 않는다.
- **장애 대응**: 제공사가 429나 5xx를 반환하면 IDE에서 직접 모델을 바꿔야 한다.

OpenRouter를 쓰면 등록 대상이 하나로 줄고, 사용량은 [Activity](https://openrouter.ai/activity) 화면에 모인다. IDE별로 키를 나눠 발급하면 도구별 비용과 한도도 분리할 수 있다.

### 쓰지 않는 편이 나은 경우

- 제공사 한 곳의 모델만 쓰고, 이미 구독 요금제로 충분할 때
- 사내 보안 정책상 코드가 중간 사업자를 거칠 수 없을 때
- 인라인 자동완성 모델만 바꾸고 싶을 때

---

## 어떻게 동작하는가 (How)

아래는 IDE에서 보낸 요청이 처리되는 흐름이다.

```mermaid
sequenceDiagram
  participant I as IDE
  participant R as OpenRouter
  participant P1 as 제공사 A
  participant P2 as 제공사 B
  I->>R: 모델 ID + API 키
  R->>R: 크레딧·한도 확인, 제공사 선택
  R->>P1: 요청 전달
  P1-->>R: 429 또는 5xx
  R->>P2: 같은 모델로 재시도
  P2-->>R: 응답
  R-->>I: 응답 전달, 크레딧 차감
```

제공사 선택에는 실효 가격, 처리량, 첫 토큰 지연, 429 비율, 안정성, tool call 품질이 반영된다. 별도 설정이 없어도 기본으로 적용된다.

### Step 1. 키 발급과 한도 설정

1. [openrouter.ai](https://openrouter.ai)에 가입하고 [Credits](https://openrouter.ai/settings/credits)에서 충전한다.
2. [API Keys](https://openrouter.ai/settings/keys)에서 IDE별로 키를 만든다. 키는 `sk-or-`로 시작한다.
3. 키마다 credit limit을 지정한다. 에이전트가 반복 호출에 빠져도 손실이 한도 안에서 멈춘다.

macOS라면 키를 `.zshrc`에 평문으로 적지 말고 Keychain에 넣는다.

```bash
# 실행하면 키 입력을 요청한다 (셸 히스토리에 키가 남지 않음)
security add-generic-password -a "$USER" -s openrouter -w
```

```bash
# ~/.zshrc : Keychain에서 읽어 환경변수로 노출
export OPENROUTER_API_KEY="$(security find-generic-password -s openrouter -w)"
```

### Step 2. IDE 연결 전에 curl로 확인

키 문제와 IDE 설정 문제를 먼저 분리해 두면 원인을 찾기 쉽다.

```bash
# 키 상태와 남은 한도 조회
curl -s https://openrouter.ai/api/v1/key \
  -H "Authorization: Bearer $OPENROUTER_API_KEY"
```

```bash
# 실제 모델 호출 (소액의 크레딧이 차감됨)
curl -s https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek/deepseek-v4-flash",
    "messages": [{"role": "user", "content": "ping"}]
  }'
```

여기까지 성공했다면 이후의 오류는 IDE 쪽 설정에서 찾으면 된다.

---

## IDE별 OpenRouter 설정

### 한눈에 보는 설정값

| 도구 | 연결 방식 | Base URL | 인라인 자동완성 |
| ---- | --------- | -------- | --------------- |
| VS Code Copilot | Custom Endpoint | `https://openrouter.ai/api/v1/responses` | 미적용 |
| VS Code + Cline | 내장 provider | 입력 불필요 | 해당 없음 |
| Cursor (Grok Build) | OpenAI Base URL 재정의 | `https://openrouter.ai/api/v1/cursor` | 미적용 |
| JetBrains AI Assistant | OpenAI-compatible | `https://openrouter.ai/api/v1` | 별도 설정, 전용 모델 필요 |
| Zed | 내장 provider | 입력 불필요 | 이 설정과 별개 |
| Claude Code (CLI·확장) | 환경변수 | `https://openrouter.ai/api` | 해당 없음 |

### VS Code: GitHub Copilot Chat

VS Code의 BYOK(Bring Your Own Key)는 채팅과 유틸리티 작업에 적용된다. 인라인 제안과 시맨틱 검색은 여전히 GitHub Copilot 서비스를 쓴다.

1. Command Palette에서 **Chat: Manage Language Models**를 실행한다.
2. **Add Models → Custom Endpoint**를 선택하고 그룹 이름과 키를 입력한다.
3. API type은 **Responses**를 고른다.
4. 열리는 `chatLanguageModels.json`에 모델을 등록한다.

```json
[
  {
    "name": "OpenRouter",
    "vendor": "customendpoint",
    "apiKey": "${input:openrouterApiKey}",
    "apiType": "responses",
    "models": [
      {
        "id": "~anthropic/claude-sonnet-latest",
        "name": "Claude Sonnet (OpenRouter)",
        "url": "https://openrouter.ai/api/v1/responses",
        "statefulResponses": false,
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxOutputTokens": 64000
      }
    ]
  }
]
```

놓치기 쉬운 값은 세 가지다.

- **`apiType: responses`**: OpenRouter는 Copilot에서 Responses를 쓰라고 안내한다. Chat Completions로 두면 같은 턴이 두 번 전송되어 답변이 중복되거나 `missing_finish_reason` 오류가 날 수 있다.
- **`statefulResponses: false`**: VS Code의 기본값은 `true`이고, 이때 `previous_response_id`를 보낸다. OpenRouter의 Responses API는 stateless라서 이 값이 있으면 `400`으로 거부한다.
- **`toolCalling: true`**: 이 값이 없으면 에이전트용 모델 목록에 나타나지 않는다.

Copilot harness에서 쓰려면 `chat.agentHost.byokModels.enabled` 설정도 켠다. Copilot Business·Enterprise 사용자는 관리자가 **Bring Your Own Language Model Key in VS Code** 정책을 허용해야 한다.

### VS Code: Cline 확장

Cline은 OpenRouter를 내장 provider로 지원해서 설정이 가장 짧다.

1. Cline 패널의 설정 아이콘을 누른다.
2. **API Provider**에서 **OpenRouter**를 선택한다.
3. 키를 붙여 넣고 모델을 고른다.

Gemini 계열을 쓸 때는 **Enable Prompt Caching**을 직접 체크해야 캐싱이 적용된다.

### Cursor(현 Grok Build) 설정

Cursor는 2026년 11월 30일 Grok Build로 이름이 바뀌었다. OpenRouter 문서는 아직 Cursor라는 이름을 쓰며, 연동은 베타로 표시되어 있다.

1. 설정의 **Models → API Keys**를 연다.
2. **OpenAI API Key**를 켜고 OpenRouter 키를 입력한다.
3. **Override OpenAI Base URL**을 켜고 아래 주소를 입력한다.

```text
https://openrouter.ai/api/v1/cursor
```

4. **+ Add model**로 `~anthropic/claude-sonnet-latest` 같은 모델 ID를 추가한다.

오래된 글에는 `/api/v1`로 안내된 경우가 많다. 이 주소로는 Cursor의 tool 형식이 처리되지 않아 에이전트의 도구 호출이 실패할 수 있다.

미리 알아둘 제약은 다음과 같다.

- Tab 자동완성은 항상 내장 모델을 쓴다.
- Auto와 Composer는 등록한 키를 거치지 않을 수 있다.
- 요청은 IDE 제조사의 서버를 거쳐 OpenRouter로 간다. 자체 키를 쓰면 IDE 쪽의 Zero Data Retention 정책도 적용되지 않는다.
- 현재 공식 BYOK 도움말에는 Base URL 재정의 항목이 없다. 메뉴가 보이지 않으면 버전에 따른 변경을 의심해야 한다.

### JetBrains 설정 (IntelliJ IDEA, PyCharm, GoLand 등)

AI Assistant 플러그인에서 설정한다.

1. **Settings → Tools → AI Assistant → Providers & API keys**를 연다.
2. **Third-party AI providers**에서 OpenAI 호환 provider를 고른다.
3. URL에 `https://openrouter.ai/api/v1`, API Key에 OpenRouter 키를 넣는다.
4. MCP 도구를 쓴다면 **Tool calling**을 켜고 **Test Connection**을 누른다.
5. **Models Assignment**에서 Core features와 Instant helpers에 모델을 지정한다.

5번을 건너뛰면 연결 테스트는 성공해도 모델이 AI Chat에서만 보인다. OpenAI 호환 엔드포인트의 모델은 커밋 메시지 생성 같은 기능에 자동 배정되지 않기 때문이다.

코드 자동완성은 같은 화면의 **AI Completion**에서 따로 설정한다. FIM(Fill-in-the-Middle)을 지원하는 코드 완성 전용 모델이 필요하고, 일반 채팅 모델은 대체로 맞지 않는다.

터미널 에이전트인 Junie CLI를 쓴다면 환경변수 하나로 끝난다.

```bash
export JUNIE_OPENROUTER_API_KEY="$OPENROUTER_API_KEY"
```

### Zed

Zed도 OpenRouter를 내장 provider로 지원한다. **Settings → AI → LLM Providers**의 OpenRouter 항목에 키를 입력하거나, `OPENROUTER_API_KEY` 환경변수를 사용한다. 화면에서 입력한 키는 `settings.json`이 아니라 시스템 키체인에 저장된다.

기본 모델은 `settings.json`에 명시한다.

```json
{
  "agent": {
    "default_model": {
      "provider": "openrouter",
      "model": "~anthropic/claude-sonnet-latest"
    }
  },
  "language_models": {
    "open_router": {
      "api_url": "https://openrouter.ai/api/v1",
      "available_models": [
        {
          "name": "~anthropic/claude-sonnet-latest",
          "display_name": "Claude Sonnet (OpenRouter)",
          "max_tokens": 1000000,
          "max_output_tokens": 64000,
          "supports_tools": true,
          "supports_images": true,
          "provider": {
            "allow_fallbacks": true,
            "data_collection": "deny"
          }
        }
      ]
    }
  }
}
```

provider 값은 `openrouter`인데 설정 키는 `open_router`다. 철자가 달라서 복사할 때 틀리기 쉽다. 대신 Zed는 `data_collection` 같은 라우팅 조건을 모델별로 IDE에서 바로 지정할 수 있다.

### Claude Code (CLI와 VS Code 확장)

Claude Code는 Anthropic Messages API 형식을 쓰므로 주소가 다르다. 뒤에 `/v1/messages`를 스스로 붙이기 때문에 `/api/v1`을 넣으면 경로가 중복되어 404가 난다.

```bash
# ~/.zshrc : OPENROUTER_API_KEY를 정의한 줄보다 아래에 둔다
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""   # 반드시 빈 문자열로 지정
```

기존에 Anthropic 계정으로 로그인했다면 `/logout` 후 다시 실행한다. `/status`에 아래처럼 나오면 정상이다.

```text
Auth token: ANTHROPIC_AUTH_TOKEN
Anthropic base URL: https://openrouter.ai/api
```

VS Code 확장까지 함께 쓰려면 환경변수 대신 `~/.claude/settings.json`에 넣는 편이 낫다. 확장과 CLI가 이 파일을 공유한다. `env` 값은 셸 변수를 확장하지 않으므로, 키는 `apiKeyHelper`로 Keychain에서 읽는다.

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_API_KEY": ""
  },
  "apiKeyHelper": "security find-generic-password -s openrouter -w"
}
```

이 방식을 쓸 때는 셸에서 `ANTHROPIC_AUTH_TOKEN`을 제거한다. 두 값이 함께 있으면 `ANTHROPIC_AUTH_TOKEN`이 우선한다. 확장에서 로그인 화면이 계속 뜨면 `claudeCode.disableLoginPrompt` 설정을 켠다.

OpenRouter는 Claude Code 연동에 대해 Anthropic이 직접 제공하는 엔드포인트에서만 동작을 보장한다고 밝히고 있다. 다른 회사 모델도 지정할 수 있지만 정상 동작을 전제로 쓰기는 어렵다.

---

## 비용과 프라이버시 점검

### 비용

- 추론 단가에는 마진이 붙지 않는다. 대신 PayGo Standard 기준으로 카드 충전 시 5.5%(최소 $0.80) 수수료가 붙는다.
- $5를 충전하면 최소 수수료 때문에 $5.80이 결제된다. 소액으로 자주 충전할수록 불리하다.
- 무료 모델은 하루 50회로 제한되고, 누적 10크레딧 이상 구매하면 1,000회로 늘어난다. 에이전트는 작업 한 건에 여러 번 호출하므로 50회는 금방 소진된다.

### 프라이버시

- OpenRouter는 프롬프트와 응답을 기본적으로 저장하지 않는다. 다만 안전 관련 보관 등 문서에 명시된 예외가 있다.
- 제공사의 보관·학습 정책은 제각각이다. [Privacy 설정](https://openrouter.ai/settings/privacy)에서 학습에 쓰는 제공사를 제외할 수 있고, 유료 모델과 무료 모델의 설정이 나뉘어 있다.
- 업무 코드를 다룬다면 ZDR(Zero Data Retention) 전용 라우팅을 켜고, 회사의 외부 전송 정책부터 확인한다.

---

## 자주 만나는 오류

| 증상 | 원인 | 조치 |
| ---- | ---- | ---- |
| `401` | OpenAI 키를 넣었거나 환경변수가 비어 있음 | `sk-or-` 키인지 확인, Step 2의 curl 실행 |
| `402` | 잔액 또는 키 한도 부족 | `/api/v1/key`의 `limit_remaining` 확인, 최대 출력 토큰 축소 |
| `403` | 조직·워크스페이스·키 예산 초과 | 관리자에게 예산 확인 |
| `429` | 무료 모델 일일 한도 또는 요청 한도 초과 | 유료 모델로 전환. 키를 추가로 발급해도 한도는 늘지 않음 |
| Claude Code에서 `404` | Base URL에 `/v1`까지 입력 | `https://openrouter.ai/api`로 수정 |
| Copilot 답변이 두 번 표시 | Chat Completions 사용 | Responses로 변경 |
| Copilot에서 `400` | stateful Responses 사용 | `statefulResponses: false` 추가 |
| Cursor에서 도구 호출 실패 | 일반 `/api/v1` 주소 사용 | `/api/v1/cursor`로 변경 |
| 모델을 찾을 수 없음 | `-latest` 별칭에서 `~` 누락 | `~anthropic/...` 형식으로 입력 |

---

## 선택 가이드

| 상황 | 추천 |
| ---- | ---- |
| 설정을 최소화하고 싶다 | Cline 또는 Zed. OpenRouter가 내장되어 있다 |
| Copilot Chat 화면을 유지하고 싶다 | VS Code Custom Endpoint + Responses |
| JetBrains를 주로 쓴다 | AI Assistant에 연결하고 Models Assignment까지 지정 |
| Cursor를 이미 구독 중이다 | 내장 모델을 우선 쓰고, 없는 모델만 OpenRouter로 추가 |
| Claude Code를 쓴다 | Anthropic 모델로 한정해 연결 |

처음이라면 한도를 낮게 건 키 하나로 curl 호출부터 확인하고, 주로 쓰는 IDE 하나만 연결해 보는 순서를 권한다.

---

## 참고 자료

- [OpenRouter Quickstart](https://openrouter.ai/docs/quickstart)
- [OpenRouter FAQ: 요금과 수수료](https://openrouter.ai/docs/faq)
- [OpenRouter Limits](https://openrouter.ai/docs/api_reference/limits)
- [OpenRouter Provider Routing](https://openrouter.ai/docs/guides/routing/provider-selection)
- [OpenRouter Responses API](https://openrouter.ai/docs/api_reference/responses/overview)
- [OpenRouter Data Collection](https://openrouter.ai/docs/guides/privacy/data-collection)
- [OpenRouter: GitHub Copilot 연동](https://openrouter.ai/docs/cookbook/coding-agents/github-copilot-byok)
- [OpenRouter: Cursor 연동](https://openrouter.ai/docs/cookbook/coding-agents/cursor-integration)
- [OpenRouter: Claude Code 연동](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration)
- [OpenRouter: Junie CLI 연동](https://openrouter.ai/docs/cookbook/coding-agents/junie)
- [VS Code: 모델 제공자 추가](https://code.visualstudio.com/docs/agent-customization/model-providers)
- [Claude Code: VS Code 확장](https://code.claude.com/docs/en/vs-code)
- [Cline: OpenRouter 설정](https://docs.cline.bot/provider-config/openrouter)
- [Grok Build: 자체 API 키 사용](https://cursor.com/help/models-and-usage/api-keys)
- [Cursor의 Grok Build 개명 보도](https://teslanorth.com/2026/11/30/cursor-grok-build-rebrand-desktop-terminal/)
- [JetBrains AI Assistant: 외부 모델 연결](https://www.jetbrains.com/help/ai-assistant/use-custom-models.html)
- [JetBrains IDE Services: OpenRouter 엔드포인트](https://www.jetbrains.com/help/ide-services-cloud/manage-aie.html)
- [Zed: Use a Gateway](https://zed.dev/docs/ai/use-a-gateway)
