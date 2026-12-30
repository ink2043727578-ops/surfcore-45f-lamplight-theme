# 第四十五层 · 留灯（45F LAMPLIGHT）

**SurfCore 主题 04**　·　`astra-lamplight`　·　**v3.0.1**　·　[下载 Release 主题包](https://github.com/ink2043727578-ops/surfcore-45f-lamplight-theme/releases/tag/v3.0.1)　·　[有声实机演示视频](https://github.com/ink2043727578-ops/surfcore-45f-lamplight-theme/releases/download/v3.0.1/SurfCore_45F_Lamplight_Showcase_720p.mp4)　·　[更新说明](./RELEASE_NOTES.md)

> 他们已抵达另一条时间线，我们这一边灯还亮着。

![第四十五层 · 夕阳窗景与黄铜怀表](gallery/01_home_sunset_45f.png)

一套以「**旧世界仍在静静运转的第四十五层留灯处**」为原创观察视角的 SurfCore 独立主题。五座空间画面全部原创重绘（零角色立绘干扰），内置 Three.js 离线工作线程实时 3D 意识深井、独立于内核电源的井闸应急照明、零时庭院莲池水面分类交互与逆雨街区发光招牌。完整接入 SurfCore 真实宿主接口与 Antigravity 黄铜外壳皮肤。

## 五大空间实机一览

| 第四十五层 · 黑日风暴切换态 | B9 意识深井 · 3D 井筒与运行晶核 |
| --- | --- |
| ![第四十五层黑日](gallery/02_home_eclipse_45f.png) | ![意识深井常亮](gallery/03_kernel_deep_well.png) |
| **B9 意识深井 · 井闸断电应急红光** | **00F 零时庭院 · 莲池水面记忆节点** |
| ![意识深井应急照明](gallery/04_kernel_emergency_light.png) | ![零时庭院](gallery/05_memory_zero_courtyard.png) |
| **72F 整备坞 · 在轨模块机械泊位** | **02F 逆雨街区 · 自主意识与逆雨演出** |
| ![整备坞](gallery/06_orbit_module_hangar.png) | ![逆雨街区](gallery/07_nexus_reverse_rain.png) |

## 核心亮点

- **45F 事务所 · 夕阳 / 黑日双景与实体怀表**：一键在温暖海湾夕阳与黑日赤云间切换（景观与真实电源解耦）；右侧怀表表针随指针偏转并在移开后平滑归位，点怀表触发宿主内核启停确认。
- **B9 意识深井 · Three.js 实时 3D 井筒与拉闸照明**：升降晶核随真实内核状态实时点亮与起伏；3.0.1 去除斜放蓝屏与井闸的悬停虚线框，改用柔和静态玻璃反光与实体指示灯（保留键盘 `Tab` 焦点轮廓）；拉动橙色井闸即时切入深井应急暗光，同时保持内核运行不受打断；底部 5 枚实体键直连大脑 / 记忆 / 感官 / 表达 / 自主意识，`Esc` 精准回到原键。
- **00F 零时庭院 · 72F 整备坞 · 02F 逆雨街区**：莲池水面触点涟漪直接筛选记忆分类与向量索引；整备坞泊位直观管理在轨扩展 ZIP 与 QQ 通道；逆雨街区三块发光招牌直达行为环、管家与审查记录，并附轻量逆雨环境演出。
- **静谧声场与 Antigravity 外壳全适配**：声音默认静音，支持背景音乐与交互音效分别调节音量；配备深海黑蓝 × 暖黄铜金 `shell.css` 顶栏与抽屉皮肤，与原版深海、元素猫娘 v4、尼尔 YoRHa、AGY-α 轨道天梯和平共存。

## 安装到现有 SurfCore

适配基准为 **pre-release 0.8.11-pre-release.1**。需 Node.js 20+（零 npm 依赖），共含 **147** 个运行文件。

前往 [v3.0.1 Release 页面](https://github.com/ink2043727578-ops/surfcore-45f-lamplight-theme/releases/tag/v3.0.1) 下载 `surfcore-45f-lamplight-theme-v3.0.1.zip`（16,797,809 字节 / 16.02 MiB），对照 [SHA256SUMS.txt](./SHA256SUMS.txt) 核验后解压。

```text
53c6b7103df7dea3b8e14522867229b00cffe9067617b9b79ce29912f4ee28ea
```

**交给 AI 安装**（DSH、Antigravity、Claude Code、Codex、OpenClaw 均适用）：

> 请阅读解压目录中的 `AGENT_INSTALL.md`，确认当前 SurfCore 的宿主目录和数据目录，先试跑，再安装并验证第四十五层 · 留灯 v3.0.1。保留已有主题、人格卡、记忆和用户配置。

**命令行安装**（在解压后含 `install.mjs` 的目录运行；旧版 HTTP Shell 请先停服）：

```sh
node install.mjs --dry-run --data-dir "<数据目录>" --host-dir "<宿主目录>"
node install.mjs --data-dir "<数据目录>" --host-dir "<宿主目录>"
```

已支持多主题的宿主刷新即生效；旧宿主自动备份（`.bak-pre-lamplight-301`）并升级桥接，重启后生效。只安装不切换请加 `--no-activate`，卸载请加 `--uninstall`。

## 常用操作

| 操作 | 效果 |
| --- | --- |
| `1` ～ `5` | 依次切换 `事务所 / 内核·意识深井 / 记忆·零时庭院 / 扩展·整备坞 / 自主意识·逆雨街区` |
| 点击「夕阳 ⇄ 黑日」 | 切换 45F 窗外景观（不影响内核电源） |
| 点击深井「井闸」 | 切换深井常亮 / 应急暗光照明（不影响内核电源） |
| `Tab` / `Esc` | 键盘焦点巡航 / 收起面板或从子项返回原实体键 |
| `Ctrl+K` 或 `⌘K` | 打开命令面板 |
| 右上角音量 / 设置钮 | 开启或关闭声音，分别调节 BGM 与 SFX 音量，开启省核显低负载模式 |

## 许可与致谢

仅限个人及其他非商业致敬用途。详见包内 [LICENSE](./LICENSE) 与 [CREDITS.md](./CREDITS.md)。
