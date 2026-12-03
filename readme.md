# Pi 扩展安装配置清单

本手册是一份**可直接照做的安装 + 配置清单**：装哪些、按什么顺序装、每个必做配置写什么、以及每条结论的实测依据。
扩展统一装在 `~/.pi/agent`（Windows：`%USERPROFILE%\.pi\agent`），下文路径均以此计。

**本机基线（所有实测都在这上面做的）**：Pi **1.3.0**（装在 `D:\Agent\pi`）、node **24.16.0**、npm 12、模型走本地代理 `http://localhost:20128/v1`（`openai-completions`，模型 id `1`，窗口 **128K** —— `models.json` 里 `contextWindow: 128000`）。
> ⚠️ node 低于 `pi-agent-browser-native` 声明的 `>=24.21.0`，但该包已卸，本机装/卸扩展时已不再打 `EBADENGINE` 警告。

本 README 只写三件事：**装什么**（§1 清单）、**怎么装**（§2 安装）、**装完去哪看**（底部文档导航）。

- **版本沿革、卸载理由、冲突与实测记录** → [`CHANGELOG.md`](./CHANGELOG.md)
- **必做配置、工具归属、使用纪律、token 优化、体检排障** → 底部导航（`docs/` 各文件）

> 要查某个包为什么被卸、某次体检的原始输出，去 CHANGELOG 找对应日期。

## 1. 清单（在用 9 个扩展 = 6 npm + 2 git + 1 本地 fork）

```
npm: pi-tps · pi-cache-guardian · pi-prefix-stabilizer · @aboutlo/pi-smart-edit
      @xynogen/pix-optimizer · pi-agent-desktop
git: github.com/BeYourDreams/pi-dsh-pet（扩展被屏蔽） · pi-one-ui
本地: vendor/pi-reflag（本地 fork，替代 npm:@piotr-oles/pi-reflag）
```

**本清单以 `pi list` 实数为准**，任何增减都同步改这一节与 §2.1 的安装命令。版本不锁（安装命令一律不带 `@版本号`，取 npm 最新），要查本机实际版本：


```bash
node -e 'const{execSync}=require("child_process"),fs=require("fs");
execSync("pi list",{encoding:"utf8"}).split("\n").filter(l=>/^  \S/.test(l)).map(l=>l.trim())
 .forEach(s=>{const n=s.split(" ")[0].replace(/@latest$/,""),pkg=n.replace(/^(npm|git):/,"");
  try{console.log(n,"→",JSON.parse(fs.readFileSync(process.env.USERPROFILE+"/.pi/agent/npm/node_modules/"+pkg+"/package.json","utf8")).version)}catch{console.log(n,"→ (git/本地)")}})
```

### 1.1 装什么（先装，装完先跑一次冒烟）

**npm 源 6 个**：

| 包 | 作用 | 装完要做的 |
|---|---|---|
| `npm:pi-tps` | 底部 token/speed 状态栏 | 跑 `fix-tps-theme.ps1` 让配色跟随系统主题 |
| `npm:pi-cache-guardian` | 缓存命中巡检 + 前缀漂移告警 | 无（与 `pi-prefix-stabilizer` 是同一根因的两端，一并用） |
| `npm:pi-prefix-stabilizer` | 系统提示词前缀稳定 + 漂移检测 | 无；**当前无顺序约束**（§2.2） |
| `npm:@aboutlo/pi-smart-edit` | 覆盖内建 `edit`，容忍引号/空白不匹配 | 无；`edit` 归它，匹配走「精确 → NFKC 归一化行」（[配置 §3.6](./docs/配置.md)） |
| `npm:@xynogen/pix-optimizer` | **压缩三合一**：caveman（输出，ASD-STE100 四档）+ ponytail（做法，YAGNI 三档）+ RTK（输入，bash 命令改写） | **写 `~/.pi/agent/pix.json`**（[配置 §3.5](./docs/配置.md)）；本机三档全 ultra。不注册工具，唯一入口 `/optimizer` 交互面板；RTK 首次加载自动下二进制到 `~/.pi/agent/bin` |
| `npm:pi-agent-desktop` | 用**无障碍树**操作 Windows 桌面应用（snapshot → 对 ref act → verify），ref 动作**不抢前台、不动鼠标** | **前置 `npm install -g agent-desktop`**（§2.1 ⓪：Vercel 的 CLI，扩展自己不带）；14 个 `desktop_*` 全走懒加载（[工具归属 §4](./docs/工具归属.md)）；本机 `images.blockImages` 挡住截图回传（[配置 §3.9](./docs/配置.md)） |

