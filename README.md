# Waterloo Realistic Legs (R6 真实腿部系统)

一套从《滑铁卢》项目中完整剥离、**零外部依赖**的 Roblox R6 地形自适应腿部视觉系统。角色在斜坡、台阶或凹凸地形行走站立时，左右腿会自动探测脚下地形高度与前方坡度，实现自然的落地贴合与上坡前倾效果。

## 核心特性

- **开箱即用（零手动搭模型）**：脚本启动时自动构造隐藏的 R6 视觉腿部 `ViewModel` 与射线探针 `RayPart`；若你在 `ReplicatedStorage` 放了自定义 `ViewModel` / `RayPart` 模板，也会自动优先复用。
- **双腿独立射线与上坡倾斜**：通过脚下射线与前方 `AheadProbeDistance` 高度差动态计算上坡俯仰角（下坡保持自然垂直，不鬼畜前翻）。
- **裤装异步预加载防灰腿**：自动监听角色 `Pants`（及自定义制服 `UniformPants`）变化，等贴图预加载完成后再切换视觉腿，避免换装瞬间闪灰；没有穿裤子时也支持通过 `ShowWithoutPants = true` 直接同步腿部肤色显示。
- **死亡 / 布娃娃兼容**：所有辅助实例均标记 `Archivable = false`，并在 `Humanoid.Died` 与 `CharacterRemoving` 时完整还原原腿透明度并销毁辅助件，不污染死亡克隆体或布娃娃系统。

## 目录结构

```text
Waterloo-Realistic-Legs/
├── README.md
├── TUTORIAL.md                         # 详细 Studio 接入与调参教程
├── LICENSE                             # Waterloo Attribution License 1.0
├── default.project.json                # Rojo 同步配置
├── WaterlooRealisticLegs.rbxmx         # Studio 一键拖拽模型文件
└── src/
    └── StarterCharacterScripts/
        └── RealisticLegs.client.luau   # 独立客户端脚本（完整源码）
```

## 快速安装

1. 确保你的体验角色类型为 **R6**（Studio 顶部菜单 `Game Settings` -> `Avatar` -> `Avatar Type` 选 `R6`）。
2. 将 `WaterlooRealisticLegs.rbxmx` 拖入 Studio，再把里面的 `RealisticLegs`（`LocalScript`）移入 `StarterPlayer -> StarterCharacterScripts`。
3. 按 Play 走上斜坡即可看到效果。

更详细的安装步骤、参数说明与自定义制服适配请阅读 **[TUTORIAL.md](./TUTORIAL.md)**。

## 开源协议与署名要求

本项目基于 **Waterloo Attribution License 1.0** 开源，详见 [`LICENSE`](./LICENSE)。允许商用、修改与再分发，请务必保留版权声明、协议副本，并按协议第 2 条要求在游戏简介或制作者名单中署名。
