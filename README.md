<div align="center">
  <img src="icon.png" width="108" height="108" alt="FontFlow Icon" />
  <h1>FontFlow</h1>
  <p><strong>Android 分应用字体接管模块 × 内置字体测试 × 纯 Kotlin 离线字体修改</strong></p>

  <p>
    <a href="https://github.com/Hoshizuki723/FontFlow/releases"><img src="https://img.shields.io/github/v/release/Hoshizuki723/FontFlow?include_prereleases&style=flat-square&color=4442D6" alt="Release" /></a>
    <img src="https://img.shields.io/badge/Android-API%2029%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android API 29+" />
    <img src="https://img.shields.io/badge/LSPosed%20%2F%20Vector-Compatible-6366F1?style=flat-square" alt="LSPosed" />
    <img src="https://img.shields.io/badge/APK-~3%20MB%20%7C%2016%20KB%20Aligned-0EA5E9?style=flat-square" alt="Size" />
    <img src="https://img.shields.io/badge/Kotlin-Pure%20OpenType%20Engine-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  </p>

  <p>
    <a href="#-核心特性">核心特性</a> •
    <a href="#-离线字体修改">字体修改</a> •
    <a href="#-快速上手">快速上手</a> •
    <a href="#-常见问题">常见问题</a> •
    <a href="ABOUT.md">关于项目</a>
  </p>
</div>

---

## ✨ 简介

**FontFlow** 是一款面向现代 Android（API 29+）的轻量级全能字体工具套件。它最初用于解决海外与应用内置字库无视系统全局字体及可变字重的问题；如今已演进为集 **LSPosed 分应用换字引擎**（含可选 Native/WebView 强制模式）、**内置字体测试** 与 **纯 Kotlin 离线字体修改工具** 于一体的完整方案。

整套 OpenType / TrueType 与可变字体（`gvar`）修改引擎均由纯 Kotlin 本地手写，同时内置可选的 16 KB 页对齐轻量 Native 重定向组件用于按需接管 Flutter / XWeb / 小程序 / 内置网页，R8 压缩后安装包依然控制在 **~3 MB**。

<!--
## 📸 界面预览
上传实机截图到仓库的 screenshots/ 目录后，去掉外层的注释符号即可自动展示：

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="screenshots/home.png" width="200" alt="主页概览" /><br /><sub>主页自检与字体预览</sub></td>
      <td align="center"><img src="screenshots/apps.png" width="200" alt="应用配置" /><br /><sub>单应用字重与混排</sub></td>
      <td align="center"><img src="screenshots/lab.png" width="200" alt="字体测试" /><br /><sub>内置字体测试</sub></td>
      <td align="center"><img src="screenshots/studio.png" width="200" alt="字体修改" /><br /><sub>离线字体修改</sub></td>
    </tr>
  </table>
</div>
-->

---

## 🚀 核心特性

### 1. 分应用字流接管引擎（LSPosed / Vector）
无需勾选「系统框架」，仅对目标应用生效，未配置的软件默认放行：

| 功能模块 | 说明 |
| :--- | :--- |
| **正向 · 跟随系统** | 无需导入字库，自动劫持 X (Chirp)、Gemini / Google 全家桶 (Google Sans)、Discord (gg sans)、Instagram、Spotify 等内置字库，严格按页面请求的 `1–1000` 字重映射至当前系统字体，并实时探测显示当前系统真实字体名。 |
| **反向 · 自定义、多字重静态映射与双槽混排** | 无需刷入全局字体模块即可单独给任意 App 指定 `.ttf` / `.otf`；主字库为静态字体时支持按需折叠添加**原厂多字重映射（100–900 散包家族自动就近路由）**；基于 `Typeface.CustomFallbackBuilder` 支持**主槽（中文）+ 副槽（纯英数）双槽混排**与**原生 `slnt`/`ital` 可变斜轴透传**。 |
| **强制模式 (Force Mode)（按需开启）** | 单应用独立开关（附 `?` 说明与游戏免责提示）：内置 16 KB 页对齐轻量 Native 重定向（含 **Flutter 引擎初始化前早期接管**、TTC 合集索引归零适配与 `TextRunShaper` 实时探测系统字）与 **WebView / XWeb / Via 双轨网页注入**（小程序与支付宝走极简防白屏轨道，完整轨道覆盖线上网页、公众号及 Via 收藏栏 / 本地 `.html`）；白名单关键字同时联动放行指定网页域名。 |
| **可变字体字重与水土不服专治** | 单应用支持 `100–900` 字重偏移微调、**字号缩放（85%–115%）**（带防重复叠加保护）与 **禁止伪粗体（Fake Bold）**；静态字体自动识别并跳过。 |
| **精准放行与深度加固** | 同步刷新底层 `libhwui` 默认字体指针与 OEM 系统字体族映射（保留原生 `null` 字体契约，兼容 Discord 等 React Native 控件并统一微信主列表等自绘界面）；内置彩色字表（`CBDT/COLR/sbix/SVG`）与 `cmap` 快检自动保护彩色 Emoji 与 PUA 图标字体；支持单应用 **放行字体关键字白名单** 及 **等宽字体（Monospace）** 独立三态控制。 |