**git 源 2 个**（都必须串行 `pi install`，且先 `pi remove` 掉旧的 npm/本地路同源条目）：

| 包 | 作用 | 装完要做的 |
|---|---|---|
| `git:github.com/BeYourDreams/pi-dsh-pet` | 桌面宠物：Electron 透明浮窗 + 91 个 WebM 动画 | **必须 `pi install`**（光 `npm i -g` 不加载）；上游扩展用 object form 屏蔽（[配置 §3.3](./docs/配置.md)）；**写 `extensions/pi-dsh-pet.json`**；**先设 `ELECTRON_MIRROR`**（§2.1），否则首次开窗下不动 Electron |
| `git:github.com/BeYourDreams/pi-one-ui` | 状态栏 / 主题增强（`/colors`、`pi-one-ui.json`） | **走 git 不走 npm**（npm 0.9.1 主题过不了 pi 严格 schema）；**写 `pi-one-ui.json` 的 `colors.cwd`**（[配置 §3.8](./docs/配置.md)） |

**本地 fork 1 个**（不随 `pi update --extensions` 升级；改动记录见 [vendor/pi-reflag/UPSTREAM.md](./vendor/pi-reflag/UPSTREAM.md)）：

| 包 | 作用 | 装完要做的 |
|---|---|---|
| `vendor/pi-reflag` | 透明把 bash 里的 `find`→`fd`、`grep`→`rg` 改写后执行；本地版覆盖 GNU find `--help` 全部 flag 与 grep 命令族 | 用 `pi install` 注册本地路径；要求 `fd` / `rg` 在 PATH（[配置 §3.7](./docs/配置.md)） |

> 另：**本地扩展 3 个**（`extensions/pi-pet-autostart.ts`、`extensions/pi-skills-lazy.ts`、`extensions/skill-updater.ts`），由 `node install-local-extensions.mjs` 同步（§1.2）。
> 扩展的具体版本号不锁、不记在本清单里：安装命令一律不带 `@版本号`（取 npm 最新），要查本机实际版本跑下面那段脚本。

### 1.2 本地扩展（3 个）

仓库 `extensions/` 是 canonical 源，`node install-local-extensions.mjs` 幂等同步到用户目录（`--check` 只体检、有漂移 exit 1）。

| 文件 | 作用 |
|---|---|
| `pi-pet-autostart.ts` | 让 `pi-dsh-pet` **默认常驻且整机只留一只**：TUI 会话一开就派发 `/pet`，已有宠物窗就复用不新开，跨会话/多开 pi 也只一只。不注册工具，只挂 `session_start` + `/pet-auto` 开关。配置见 [配置 §3.3](./docs/配置.md) |
| `pi-skills-lazy.ts` | 会话启动时自愈技能懒加载标记：扫描 `~/.pi/agent/skills/*/SKILL.md` 与 `~/.pi/skills/*/SKILL.md`，缺 `disable-model-invocation: true` 就自动补回（幂等）。不注册工具；手工更新脚本仍建议末尾跑 `node mark-skills-lazy.mjs`（§1.4） |
| `skill-updater.ts` | 启动自动更新技能与插件：并发取回所有远端 ref（时间戳 `~/.pi/agent/skill-updater-check-stamp` 全局共享、10 分钟内只跑一次），技能按 `skill-updater.json` 的 `checkIntervalMinutes=10` 更新、插件走 `pi update --extensions` 按 `extension-updater.json` 的 10 分钟间隔并自动重跑主题补丁；手动 `/skill-update` 不限间隔。远端 git 走 `ghfast.top` 加速源，失败回退直连（不写全局 git config） |

> 同步是双向的：仓库删掉的本地扩展要跑 `node install-local-extensions.mjs --prune` 才能从用户目录清掉，否则残留副本仍然被加载（`--check` 会把孤儿报 `[orphan]` 并 exit 1）。
> `/skill-update` 只在交互 TUI 有效：`pi -p "/skill-update"` 不执行命令（print 模式吞 slash 命令、exit 0 无输出）。体检启动钩子：`node skill-updater.check.mjs`；或临时把 `checkIntervalMinutes` 设 0 起一次会话，看 `~/.pi/agent/skill-updater-state.json` 与 `~/.pi/agent/extension-updater-state.json` 的 `lastCheck` 是否前移，再改回。

