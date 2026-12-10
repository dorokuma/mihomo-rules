# Mihomo Rules

English | [简体中文](README.zh-CN.md)

Modular `rule-providers` routing sets for [Mihomo](https://github.com/MetaCubeX/mihomo) (Clash.Meta). Each target ecosystem lives in its own standalone file with zero cross-file domain overlap, keeping AI/Google/Meta policies cleanly decoupled from high-bandwidth YouTube video delivery.

## Rule Files Inventory

All counts below are verified directly against the YAML `payload` entries in this repository (**601** unique `DOMAIN-SUFFIX` rules across **2** files, with **0** duplicates and **0** shared rules between files):

| File | Behavior / Format | Rule Type | Rules | Scope and Verified Section Breakdown |
| :--- | :--- | :--- | ---: | :--- |
| [`ai_rules.yaml`](ai_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **584** | **Google & Alphabet (`400`)**: core services (`76`), developer & open source (`20`), Google AI (`30`), infrastructure & misc (`32`), Alphabet subsidiaries (`5`), Android & hardware (`8`), ads & measurement (`15`), consumer & content (`6`), brand gTLDs (`8`), global ccTLD matrix (`200`). **Meta (`88`)**: Meta family (`41`), group & careers (`4`), Facebook infra & brand (`11`), connectivity (`3`), Instagram (`1`), WhatsApp (`2`), Messenger (`1`), VR & Workrooms (`4`), developer & open source (`13`), ads & acquisitions (`8`). **Foreign AI services (`96`)**: OpenAI/ChatGPT/Sora, Anthropic/Claude, xAI/Grok, Perplexity, Phind, Mistral, Cohere, Stability AI, Hugging Face, Ollama, LangChain, Groq, Cerebras, Fireworks, Together, OpenRouter, Replicate, Cursor, Codeium/Windsurf, v0, Replit, Sourcegraph/Cody, Tabnine, JetBrains AI, Midjourney, Pika, Runway, Suno, Udio, ElevenLabs, Krea, Leonardo, Ideogram, Luma, Synthesia, HeyGen, Descript, Civitai, Poe, Character.AI, Jasper, Manus, DeepL, and Microsoft Copilot. |
| [`youtube_rules.yaml`](youtube_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **17** | Dedicated YouTube routing split out from `ai_rules.yaml` so video streams can bind to a separate proxy group. **YouTube core & video CDN (`10`)**: `youtube.com`, `youtu.be`, `youtube-nocookie.com`, `ytimg.com`, `ytimg.l.google.com`, `googlevideo.com`, `ggpht.com`, `ggpht.cn`, `yt.be`, `youtube`. **YouTube sub-brands (`7`)**: `youtubekids.com`, `youtubegaming.com`, `youtubeeducation.com`, `youtubego.com`, `youtubefanfest.com`, `youtubeartists.com`, `youtube-creator-community.com`. |

## Mihomo / Clash.Meta Configuration

Reference each file via `rule-providers` and bind it to your target policy groups with `RULE-SET`:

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

Place `RULE-SET,YouTube,...` above broad fallback rules (and keep YouTube separated from `ai_rules.yaml`) when routing YouTube video CDN traffic (`googlevideo.com`, `ytimg.com`, `ggpht.com`) to high-throughput nodes while pinning AI endpoints to dedicated regional exits.

## Adding Rule Sets and Naming Conventions

Create a standalone file at the repository root for each new service instead of merging unrelated services together.

### File Naming Conventions

- `<service>_rules.yaml`: `classical` rule provider (`behavior: classical`, `format: yaml`) under a top-level `payload:` list, supporting `DOMAIN-SUFFIX`, `DOMAIN`, `DOMAIN-KEYWORD`, and `IP-CIDR` (append `no-resolve` on IP rules when DNS resolution is undesired).
- `<service>_domains.list`: plain domain-only list intended for `behavior: domain` providers.

### Example (`netflix_rules.yaml`)

```yaml
payload:
  - DOMAIN-SUFFIX,netflix.com
  - IP-CIDR,1.2.3.4/32,no-resolve
```

Corresponding Mihomo configuration entry:

```yaml
rule-providers:
  Netflix:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/dorokuma/mihomo-rules/main/netflix_rules.yaml"
    path: ./ruleset/netflix_rules.yaml
    interval: 86400

rules:
  - RULE-SET,Netflix,Netflix
```

## Upstream Sources and Maintenance

Rule lists are curated and manually synchronized from upstream community datasets:

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [Accademia/Additional_Rule_For_Clash](https://github.com/Accademia/Additional_Rule_For_Clash)
