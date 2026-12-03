# 更新日志（HoneySky White Board）

本文件记录对外发布版本的主要变化。详细交付信息见 `docs/delivery-report.md` 与 `docs/release/` 下的历史报告。

## v1.2.9（2026-12-03）

- 版本与安装身份：1.2.9（AssemblyVersion / FileVersion / InformationalVersion 均为 1.2.9，Inno VersionInfoVersion 取 1.2.9.0）；MSI 新 ProductCode {D5876FC3-A057-4E89-A03C-99CBACFDB3C3}，UpgradeCode {B7D41E2A-9C33-4F6B-8E21-5A0C3D9F6B14} 与 Inno AppId 不变；最低系统 Windows 10 1709（build 16299）不变。
- 依据：《HoneySky 大屏卡顿架构调查报告》（2026-12-03，对象 v1.2.8；16 项风险、7 项高）——修「书写之外」的卡顿：周期性 UI 线程重活、视图变化全量重建、伴随窗口合成开销。
- 自动保存搬离界面线程：`AutoSaveService.SaveNowAsync` 原来在 UI 线程做 msgpack/gzip/SHA256/ZIP；现在 UI 线程只 `document.CloneShallowPages()` 取快照，`HswbPackage.Write`、哈希、`RecoveryService.WriteEncoded` 全部 `Task.Run`，完成回 UI 线程抛事件；`_saving` 闸与 `LastSavedUtc/Path` 语义不变。
- 图片资源复用：`AssetImageProvider` 新增按「路径 + 长度 + 写入时间」失效的编码字节缓存（`ConcurrentDictionary`，上限 96 MB），自动保存不再每次重读重哈希截图与导入图。
- 倒计时/时钟窗：`CountdownControl` 进度条改 `ScaleTransform.ScaleX`（亚像素变化跳过），ticker 降 `DispatcherPriority.Background`；`ClockControl` ticker 同样降优先级；`ClockWindow.xaml` 卡片阴影 BlurRadius 24→12、ShadowDepth 5→4、Opacity 0.20→0.18（分层窗每次内容变化都会整窗重合成）。
- 相机：`CameraService.HighestResolutionCandidates` 收窄为 1080p/1600×900/720p（4K 每帧 33 MB 持续制造 LOH）；像素缓冲改 `ArrayPool<byte>.Shared.Rent`，`CameraFrame` 实现 `IDisposable`（`Pooled` + 防重复归还）；`PodiumWindow.ShowFrame` 在 `Process` 之后 `finally` 归还帧，`AiWindow` 取景预览复用同一个 `WriteableBitmap` 并在两处抓拍后归还。
- 讲台：`TargetFps` 30→20，`VideoImage` 缩放改 `LowQuality`（静态图仍 HighQuality），缩略图改 `RefreshMinimapFromFrame()` 10 Hz 节流。
- 书写路径：`CanvasHost.OverlayWorldBounds` 对钢笔/马克笔只取「新增笔迹段 ∪ 上一帧覆盖层」（`StrokeTailBounds`，最多回看 64 点）；`ContinueMoveSelection` 改用 `GridSpatialIndex.Update` 增量更新索引；`SetBackgroundAnimationFrame` 不再 `_contentRevision++`，只让光栅缓存失效；`RecordFrameStats`/`FlushStrokeStats` 与 `BrandSweepText.SuspendAnimations/ResumeAnimations` 成对挂起品牌扫光；`EndErase` 差集改 `HashSet`。
- 缩略图：`MainWindow.RefreshThumbnails` 改 async——UI 线程 `page.Clone()` 快照，`Task.Run` 离屏渲染后回 UI 线程套用，`_thumbnailRendering` 闸 + 期间新增脏页再排一次。
- 测试：修掉 `PodiumAlbumStoreTests.Load_RestoresPhotosFromDisk` 的时间炸弹（写死 2026-11-02 + 30 天保留期）；新增 `tests/HoneySky.UiTests/xunit.runner.json` 串行跑集合，`ClockCountdownWheelClickTests` 点击前 `SetForegroundWindow` 并允许「这一次没送到」的重试（「一次点击跳多档」「抖动被当成拖动」仍直接失败）。
- 冻结与验证（2026-12-03）：sln Debug 0 警告 0 错误；HoneySky.Tests 1364/1364；HoneySky.UiTests 70/70（连续 3 轮全量稳定）；构建 / Verify-Release / 升级测试 / 发布 / 线上校验见 docs/release/v1.2.9-*.log 与 docs/release/delivery-report-v1.2.9.md。