### 1.3 Skills（可选，非扩展）

本机在装 15 个技能目录（14 个有顶层 SKILL.md）：`~/.pi/agent/skills/` 5 个 + `~/.pi/skills/` 10 个（drama 线）（索引已按 §1.4 隐藏，名单在 `config/agent/AGENTS.md`）：

| 技能 | 装法 | 用途 |
|---|---|---|
| `cangjie-skill`（仓颉） | adopt 副本（源 `github.com/kangarooking/cangjie-skill`） | 把书 / 长视频 / 播客 / 课程蒸馏成可执行 skills |
| `goutoujunshi`（狗头军师） | adopt 副本（源 `github.com/shengjidaguai-china/goutoujunshi`） | 恋爱军师与情绪支持 |
| `short-drama` | 仅全局副本（见下） | 短剧/漫剧项目总控：初始化、下一步、Dashboard |
| `short-drama-breakdown` | 仅全局副本 | 对标成片拆解：集长/镜长/对白密度/留钩节奏，反推剧本 |
| `short-drama-develop` | 仅全局副本 | 开发/故事设定/分集地图/导演阐述/画风 |
| `short-drama-novel-analyze` | 仅全局副本 | 长篇小说 → 原著分析 → 分集候选 |
| `short-drama-assets` | 仅全局副本 | 人物/造型、地点、道具的视觉设定 |
| `short-drama-image-prompts` | 仅全局副本 | 人物/场景/道具图片提示词 |
| `short-drama-pro` | 仅全局副本（自建，含 SHT-31 / PAC-01~05 / CON-08 补丁） | 剧本 + 分镜 + 视频提示词一条链 |
| `short-drama-produce` | 仅全局副本 | 确认后跑图/跑视频/配音/配乐 |
| `short-drama-review` | 仅全局副本 | 审稿与跨场连续性检查 |
| `short-drama-edit` | 仅全局副本 | 剪辑/字幕/响度/交付规格 |
| `short-drama-factory` | git clone `github.com/wsf73/short-drama-factory`（`~/.pi/agent/skills/`） | 工业化编剧系统 v4.4：题材/钩子/反转矩阵、分档剧本与合规红线 |
| `code-review` | 普通副本（`~/.pi/agent/skills/`） | 审查代码项目，输出带证据的 Markdown 问题报告，不改源码 |
| `400-duanju-shuangdian` | git clone `github.com/icooldp/400-duanju-shuangdian`（`~/.pi/agent/skills/`） | 400 个短剧爽点子技能包：无顶层 SKILL.md，按 a/b/c/d/meta 分类按需读子技能 |

> **十件 `short-drama-*` 没有仓库镜像**（其中 `short-drama-pro` 自建）：`git ls-files skills` 只剩 `UPSTREAM.md`，SKILL.md 与脚本只存在于 `~/.pi/skills/`——改它们等于直接改全局，仓库里没有备份（要留底自己另存）。九件上游技能由 `skill-updater.ts` 从 drama-skills 同步，`sync-drama-skills.mjs` 的 `CUSTOM` 已清空、`check` 恒报无漂移。
>
> **换代技能已落地**：`400-duanju-shuangdian`（git clone，无顶层 SKILL.md，子技能在子目录）、`short-drama-factory`（git clone）、`code-review`（普通副本）均装在 `~/.pi/agent/skills/`；前两个由 `skill-updater.ts` 的本地 git 扫描拉取。三者尚未进 `config/agent/AGENTS.md` 的路由名单。
>
> **新装 skill 四步**：① clone 到 `~/.pi/agent/skills/`；② `node mark-skills-lazy.mjs`（否则索引又常驻）；③ 在 `config/agent/AGENTS.md` 名单补一条 + `node install-project-config.mjs`；④ 开新会话。  
> **手工更新技能后**：在更新脚本末尾跑 `node mark-skills-lazy.mjs`；已装本地扩展 `pi-skills-lazy.ts` 时，下次 `session_start` 也会自动补回缺失标记（名单增删/改名仍需手工同步）。
>
> **脚本侧**：`disable-model-invocation` 只影响提示词；`omnify`（pi-lazy-tools）已卸，codemode 沙箱无 skills API，脚本侧无按 goal 检索技能的入口，需直接 `tools.read` 已知 `SKILL.md` 路径。

### 1.4 技能索引懒加载（纯配置，2026-11-14）