### 2. 原创内置字体测试（Font Lab）
从首页「当前系统字体」卡片或字体库即可直达，无需额外安装第三方测试软件：
- **系统四族切换**：测试系统字体时提供 **综合 / 无衬线 / 衬线 / 等宽** 4 栏独立视角。
- **下拉样文切换**：默认清爽展示苏轼《赤壁赋》，支持一键切换**极限压力测试**、**国 あ G 8**、**易混字符与标点**。
- **可变字重与字号交互测试仪**：`100–1000` 字重滑块 + `12–56sp` 字号滑块 + 斜体预览 + 自定义输入。
- **九级渐进字重对比卡**：单行 `国 / あ / G / 8` 从 `100→900` 渐增，支持下拉自由选择字体库内任意字库上下贴脸对比。
- **全档位与多语种梯度**：内置 `100–900` 标准命名梯度、中日韩英数正斜体双梯度及默认折叠的全字符精细示例。

### 3. 字体库、作用域联动与高效管理
- **主题包自动解包与三格式导出**：支持直接导入 `.ttf` / `.otf` / `.ttc`，以及小米 `.mtz` / 华为 `.hwt` / `.zip` 主题包自动提取字库；支持导出 `.ttf` 及一键直存 `/Download/FontFlow/` 生成标准小米 `.mtz` 与华为/荣耀 `.hwt` 字体包（自动避免系统保存器篡改后缀）。
- **完整 OpenType 信息面板**：展示家族名、轮廓格式、UPM / 字形数、`cmap` 字符数、表数量及等宽分格的 `hhea` / `OS/2 Typo` 垂直度量；支持反向查看引用应用并一键批量迁移字体。
- **作用域实时联动 & 全页面下拉刷新**：自动兼容读取 LSPosed / Vector 作用域配置，首页与筛选栏直观展示作用域数量及徽章；从 LSPosed / 文件管理器切回前台时自动静默刷新，概览 / 应用 / 字体库 / 日志全页面支持下拉刷新。
- **防挤压列表与效率工具**：已配置应用的字体胶囊独立分行展示并支持超长字体名自动跑马灯滚动、不再挤压应用名；支持一键接管推荐应用、批量多选配置、已配置置顶、长按快捷菜单（强停并启动 / 启动 / 强停 / `speed-profile` 优化 / 应用信息）。
- **三项自检、拦截与崩溃双视图日志与高定制外观**：首页亮出「模块激活 / Root 权限 / 规则同步」三盏灯；内置零后台耗电的日志诊断页（支持 **拦截日志 / 系统崩溃堆栈** 切换，适配 ColorOS）；提供 Material / Miuix 双风格、9 套 Material 3 调色板与 2021/2025 色彩规范、自定义 HSV 拾色盘、AMOLED 纯黑、底栏动态数字角标、独立模糊 / 悬浮底栏 / 官方 Kyant0 Backdrop 液态玻璃开关、4 套自适应图标切换、隐藏桌面图标与 `v3` 格式 `.zip`/`.json` 备份还原。

---

## 🔧 离线字体修改

