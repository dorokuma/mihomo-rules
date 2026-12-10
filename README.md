# Mihomo Rules

English · [简体中文](README.zh-CN.md)

Standalone `rule-providers` rule sets for [Mihomo](https://github.com/MetaCubeX/mihomo) (Clash.Meta). Each service group lives in its own YAML file with no duplicate rule entries (`ytimg.l.google.com` is split out into `youtube_rules.yaml`), so you can route YouTube video streams separately from AI, Google, and Meta traffic.

## Rule Sets

The repository contains **601** distinct `DOMAIN-SUFFIX` entries across **2** files, with no duplicate rule entries within or across files:

| File | Behavior / Format | Rule Type | Rules | Coverage |
| :--- | :--- | :--- | ---: | :--- |
| [`ai_rules.yaml`](ai_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **584** | **Google & Alphabet (`400`)**: core services (`76`), developer & open source (`20`), Google AI (`30`), infra & misc (`32`), Alphabet subsidiaries (`5`), Android & hardware (`8`), ads & analytics (`15`), consumer & content (`6`), brand gTLDs (`8`), regional ccTLDs (`200`). **Meta (`88`)**: Meta & Llama (`41`), corporate & careers (`4`), Facebook infra (`11`), connectivity (`3`), Instagram (`1`), WhatsApp (`2`), Messenger (`1`), VR & Workrooms (`4`), developer & open source (`13`), ads & acquisitions (`8`). **AI services (`96`)**: OpenAI/ChatGPT/Sora, Anthropic/Claude, xAI/Grok, Perplexity, Phind, Mistral, Cohere, Stability AI, Hugging Face, Ollama, LangChain, Groq, Cerebras, Fireworks, Together, OpenRouter, Replicate, Cursor, Codeium/Windsurf, v0, Replit, Sourcegraph/Cody, Tabnine, JetBrains AI, Midjourney, Pika, Runway, Suno, Udio, ElevenLabs, Krea, Leonardo, Ideogram, Luma, Synthesia, HeyGen, Descript, Civitai, Poe, Character.AI, Jasper, Manus, DeepL, and Microsoft Copilot. |
| [`youtube_rules.yaml`](youtube_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **17** | Split out from `ai_rules.yaml` for separate proxy routing. **Core & video CDN (`10`)**: `youtube.com`, `youtu.be`, `youtube-nocookie.com`, `ytimg.com`, `ytimg.l.google.com`, `googlevideo.com`, `ggpht.com`, `ggpht.cn`, `yt.be`, `youtube`. **Sub-brands (`7`)**: `youtubekids.com`, `youtubegaming.com`, `youtubeeducation.com`, `youtubego.com`, `youtubefanfest.com`, `youtubeartists.com`, `youtube-creator-community.com`. |

> **Shared third-party domains**: To keep sign-in, customer support widgets, and real-time voice or web sessions working on overseas AI web apps, `ai_rules.yaml` also includes general authentication, support, and real-time communication domains such as `auth0.com`, `intercom.io` (`intercomcdn.com`), and `livekit.cloud` subdomains (`host.livekit.cloud`, `turn.livekit.cloud`). Other websites using these providers will also route through your `AI` policy group.

## Mihomo Configuration

Declare each file under `rule-providers` and bind it to your target proxy groups with `RULE-SET`:

```yaml
rule-providers:
  AI:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/dorokuma/mihomo-rules/main/ai_rules.yaml"
    path: ./ruleset/ai_rules.yaml
    interval: 86400

  YouTube:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/dorokuma/mihomo-rules/main/youtube_rules.yaml"
    path: ./ruleset/youtube_rules.yaml
    interval: 86400

rules:
  - RULE-SET,YouTube,YouTube
  - RULE-SET,AI,AI
```

Video CDN domains (`googlevideo.com`, `ytimg.com`, `ytimg.l.google.com`, `ggpht.com`) live only in `youtube_rules.yaml`. You must place `RULE-SET,YouTube,...` **before** `RULE-SET,AI,...`; otherwise the parent suffix `DOMAIN-SUFFIX,google.com` in `ai_rules.yaml` matches first and captures `ytimg.l.google.com`. Keeping `YouTube` above `AI` sends video streams to high-bandwidth nodes while pinning AI and Google endpoints to dedicated regional exits.

## Naming Conventions

Add a separate file at the repository root for each new service instead of mixing unrelated services:

- `<service>_rules.yaml`: `classical` rule provider (`behavior: classical`, `format: yaml`) with a top-level `payload:` list supporting `DOMAIN-SUFFIX`, `DOMAIN`, `DOMAIN-KEYWORD`, and `IP-CIDR` (append `no-resolve` to IP rules when needed).
- `<service>_domains.list`: plain-text domain list for `behavior: domain` + `format: text` providers (specify `format: text` explicitly so Mihomo does not default to `format: yaml` and fail to parse).

Example `<service>_rules.yaml` structure:

```yaml
payload:
  - DOMAIN-SUFFIX,netflix.com
  - IP-CIDR,1.2.3.4/32,no-resolve
```

## Sources

Curated and manually updated from upstream community rule sets:

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [Accademia/Additional_Rule_For_Clash](https://github.com/Accademia/Additional_Rule_For_Clash)
