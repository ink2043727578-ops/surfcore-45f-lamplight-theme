# 第四十五层 · 留灯（45F LAMPLIGHT）· v3.0.1

> 他们已抵达另一条时间线，我们这一边灯还亮着。

把 SurfCore 化作一座仍在静静运转的第四十五层事务所与地下深井——原来的人已经离开，光、雨、黑日、应急灯和还在转动的表针留了下来。五座空间画面全部原创重绘（零角色立绘），接入真实宿主状态与 Antigravity 黄铜外壳，克制、留白、适合长久常驻。

- **45F 事务所（夕阳 ⇄ 黑日）**：从海湾夕阳一键切入黑日风暴（景观切换与真实内核电源分离）；右侧黄铜怀表表针跟随指针并在移开后平滑回钟，点击怀表确认启停内核。
- **B9 意识深井（Three.js 实时 3D 井筒 + 拉闸应急照明）**：升降晶核随内核运行状态点亮起伏；3.0.1 去除斜放蓝屏与井闸的悬停虚线框，改用柔和玻璃反光与指示灯回应悬停（保留键盘 `Tab` 焦点轮廓）；拉动橙色井闸把整口深井切入应急暗光而不影响内核运行；底部 5 枚实体键直达大脑 / 记忆 / 感官 / 表达 / 自主意识，`Esc` 返回原键。
- **00F 零时庭院 · 72F 整备坞 · 02F 逆雨街区**：荷花水面触点涟漪直接筛选记忆分类与向量索引；整备坞泊位管理模块 ZIP 与 QQ 通道；逆雨街区发光招牌直连行为环、管家与审查记录，并带 10% 概率逆雨环境演出。
- **多主题无损共存**：独立安装在 `themes/astra-lamplight/`，声音默认静音且可分别调节 BGM 与 SFX 音量，与原版深海、元素猫娘 v4、尼尔 YoRHa、AGY-α 轨道天梯和平共存，零改动原主题、人格卡、记忆库与用户配置。

**操作**　**1 ～ 5** 切换五大空间，45F 点击「夕阳 ⇄ 黑日」切景、点怀表启停内核，意识深井拉动井闸切换应急照明，**Tab** 键盘焦点巡航，**Esc** 收起面板或回到原键，**Ctrl / ⌘ + K** 打开命令面板。

## 实机演示与下载

- **有声全程实机演示（103s · 720p，完整走查五空间、深井拉闸、黑日切换与声场）**：https://github.com/ink2043727578-ops/surfcore-45f-lamplight-theme/releases/download/v3.0.1/SurfCore_45F_Lamplight_Showcase_720p.mp4
- **有声全程实机演示（轻量版 9.44 MiB · 适合移动/QQ 快速预览）**：https://github.com/ink2043727578-ops/surfcore-45f-lamplight-theme/releases/download/v3.0.1/SurfCore_45F_Lamplight_Showcase_Mobile.mp4
- **v3.0.1 Release 下载页（含 `16.02 MiB` 跨宿主直装包与 `SHA256SUMS.txt`）**：https://github.com/ink2043727578-ops/surfcore-45f-lamplight-theme/releases/tag/v3.0.1

## 安装

适配 SurfCore **pre-release 0.8.11-pre-release.1**。从上方 GitHub Release 下载 `surfcore-45f-lamplight-theme-v3.0.1.zip`（`16.02 MiB`），核对 SHA-256 后解压。

```text
53c6b7103df7dea3b8e14522867229b00cffe9067617b9b79ce29912f4ee28ea
```

**AI 安装**　把解压目录交给 DSH、Antigravity、Claude Code、Codex 或 OpenClaw：

> 请阅读解压目录中的 `AGENT_INSTALL.md`，确认当前 SurfCore 的宿主目录和数据目录，先试跑，再安装并验证第四十五层 · 留灯 v3.0.1。保留已有主题、人格卡、记忆和用户配置。

**命令行安装**　在解压目录用 Node.js 20+ 运行（旧版 HTTP Shell 请先停服）：

```sh
node install.mjs --dry-run --data-dir "<数据目录>" --host-dir "<宿主目录>"
node install.mjs --data-dir "<数据目录>" --host-dir "<宿主目录>"
```

已支持多主题的宿主刷新即生效；旧版宿主自动备份并升级桥接后重启。只安装不切换请加 `--no-activate`，卸载请加 `--uninstall`。

**非商业致敬使用**　全原创五空间界面与 Three.js 3D 深井，内置开源字体 Rajdhani SemiBold（SIL OFL 1.1）；场景音乐与音效为非商业致敬用途（默认静音），仅限个人及其他非商业分享。感谢 SurfCore 提供主题协议与桥接，详见包内 LICENSE 与 CREDITS.md。