技能索引（name + description + filePath）由 pi 原生**常驻**注入系统提示词，本机 11 个技能实测 ≈ **2000 tok/请求**（现 15 个技能目录）；技能正文（≈22k tok）本来就已经是按需读的。纯配置（**0 扩展**）就能把索引压到 ≈ **180 tok**：

1. 给每个 `~/.pi/agent/skills/*/SKILL.md` 与 `~/.pi/skills/*/SKILL.md` 的 frontmatter 加一行 `disable-model-invocation: true` —— pi 用 `formatSkillsForPrompt` 过滤该标记，整条技能不再出现在提示词里；`/skill:<name>` 和直接 `read SKILL.md` 都不受影响。
2. 路由改由名单承担：`config/agent/AGENTS.md`（canonical）写「技能名=2~4 字提示」一行到底，`node install-project-config.mjs` 同步到 `~/.pi/agent/AGENTS.md`。**这是模型唯一的路由依据，别省**。

```bash
node mark-skills-lazy.mjs          # 幂等补标记（新装技能后重跑）
node mark-skills-lazy.mjs --check  # 体检，有漏标 exit 1
node install-project-config.mjs    # 名单同步到 ~/.pi/agent/AGENTS.md
```

**实测（同 cwd、`pi --print` 首请求 prompt tokens）**

| 状态 | 首请求 | 说明 |
|---|---|---|
| 默认（索引常驻） | 6724 | `<available_skills>` 全量 |
| **本机现状（frontmatter + 名单）** | **4928** | 省 1796 tok（−27%），代价 = 名单 ≈180 tok |
| 试过的扩展方案（已弃用） | 4747 | `skill` 工具按 goal 搜索；只多省 180 tok，却多一个要维护的扩展 → 弃 |

**注意**
- 生效需新会话或 `/reload`；技能名/路径变了要同步改 `config/agent/AGENTS.md`，否则模型找不到。
- 别指望 `pi-lazy-tools` 代劳：它只把 `<skills>` 段在 **transcript** 里换成一行 `SKILLS_NOTE`，**真实 provider payload 仍是全量索引**（2026-11-14 用 `before_provider_request` 抓 payload 复核，见 [token优化 §6.5](./docs/token优化.md)）。
- 只看名字不够时（比如 7 个 `short-drama-*` 分不清），名单里那 2~4 字提示就是分流依据；宁可长 50 字符也别留空。

## 2. 安装

### 2.1 顺序循环

**`pi install` 一次只写一条注册，绝不能并行**（并行会竞写 `settings.json` 丢包）。照序跑，**目标 = `pi list` 9 条（6 npm + 2 git + 1 本地 fork）**：

```bash
# ⓪ pi-agent-desktop 的前置：它包的是 Vercel 的 agent-desktop CLI（32MB，扩展自身不含二进制、也不含 UIA 实现）
# 扩展按 `npm prefix -g` 直接解析 node_modules/agent-desktop/bin/agent-desktop-win32-<arch>.exe，**不依赖 PATH**
npm install -g agent-desktop

# ① npm 源 6 个（循环里少一个就少装一个）
for p in pi-tps pi-cache-guardian pi-prefix-stabilizer \
         @aboutlo/pi-smart-edit @xynogen/pix-optimizer pi-agent-desktop; do
  pi install "npm:$p" || echo "[失败] $p"
done

# ② git 源 2 个，单独串行装
# 宠物先 remove 旧的 npm 源 / 本地源，否则两份并存各加载一次（[配置 §3.3](./docs/配置.md)）
# 源码版靠 npx 拉 Electron：默认从 GitHub 下会 fetch failed，留下坏缓存 → 窗每 20s 重开
# 用户级设一次镜像即可，重启 pi 生效（别写 ~/.npmrc 的 electron_mirror：npm 报 unknown config）
setx ELECTRON_MIRROR "https://npmmirror.com/mirrors/electron/"
pi install git:github.com/BeYourDreams/pi-dsh-pet
# pi-one-ui 走 git 不走 npm：npm 包 0.9.1 的内置主题过不了 pi 严格 schema
pi install git:github.com/BeYourDreams/pi-one-ui

# ③ 本地 fork（替代已卸的 npm:@piotr-oles/pi-reflag；本地包不装依赖，自带 web-tree-sitter）
pi install "D:/AI/pi-extensions/vendor/pi-reflag"

# ④ 本地扩展（pi-pet-autostart.ts 宠物默认常驻）
node install-local-extensions.mjs

# ⑤ 用户级配置：把仓库 config/agent/ 拷进 ~/.pi/agent/（含 settings.json；项目级 .pi/settings.json **不**拷：会覆盖顶掉全局）
node install-project-config.mjs

# ⑥ 项目级规则（单条：别写项目级 .pi/settings.json）：仓库根 AGENTS.md 就是模板，按项目拷
# cp AGENTS.md <项目>/AGENTS.md
```
> **⑤ 说明：`config/agent/settings.json` 为用户级总配置 canonical 源**
> ```jsonc
> {
>   "defaultTools": ["read", "edit", "write", "bash", "codemode"],
>   "codemode": { "mode": "only", "inlineBudget": 1000 }
> }
> ```
> `inlineBudget: 1000` = 内联默认四工具签名（实测 850 起 `read/bash/edit/write` 全齐；400 只见 read/write、800 见 read/bash/write、0 只列命名空间）；`mode:"only"` 只隐藏声明、不改 active 集，**无直调拦截器**（模型硬点名直调仍可能被执行）。改完 `/reload` 或新会话生效。