## v1.2.8（2026-11-20）

- 版本与安装身份：1.2.8（三段版本，AssemblyVersion / FileVersion / InformationalVersion 均为 1.2.8，Inno VersionInfoVersion 取 1.2.8.0）；MSI 新 ProductCode {8A6B54FD-022A-46D1-B23B-99C4B94D9B69}，UpgradeCode {B7D41E2A-9C33-4F6B-8E21-5A0C3D9F6B14} 与 Inno AppId 不变；最低系统 Windows 10 1709（build 16299）不变。
- 依据：按《HoneySky 白板书写卡顿诊断报告》（2026-11-20，对象 v1.2.7.2；每点 16.67 ms CPU、4K 每帧全幅上传 31.64 MiB、日志无性能埋点）的厂商侧建议第 10–13 条实施。
- 渲染路径（脏矩形上传）：`ViewportRasterCache` 新增 `LastRenderHit` 与 `TryRender/TryPatchRegion` 的可选 `blitRegion`，命中只贴变化矩形；`CanvasHost` 每帧以覆盖层（选中/套索/橡皮光标/进行中笔迹/形状预览）包围盒 + 新增对象 + 橡皮补丁算出脏区，脏区小于表面 60% 时只上传该矩形的 `WritePixels`，覆盖层绘制 `ClipRect` 到脏区；否则整幅上传。
- 4K 像素预算：物理像素超过 4,000,000 时按 `sqrt(2,073,600/physical)` 限制渲染缩放（4K→0.50，内部 1920×1080 渲染后由 WPF 放大）；`CanvasHost.xaml` 的放大滤镜由 HighQuality 改 LowQuality。
- 性能埋点：每次书写/橡皮结束向 `Logs\app.log` 写「书写性能：点数/时长/帧数/平均帧/最大帧/整幅上传/局部上传/渲染缩放/画布/档/CPU/每点/点数率」，自适应质量变化记「书写质量：…」，可直接与诊断报告数字对照。
- 时钟修复：倒计时滚轮的上下箭头点不动（`WheelColumn.OnDragStart` 只判 `e.OriginalSource is Button`，真实输入命中的是按钮模板内元素 → 列抢走鼠标捕获 → 按钮不触发 Click）；改为沿视觉树判断是否落在 `ButtonBase` 内，命中箭头不再启动拖动；数值区拖动调节与滚轮/键盘不变。
- 测试：HoneySky.Tests 新增 `RasterCacheDirtyRectTests`（4 个），HoneySky.UiTests 新增 `ClockCountdownWheelClickTests`（3 个，真实 `SetCursorPos`+`mouse_event` 输入，修复前为红）。
- 冻结与验证（2026-11-20）：sln Debug 0 警告 0 错误；HoneySky.Tests 1364/1364；HoneySky.UiTests 70/70；构建 / Verify-Release / 升级测试 / 发布 / 线上校验结果见 docs/release/v1.2.8-*.log 与 docs/release/delivery-report-v1.2.8.md。
- 详细说明：docs/release/v1.2.8-changes.md、docs/release/v1.2.8-release-notes.md。

## v1.2.7.2（2026-11-13）

