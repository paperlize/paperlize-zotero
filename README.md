# Paperlize for Zotero 10 & 11

> 在 Zotero 阅读器里向论文提问，点击回答中的 `[Pn]` 页码跳回 PDF 原文核对。  
> Ask questions inside the Zotero 10 / 11 PDF reader and click `[Pn]` page badges to jump straight back to the source page for verification.

**官网 / Website**: [https://paperlize.cn](https://paperlize.cn) · **安装指南 / Install**: [https://paperlize.cn/install](https://paperlize.cn/install) · **定价说明 / Pricing**: [https://paperlize.cn/pricing](https://paperlize.cn/pricing) · **最新版本下载 / Latest Release**: [Releases](https://github.com/paperlize/paperlize-zotero/releases/latest)

![Paperlize in Zotero 10 PDF Reader](https://paperlize.cn/paperlize-reader-main.png)

---

## 关于本仓库 / About This Repository

本仓库是 **Paperlize 官方安装包发行与问题反馈仓库（Release-only Repository）**：

- **发布安装包**：通过 [GitHub Releases](https://github.com/paperlize/paperlize-zotero/releases) 分发与官网完全一致的 `.xpi` 插件包（含 SHA-512 校验值），便于 Zotero 中文社区插件商店及插件目录自动同步更新。
- **收集反馈**：欢迎在 [Issues](https://github.com/paperlize/paperlize-zotero/issues) 提交 Bug 反馈、兼容性报告或功能建议。
- **授权说明**：Paperlize 自有程序为商业闭源专有软件（详见 [`LICENSE`](LICENSE)），本仓库不包含自有源代码；插件内使用的第三方开源组件按各自许可证提供（详见 [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)）。由呼啸科技运营，与 Zotero 官方无隶属关系。

---

## 核心特性 / Key Features

- **零配置开箱即用**：国内备案服务（浙ICP备2026047911号-4），安装 `.xpi` 后在 Zotero 10 / 11 阅读器侧栏微信扫码即可提问，无需自备海外 API Key 或配置代理。
- **`[Pn]` 页码溯源与点击跳页**：回答中有原文依据的结论会附带已验证的 `[Pn]` 页码标记，点击即可直接跳回 PDF 对应页核对原句、表格与受试者流程图；无页码证据的标记会灰显区分。页码帮助定位，不代替人工查证。
- **阅读器上下文协同**：支持 PDF 全文分段检索、划词发送提问、右键批注追问与图表截图提问，内置数学公式（KaTeX）渲染。
- **受控写回 Zotero**：支持将整理好的结论写回 Zotero 条目笔记（Note）、标签（Tag）或收藏夹（Collection），每次写入前均弹出参数可编辑的确认框，也支持一键导出 GB/T 7714、APA、IEEE、BibTeX 等引文格式。

---

## 下载与安装 / Installation

**兼容版本**：Zotero 10 / 11 桌面版（`10.0 – 11.*`，支持 macOS / Windows / Linux）

1. 前往本仓库 [**Releases 页面**](https://github.com/paperlize/paperlize-zotero/releases/latest) 或官网 [https://paperlize.cn/install](https://paperlize.cn/install) 下载最新的 `paperlize.xpi`（*Safari 浏览器如自动解压，请右键链接选择「下载链接的文件」*）。
2. 打开 Zotero 10 或 Zotero 11 桌面版，点击顶部菜单 **工具（Tools） → 插件（Plugins）**。
3. 点击右上角齿轮图标 ⚙️，选择 **Install Plugin From File…（从文件安装插件）**，选中刚下载的 `.xpi` 文件。
4. 双击打开任意英文或中文 PDF 文献，在右侧面板切换到 **Paperlize**，微信扫码登录即可开始提问。

> 安装完成后，后续版本可通过 Zotero 内置插件更新机制自动检测并升级（更新清单：`https://paperlize.cn/download/update.json`）。

---

## 定价与免费额度 / Pricing

采用 **部分免费（Freemium）+ 按点数计费** 模式，**不设自动续费包月陷阱**：

- **每日免费额度**：登录用户每天自动获得 **10 点免费额度**，可直接使用免费档模型（`Qwen4 35B A3B`，1 点/次）完成日常论文问答；当日未用完的免费点数不结转。
- **按需点数包**：如需调用深度推理与高阶模型（`DeepSeek Flash` 思考模式 3 点/次、`Qwen3.7 Plus` 思考模式 5 点/次）或补充提问额度，可按需购买点数包：
  - 新人尝鲜包：**¥1.60 / 66 点**（有效期 7 天，每账户限购一次）
  - 轻量包：**¥9.90 / 300 点**（有效期 30 天）
  - 标准包：**¥29.90 / 999 点**（有效期 90 天）
  - 课题组 / 重度包：**¥99.00 / 3666 点**（有效期 180 天）
- 优先消耗最早到期的点数包，提问失败不扣点。完整规则见 [https://paperlize.cn/pricing](https://paperlize.cn/pricing)。

---

## 数据与隐私边界 / Data & Privacy

- **本地优先存储**：你的完整 Zotero 文献库保留在本地；插件对话历史默认保存在本机 Zotero 数据目录下的独立 SQLite 文件（`zotero-ai/zotero-ai.sqlite`）中。
- **按需最小化传输**：仅在你主动发起提问时，当前问题、匹配到的相关文献文本片段（或你主动截取的图片）及必要元数据才会通过 HTTPS 发送至云端模型接口完成推理；插件启动期零静默上传，不会在后台扫描或上传你的整个 Zotero 文献库。
- 详见 [隐私说明](https://paperlize.cn/privacy) 与 [服务条款](https://paperlize.cn/terms)。

---

## 反馈与支持 / Feedback & Support

- Bug 反馈与功能建议：直接在本仓库提交 [GitHub Issue](https://github.com/paperlize/paperlize-zotero/issues)
- 使用文档与常见问题：[https://paperlize.cn/docs/getting-started/overview](https://paperlize.cn/docs/getting-started/overview)
- 商务、高校课题组批量采购及客服联系：请访问 [https://paperlize.cn/pricing](https://paperlize.cn/pricing)
