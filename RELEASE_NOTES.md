# 第四十五层 · 留灯（astra-lamplight）v3.0.1

SurfCore 主题 04 正式跨宿主发行版。适配基准为 **pre-release 0.8.11-pre-release.1**，全原创五空间画面（147 个运行文件），零 npm 依赖，与既有主题和平共存。

## 本版亮点与改动

- **3.0.1 意识深井悬停精修**：去除斜放蓝屏控制台与井闸的虚线命中框，改以静态玻璃柔光反光、实体指示灯与晶核轻量提示回应悬停（保留键盘 `Tab` 焦点轮廓，低帧时无性能尖峰）。
- **无立绘纯净画面**：移除未引用与默认隐藏的旧立绘残留及对应复选框，五座空间全部保持纯粹的原创场景与「他们已抵达另一条时间线，我们这一边灯还亮着」的留白气质。
- **完整生产宿主与外壳皮肤适配**：
  - 补全 `shell.css` 深海黑蓝 × 暖黄铜金 Antigravity 面板顶栏、QQ 通道钮与抽屉外壳样式；
  - 补齐生产全组件就绪态枚举本地化（`bound → 已绑定`、`verified → 已验证`、`healthy / degraded / unhealthy`）及绿色状态高亮，隐藏模块卡片无健康探针时的冗余灰色 `未知` 标签，修复逆雨街区「管家」发光招牌状态行折行显示。
- **跨宿主原子安装器**：随附零依赖 `install.mjs`、`host-bridge/`（`custom-theme.mjs` + `atomic-json.mjs`）与 `AGENT_INSTALL.md`，已通过隔离环境安装、幂等复跑与卸载回退验证。

## 下载与校验

```text
53c6b7103df7dea3b8e14522867229b00cffe9067617b9b79ce29912f4ee28ea  surfcore-45f-lamplight-theme-v3.0.1.zip
e6070233f80fa70a2d5ce48db1862a5d594dda7998b29a86c579a1b40e144dab  SurfCore_45F_Lamplight_Showcase_720p.mp4
b0a501919debd5dc851ec4fa27148adf0759958d044f1de6c08a3065141c62d0  SurfCore_45F_Lamplight_Showcase_Mobile.mp4
```

- 主题跨宿主直装包：`surfcore-45f-lamplight-theme-v3.0.1.zip`（**16,797,809 字节 / 16.02 MiB**）
- 有声全程实机演示（720p）：`SurfCore_45F_Lamplight_Showcase_720p.mp4`（**23,366,396 字节 / 22.28 MiB**）
- 有声全程实机演示（轻量移动/QQ 版）：`SurfCore_45F_Lamplight_Showcase_Mobile.mp4`（**9,896,679 字节 / 9.44 MiB**）

## 安装与卸载

解压后交给 Agent（附 `AGENT_INSTALL.md`）或用 Node.js 20+ 运行：

```sh
node install.mjs --dry-run --data-dir "<数据目录>" --host-dir "<宿主目录>"
node install.mjs --data-dir "<数据目录>" --host-dir "<宿主目录>"
```

卸载回退：`node install.mjs --uninstall --data-dir "<数据目录>" --host-dir "<宿主目录>"`