- 版本与安装身份：1.2.7.2（四段版本，AssemblyVersion / FileVersion 1.2.7.2）；MSI 新 ProductCode {17980B49-5DA4-47C7-99AE-ECB4DE61B897}，UpgradeCode {B7D41E2A-9C33-4F6B-8E21-5A0C3D9F6B14} 与 Inno AppId 不变；最低系统 Windows 10 1709（build 16299）不变。
- 讲台：修复「画面」弹层被底部按钮行遮挡；新装默认「采集=设备最高 / 显示=原始不缩放」并做旧配置一次性迁移；修复连续点击旋转（≥2 次）触发内存溢出崩溃。
- AI 抽屉：回答区改为真正撑满可用高度（空态与有回答均填满，长回答内部滚动）；关闭从右上角 ✕ 改为左边缘中部箭头把手（收起/展开，UIA 保留与新增对应名称）。
- 设置：软件更新相关项从「关于」页迁到新的「更新」页（检查更新 / 更新源 / 进度 / 即刻更新 / 重试 / 发布页 / 更新内容）；「常规」页新增配置导入导出（不含文档与 API Key 明文）；更新下载支持取消（无 .part 残留）与删除已下载安装包。
- 发布工程（阶段 A）：版本号全线 1.2.7.2；build / Verify-Release / Test-Upgrade（基线 1.2.7.1）/ Run-Release / publish-github / Verify-Online 默认参数同步；新增 make-v1272-probes.ps1；全部 .ps1 ParseFile 0 错误；publish-github.ps1 -DryRun -Version 1.2.7.2 退出 0；dist 未改动。
- 冻结与验证（2026-11-14）：sln Debug 0 警告 0 错误；HoneySky.Tests 1360/1360；HoneySky.UiTests 67/67；Verify-Release 62 项通过 0 失败；1.2.7.1 → 1.2.7.2 升级测试 101 项断言通过 0 失败（U1/U2/U3/U5a/U5b/U6；U4 perMachine 未测）。
- 三产物（2026-11-14 00:13–00:15）：EXE 81,439,333 字节 SHA-256 8f6f475e13e9e7e049c52bfd8aff42cfbca0cd19366afc4371c0ca8d8501773b；MSI 90,472,672 字节 SHA-256 28ef40139c171661c8d32a3e91f0ca1511385d291c46d63adf84864978ee5332；绿色版 zip 110,957,751 字节 SHA-256 0dfa9716787054a91aa0a4240a4071dc85ca7b26fdc93a695f3e20089103573d。
- GitHub Release 与官网（2026-11-14）：Release https://github.com/ChenyangLT/HoneySky-White-Board/releases/tag/v1.2.7.2 四资产上传（digest 与本地一致）；Pages 更新为 gh-pages 95cf553，Verify-Online 27 项通过 0 失败（首页 25,822 B、11 图逐字节一致）。
- 详细说明：docs/release/v1.2.7.2-changes.md、docs/release/v1.2.7.2-release-notes.md、docs/delivery-report.md。

## v1.2.7.1（2026-11-13）

