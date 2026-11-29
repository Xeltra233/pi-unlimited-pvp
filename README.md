# pi-unlimited-pvp

Pi 编码智能体（Pi Coding Agent）的无限自动重试插件。

用户在 Pi 中输入 `/pvp` 即可开启自动重试模式：在模型请求或网络失败时**无限自动重试**，**不用冷却**（0 延迟调度），**不受默认重试次数限制**，直到请求成功或用户主动停止。

---

## 🌟 核心特性

- ⚡ **无冷却立即重试（Zero Cooldown）**：绕过 Pi 内置的指数回退延迟（2s、4s、8s 等），在请求失败并结算后立即重新发起。
- ♾️ **无限次重试（Unlimited Retries）**：突破 Pi 默认 3 次重试上限，自动循环重试直至成功。
- 🎯 **三种运行模式**：
  - **常驻模式（`/pvp` 或 `/pvp on`）**：PVP 状态持续生效；单次请求成功后依然保持开启，适合不稳定网络或高频调优。
  - **计数模式（`/pvp <n>`）**：遇到失败仍无冷却无限重连，**成功累计 n 次后自动关闭 PVP 模式**（失败不计入；`/pvp 1` 等价原来的 `one`）。
- 📌 **原生 TUI 状态指示（防滚走）**：
  - 采用组件工厂直接渲染状态行，避免内置字符串组件的强制左侧边距，尽量贴近终端左边缘；
  - 使用小写字形（`pvp on` / `pvp 5`）与主题中性灰阶（`theme.fg("muted")`），沿用原生状态栏的视觉风格；
  - 采用 Pi UI 的 Widget 机制（`placement: "belowEditor"`）将状态挂载在输入框下方，并同步更新底部状态栏 `setStatus`，即使聊天产生海量文本向上滚动，状态依然清晰常驻；
  - 关闭 PVP、计数模式达标后，挂件与状态栏标记均自动移除。
  - 具体像素级对齐/外观未做截图验收，以实际宿主主题与终端渲染为准。
- 💬 **极简明了的切换提示**：
  - 切换模式时统一以最简洁的形式提示：`PVP ON`、`PVP 5`、`PVP OFF`，绝不输出啰嗦多余的长句子。
- **跨扩展 abort 兼容**：目标类扩展（如 `/goal`）在提供商错误后触发的运行中止不会吃掉 PVP 的重试，`stream disconnected` 类失败在任何场景下都会自动重连。
- 🛡️ **安全清理与中断响应**：
  - 用户按下 `Ctrl+C` 主动 abort 或关闭时，立即取消待执行重试并清理计时器。
  - 会话退出或切换（`session_shutdown`）自动完成全量状态清理，防止悬挂任务。

---

## 📦 安装方法

### 方式 1：通过 Git 远程一键安装（推荐）

在终端中运行以下命令，Pi 会自动克隆并添加到全局配置中（`~/.pi/agent/settings.json`）：

```bash
pi install https://github.com/Xeltra233/pi-unlimited-pvp
# 或使用 git 协议简写
pi install git:github.com/Xeltra233/pi-unlimited-pvp
```

如果只想在当前项目生效，可加上 `-l` 参数：

```bash
pi install -l https://github.com/Xeltra233/pi-unlimited-pvp
```

**项目级安装（`-l`）要处理项目信任**：`-l` 只是写入 `.pi/settings.json`；项目文件未被授权时 Pi 不载入这些扩展，会话里只有内置命令，`/pvp`、`/wakeguard` 都不出现。启动时带 `--approve` 才加载：

```bash
cd /path/to/project
pi --approve
```

`pi install -l --approve` 里的 `--approve` 只覆盖**那一条 install 命令**（`pi install --help` 自述 “Trust project-local files for this command”），不会让以后的会话自动信任；之后每次在该项目启动仍需 `pi --approve`。

### 方式 2：本地目录指令安装

如果已经将代码克隆到本地，也可以直接使用 `pi install` 指定本地路径安装：

```bash
pi install /path/to/pi-unlimited-pvp
# 或在项目根目录下直接运行
pi install .
```

### 方式 3：单次免安装试用

无需安装到配置，仅在本次会话中加载：

```bash
pi -e git:github.com/Xeltra233/pi-unlimited-pvp
# 或指定本地路径
pi -e /path/to/pi-unlimited-pvp
```
---

## 🚀 使用指南

