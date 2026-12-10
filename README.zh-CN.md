# Mihomo Rules

[English](README.md) · 简体中文

面向 [Mihomo](https://github.com/MetaCubeX/mihomo)（Clash.Meta）的独立 `rule-providers` 分流规则集。每个服务对应单独的 YAML 文件，文件之间无重复规则条目（`ytimg.l.google.com` 单独拆入 `youtube_rules.yaml`），方便将高带宽 YouTube 视频流与 AI、Google、Meta 服务分配到不同代理组。

## 规则清单

全仓共 **2** 个文件、合计 **601** 条不重复的 `DOMAIN-SUFFIX` 条目，文件内与文件间均无重复规则条目：

| 文件名 | 行为模式 / 格式 | 规则类型 | 条目数 | 覆盖范围 |
| :--- | :--- | :--- | ---: | :--- |
| [`ai_rules.yaml`](ai_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **584** | **Google 与 Alphabet（`400` 条）**：核心服务（`76`）、开发者与开源（`20`）、Google AI（`30`）、基础设施与杂项（`32`）、Alphabet 子公司（`5`）、Android 与硬件（`8`）、广告与统计（`15`）、消费与内容（`6`）、品牌顶级域 gTLD（`8`）、国家及地区顶级域 ccTLD（`200`）。**Meta（`88` 条）**：Meta 与 Llama（`41`）、集团与招聘（`4`）、Facebook 基础设施（`11`）、网络连通项目（`3`）、Instagram（`1`）、WhatsApp（`2`）、Messenger（`1`）、VR 与 Workrooms（`4`）、开发者与开源（`13`）、广告与收购（`8`）。**海外 AI 服务（`96` 条）**：OpenAI/ChatGPT/Sora、Anthropic/Claude、xAI/Grok、Perplexity、Phind、Mistral、Cohere、Stability AI、Hugging Face、Ollama、LangChain、Groq、Cerebras、Fireworks、Together、OpenRouter、Replicate、Cursor、Codeium/Windsurf、v0、Replit、Sourcegraph/Cody、Tabnine、JetBrains AI、Midjourney、Pika、Runway、Suno、Udio、ElevenLabs、Krea、Leonardo、Ideogram、Luma、Synthesia、HeyGen、Descript、Civitai、Poe、Character.AI、Jasper、Manus、DeepL 与 Microsoft Copilot。 |
| [`youtube_rules.yaml`](youtube_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **17** | 从 `ai_rules.yaml` 拆出的 YouTube 域名集，便于单独指定代理组。**核心与视频 CDN（`10` 条）**：`youtube.com`、`youtu.be`、`youtube-nocookie.com`、`ytimg.com`、`ytimg.l.google.com`、`googlevideo.com`、`ggpht.com`、`ggpht.cn`、`yt.be`、`youtube`。**子品牌（`7` 条）**：`youtubekids.com`、`youtubegaming.com`、`youtubeeducation.com`、`youtubego.com`、`youtubefanfest.com`、`youtubeartists.com`、`youtube-creator-community.com`。 |

> **共享第三方域名提示**：为保证海外 AI 网页端正常登录与交互，`ai_rules.yaml` 一并收录了 `auth0.com`、`intercom.io`（含 `intercomcdn.com`）、`livekit.cloud` 子域（如 `host.livekit.cloud`、`turn.livekit.cloud`）等通用认证、客服与实时通信域名，使用这些基础设施的其他网站也会走 `AI` 策略组。

## Mihomo 配置示例

在 Mihomo 配置文件中声明 `rule-providers`，并在 `rules` 中绑定对应策略组：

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

`googlevideo.com`、`ytimg.com`、`ytimg.l.google.com`、`ggpht.com` 等视频 CDN 域名仅包含在 `youtube_rules.yaml` 中。必须将 `RULE-SET,YouTube,...` 放在 `RULE-SET,AI,...` **之前**，否则 `ai_rules.yaml` 中的父级后缀 `DOMAIN-SUFFIX,google.com` 会提前匹配并吞掉 `ytimg.l.google.com`。按上述顺序配置后，可将 YouTube 视频流量导向大带宽节点，同时将 AI 与 Google 服务固定在指定地区出口。

## 命名约定

新增服务时，请在仓库根目录单独建文件，不要将无关服务混入同一文件：

- `<service>_rules.yaml`：`classical` 规则集（`behavior: classical`、`format: yaml`），顶层键为 `payload:`，可包含 `DOMAIN-SUFFIX`、`DOMAIN`、`DOMAIN-KEYWORD` 与 `IP-CIDR`（IP 规则可按需附加 `no-resolve`）。
- `<service>_domains.list`：纯域名列表，配套参数需指定 `behavior: domain` + `format: text`（避免沿用默认 `format: yaml` 导致解析报错）。

`<service>_rules.yaml` 文件结构示例：

```yaml
payload:
  - DOMAIN-SUFFIX,netflix.com
  - IP-CIDR,1.2.3.4/32,no-resolve
```

## 数据来源

规则列表由人工整理维护，参考并按需同步以下开源项目：

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [Accademia/Additional_Rule_For_Clash](https://github.com/Accademia/Additional_Rule_For_Clash)