- 版本与安装身份：1.2.7.1（AssemblyVersion / FileVersion 1.2.7.1）；MSI ProductCode {114177D4-D9B1-42A9-92A9-25C22FBEC362}，UpgradeCode {B7D41E2A-9C33-4F6B-8E21-5A0C3D9F6B14} 不变；安装器最低系统 Windows 10 1709（build 16299）。
- 笔刷与画笔面板：六笔尖修复（钢笔/马克笔快速甩动 gap=0、水彩去中心线、粉笔直线 p95 偏差 0.5px、直线笔实时预览）；删除荧光笔入口（旧文档笔迹照常渲染）。
- 讲台：打开即全屏、无窗口化（只有最小化 / 退出展台）；拍照与相册并入可拖动、可收起的玻璃胶囊 Dock（收起 32×24）；左下角新增鸟瞰图，拖动可移动画面；「更多」只剩 3 项。
- 问 AI：主界面与讲台共用右侧抽屉 AiPanel（420px，可中断滑入），回答区独立滚动（MinHeight 220、MaxHeight 45% 抽屉高度），字号滑块保留；图片来源只剩摄像头拍照 / 本地图片 / 剪贴板，删除页面截图按钮；讲台拍照直接截当前画面（含批注）入候选。
- 图片问答修复：白底黑字题图不再误判过白（阈值仅平均亮度 ≥246 且近白 ≥99.5%）；真实 DeepSeek 服务解示例题通过。
- 主窗口不再自动置顶（删除全屏自动置顶与 WM_ACTIVATEAPP 分支），图钉只对独立窗口生效；时钟 NTP 源扩展到 8 个；触控与书写性能继续优化。
- 冻结与验证（2026-11-13）：sln Debug 0 警告 0 错误；HoneySky.Tests 1353/1353；HoneySky.UiTests 50/50；Verify-Release 62 项通过 0 失败；1.2.7 → 1.2.7.1 升级测试 101 项断言通过 0 失败（U1/U2/U3/U5a/U5b/U6；U4 perMachine 未测）。
- 三产物：EXE 81,434,991 字节 SHA-256 e4025c43a2dc85ed8008bd5300c8642f6aacc57957a9409ba3c9b542903145ef；MSI 90,484,960 字节 SHA-256 526a38206330f8c48d4319dcda156741c886e8ec11a31eb833ca20d072e47c1f；绿色版 zip 110,952,356 字节 SHA-256 93188972336dd99fc0db9ebc68bbb711928f47c79c05f8b9a8df70983cd338fe。
- 详细说明：docs/release/v1.2.7.1-changes.md、docs/release/v1.2.7.1-release-notes.md、docs/delivery-report.md。

## v1.2.7（2026-11-13）

- 版本号 1.2.6.1 → 1.2.7（三段版本，AssemblyVersion/FileVersion 1.2.7.0）；MSI 换新 ProductCode {61D4585B-2EFB-46DF-828A-BFD05A637F74}，UpgradeCode {B7D41E2A-9C33-4F6B-8E21-5A0C3D9F6B14} 与 Inno AppId {A8E3F1C7-5B2D-4E9A-8C61-7F0B92D4E3A5} 不变。
- 最低系统明确为 Windows 10 1709（build 16299）及以上：Inno Setup MinVersion=10.0.16299；MSI 增加 Package InstallerVersion="500" 与 LaunchCondition（Installed OR (VersionNT >= 1000 AND WindowsBuild >= 16299)）。
- D1 触控仲裁：多指落笔按触摸类型与顺序仲裁主触点，其余触点用于掌擦/手势。
- D2/D3 画笔与橡皮性能：笔画与擦除增量处理，长文档延迟降低。
- D5 时钟拆为独立进程，时钟窗口右上角新增「图钉」，可让全部 HoneySky 窗口保持置顶。
- D6 倒计时新增常用时长选择器；D7 支持多个 NTP 服务器并可自定义。
- D8 讲台 Dock 只保留书写相关功能，其余收进「⋯」。
- 阶段 A（版本号/安装器/脚本/文档）自检：8 个 .ps1 BOM + ParseFile 0 错误，publish-github.ps1 DryRun 退出码 0；三产物构建与发布见 docs/delivery-report.md（阶段 B）。
- 详细变更与验收见 docs/release/v1.2.7-changes.md。

## v1.2.6.1（2026-11-03）