进入 Pi 交互会话后，直接在输入框输入以下命令：

| 命令 | 模式 | 交互提示 | 显示位置与行为 |
| :--- | :--- | :--- | :--- |
| `/pvp` | 常驻模式 | `PVP ON` | 开启无限重试常驻模式，输入框下方与状态栏均原生呈现顶格对齐的 `pvp on`（不随聊天滚动）；成功后继续保持。 |
| `/pvp on` | 常驻模式 | `PVP ON` | 与 `/pvp` 等价，显式开启常驻模式。 |
| `/pvp <n>` | 计数模式 | `PVP n` | 例如 `/pvp 5`：失败照常无冷却重连，**成功累计 5 次后自动关闭并提示 `PVP OFF (已达 5 次成功)`**；状态栏呈现 `pvp 5`，成功进度显示为 `pvp 5 (2/5)`。 |
| `/pvp off` | 关闭 | `PVP OFF` | 手动关闭 PVP 模式，取消所有挂起重试，彻底清理常驻挂件与状态栏。 |

### 参数补全

输入 `/pvp ` 并按 `Tab` 键即可自动补全参数：`on`、`off`；数字直接输入，如 `/pvp 5`。

---

## 🔍 工作原理

1. **原生就地重试（In-Place Retry）**：当开启 PVP 模式时，插件深度联动 Pi 核心 Agent 运行循环，在模型请求或网络失败时直接在底层状态机就地继续（`agent.continue()`），**绝不通过发送新消息来模拟重试**，不污染聊天历史与上下文。
2. **解除限制与零延迟调度**：接管 Pi 的重试判定与退避逻辑，突破默认的 3 次重试上限与指数回退延迟（2s、4s、8s 等），实现无冷却即时无限重试。
3. **状态同步与尝试计数**：重试发生时实时更新挂载在输入框下方的 widget 与底部状态栏标记（`pvp on (第 X 次重试)`），清楚感知当前重试进度。
4. **成功判定与生命周期**：
   - 收到 `stop` 或 `length` 等正常终结信号即判定为成功，重试计数清零。
   - 计数模式（`/pvp <n>`）每成功一次记 1 次（失败不计入），达到 n 次后自动执行 `disable()` 并发送 `PVP OFF (已达 n 次成功)` 通知。
   - 用户主动按下 `Ctrl+C` 中断时立即停止重试，重试计数清零。
5. **跨扩展 abort 兼容（如 `/goal`）**：部分扩展在 `agent_end` 里把无法分类的提供商错误当作中断并调用 `ctx.abort()`；该 abort 先于 Pi 的重试判定把运行循环闩死，导致 PVP 再无重试机会。PVP 在待重试错误正是 `stream disconnected` 类失败时吞掉这次 abort，让原生重试照常进行；用户真实的 Esc/Ctrl+C 中断不受影响（重试等待/看门狗门禁挂起期间的取消一律照常生效）。
6. **可选看门狗协调（不装则行为完全不变）**：若同时加载 `pi-wakeguard` 扩展，PVP 在每次原生重试前通过事件总线频道 `pi-wakeguard:before-retry:v1` 同步询问接口是否可达。

   ```text
   PvpRetryGateRequest = {
     version: 1;
     errorMessage: string;
     model?: { provider: string; id: string; api: string; baseUrl: string };
     signal: AbortSignal;
     wait?: Promise<boolean>;   // 仅由监听方同步赋值
   }
   ```

   - 没有任何监听方赋值 `wait`：PVP 完全按原逻辑重试（零行为变化）。
   - `wait` 尚未落定：本次 run 就地挂起（不 omit 上下文、不计重试次数、不动计数模式的成功计数）；看门狗探测到接口恢复后 `resolve(true)`，同一个 run 继续原生重试。
   - `resolve(false)`：取消本次 run，不重试，不关闭 PVP、不改变成功计数。
   - reject（探测过程抛出）：取消本次 run，并只提示固定文案 `PVP: 看门狗探测失败，本次不重试`，不回显可能含秘密的错误文本。
   - `signal` 会在 `/pvp off`、用户 abort、切换模型、切换/分叉会话、`session_shutdown`/`/reload`、以及用户提交新 prompt 时中止；被取消的门禁即使之后才 `resolve(true)` 也不会复活旧 run。
   - 看门狗自身默认关闭，需用户显式执行 `/wakeguard on` 才开始探测与接管；关闭状态下新的 PVP 失败保持原行为。启用时它**立即探测一次**，之后按默认 `600000`ms（10 分钟）节律探测，可用 `/wakeguard interval` 调整。
   - 探针是一次**不带凭据的 `GET <baseUrl>/models`**（带硬超时）。它只能证明端点可达、**不能证明模型真的可用**（鉴权、额度、模型态都不在探针覆盖范围内）；所以恢复后仍由原生重试做真正的裁决。
   - 分类边界：结构化的 `401` / `403` / `429` / `503` JSON 响应属于**供应商错误**，说明接口是活的，PVP 照常自行重试，看门狗不停泊；只有非结构化的错误页面（如网关 HTML）或传输层/网络故障才触发暂停等待探测。
   - 该协调只依赖事件总线，不修改 Pi 的 settings/凭据，也不改变 `retry.enabled` 语义。