内置纯 Kotlin 手写的 SFNT 封装器、OpenType `gvar`（含 IUP 未引用点插值）与 CFF1/Type 2 曲线转换引擎，覆盖 **7 大离线工具栏**并配有实时矢量/排版对比预览，生成后一键送测、一键入库或按真实后缀导出 `.ttf` / `.otf` / 小米 `.mtz` / 华为 `.hwt`：

- **无损精修（静态 & VF 通吃）**：UPM 无损缩放（80%–120%）、全局字距（`hmtx`）、垂直基线与行高（`hhea` / `OS/2`）、VF 默认字重轴（`fvar`）、`OS/2` 标称字重及可选的**单字库内英数独立缩放与基线微调**（保 VF 联动），实时预览且 100% 保留可变轴。
- **独立字体信息编辑（静态 / VF / OTF 通吃）**：支持原位改文件名（自动同步更新已绑定规则）与完整 OpenType `name` 表 **ID 0–17 元数据**（家族名、子样式、PostScript、版权、设计师、许可等）编辑。
- **离线格式互转（静态 `CFF1 ↔ TTF` & 可变 `CFF2 ↔ TTF VF`）**：纯 Kotlin 本地离线全双向互转——静态 `OTF ↔ TTF` 支持商业 CID-keyed 中文字库子程序展开、`cu2qu` 误差可控降阶与无损升阶；可变字体完整支持 **`CFF2 可变 OTF ↔ TrueType VF`** 双向互转（跨母版同拓扑 `cu2qu`、`blend` 编码与 `HVAR` 字宽变体表自动同步），`TTF VF → OTF` 亦可按需切换冻结为静态 `CFF1`。
- **VF 拆分与静态合成 VF**：
  - **VF 拆分单字重**：解析 `fvar / avar / gvar` 并支持真实字重实时预览，精准冻结提取任意档位输出独立静态 `.ttf`。
  - **静态合成 VF**：内置真实矢量轮廓 `Canvas` 三档实时预览与放大对比，搭载**边级精确缝隙防糊 + 低 UPM 自动 2× 升频**算法，支持自定义母版默认字重（偏粗原字可设 500–600 让 400 自动变细）与 `-30` 细端收缩，将任意静态 TrueType 提炼为无级可变字体（`wght 100–900`）。
- **保 VF 中英文脱钩合并**：自由勾选拉丁字母、数字、西文标点或日文假名写入主字库，自带中英混排实时对齐与联动字重预览；主字库未改动汉字的轮廓与 `gvar` 100% 零损保留，副字库支持双 VF 轴映射或静态字体自动合成同步可变轴。
- **保 VF 单字魔改**：支持同字库自取或跨字库借字（内置「倒置 `1 → l`」等快捷预设），支持旋转 180°、水平镜像、垂直翻转、整体及独立 X/Y 轴宽窄高矮缩放、X/Y 微调、**「贴齐基线 / 保持顶高 / 中心对齐」三档垂直锚点**与批处理队列，带实时模拟预览；主字库为 VF 时同步变换 `gvar` 向量全字重联动。
- **静态分轴加粗 / 减细**：X/Y 轴独立轮廓外扩/收缩并带真实矢量轮廓实时对比预览，内置密集汉字防粘连保护、内孔防塌陷、斜接限制与 `hmtx` 字宽自动补偿。

---

## 📋 环境要求

- **系统版本**：Android 10+（API 29 及以上，实测兼容至 Android 17 / ColorOS 17）
- **Root 权限**：Magisk / KernelSU / APatch（用于同步公共配置、读写公共字库与读取作用域）
- **Hook 框架**：LSPosed（1.9.2+ / 2.x）或 Vector

---

## ⚡ 快速上手

1. **安装与授权 Root**：安装 APK 后打开 FontFlow 并授予 Root 权限（KernelSU / APatch 用户请在管理器的「超级用户」列表中手动开启）。
2. **勾选模块作用域并冷重启**：在 LSPosed / Vector 中启用 **FontFlow** 并勾选目标应用（**无需勾选「系统框架」**）。首次启用或切换开关后，请**彻底划掉 FontFlow 后台（或强行停止）并重新打开**以刷新激活状态。
3. **配置换字规则**：
   - 替换海外软件内置字体 → 在「应用」页将对应软件设为 **跟随系统**（或点击顶栏魔法棒一键接管已安装的推荐应用）；
   - 指定专属字库 / 混排 → 先在「字体库」导入 `.ttf` / `.otf` / `.mtz` / `.hwt`，再将目标软件设为 **自定义**；
   - 遇到内置网页、公众号或小程序未换字 → 在该应用的配置中按需开启 **「强制模式 (Force Mode)」**。