- 版本号规则：改用四段版本 1.2.6.1（AssemblyVersion/FileVersion 只接受 4 段）；MSI 换新 ProductCode {278E9BFD-8116-4878-9EA2-7733D6C44432}，UpgradeCode 不变。
- 讲台缩放按钮（D1）：展台画面新增 +/- 按钮，与白板一致显示当前倍数，可一键重置到 1.0；范围 1.0–6.0。
- 相册合并（D2）：拍照后的照片条目与「▾」入口合并进相册，删除 v1.2.6 的独立照片条与照片面板。
- 置顶策略（D3）：白板、讲台、AI 窗口不再常驻置顶，只在打开或启动时激活到最前；时钟/倒计时继续保持始终置顶直到关闭。
- 相册面板常驻（D4）：点画面空白或点缩略图不再关闭相册，只有点相册右上角 ×、最小化或退出讲台才关闭。
- 照片默认不落盘（D5）：讲台照片默认只保留在本次会话内存中；可在「设置 → 展台」打开保存并设置保留天数（默认 1 天，1–30 天）。
- 展台底栏（D6）：最小化与退出讲台按钮从右上角移到下方底栏最右侧。
- 展台笔与橡皮（D7）：沿用白板六种笔形，默认整笔擦除；「设置 → 展台」可选择跟随白板或单独指定笔形与橡皮方式。
- 设置界面细化（D8）：7 页签拆为 10 页签，新增「展台」「更新」页。
- 全屏置顶竞态修复（D9）：全屏白板此前用 WPF Topmost=true，切走后在 Deactivated 里置 false 仍会被 WPF 重新压回 WS_EX_TOPMOST（实测 Alt+Tab 到记事本后 main_after_switch_topmost=True）。改为 WPF Topmost 属性始终 false、只用原生 SetWindowPos 控制，并新增 120ms 定时器：仅当 GetForegroundWindow() 是主窗时才置顶，切走立即取消；全屏沉浸时同样只在前台激活时置顶。时钟/倒计时仍始终置顶。

## v1.2.6（2026-11-02）

- AI 讲台影像增强：采集分辨率预设 640×480 / 720p / 1080p / 1440p / 设备默认（Open 前写 PreferredWidth/Height 并读回实际值）；显示分辨率 720p / 1080p / 1440p / 原始长边只影响显示与批注底图；色温 2000–10000K、饱和度 0–200%、对比度与亮度 50–150% 用 Skia 颜色矩阵处理，跨设备稳定，可一键重置，1280×720 不低于 20 FPS，设置持久化。
- 讲台缩放与平移：1.0–6.0 滚轮缩放以光标为中心，中键/右键拖动平移，双击或按钮重置，批注与画面同步缩放，退出重进恢复，不拦截底栏点击。
- 讲台相册：拍照最多缓存 24 张（AlbumCapacity），底栏拍照旁新增相册入口，支持网格浏览、点击讲解、删除单张、清空、保存合成 PNG；缓存持久化到 %LOCALAPPDATA%\HoneySky White Board\Cache\PodiumAlbum（SaveAlbumToDisk，文件名含时间戳）；讲台顶栏可最小化、照片面板可收起，关闭讲台仍询问是否并入白板。
- 书写性能：ViewportRasterCache.TryAppendObject 增量追加，EndInk 同页先追加再渲染，避免每笔整页重建；自适应 renderScale 0.5–1.0；新增 InkEngineMode（自动 / 流畅优先 / 平衡 / 画质优先）与设置页机型建议，改动即时生效。
- 新增三种笔尖：Straight（两点实时预览、端点不抖、支持压感）、Watercolor（低透明多层、边缘略深不糊）、Chalk（确定性颗粒不闪、边缘粗糙）；连同钢笔/马克笔/毛笔共 6 种，Dock 与笔面板两行布局不溢出。
- PPT 切页优化：同源文件复用 PptAnimationFrameEngine 只换页号，Preload 后台预热当前页与相邻页，切页先显示静态页或上一帧再启动动画，低配 10–12 FPS / 常规 14 FPS，动画帧可取消不堆积。
- 时钟/倒计时真正独立：去掉 Owner，主窗最小化或失焦时仍显示并可置顶其他软件；关闭主窗口时一并关闭，不残留进程、恢复不重建不抢焦点。
- 关于页作者头像：从 B 站卡片接口获取头像并缓存 24 小时，失败回退内置蓝色品牌图标，可取消、不记录隐私；关于页圆形头像 56–64 DIP 并显示作者名 Chen_yang_LT / 独立开发者。
- 品牌图标统一：主界面所有黄底白 H 换为 assets/branding/honeysky-icon-1024.png 蓝底带笔图标（顶栏、水印、启动页、更新窗、关于页），保留圆角与阴影。
- 启动页与设置精简：启动页删除「即刻启动 / 以后直接启动」按钮，只保留图标、名称、版本与进度；设置 → 常规新增「笔画算法」下拉与低配模式开关，启动动画最短时长与启动时进入全屏保留。
- 更新源可选：更新弹窗与关于页新增 UpdateSourceSelector（自动镜像优先 / GitHub 官方 / gh-proxy.com 镜像 / ghproxy.net 镜像），自动模式按 gh-proxy JSON → GitHub API JSON → gh-proxy atom 回退；下载与 SHA256SUMS 校验使用同一源顺序，校验失败切换下一源；断点续传、后台下载与即刻更新保持不变。
- 版本号 1.2.6；MSI ProductCode 更新为 {D523D5E7-D8BB-44A1-83F4-C1F5EF4FFD6B}，UpgradeCode 与 Inno AppId 不变，支持 1.2.5 就地升级。

