# Paper Margin 网页版 + Agent插件版

## 人工写的注意事项（必看）
- 灵感来源：忘了，可能是B站，可能是小黑盒。总之就是我在网上看到了别人的idea，然后自己wish coding了一下。
- 1.最新版本：**20261130**（0.1.9）
- 2.目前非常的初版，功能还比较简陋，欢迎填issue！
- ~~3.后续会在releases上传一个适用于DeepSeek Harness和Reasonix Studio的插件压缩包。~~ 已上传。
- 4.margin是页边/侧栏的意思，不是保证金！
- 5.每个版本的更新内容现在放在code/update history文件夹里了，需要的自行查看即可！
- 6.如果你发现网页版更新了而release里面还没有，那恭喜你撞大运了，开发者正在测试新版本！在可能没有明显bug后就会立刻发布的！

#### 网页版请前往https://tyanbilibili.github.io/Paper_Margin/ 在线使用。最大支持100页pdf。

#### Agent插件版请去Releases下载并让你的AI自己安装。最大支持300页pdf。

## 网页版花费token数参考（测试用例为DS4.1flash）：
- 40%缓存未命中，10%缓存命中，50%输出。
- OCR网页自带，是免费的。但是OCR会把数字单独识别成一个段落，需要AI智能重排段落，这个过程会花费大量token。
- 3000字水课论文（不用OCR）：总共33,000 tokens
- 3000字水课论文（OCR）：总共100,000 tokens
- 8页英文标准学术论文（OCR）：300,000 tokens
- 测试版本：**0.1.4**。花费token数可能会随着新版本而有所变化，具体以你那边的实际情况为准。

### 致谢
- 我
- gpt6.1-sol（以及它背后的不知名小中转站）
- deepseek-v4.1-flash
- reasonix studio