4. **即时生效**：在应用配置页点击 **强停并启动**（或长按应用列表项选择）即可立即验收，无需重启手机。

---

## ❓ 常见问题

<details>
<summary><strong>为什么某些 App 顶栏品牌字样（如 Telegram / YouTube Logo）或小程序里的价格/日期数字没有变化？</strong></summary>

- **顶栏品牌 Logo**：这类位置通常是由开发者直接绘制的静态矢量图片（Vector Drawable / SVG Logo），并非文本控件，任何字体模块都不会改动它。
- **小程序内的部分金额/日期大字**：少数小程序会将专用数字字体直接嵌在内存包里由私有引擎解码渲染，不经过系统文字管线与磁盘字体读取，属于客观引擎边界。
</details>

<details>
<summary><strong>开启「强制模式 (Force Mode)」会影响其他未配置的软件吗？</strong></summary>

不会。该开关是严格的**单应用独立开关**，仅对你明确开启的那一个软件生效（例如只给微信开启，完全不会影响 QQ 或浏览器）。银行、支付类高风控软件建议按需谨慎开启。
</details>

<details>
<summary><strong>开启「拦截日志诊断」会后台耗电吗？</strong></summary>

不会。日志页没有任何后台常驻服务，仅在你打开页面或下拉刷新时按需抓取一次记录；平时关闭「详细字体拦截日志」时，每个被接管的应用仅在冷启动时写入 1 条状态记录，对续航和流畅度基本零影响。
</details>

<details>
<summary><strong>为什么 KernelSU / APatch 下点击保存提示配置同步失败？</strong></summary>

KernelSU 与 APatch 默认不会对未授权应用弹出 Root 授权窗。请打开 Root 管理器，在超级用户列表中找到 **FontFlow** 手动打开开关，再返回首页点击三项自检栏中的「Root 权限」或「规则同步」即可。
</details>

<details>
<summary><strong>「字体修改」里的「轮廓外扩 / 双字库合并 / VF 合成」支持 .otf 字体吗？</strong></summary>

「无损精修」（UPM 缩放、字距、基线、行高、重命名）同时支持 TrueType (`.ttf`) 与 OpenType CFF (`.otf`)；涉及笔画几何轮廓重建的功能（分轴加粗减细、VF 拆分与合成、双字库合并、单字魔改）目前专精于 TrueType (`.ttf` / `glyf`) 字库。
</details>

---

## 🔐 隐私与安全声明

- **本地离线运行**：所有核心换字、字库解析、测试预览、字体修改运算与本地备份均 **100% 在设备本地执行**，不收集、不上传任何个人数据或设备标识。
- **最小化网络权限**：网络权限仅用于访问公开 GitHub API（静默缓存开发者名片及检查 GitHub Releases 更新），自动检查更新可在「设置」中随时关闭。
- **可审计存储路径**：同步配置与导入字库均明文存放于 `/data/fonts/anyfont_custom/`，不修改 `/system` 分区文件，禁用或卸载模块后即刻恢复原状。

---

## 👤 开发者与反馈

- **维护者**：[HOSHIZUKI (@Hoshizuki723)](https://github.com/Hoshizuki723)
- **详细介绍与架构**：请查阅 [ABOUT.md](ABOUT.md)
- **下载与更新日志**：前往 [GitHub Releases](https://github.com/Hoshizuki723/FontFlow/releases)
- **问题反馈与建议**：欢迎在 [GitHub Issues](https://github.com/Hoshizuki723/FontFlow/issues) 提交复现步骤、目标应用包名以及「拦截日志诊断」中复制的日志片段。

> 如果 FontFlow 让你的手机字体体验更顺眼了一点，欢迎点一颗 ⭐ Star 支持！