## v1.2.5（2026-11-01）

- 画布对象可锁定：右键菜单新增“固定/解除固定”，锁定对象不会被选中、拖动、删除或被橡皮擦除，锁定/解锁均可 Ctrl+Z 撤销。
- 画布右键菜单：复制、剪切、粘贴、复制一份、删除、置于顶层、置于底层；剪贴板在同一进程内跨页面可用，粘贴对象自动偏移并选中，全部可撤销。
- 背景图渲染优化：扫描件、PDF 页与图片背景改为按缩放级别缓存多级预缩放图（放大取高精度、缩小取平滑精度），放大与平移不再每帧对原图整图重采样，15 页文档帧率明显改善。
- 支持导入 .ppt / .pptx：优先调用本机 PowerPoint 导出 PDF 后复用 PDF 页渲染，常见入场动画按步骤分页呈现，复杂效果降级为整页；未安装 Office 时给出中文提示不崩溃。
- Word 导入改为懒加载：按访问页栅格化并缓存，导入完成即可书写，不再等待全部页面渲染。
- Word 阅读模式：支持居中排版、按页/按宽度适配、字号 A−/A+ 与紧凑/标准/宽松三档行距，文字不溢出页宽，长单词与中文换行正确；字号与行距不再每次导入询问（固定 14 号、1.4 倍行距）。
- 统一蓝色品牌图标（蓝渐变圆角方 + 白云 + 白铅笔）：用于顶栏、启动页、更新窗口与关于页；关于页移除个人主页入口，保留 GitHub 仓库链接。
- 启动页精简：移除“即刻启动”与“以后不要再显示启动界面”两个控件；设置 → 常规新增“启动时立即进入主界面”与“启动时显示动画（默认开启）”。
- 设置 → 常规新增左上角水印大小（0.6–1.6）与右下角操作条大小（0.7–1.5）调节。
- 版本号 1.2.5；MSI ProductCode 更新为 {704AC41A-C287-489D-BE30-370BFF254D7F}，UpgradeCode 与 Inno AppId 不变，支持 1.2.4 就地升级。

## v1.2.4（2026-11-01）