要保留 fork 就在同步后重跑 §2.1 ③ 的 `pi install`

> **别再把历史上卸掉的包装回来**（全部 20+ 个，理由都在 CHANGELOG 对应日期）。本机清了它们是为了「一个 user turn = 一个 provider 请求」，装回前先答一遍这个问题。典型黑名单：`pi-web-access` / `pi-agent-browser-native` / `@chendpoc/pi-memory` / `@arhen/pi-core-subagent` / `pi-test-runner` / `pi-ocr` / `pi-cache-compact` / `@tian.zuo/pi-find` / `@trycedar/pi-mdiff` / `pi-mcp-adapter` / `@henryqw/pi-ask-question` / `@ssk_dev/rpiv-todo-lean` / `@narumitw/pi-lsp` / `@narumitw/pi-plan-mode` / `pi-secret-guard` / `pi-smart-reader` / `pi-budget-guard` / `pi-warm-cache` / `pi-deepseek-cache` / `pi-compaction-cache` / `pi-mono-context-guard` / `@bacnh85/pi-checkpoint` / `pi-meter` / `pi-notify`。

> **GitHub 直连不通（国内出口 443 超时）时走加速源**：先把 git 的 https 改写到可达镜像，再照上面装。实测 `gh-proxy.com` 可用，`ghproxy.com`/`gitclone.com`/`ghproxy.cc` 本机 2026-10-02 均不可达或证书过期。全局设置一次即生效（含 `pi install` 内部的 git clone）：
>
> ```bash
> git config --global url."https://gh-proxy.com/https://github.com/".insteadOf "https://github.com/"
> pi install git:github.com/BeYourDreams/pi-lazy-tools
> pi install git:github.com/BeYourDreams/pi-dsh-pet
> pi install git:github.com/BeYourDreams/pi-one-ui
> # 不想留全局改写就改完装完撤掉：
> git config --global --unset url."https://gh-proxy.com/https://github.com/".insteadOf
> ```
>
> 若 `pi update --extensions` 也超时，同一改写继续生效（git 源的 update 就是 git pull）；装完即可 `/reload`。

**装完自查**：`pi list` 应见 **9 个扩展（6 npm + 2 git + 1 本地 fork）**，且 `git:github.com/BeYourDreams/pi-dsh-pet` 那行带 `(filtered)`（[配置 §3.3](./docs/配置.md)）。不是 9 条就是漏装/多装，回头查。

### 2.2 硬顺序约束

- **当前无顺序约束**（2026-11-04）：唯一的硬要求是「`pi-cache-compact` 必须装在 `pi-prefix-stabilizer` 之后」，而 cache-compact 已卸（[CHANGELOG §7.29](./CHANGELOG.md)），现在没有任何两个扩展抢 `session_before_compact`。日后重装压缩缓存类扩展时，回到历史教训那条来排顺序。
- **历史教训**：`pi-deepseek-cache` / `pi-compaction-cache` / `pi-warm-cache` / `pi-cache-compact` 都抢过（或试图抢）同一个压缩钩子，同场时接管权按装卸顺序互相覆盖 —— 压缩侧只能留一个，且必须排在 `pi-prefix-stabilizer` 之后（[CHANGELOG §7.13](./CHANGELOG.md)）。
- 其余顺序不限（注：`pi-ask` / `rpiv-todo-lean` 本身已于 2026-11-04 晚卸，[CHANGELOG §7.32](./CHANGELOG.md)）。

