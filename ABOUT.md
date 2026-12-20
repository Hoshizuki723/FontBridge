# 关于 FontFlow

## 🌱 项目缘起

在 Android 上折腾全局自定义字体（尤其是精致的可变字体 VF）时，常常会遇到三类割裂的体验：

1. **内置字库“各自为政”**：越来越多海外与现代应用（如 X、Gemini、Google 全家桶、Discord、Instagram 等）在安装包内打包了自家品牌字体，彻底无视用户辛苦换好的系统全局字库。
2. **一刀切带来的副作用**：某些系统级场景（例如相机水印、相册编辑）需要保留原厂字体以维持构图与排版，而另一些应用换字后又会出现字号偏大、静态字体被系统强行伪加粗糊成一团、或等宽/图标字体被误伤的问题；还有部分软件的内置网页、朋友圈或小程序会绕过安卓原生渲染层。
3. **调字与改字工具链割裂**：想验一验可变字体 100–900 各档字重有没有断层、查一下 `hhea` / `OS/2` 基线参数、或者想把两套中英字库脱钩合并、微调个别容易混淆的字符（例如把 `1` 倒置替换小写 `l`），往往得在手机端装好几个功能残缺的测试/改字软件，或者切回电脑跑 Python 脚本。

**FontFlow** 的诞生就是为了把这三件事收拢到同一个克制、轻量、高完成度的单 APK 应用里——无需额外刷入 KernelSU / Zygisk 附加模块，既能做安静稳定的底层字流接管模块，也能随时化身口袋里的字体测试与离线字体修改工具。

---

## 🎯 设计哲学

- **精准介入，不碰系统框架**
  模块不在 `android` 系统框架内常驻，所有 Hook 均严格限定在用户主动勾选并配置规则的宿主进程中。通过 `/data/fonts/anyfont_custom/config.json` 原子同步配置，绕开老旧 `XSharedPreferences` 在新版 Android（API 29+ 至 Android 17）与 LSPosed / Vector 下的权限隐患。
- **尊重排版层次与字重语义**
  换字不是粗暴地把全屏刷成同一个字重。FontFlow 拦截所有主流 `Typeface` / `Paint` 构建入口并提取原始请求的 `1–1000` 字重与斜体属性，让标题、正文、副标题维持原有层次；即便用户调整了全局字重偏移，依然以相对偏移量保住排版节奏。
- **轻量克制，按需强力**
  整套 OpenType / TrueType 及可变字体（`gvar`）编解码与几何修改引擎均由纯 Kotlin 从零手写；针对 Flutter / XWeb / 小程序 / 内置网页，提供 16 KB 页对齐的轻量 Native 重定向与同源网页字体注入，并做成单应用默认关闭、按需开启的可选开关。在集成全部功能的前提下，APK 依然控制在约 3 MB。
- **审美克制，细节可控**
  从默认干净的 Material 风格、可选的 Miuix 卡片与 Android 13+ AGSL 液态玻璃，到反复推敲圆形安全区留白的 4 套自适应矢量图标与「隐藏桌面图标」，尽量把选择权交还给用户，而不是把花哨特效强加在默认状态里。

---

## 🧩 架构速览

```text
io.github.fontflow
├── cpp/
│   └── fontflow_native.cpp   # 可选 16 KB 页对齐轻量 Native 重定向引擎（精准渲染引擎白名单）
├── hook/
│   ├── FontHookEntry.kt        # Xposed 入口：Typeface/Paint/TextView 拦截、静态多字重映射、原生斜轴、双槽混排与缩放
│   ├── NativeFontFlow.kt     # Native 重定向引擎安全加载与生命周期/弹窗安全刷新桥接
│   └── WebFontInjector.kt      # WebView / XWeb / Via 全模式网页注入（含本地主页与白名单域名放行）
├── core/
│   ├── OpenTypeInspector.kt    # OpenType 二进制快检（cmap 图标识别、fvar wght/slnt/ital 与完整 name ID 0–17 解析）
│   ├── SfntFont.kt             # 纯 Kotlin SFNT 容器与表编解码器（glyf/loca/hmtx/cmap/fvar/STAT/name）
│   ├── GvarCodec.kt            # OpenType gvar 编解码器（TrueType IUP 插值、复合字形评估、RLE 增量压缩）
│   ├── OtfTtfConverter.kt      # 纯 Kotlin 离线静态 OTF (CFF1) ↔ TTF 双向互转（Type 2 虚拟机 + cu2qu + 无损升阶）
│   ├── Cff2VariableConverter.kt # 纯 Kotlin 离线可变 OTF (CFF2) ↔ TTF VF 双向互转（blend/ItemVariationStore/HVAR + 同拓扑 cu2qu）
│   ├── FontStudioEngine.kt     # 离线字体修改引擎（无损精修、字体信息、VF 拆分/合成、保 VF 合并、保 VF 单字魔改、边级防糊外扩）
│   ├── SystemFontDetector.kt   # 基于 TextRunShaper 的当前系统主字库实时探测
│   └── LauncherIconManager.kt  # 4 套 activity-alias 图标热切换与桌面隐藏管理
├── data/
│   ├── PrefsManager.kt         # 规则管理与原子化 public config.json 同步
│   ├── FontRepository.kt       # 公共字库管理、.mtz/.hwt/.zip 解包与直存导出、LSPosed 作用域与双路日志读取
│   ├── BackupManager.kt        # v3 格式 .zip（含字库）与 .json 备份恢复
│   └── GitHubService.kt        # 静默检查 GitHub Releases 更新与开发者名片缓存
└── ui/
    ├── MainActivity.kt         # 主页自检与作用域概览、防挤压应用列表、全页面下拉刷新、字体库与设置主框架
    ├── FontTesterScreen.kt     # 原创内置字体测试（四族切换、样文下拉、交互测试仪、九级对比）
    ├── FontStudioScreen.kt     # 离线字体修改界面与全 5 栏实时预览 / VF 对比
    ├── FontDetailSheet.kt      # OpenType 信息面板、等宽度量格、瀑布流、反向引用迁移与三格式导出
    ├── LogViewerScreen.kt      # 按需拉取的内置拦截日志诊断页（支持下拉刷新与分色筛选）
    └── ThemeSettingsScreen.kt  # Material/Miuix 双风格、莫奈取色、调色板与视觉特效配置
```