- 软件自带更新下载器：发现新版本后按安装形态（EXE 安装下 setup.exe，MSI 部署下 .msi）自动选择资产并在后台下载，支持镜像回退与断点续传；下载完成用同一 Release 的 SHA256SUMS.txt 做 SHA-256 校验，校验失败会删除文件且绝不运行。
- 双处进度条：更新弹窗与「设置 → 关于」的「软件更新」卡片共享同一状态（已下载/总大小、百分比、速度、阶段），关闭弹窗不中断下载。
- 即刻更新：下载完成后可一键安装——确认后走正常关闭流程（未保存文档仍有保存提示），由 .cmd 启动器静默运行安装包并在安装结束后重新打开白板。
- 关于页打开时不再弹更新窗口，只在该页显示下载进度与更新内容，避免打断操作。
- 启动动画最短 3 秒（「设置 → 常规 → 启动动画时长」可调 3–15 秒），新增「即刻启动」按钮与「以后直接启动」复选框。
- 安全升级：MessagePack 2.5.198 → 2.5.307，消除 GHSA-hv8m-jj95-wg3x 等审计告警（NU190x 清零），.hswb 读写单测全通过。
- 即刻更新前先走未保存提示（是/否/取消），避免静默关闭导致丢稿；启动器改用系统绝对路径 timeout，避免 PATH 中 GNU timeout 冲突。
- 版本号 1.2.4；MSI ProductCode 更新为 {E2E6D6F3-0D8B-40BA-BA9F-6D3A0907DF55}，UpgradeCode 与 Inno AppId 不变，支持 1.2.3 就地升级。
- 发布后修订（版本仍 1.2.4）：修复启动动画播放时四周露出黑色页面——主窗口改为在屏幕外完成首帧预渲染，启动页结束后再移回屏幕内；全屏与窗口化启动均实测无黑帧。

## v1.2.3（2026-10-31）

- 触控书写优化：触摸笔迹并入统一手势通道，合并系统中间点并平滑，按屏幕刷新率合并渲染；双指缩放/平移不再与单笔画互相抢，两指落下立即结束当前笔画。
- 新增掌压自动橡皮：手掌或大面积接触屏幕时临时切到橡皮，抬起或笔尖变细后自动恢复原工具；「设置」中「手掌误触自动橡皮」默认开启，只对触摸生效，不改变当前笔。
- 导入 PDF/Word 翻页异步化：背景改为后台渲染 + 内存只缓存最近 4 页，翻页立即返回，低端机不再短暂卡死；首屏显示「正在渲染背景」提示。
- Dock 放大并可调：图标下方显示功能名称；新增设置「Dock 大小」（0.85–1.40，默认 1.10），窄窗口自动等比回退，不遮挡画布两侧按钮。
- AI 讲台画面旋转：新增旋转按钮，按 0°→90°→180°→270° 循环，批注、拍照与问 AI 输出同步旋转（状态仅会话内保留）。
- 导入页显示细边框与柔和投影，页面下方新增「‹ 第 x / y 页 ›」浮动翻页条。
- 官网版本号更新到 1.2.3，许可说明改为「不开源，正式版可免费使用」。
- 版本号 1.2.3；数据目录、.hswb 格式与安装/升级方式不变。

## v1.2.2（2026-10-31）

- 全屏下问 AI 等浮窗置顶优先级最高：全屏白板上打开的浮窗始终位于最上层，退出全屏后恢复普通层级。
- 「设置 → 关于」新增 GitHub 仓库链接，点击直接用默认浏览器打开项目主页。
- 更新检查改为优先访问 GitHub Releases，失败后自动切换镜像源；仍然失败则静默跳过。
- 启动默认不再提示「上次未保存的文件」，可在「设置 → 常规」重新开启；Recovery 草稿不会被自动删除。
- 「设置 → 关于」新增「清除缓存」按钮：只清理 Cache 与 Thumbnails，不动文档、设置、Recovery 与日志。
- 版本号 1.2.2；数据目录、.hswb 格式与安装/升级方式不变。

## v1.2.1（2026-10-31）

- 启动即全屏：打开程序直接进入全屏白板；退出全屏时恢复窗口/最大化状态。
- 右下翻页条新增全屏按钮（⛶），可直接进入/退出全屏。
- 页面缩略图条只显示设定数量的页面（数量可设并记住）。
- 修复：橡皮与形状工具互相切换时不再意外取消当前工具。
- 关于页品牌动画默认每 5 秒循环播放（可调）；全屏左上角品牌水印位置与透明度调整。
- 版本号 1.2.1；MSI ProductCode 换新（{3F3B8A2E-5C9D-4E52-9C3A-0B7D6E1F9A24}），UpgradeCode 不变，支持 1.2.0 就地升级。

## v1.2.0（2026-10-31）