### 2.3 升级

```bash
pi update --extensions        # 只升扩展，不动 pi 本体（--all 会连 pi 一起升）

# 升完先看谁动了（fork 与 major 变更最容易出兼容问题）
pi list                                # 升完核一遍实际版本
```

**已改为启动自动升级**：技能与插件都按 10 分钟间隔自动跑（启动节流同为 10 分钟）；插件升级后自动重跑 `fix-pi-one-ui-theme.mjs`，手动 `pi update --extensions` 仍可用。

**升级禁用 `pi install`**：对已装包会命中 npm 缓存、不升版本。升级一律走 `pi update --extensions`（不带版本号 = 取各包 npm 最新）。升级后跑 [体检与排障](./docs/体检排障.md)。本地 fork `vendor/pi-reflag` 不走 `pi update`；要合上游按 [UPSTREAM.md](./vendor/pi-reflag/UPSTREAM.md) 重放补丁并跑 `check-find.mjs`。

打标技能升级后要重跑 `node mark-skills-lazy.mjs`（或依赖本地扩展 `pi-skills-lazy.ts` 在下次启动自愈标记）；`skill-updater.ts` 同步技能后也会立即补回标记，两个技能根目录都覆盖。

> 首次安装（§2.1）同样不带版本号，npm 自动解析 latest；**本仓库任何位置都不写死扩展版本号**。
> **两个 git 源走同一条命令**

> **升 `pi` 本体（`pi update --all`）或重装依赖会覆盖 `~/.pi/agent/node_modules` 里的补丁**：`fix-proper-lockfile-proxy.mjs`（防 jiti Proxy 崩 pi，[CHANGELOG §7.14](./CHANGELOG.md)）会被冲掉，升完重跑一次即可（`node fix-proper-lockfile-proxy.mjs --check` 只体检）。
> **`pi update npm:<包>` / 重装那个包会连它目录里的补丁一起冲掉**：`fix-pi-one-ui-theme.mjs` 打在 `npm/node_modules/pi-one-ui/themes/*.json` 上的补丁同理（[CHANGELOG §7.26](./CHANGELOG.md)），升完按 [体检与排障 §8](./docs/体检排障.md) 表重跑。

> `pi-dsh-pet` 换 git 源后 **`pi update` 只拉增量**（clone 就带 `assets/thumb`，91 个 WebM）；只有第一次开窗要下 Electron ≈100MB。修复已写进**用户环境变量**：`ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/`（`setx ELECTRON_MIRROR "https://npmmirror.com/mirrors/electron/"`），npx 的 install 脚本会直接读它；换机/清缓存后照设一次，**重启 pi 生效**。不要写在 `~/.npmrc` 的 `electron_mirror` 里：npm 会报 unknown config 且下个大版本可能不再透传。

**升完必须验收两件事**：① `node fix-proper-lockfile-proxy.mjs --check` 为 exit 0（补丁没被冲掉）；② `pi --no-session -p "reply with: ok"` 里 `extension_error` 0、工具集没变（[token 优化 §6.4](./docs/token优化.md) 基线 5 个 / 5664B）。

### 2.4 卸载

```bash
pi remove npm:<包名>
```

卸载后同步删掉只为它存在的配置（例：`pi-footer-template` 卸载时连带删 `~/.pi/agent/pi-one-ui.json`），否则留下死配置。

`npm:pi-agent-desktop` 还要 `npm uninstall -g agent-desktop`：全局 CLI 不在 `pi remove` 的管辖范围（32MB）。

---

## 文档导航

| 文档 | 内容 |
|---|---|
| [配置](./docs/配置.md) | §3 必做配置（`defaultTools` / 桌宠 / `pix.json` / `pi-one-ui` 等） |
| [工具归属](./docs/工具归属.md) | §4 谁注册了什么、`defaultTools` 闸门、搜文件路径 |
| [使用纪律](./docs/使用纪律.md) | §5 装机前审 active 集、命令超时、不进常驻集硬规则 |
| [token 优化](./docs/token优化.md) | §6 首字 token 优化、`codemode` 常驻与模式 |
| [体检与排障](./docs/体检排障.md) | §8 体检脚本、排障表、磁盘布局速查 |
| [CHANGELOG](./CHANGELOG.md) | 版本沿革、卸载理由、冲突与实测记录 |

---

