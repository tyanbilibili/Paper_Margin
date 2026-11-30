# Paper Margin v0.1.9

本版起，Agent 插件与网页版使用**同一版本号**（此前 Agent 为 `1.0.8`、网页为 `0.1.8-r1`）。以下内容已合并进同一份交接基线。

## 版本号统一

- Agent：`package.json`、`pyproject.toml`、`src/paper_margin/__init__.py` 改为 `0.1.9`。
- 网页：`web/package.json`、`web/package-lock.json`、`web/index.html`（页头与页脚）、`web/src/main.ts` 导出页标题改为 `0.1.9`。
- 版本号回退到 `0.x` 序列是刻意选择：两端同号，避免出现「Agent 1.0.8 / 网页 0.1.8」这种无法比较的版本对。
- 已安装的全局 Skill 与用户机器上的 MCP 进程不会自动更新，升级后需手动同步并重连。

## 正确性与安全

- **任务恢复校验集中化**：新增 `web/src/task.ts`，恢复任务时校验页码与段落 ID 一致、`raw_blocks`、图片解码总量与文本总量上限、建议模式；用索引表查找批注，避免逐条线性扫描。
- **超长文本防护**：解析与 OCR 阶段按 `blockText` 上限切分；分段合并改为按原块边界分组（`merge_blocks` / `groupBlocks`），保证每个来源块只出现一次。
- **请求预算**：发送模型请求前按 `requestBodyChars` 预检，超限直接给出可操作提示，不再等接口报错。
- **参数展开风险**：`Math.min(...ids)` 改为循环归约，避免大量来源块时栈溢出。
- **更新检查降级**：`updates.py` 的缓存写入独立兜底，数据目录只读或写满时返回 `cache_warning`，不影响阅读。
- **导出 CSP 收紧**：两端导出的离线 HTML 改用每次生成的 script nonce，不再需要 `script-src 'unsafe-inline'`。
- **OCR 判定**：除字符数外，结合文本覆盖率判断扫描页，减少「少量文字页面被误判」与「混合页漏判」。

## 性能

- **增量渲染**：阅读器只重建内容签名变化的页面，保留已展开批注与阅读位置，不再每批批注重建整篇。
- **图片内存**：内存中以 `Blob` 保存原页，渲染用 Object URL 并在替换时回收；仅在导出任务 JSON 与离线 HTML 时转成 Data URL，磁盘格式不变。
- **数据分文件**：Agent 端把 `paper.json` 拆为 `meta` / `pages` / `notes` 三份，批注写入不再重写全部页面；旧的整包格式仍可读取。
- **OCR 资源**：`web/scripts/assets.mjs` 先清空再复制，只保留 LSTM 核心（SIMD 与非 SIMD 各一），`public/ocr` 由约 52.4 MiB 降到约 42.8 MiB。

## 一致性

- 新增共享契约 `src/paper_margin/contract/limits.json`：字段上限、枚举（建议模式、可视化类型、OCR 语言、主题）、两端页数上限同源。
- 新增 `contract/markdown-vectors.json`：两端 Markdown 渲染器使用同一组测试向量；Python 侧补齐行内 `` `code` `` 并统一单引号转义为 `&#39;`。
- 网页端 `summary.analysis` 超长时改为报错，不再静默截断。

## 工程

- 网页新增 `npm test`（Node 内置测试运行器）与 `npm run check`（类型检查 + 单测）；`tsconfig.json` 覆盖 `src` 与 `tests`。
- 新增测试：`tests/test_contract.py`、`tests/test_limits.py`、`web/tests/markdown.test.ts`、`web/tests/task.test.ts`。

## 兼容与验证

- 任务 JSON 仍为 `schemaVersion: 1`，旧任务可直接恢复，只是校验更严格；未智能分段页的旧批注仍按原规则清除。
- 回归：42 项 Python 测试、14 项网页测试、TypeScript 类型检查与 Vite 生产构建均通过。
- 未验证：付费模型的真实解读质量、长扫描件的实际内存峰值、Safari/Firefox 行为、浏览器端 OCR 精度。

## 发布状态

- 已打包 `releases/paper-margin-agent-v0.1.9.zip`（33 个条目，含 `contract/` 数据、阅读器资源、两项 Skill、适配配置与 8 个测试文件），校验和见 `releases/SHA256SUMS`。
- 打包验证：解压后运行包内测试 42 项通过（网页专属的 CSS 断言在无 `web/` 时按设计跳过）；构建 wheel 后确认 `contract/*.json` 与 `assets/*` 均进入 site-packages；在独立 venv 安装后 `paper_margin.__version__ == '0.1.9'` 且合约数据可读取。
- 尚未上传 GitHub Releases，也未部署网页；上传前请核对版本号与校验和。