- 界面重做：极简顶栏（主菜单/品牌/文档名+版本徽标/窗口按钮）、底部 12 入口可拖动 Dock、6 个二级面板、全屏左上角半透明品牌水印。
- 页面导航改为左下缩略图条 + 右下翻页条（含缩放与适应页面）；设置入口统一收进「⋯」。
- 新增启动动画（可 --no-splash 跳过）、关于页品牌逐字点亮与 B 站头像、更新检测（GitHub Releases + 镜像回退，5 秒超时）。
- 新增导入 PDF/Word 作为页面背景（PDF 多页/清晰度切换、Word 字号行距调整，可撤销清除）。
- 讲台拍照增强：最多 12 张缓存切换、对比（仅原图/仅批注/叠加 50%/按住看原图）、合成 PNG 保存、每张独立批注。
- AI 回答字号可调（12–22，设置持久化）。
- 版本号 1.2.0；MSI ProductCode 换新（{76D23280-8FDB-4872-A676-FB35AFBDC8FE}），UpgradeCode 不变，支持 1.1.3 就地升级。

## v1.1.3（2026-10-31）

- 修复时钟/倒计时窗口放大字号后文字模糊：文字渲染由 TextFormattingMode=Display 改为 Ideal 并启用灰度抗锯齿（真机对比 meanEdgeDelta 51.06 → 70.95）。
- 时钟时间默认字号由 1.0 提升到 1.15；首次打开时钟窗口时按屏幕居中，之后恢复用户保存的位置与字号。
- 倒计时最后 3 秒逐秒提示音，归零时播放另一种结束音效。
- 版本号 1.1.3；MSI ProductCode 换新（{BFDCCCFB-9FCB-4A10-8AAC-4472942A6F41}），UpgradeCode 不变，支持 1.1.2 就地升级。

## v1.1.2（2026-10-30）

- 时钟与倒计时改为独立置顶窗口：可拖动、置顶、模式切换；窗口大小随字号自适应（0.7–2.4 倍），背景透明度 10%–100% 可调；位置与设置持久化，启动恢复；倒计时支持预设/自定义分钟与结束提示音。
- 移除画布内旧时钟悬浮卡片，避免双时钟。
- 新增产品官网（Apple 风格静态站，中英双语），随 GitHub Pages 发布。
- 新增 GitHub 非开源发布流程：公开仓库只含安装包、文档与官网，不含源码；Release 附三产物与 SHA-256 校验和。
- 版本号 1.1.2；MSI ProductCode 换新（{09C801FF-C5BB-4E56-8E3C-4B0D658EE0F1}），UpgradeCode 不变，支持 1.1.1 就地升级。

## v1.1.1（2026-10-30）

- 修复首次保存设置必崩（窗口坐标 NaN 被 System.Text.Json 拒绝）与保存 .hswb 抛 MessagePack 异常（计算属性缺 IgnoreMember）两个真实缺陷。
- 修复 AI 讲台动作枚举不一致导致入口无反应；讲台退出保存的批注并入新页并可撤销。
- 修复「关于」页签路由错误。
- 新增 12 个回归测试；默认 AI 模型调整为 deepseek-flash。
- 版本号 1.1.1。

## v1.1.0（2026-10-30）

- 希沃式全屏界面：无边框主窗口、36px 顶栏、64px 底栏三组控件、左侧自动隐藏页面栏、可拖动浮动工具条、F11 沉浸模式。
- 笔/荧光笔/橡皮二级面板：钢笔/马克笔/毛笔三种笔尖、颜色与粗细、整笔擦除。
- AI 讲台（摄像头 + 批注 + 拍照入白板）、问 AI 浮窗、AI 分段超时与测试连接。
- 版本号 1.1.0。

## v1.0.0（2026-10-30）

- 首个正式版本：无限画布、压感手写、荧光笔/橡皮、形状与图片、多页与缩略图、直尺/圆规/时钟/倒计时教具、AI 讲解、.hswb 文档格式、设置与快捷键。
- 提供 EXE、MSI、绿色版三种发行形态。