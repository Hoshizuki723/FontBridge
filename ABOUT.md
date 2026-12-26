# 关于 FontFlow

## 🌱 项目缘起

在 Android 上折腾全局自定义字体（尤其是精致的可变字体 VF）时，常常会遇到三类割裂的体验：

1. **内置字库“各自为政”**：越来越多海外与现代应用（如 X、Gemini、Google 全家桶、Discord、Instagram 等）在安装包内打包了自家品牌字体，彻底无视用户辛苦换好的系统全局字库。
2. **一刀切带来的副作用**：某些系统级场景（例如相机水印、相册编辑）需要保留原厂字体以维持构图与排版，而另一些应用换字后又会出现字号偏大、静态字体被系统强行伪加粗糊成一团、或等宽/斜体/图标字体被误伤的问题；还有部分软件的内置网页、公众号或小程序会绕过安卓原生渲染层。
3. **调字与改字工具链割裂**：想验一验可变字体 100–900 各档字重有没有断层、对比两套字库的墨量与字集差异、查一下 `hhea` / `OS/2` 度量参数，或者想把两套中英字库脱钩合并、补齐生僻缺字、给黑体改圆或重建整套上下标，往往得在手机端装好几个功能残缺的软件，或者切回电脑跑 Python 脚本。

**FontFlow** 的诞生就是为了把这三件事收拢到同一个克制、轻量、高完成度的单 APK 应用里——无需额外刷入 KernelSU / Zygisk 附加模块，既能在完整模式下充当安静稳定的底层字流接管模块，也能在免 Root 工具模式下随时化身口袋里的字体测试与 17 项离线字体修改工具。

---

## 🎯 设计哲学

- **精准介入，不碰系统框架**
  模块不在 `android` 系统框架内常驻，所有 Hook 均严格限定在用户主动勾选并配置规则的宿主进程中（并内置共享进程防重复挂钩守卫）。通过 `/data/fonts/anyfont_custom/config.json` 串行原子同步配置，绕开老旧 `XSharedPreferences` 在新版 Android（API 29+ 至 Android 17）与 LSPosed 下的权限隐患。
- **尊重排版层次与字重语义**
  换字不是粗暴地把全屏刷成同一个字重。FontFlow 拦截所有主流 `Typeface` / `Paint` 构建入口并提取原始请求的 `1–1000` 字重与斜体属性，让标题、正文、副标题维持原有层次；通过五层槽位路由与 OpenType 特性透传，兼顾中文、英数、生僻增补、代码等宽与真斜体排版节奏。
- **轻量克制，按需强力**
  整套 OpenType / TrueType、可变字体（`gvar` / `avar` / `HVAR`）、CFF1/CFF2 与 WOFF/WOFF2 编解码及多核并行几何修改引擎均由纯 Kotlin 从零手写；针对 Flutter / XWeb / 小程序 / 内置网页，提供 16 KB 页对齐的轻量 Native 重定向（原子 GOT 写槽位）与同源网页字体注入，并做成单应用默认关闭、按需开启的可选开关。在集成全部 17 大离线工具的前提下，APK 依然控制在约 5.8 MB。
- **审美克制，细节可控**
  从默认干净的 Material 风格、精调深色/AMOLED 灰阶的 Miuix 卡片与 Android 13+ AGSL 液态玻璃，到严格适配 80%–110% 界面缩放防截断、顶边框切口紧凑输入框、8 套自适应矢量图标与「隐藏桌面图标」，尽量把选择权交还给用户，而不是把花哨特效强加在默认状态里。

---

## 🧩 架构速览