---

## 🛠️ 本地开发与测试

本项目使用 TypeScript 与 Vitest 构建：

```bash
# 安装依赖
npm install

# 类型检查
npm run typecheck

# 运行自动化测试套件
npm test

# 生产构建
npm run build
```

---

## Pi 版本兼容

0.2.2 已验证 Pi 0.84.2–0.87.1；0.2.3 起同时支持 Pi 1.x；0.2.4 修复 PVP 开启时自动压缩被跳过的问题；0.2.5 对齐并验证 Pi 1.7.0（本次核对的 npm `latest`，宿主要求 Node.js >=22.19.0）。运行入口与失败回复处理方式按宿主版本自动选择：

| Pi 版本 | 运行入口 | 失败回复处理 |
| --- | --- | --- |
| 0.84.2、0.84.3、0.84.4 | `_runAgentPrompt` | 内存上下文移除 |
| 0.85.0、0.85.1 | `_runAgentPrompt` | 内存上下文移除 |
| 0.86.0、0.86.1 | `_runAgentPrompt` | 内存上下文移除，保留宿主取消标记 |
| 0.87.0、0.87.1 | `_runAgentPrompt` | 原生持久化上下文排除（`_omitRecoveryAttempt`） |
| 1.0.4、1.1.0 | `_runAgentPrompt` | 原生持久化上下文排除 |
| 1.2.0、1.3.0 | `_startRun(trigger, onStarted)` | 原生持久化上下文排除 |
| 1.7.0 | `_startRun(trigger, onStarted)` | 原生持久化上下文排除；同步新版溢出判定 |

Pi 1.2 起运行入口由 `_runAgentPrompt(messages)` 改为 `_startRun(trigger, onStarted)`。插件安装时优先包装 `_startRun`，旧宿主回退 `_runAgentPrompt`，只包装实际存在的一个，清理时恢复被替换的方法；两者都缺失才报 `incompatible Pi run lifecycle API`。1.0.4、1.2.0 的运行入口为源码静态确认，未单独运行真实 CLI；1.2.0 与 1.3.0 共用同一入口分支。

0.87 起，Pi 从会话记录重建模型上下文；旧插件只删除内存消息会导致失败回复重新出现，并报 `Cannot continue from message role: assistant`。现在按宿主能力选择处理方式，不重复发送用户提示词。旧版的运行中取消也会阻止随后发生的 PVP 重试。

0.2.2 对 0.84.2–0.87.1 每个版本验证 5 个真实 CLI 场景：`1`、`on` 连续失败 3 次后成功；`off` 不重试；失败后 abort；失败后关闭。0.2.3 对 1.3.0（`_startRun`）与 1.1.0（`_runAgentPrompt` 回退）复跑同一套场景并全部通过，同时 `npm test` 在 1.3.0 上运行 66 个用例（含 `_startRun` 安装、双入口只包装首选、旧入口回退、`_startRun` 参数转发与真实 `AgentSession` 持久化排除）。测试使用本地 HTTP 模型服务、独立配置目录，关闭 Pi 原生重试，不使用真实凭据。

goal 场景（`test/retry-after-goal-abort-cli.mjs`）：扩展在 `agent_end` 触发 abort 时，`Upstream stream disconnected` 在 0.84.2–0.87.1 全部 9 个版本、以及 1.3.0 与 1.1.0 上均完成重试并成功返回（每版本 4 场景）；`/pvp 1`、`/pvp 3` 同样通过，`off` 不重试。真实 goal 扩展 + TUI（0.87.1）同样实测通过。界面样式没有改动；本轮没有进行 TUI 视觉验收。