### 谴责
- [阿巴阿巴713](https://space.bilibili.com/1781884621)

# （下面都是AI写的，看不看随你）

**交接基线：v0.1.9。** 本项目有两个独立交付物：Reasonix Studio / DeepSeek Harness 的 Agent 插件，以及可部署到 GitHub Pages 的静态网页。两版共用精读方法，不共用运行环境或任务文件格式；本版起两端使用同一版本号。本地已完成 v0.1.9 源码更新；**不代表已经打包发布、部署到 GitHub 或升级到用户机器上的现有 Agent 会话。**

- 仓库：[tyanbilibili/Paper_Margin](https://github.com/tyanbilibili/Paper_Margin)
- 网页入口：[Paper Margin](https://tyanbilibili.github.io/Paper_Margin/)（以网页右上方或标题旁实际显示的版本为准）
- 本地发布物：Agent [v0.1.9 ZIP](releases/paper-margin-agent-v0.1.9.zip)（校验和见 `releases/SHA256SUMS`）；网页产物在 `web/dist/`
- 阅读规范：[工作流程.md](工作流程.md)；本版变化：[UPDATE_0.1.9.md](docs/UPDATE_0.1.9.md)

## 产品与支持范围

Paper Margin 把原页、可定位的段落讲解和全文论证脉络放在一份离线 HTML 里。原页保留图表与版式，批注默认折叠；点击原文框展开对应批注，跨栏段落分别高亮其多个来源区域。桌面可拖动分栏宽度，窄屏改为上下排列。可选逐段中文译文，原文附录也会展示已有译文。

| 能力 | Agent 插件 | 网页版 |
|---|---|---|
| 模型 | 由宿主 AI 调用 MCP；无需再为插件配 Key | 用户提供 OpenAI-compatible Chat Completions 的 Base URL、模型 ID、API Key；服务端需允许浏览器 CORS |
| PDF | 最多 300 页、100 MiB；原页以图像保留 | 最多 100 页、30 MiB；PDF.js 本地解析和渲染 |
| DOCX / PPTX | 本机 LibreOffice 或 Windows Microsoft Office + `pywin32` 先转 PDF | 本地提取文字并重排，不保留原版式、图片及复杂图表 |
| DOC / PPT / CAJ | DOC/PPT 走同一转换器；CAJ 先自行转 PDF | DOC/PPT/CAJ 先自行转 PDF |
| TXT / Markdown | 本地分页为阅读稿；无需 Office | 本地文字重排并进入标准精读流程 |
| 扫描页 | 本地 Tesseract 程序及 `eng` / `chi_sim` 语言包；另有坐标导入接口 | Tesseract.js 本地 OCR；发布时须包含 `ocr/` |
| 续做 | `paper_id` + 会话目录 | 任务 JSON 导出与恢复；默认不自动持久化 |

Markdown 当前是**源文本重排**，不是完整 Markdown 渲染器；不会执行嵌入的 HTML 或加载外部图片。页数上限是输入边界，不保证高密度文档一定能一次完成总结。网页版任务 JSON 导入上限为 100 MiB；长扫描件应先用短样本确认内存与 OCR 表现。

## 精读流程与校验边界

1. **确定偏好与结构体检**：先确认是否附中文译文，以及是否提供修改建议；检查页数、OCR 状态、双栏顺序和可识别的引用缺损。
2. **无损分段**：每个原始块恰好归入一组，保留来源及坐标。可合并、重排，暂不能拆分单个来源块。网页版遇到重复、未知或遗漏 ID 会请求一次格式修复；仍失败则停止而不是丢字继续。
3. **逐段精读与复核**：结合相邻上下文，先提炼可核查断言，再写方法、主张、证据和边界四问。保留数值、对照和限定条件，区分作者陈述、数据与解读；能核对图表时先核对图表，不能时说明仅依据文本。逐段附真实短引文，非正文排除需说明理由。
4. **总结与建议**：总结串联问题、方法、证据、结论和边界，要求指出证据链中最弱一环，并区分作者承认的局限与读者判断。模型选择 `flow`、`table` 或 `mindmap`，程序以离线 HTML 渲染并保留原文链接。建议模式为 `none`、`revision`、`originality`；后两种在原文附录上方展示默认折叠的「修改建议」。其中原创性建议侧重独立论证、清楚表达和规范引用，不承诺检测分数。
5. **检查后导出**：未处理完 OCR、分段、批注或总结时不能按完整任务导出。已完成批注可续做；网页版建议失败可单独重试。旧任务没有建议偏好时默认不生成；旧总结缺少可视化类型时默认流程视图。

程序校验的是来源覆盖、字段格式和引用是否能定位，**不是论文正确性或模型理解质量**。断言粒度、图表核对、限定条件与「最弱一环」主要靠提示约束；不要将结构校验写成语义审稿。网页只发送文本给模型，不会替读者看图。

## 本地开发与安装

### Agent：Python MCP + Skill

在项目根目录执行（Windows PowerShell；需要 Python 3.10+）：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

- **Reasonix Studio**：用 [TOML 模板](adapters/reasonix.example.toml) 或 [MCP JSON 模板](adapters/mcp.example.json) 新增/更新 `paper-margin`，连接类型为 stdio。`command` 指向安装该包的 Python 绝对路径，`args` 为 `['-m', 'paper_margin.server']`。安装或更新 `skills/paper-margin` 和 `skills/paper-margin-ocr`，重新连接 MCP 后确认 **13 个工具**。避免覆盖其他配置或输出密钥。
- **现有本机配置**：此前的 Reasonix 全局 MCP 通过 `PYTHONPATH` 引用工作区 `src`；源码更新后仍需重连旧进程。全局 Skill 是单独安装的副本；工作区更新不会自动同步。本次 v0.1.9 更新未同步已安装的 Skill，接手者应先核对两边版本。
- **DeepSeek Harness / DSH Go**：实际包入口为 `cordis.patch.yml`，直接使用内置 MCP client 和 Skill filesystem provider；`package.json` 声明目标 `0.2.2-rc.1` 的依赖。应让实际运行引擎继承 `PAPER_MARGIN_PYTHON`；解压或 npm 链接不等于启用 profile bundle，更不等于 MCP 已握手。验证步骤见 [v0.1.6 排查记录](docs/UPDATE_0.1.6.md)。Android 16 实机连接仍未验收。
- **本地 OCR**：安装 Tesseract 与所需语言包，确认 `local_ocr_status` 能列出 `eng`、`chi_sim`。Windows 常规安装路径可被检测，也可用 `PAPER_MARGIN_TESSERACT` 指定程序。ZIP 不包含原生 OCR 程序或模型；已在本机用合成纯图片 PDF 验证中英文 OCR 和 MCP 握手。
- **数据**：默认保存在用户主目录的 `.paper-margin/<paper_id>/`，内有任务数据、原页图片与 `reading.html`。可通过 `PAPER_MARGIN_HOME` 或服务参数 `--data-dir` 改目录。排查时优先记录工具名、脱敏状态和 `paper_id`，不要复制论文或个人配置到发布包。

### 网页：Vite + TypeScript

```powershell
cd web
npm ci
npm run assets
npm run dev
```

生产验收执行 `npm run build`，可用 `npm run preview` 预览构建产物；网页单测与类型检查用 `npm test` 或 `npm run check`。不要直接双击源码 `index.html`，PDF worker 和 OCR 资源需要 HTTP(S)；已导出的阅读 HTML 可离线打开。`npm run assets` 从已安装依赖准备本地 OCR 资源（只复制 LSTM 核心），不应把生成目录或 `node_modules` 当源码提交。

## 接手从哪里改

| 位置 | 职责 |
|---|---|
| `工作流程.md`、`skills/paper-margin/SKILL.md` | 精读质量规范和 Agent 可执行流程；改提示时同时检查网页版，避免两版分叉 |
| `src/paper_margin/server.py`、`core.py` | MCP 工具入口、任务状态、分段/批注/总结校验、HTML 导出 |
| `src/paper_margin/plaintext.py`、`documents.py`、`ocr.py`、`updates.py` | TXT/MD 重排、Office 转换、OCR、Release 元数据检查 |
| `src/paper_margin/review.py`、`assets/reader.*`（在 Python 包目录下） | 建议校验、总结可视化及 Agent 离线阅读交互 |
| `web/src/main.ts`、`office.ts`、`segmentation.ts`、`summary.ts`、`review.ts`（后四者也在 `web/src/`） | 浏览器导入、模型调用、分段修复、总结与建议；网页和网页离线导出共用阅读器 |
| `web/index.html`、`web/src/style.css`、`web/public/tutorial.html` | 网页界面、样式、模型配置教程 |
| `tests/`、`docs/UPDATE_*.md` | Python 回归/MCP stdio 测试和版本验收记录；较早的验收文档是历史快照 |

## 构建与发布清单

1. **先跑回归**：Agent 单测；网页 `npm run check`（类型检查 + 单测）与 `npm run build`。涉及流程时用 Chromium + 模拟 API 检查导入、三种建议模式、错误恢复、总结与离线导出；涉及 OCR 时另做实际扫描页测试。当前基线已通过 42 项 Python 测试、14 项网页测试及网页生产构建；未验证付费模型的学术解读质量。
2. **同步版本**：Agent 检查 `pyproject.toml`、根目录 `package.json`、Python `__init__.py`、安装文档；网页检查 package/lock、页头页脚及导出页版本。新增工具时同步 MCP 测试和安装指引。
3. **Agent 发布**：ZIP 收录 Python 源码和阅读器资源、两项 Skill、适配配置、测试、许可证及安装说明；**不要放入网页版、虚拟环境、密钥或论文**。在 GitHub Releases 上传自制附件，不用 GitHub 自动生成的 Source code ZIP 替代。确认安装指南以本 README 和最新更新记录为准：随包 `INSTALL.md` 仍有历史工具数量和 OCR/DSH 描述，下一次打包应先同步。
4. **网页发布**：`npm ci` → `npm run assets` → `npm run build`。上传 `web/dist/` **内部**的 `index.html`、`tutorial.html`、`assets/`、`ocr/` 等，不要多套一层 `dist`。相对路径可用于仓库子路径；网页上传大型 OCR 资源失败时，使用 GitHub Desktop 或 Git 提交完整目录，不把 OCR 压成 ZIP 代替。上线后核对标题版本、新 JS 和 OCR worker 能正常加载。

## 接手优先核查项

- **安装链路**：用干净环境安装发布 ZIP，确认 Skill 与 MCP 已加载；Windows 上补真实 Office 转换样本，Android DSH Go 验证引擎环境中的 Python 依赖及 MCP 真实握手，不能只核对插件已出现在配置中。
- **长文和复杂版式**：总结输入有长度保护，PDF 复杂双栏、图内文字、公式和部分带文本层的扫描页需要人工核对。两版对 DOCX/PPTX 的保真度本就不同。
- **质量验证**：补一组真实论文验收样本，分别检查数字、否定与不确定措辞、引文、视觉效果和失败续做；模拟 API 通过不代表模型输出可靠。若继续完善双端一致性，应先对照 `工作流程.md`、Agent Skill 与网页提示，再改实现。
- **升级与隐私**：Agent 更新检查只读公开 Release 元数据并每日缓存，不自行安装。文档解析与内置 OCR 在本地，但宿主模型或网页配置的 API 可能接收论文文本；用户需自行确认授权和保密要求。API Key 不应进任务、HTML、日志或仓库。自有代码为 MIT，PyMuPDF 等依赖的许可独立，分发或商用前须审查。
