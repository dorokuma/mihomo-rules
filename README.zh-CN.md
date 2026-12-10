# Mihomo Rules

[English](README.md) | 简体中文

面向 [Mihomo](https://github.com/MetaCubeX/mihomo)（Clash.Meta）的模块化 `rule-providers` 分流规则集。按目标服务生态拆分为独立规则文件且文件间零域名重合，便于将 AI / Google / Meta 策略组与高带宽 YouTube 视频流独立调度至不同出口节点。

## 规则文件清单

以下条目数与规则类型均直接核对自仓库内 YAML 文件的 `payload` 列表（全仓共 **2** 个规则文件、合计 **601** 条唯一 `DOMAIN-SUFFIX` 规则，文件内零重复、文件间零重合）：

| 文件名 | 行为模式 / 格式 | 规则类型 | 条目数 | 覆盖范围与分组明细 |
| :--- | :--- | :--- | ---: | :--- |
| [`ai_rules.yaml`](ai_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **584** | **Google 与 Alphabet 全家桶（`400` 条）**：核心服务（`76`）、开发者与开源项目（`20`）、Google AI（`30`）、基础设施与杂项（`32`）、Alphabet 子公司（`5`）、Android 与硬件（`8`）、广告与统计基础设施（`15`）、内容与消费产品（`6`）、品牌顶级域 gTLD（`8`）、全球国家及地区顶级域 ccTLD 矩阵（`200`）。**Meta 全家桶（`88` 条）**：Meta 核心产品与 Llama（`41`）、集团与招聘（`4`）、Facebook 基础设施与品牌（`11`）、网络连通项目（`3`）、Instagram（`1`）、WhatsApp（`2`）、Messenger（`1`）、VR 与 Workrooms（`4`）、开发者与开源（`13`）、广告与收购业务（`8`）。**海外主流 AI 服务（`96` 条）**：涵盖 OpenAI/ChatGPT/Sora、Anthropic/Claude、xAI/Grok、Perplexity、Phind、Mistral、Cohere、Stability AI、Hugging Face、Ollama、LangChain、Groq、Cerebras、Fireworks、Together、OpenRouter、Replicate、Cursor、Codeium/Windsurf、v0、Replit、Sourcegraph/Cody、Tabnine、JetBrains AI、Midjourney、Pika、Runway、Suno、Udio、ElevenLabs、Krea、Leonardo、Ideogram、Luma、Synthesia、HeyGen、Descript、Civitai、Poe、Character.AI、Jasper、Manus、DeepL 与 Microsoft Copilot。 |
| [`youtube_rules.yaml`](youtube_rules.yaml) | `classical` / `yaml` | `DOMAIN-SUFFIX` | **17** | 从 `ai_rules.yaml` 独立拆出的 YouTube 专属域名集，确保视频流量可单独绑定代理策略。**YouTube 核心与视频 CDN（`10` 条）**：`youtube.com`、`youtu.be`、`youtube-nocookie.com`、`ytimg.com`、`ytimg.l.google.com`、`googlevideo.com`、`ggpht.com`、`ggpht.cn`、`yt.be`、`youtube`。**YouTube 子品牌（`7` 条）**：`youtubekids.com`、`youtubegaming.com`、`youtubeeducation.com`、`youtubego.com`、`youtubefanfest.com`、`youtubeartists.com`、`youtube-creator-community.com`。 |

## Mihomo / Clash.Meta 配置示例

在 Mihomo 配置文件中通过 `rule-providers` 声明远程规则集，并在 `rules` 中绑定到各自的目标策略组：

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

由于 `googlevideo.com`、`ytimg.com`、`ggpht.com` 等视频 CDN 域名已悉数移入 `youtube_rules.yaml`，上述配置可将 YouTube 高带宽视频流分配至大流量代理组，同时将 AI 与 Google 服务固定至特定地区出口节点。

## 扩展规则与文件命名规范

新增目标服务时，请在仓库根目录按服务粒度创建独立文件，避免混入无关服务的规则文件。

### 文件命名规范

- `<service>_rules.yaml`：`classical` 格式规则集（`behavior: classical`、`format: yaml`），顶层键为 `payload:`，可混合包含 `DOMAIN-SUFFIX`、`DOMAIN`、`DOMAIN-KEYWORD` 与 `IP-CIDR` 规则（IP 类规则建议按需附加 `no-resolve`）。
- `<service>_domains.list`：纯域名列表文件，适用于 `behavior: domain` 模式。

### 新增示例（`netflix_rules.yaml`）

```yaml
payload:
  - DOMAIN-SUFFIX,netflix.com
  - IP-CIDR,1.2.3.4/32,no-resolve
```

在 Mihomo 配置中增加对应引用：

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

## 上游数据来源与维护说明

本仓库规则集由人工整理维护，参考并按需同步以下上游开源规则项目：

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)
- [Accademia/Additional_Rule_For_Clash](https://github.com/Accademia/Additional_Rule_For_Clash)
