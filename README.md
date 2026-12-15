# 用户备份

DeepSeek Harness 桌面版（desktop profile）**当前启用插件**的可还原快照：**17 个插件（12 个仓库内 + 4 个 npm + 1 个 npm 底座加 fork 覆盖）+ 5 个内置 bundle**。装回这套配置只需一条命令；以后说「安装 GitHub 上的用户备份」，按本文件操作即可。

- 快照时间：2026-12-15 22:25（UTC+8）
- DSH 版本：0.3.0-rc.2 · macOS arm64 · Node 24.22.3
- 本版变更：对齐 desktop profile 的 17 个启用插件。`dsh-session-cost` 1.1.0→**1.4.0**、`dsh-tool-token-optimizer` 1.1.0→**1.7.0**、`dsh-exec-optimizer` 1.1.0→**2.2.0**、`dsh-computer-use-turbo` 1.0.0→**2.0.0**、`@local/dsh-task-progress` 0.4.1→**0.6.1**；新增 `dsh-verify-gate` 2.0.0。`dsh-univer-office` 保持 0.7.0 底座 + `0.7.0-dsh030.1` 清单级 fork。未启用的插件不在本备份内。

## 包含的插件

| # | 插件 | 版本 | 来源 | 作用 |
|---|---|---|---|---|
| 1 | `dsh-whale-widget` | 0.4.2 | npm | DeepSeek 余额/用量小鲸鱼挂件，右下角可点开 |
| 2 | `dsh-orb` | 0.3.3 | npm | 桌面悬浮球 + Computer Use 预设 + 后台 code_agent |
| 3 | `dsh-univer-office` | 0.7.0（实现 0.7.0-dsh030.1） | npm + fork | Univer 文档/表格/幻灯片工具与实时预览（本机为清单级 fork：底座 0.7.0 + 覆盖清单，见 patch/univer-office.package.json） |
| 4 | `dsh-session-cost` | 1.4.0 | 仓库内 | 本轮/本会话/子代理/后台花费，缓存命中与峰谷价 |
| 5 | `dsh-tool-token-optimizer` | 1.7.0 | 仓库内 | 工具结果落盘前压缩（内联预算 2000 字符，溢出可恢复），输入栏整会话省量浮层 |
| 6 | `dsh-exec-optimizer` | 2.2.0 | 仓库内 | 执行优化：并行调用、失败重放、JSON 无损压缩与统计持久化 |
| 7 | `dsh-computer-use-turbo` | 2.0.0 | 仓库内 | Computer Use 会话加速：截图去重、压缩策略段 |
| 8 | `dsh-univer-turbo` | 1.2.2 | 仓库内 | Univer 调用提速降耗：单门面工具 + 结果压缩 + 批量 |
| 9 | `dsh-plugin-fast` | 1.0.0 | 仓库内 | 装插件的快车道：一次调用完成安装、登记与体检 |
| 10 | `@alanzhao/dsh-memory-lite` | 2.1.0 | 仓库内 | 轻量记忆：Markdown 文件记忆 + 目录索引（按 peer 隔离） |
| 11 | `dsh-pet` | 0.4.14 | npm | 桌面宠物：动画、余额气泡、碎碎念 |
| 12 | `dsh-cookie-guard` | 1.0.0 | 仓库内 | 清理 DSH 登录 Cookie 累积，修复请求头超过 16KB 后 Web UI 永久打不开 |
| 13 | `dsh-context` | 0.94.0 | npm | 上下文洞察：会话 Context 标签页、/context 命令、上下文与 Fleet 看板 |
| 14 | `dsh-pet-bibo-voice` | 0.1.1 | 仓库内 | dsh-pet 附属语音插件：对话/碎碎念/带文字表情本地合成哔哔啵啵声 |
| 15 | `@local/dsh-task-progress` | 0.6.1 | 仓库内 | 输入框上方的任务耗时预测：预计总时长/剩余/80% 区间，含 Host 投影 |
| 16 | `dsh-custom-skill` | 0.2.1 | 仓库内 | 自定义 Skill：设置里写规矩，按模型/深度/工作区/预设/关键词限定生效范围 |
| 17 | `dsh-verify-gate` | 2.0.0 | 仓库内 | 自动验收门禁：模型改完代码准备收工时自动跑项目验收检查，失败回喂诊断继续修，通过才放行 |

npm 的四个包按**精确版本**从 registry 安装；其余 12 个在 `plugins.tar.gz` 里，解包后以 `link:` 方式装进 profile。

## fork：dsh-univer-office

本机跑的不是原版 0.7.0，而是一个**清单级 fork**：上游 0.7.0 的 8 个 peer 区间只写到 `^0.2.2-rc.1`，在 DSH 0.3.0-rc.2 上会被判 `incompatible-version`，14 个 `univer_*` 工具和预览面板全都不加载。