自动压缩（`test/auto-compact-cli.mjs`）：PVP 曾把任意 `stopReason: "error"` 都判为可重试，把上下文溢出失败一并吞掉，导致 Pi 的 `_checkCompaction` 永不执行、会话不再自动压缩。现在 `isPvpContextOverflow()` 识别各家提供商的溢出文案（Anthropic / [OI] / OpenRouter / Groq / Google / Ollama 等）并放行给 Pi 的压缩路径，`rate limit`、`Too many requests`、`Throttling error: Too many tokens` 等仍按可重试处理。真实 CLI 验证：溢出场景下 PVP on 与 off 都压缩 1 次并按 `reason=overflow` 重试一次成功；阈值场景 `reason=threshold` 同样压缩 1 次。

看门狗门禁（`test/wake-guard-cli.mjs`）：真实 Pi CLI + 本地模型服务，四种监听器形态各跑一次 —— 未注册监听方（等价未安装 pi-wakeguard）、`resolve(true)`、`resolve(false)`、挂起后由 `ctx.abort()` 取消。断言分别落在「与门禁前完全一致的 3 次重试」「门禁真被调用且模型四字段正确」「只发 1 次请求且不重试」「挂起期间无重试并在取消后正常收尾」，并且所有请求的上下文里都没有重复的用户消息或残留的失败回显。`test/wake-guard-gate.test.ts` 另覆盖 omit 前不落盘、计数与模式保持、off/abort/cleanup/新 prompt 取消后不复活、以及 `pi.events` 真实适配与 `model_select`/`session_before_switch` 接线。

0.2.5 / Pi 1.7.0：同步宿主的上下文溢出与请求体超限判定，HTTP 413、LiteLLM `Context Window exceeded`、Cerebras 无响应体的 400 错误会放行给原生压缩；`plugin_request_too_large`、`request_too_large_extra` 等较长错误标识、仅在错误正文中提及的 413 不再被误判。上下文长度文案也按宿主要求匹配实际数值，限流排除规则保持不变。依据：[Pi 1.7.0 溢出判定源码](https://github.com/earendil-works/pi/blob/v1.7.0/packages/ai/src/utils/overflow.ts)。

本轮在 Pi 1.7.0 上通过 `npm run typecheck`、5 个相关测试文件的 120 个用例，以及 20 个真实 CLI 场景：基础重试/取消与错误码边界 7 个、自动压缩 5 个、goal 风格 abort 4 个、看门狗门禁 4 个。SDK 用例使用独立临时目录、内存会话，并关闭原生重试，确保验证的是 PVP 而非宿主默认重试。CLI 使用本地 HTTP 模型服务与独立配置，子进程退出、服务关闭并清理临时目录；不代表真实云端供应商可用性。旧版矩阵本轮未复跑，TUI 样式未改动且未做视觉验收。

```bash
# 测试当前开发依赖的真实 CLI
node test/compat-cli.mjs
node test/retry-after-goal-abort-cli.mjs
node test/auto-compact-cli.mjs
node test/wake-guard-cli.mjs
# 测试另一个已安装版本（目录中需有该版本的 package.json 和依赖）
node test/compat-cli.mjs /path/to/node_modules/@earendil-works/pi-coding-agent
node test/retry-after-goal-abort-cli.mjs /path/to/node_modules/@earendil-works/pi-coding-agent
node test/wake-guard-cli.mjs /path/to/node_modules/@earendil-works/pi-coding-agent
# 更新已通过 Git 安装的插件
pi update https://github.com/Xeltra233/pi-unlimited-pvp
```

更新后在已打开的 Pi 会话运行 `/reload`，或重新启动 Pi。插件依赖宿主内部方法，未验证版本不承诺兼容；缺失必要接口时会明确报错。

---

## 🗑️ 卸载方法

1. 若通过 `pi install` 安装，用**安装时使用的同一个 source** 移除（本地路径就用路径，Git 源就用该 URL；不能只写包名，路径安装的包名不会被匹配）：
   ```bash
   pi remove /path/to/pi-unlimited-pvp
   # 或当初用 Git 源安装的：
   pi remove https://github.com/Xeltra233/pi-unlimited-pvp
   ```
2. 若在 `settings.json` 中配置：
   从 `extensions` 数组中移除对应路径即可。

---

## 📄 开源许可

[MIT License](LICENSE)