```text
io.github.fontflow
├── cpp/
│   └── fontflow_native.cpp        # 可选 16 KB 页对齐轻量 Native 重定向引擎（原子 GOT 写槽、路径池与渲染引擎白名单）
├── hook/
│   ├── FontHookEntry.kt           # Xposed 入口：五层字体槽位、静态多字重映射、原生斜轴、OpenType 特性、缩放与防重入守卫
│   ├── NativeFontFlow.kt          # Native 重定向引擎安全加载与生命周期/动态库安全刷新桥接
│   └── WebFontInjector.kt         # WebView / XWeb / Via 双轨网页注入（增量 DOM 监听、弱引用缓存与白名单域名放行）
├── core/
│   ├── OpenTypeInspector.kt       # OpenType 二进制快检（cmap 图标/彩字识别、fvar/avar 解析与完整 name ID 0–17 读取）
│   ├── SfntFont.kt                # 纯 Kotlin SFNT 容器与表编解码器（glyf/loca/hmtx/cmap/fvar/avar/STAT/GSUB/name）
│   ├── GvarCodec.kt               # OpenType gvar 编解码器（TrueType IUP 插值、复合字形评估、HVAR 与 RLE 增量压缩）
│   ├── OtfTtfConverter.kt         # 纯 Kotlin 离线静态 OTF (CFF1) ↔ TTF 双向互转（Type 2 虚拟机 + cu2qu + 无损升阶）
│   ├── Cff2VariableConverter.kt   # 纯 Kotlin 离线可变 OTF (CFF2) ↔ TTF VF 双向互转（blend/ItemVariationStore/HVAR）
│   ├── WoffDecoder.kt             # 纯 Kotlin 离线 WOFF 1.0 (zlib) / WOFF 2.0 (Brotli) 解码与磁盘预览缓存
│   ├── WoffEncoder.kt             # 纯 Kotlin 离线 TTF / OTF → WOFF 1.0 / WOFF 2.0 编码压缩器
│   ├── FontStudioEngine.kt        # 17 大离线字体修改并行引擎（智能笔宽/经典等距、VF 拆分/轴调整/合成/直拼、改圆、合并、补字、修正、瘦身、体检修复、对比与串联）
│   ├── FontPosterGenerator.kt     # 深空暗色 / 素纸亮色高清字体样张海报渲染与相册导出器
│   ├── ScToTcFallbackTable.kt     # 简繁异体字映射辅助表
│   ├── SystemFontDetector.kt      # 基于 TextRunShaper 的当前系统主字库实时探测
│   ├── PrefsContract.kt           # 配置键、工作模式、公共路径与推荐应用常量契约
│   ├── ModuleStatus.kt            # Xposed 自检激活状态标记
│   └── LauncherIconManager.kt     # 8 套 activity-alias 矢量图标热切换与桌面隐藏管理
├── data/
│   ├── PrefsManager.kt            # 规则管理、作用域持久化缓存、英数子集同步与原子化 public config.json 同步
│   ├── FontRepository.kt          # 公共/私有字库管理、.mtz/.hwt/.zip 解包与直存导出、LSPosed 作用域与双路日志读取
│   ├── BackupManager.kt           # v3 格式 .zip（含字库）与 .json 备份恢复（带体积上限与 Zip Slip 防护）
│   └── GitHubService.kt           # 静默检查 GitHub Releases 更新（三通道兜底、可信域名限跳）与开发者名片缓存
└── ui/
    ├── MainActivity.kt            # 双模式主框架、LSPosed 风格主页自检卡、防挤压应用列表、五槽规则底栏、字体库与设置
    ├── FontStudioScreen.kt        # 17 大离线字体修改工具中心、置顶实时预览、双指缩放弹窗与双字库可视化对比
    ├── FontStudioV265Panels.kt    # SFNT 表体积占比分析、体检修复与 VF 轴范围调整专属面板
    ├── FontTesterScreen.kt        # 原创内置字体测试（全量极限验收、92 语种清单、交互字重仪、九级贴脸对比与收藏样文）
    ├── FontDetailSheet.kt         # OpenType 信息面板、等宽度量格、查字/码位定位、反向迁移、海报生成与多格式导出
    ├── GlyphGridInspectorDialog.kt # 全库字形网格浏览器（超宽 PUA 自适应、单字检视与跨库批量移植）
    ├── LogViewerScreen.kt         # 按需拉取的内置日志诊断页（拦截日志 / 崩溃堆栈双视图与分色筛选）
    ├── OnboardingScreen.kt        # 首次使用引导（完整模式与免 Root 工具模式分流）
    ├── ThemeSettingsScreen.kt     # Material / Miuix 双风格、9 套调色板、莫奈/HSV 拾色、缩放与视觉特效实时预览
    ├── components/
    │   └── DualStyleComponents.kt # 双风格统一组件库（紧凑切口输入框、48 项 LRU 异步字体加载器、单遍双指缩放容器等）
    ├── liquid/                    # Android 13+ Kyant0 Backdrop AGSL 液态玻璃底栏与阻尼拖拽动效
    └── theme/
        └── FontFlowTheme.kt       # MaterialKolor 2021/2025 动态色彩引擎与 Miuix 深浅/AMOLED 表面层级
```