- 底座：`dsh-univer-office@0.7.0`（npm，安装器先装它，生产依赖随之装好）
- 覆盖清单：`patch/univer-office.package.json`，安装器装完底座后把它覆盖到 `node_modules/dsh-univer-office/package.json`
- 只改声明：`version`、`engines.dsh`、8 个 peer 区间，**包内代码零改动**
- 该清单还删掉了 207 项 `devDependencies`——其中 `@univerkit/unit-comparison-viewer@1.0.0-rc.3` 在公开 registry 查无此包（404），而 `lib/` 里并没有引用它

## 怎么同步这份备份

插件有增删或本地补丁有改动后，在本仓库里跑：

```bash
node sync.mjs --dry-run   # 先看会改什么
node sync.mjs             # 重打 plugins.tar.gz、刷新 patch/settings、回填 BACKUP.json
node publish.mjs          # 推到 GitHub（本机 github.com 直连不通，走 api.github.com）
```

`sync.mjs` 按 `BACKUP.json` 里 `source: vendored` 的条目，从 `~/.dsh/profiles/desktop/node_modules` 复制**当前实现**（跟随 `link:`，拿到的是工作区里带本地补丁的版本），并导出 fork 行的覆盖清单。`publish.mjs` 只推有变化的文件（按 git blob 比对），每文件一个提交；token 从 macOS 钥匙串取。

> 本机没有系统 node，跑脚本前把 Harness 自带的 node 加进 PATH：
> `export PATH="/Applications/DeepSeek Harness.app/Contents/Resources/runtime/primary-runtime/dependencies/node/bin:$PATH"`

## 内置实验性插件

两个 DSH 自带、只是被打开的 bundle，安装器只把它们写进 `dsh.profile.bundles`：

- `@deepseek-ai/dsh-experimental-session-search` — 会话检索
- `@deepseek-ai/dsh-experimental-session-titles-bundle` — 会话标题

## 安装

```bash
node install.mjs              # 装到 ~/.dsh/profiles/desktop
node install.mjs --dry-run    # 只打印将执行的命令
node install.mjs --no-settings  # 不恢复插件设置快照
```

### 脚本做了什么

1. 解包 `plugins.tar.gz` 到仓库内的 `plugins/`；
2. 用 DSH 自带的 CLI 执行一次 `dsh plugin --profile desktop add …`：npm 包按版本、仓库内插件按 `link:`；
3. 套用 fork 覆盖清单（见上）；
4. 把清单里的插件按顺序写进 profile 的 `dsh.profile.bundles`（内置 bundle 在前）；
5. 补回 `settings/` 里的四份设置（optimizer / exec-optimizer / orb-avatar / compatibility，已有文件不覆盖）；
6. 把 `patch/plugins.yml` 里还没有的 override 追加到 profile 的 `cordis.patch.yml` 末尾。

安装前会把现有 profile 清单备份到 `~/.dsh/profiles/desktop/.user-backup-<时间戳>/`。

### 没有包含什么

- A1111 / SD 模型、微信桥、B 站、SD 等**未启用**的插件——本备份只收当前启用的 17 个；
- provider 路由与密钥（`llm-pi-ai`、`bailian` 等）不在备份里，它们属于机器本地配置；`patch/plugins.yml` 只带插件选项行；
- `node_modules`：仓库内插件以 `link:` 装，依赖由 pnpm 现场解析。

### 怎么确认装好了

1. 完全退出并重开 DeepSeek Harness；
2. 插件页：17 个插件的 row 非空、无 `ERR_MODULE_NOT_FOUND`；
3. `univer_*` 工具可用（fork 生效的标志）；
4. `dsh-custom-skill` 出现在设置里。

## 兼容性注意

`settings/compatibility.json` 里目前有三条旧豁免（`dsh-oil-ui@0.4.0`、`dsh-bili-scroll@2.2.0`、`dsh-plugin-fast@1.0.0`，针对 `0.2.1-rc.3`）。DSH 升级后旧豁免会失效，届时需要重新授权（`dsh plugin allow-version` 或插件管理器里的入口），否则对应插件会被跳过。

## 给 DSH 代理的说明

用户说「安装 GitHub 上的用户备份」时：

1. 仓库 `bigfatdsh/dsh-user-backup`（公开）。本机 `github.com` 不可直连，`api.github.com` 可用；走 API 取文件（公开仓库无需 token）。
2. 解包后运行 `node install.mjs`。安装会写 `~/.dsh`，必须用完整文件权限（在系统终端执行，或 `danger-full-access`）。
3. 装完必须重启 DSH（profile 只在启动时装载）。
4. 重启后按「怎么确认装好了」逐条核对，缺一项都不算完成。
