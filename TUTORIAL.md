# Waterloo Realistic Legs 使用与接入教程

本教程面向所有 Roblox 开发者，从零演示如何将真实腿部系统接入任意空白或已有 R6 体验。

---

## 一、前置要求

- 体验的 **Avatar Type 必须为 R6**（本系统直接驱动 R6 的 `Left Leg` / `Right Leg`）。
  - 检查方法：在 Roblox Studio 中打开 `Home -> Game Settings -> Avatar -> Avatar Type`，选择 **`R6`** 并保存。

---

## 二、安装方式（三选一）

### 方式 A：拖拽 `.rbxmx` 模型包（最简单，推荐）
1. 下载本仓库中的 `WaterlooRealisticLegs.rbxmx`。
2. 直接把 `WaterlooRealisticLegs.rbxmx` 拖拽到 Roblox Studio 视口中，Explorer 里会出现一个文件夹 `WaterlooRealisticLegs`。
3. 展开该文件夹，把里面的 `RealisticLegs`（LocalScript）拖进 **`StarterPlayer -> StarterCharacterScripts`**。
4. 删除空文件夹 `WaterlooRealisticLegs`，按 **Play** 即可测试。

### 方式 B：直接复制源码
1. 在 Roblox Studio 的 **`StarterPlayer -> StarterCharacterScripts`** 下右键新建一个 **`LocalScript`**，命名为 `RealisticLegs`。
2. 打开 `src/StarterCharacterScripts/RealisticLegs.client.luau`，全选复制并粘贴进去。
3. 按 **Play** 即可生效，**无需**在 `ReplicatedStorage` 手动创建 `ViewModel` 或 `RayPart`。

### 方式 C：使用 Rojo 构建
```bash
rojo build default.project.json -o RealisticLegs.rbxl
# 或在已有项目中同步：
rojo serve default.project.json
```

---

## 三、常用参数调优

打开 `RealisticLegs.client.luau` 顶部的 `Config` 表，可以按自己游戏的节奏与地形坡度自由调整：

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `StartupDelay` | `0.6` | 角色出生后延迟几秒启动（给自定义外观加载留缓冲） |
| `RayLength` | `1.4` | 腿部向下的射线探测距离（单位：stud） |
| `AheadProbeDistance` | `1.2` | 向前方探测坡度高度差的距离 |
| `MaxSlopePitchRad` | `0.7` | 上坡时腿部最大前倾弧度（`0.7` 约等于 40°） |
| `MinSlopePitchRad` | `0.03` | 低于该弧度视为平地，不倾斜 |
| `ForwardOffset` | `0.3` | 踩中斜坡时腿部微幅前移距离 |
| `LerpAlpha` | `0.2` | 每帧插值平滑系数（越大越跟手，越小越柔和） |
| `ShowWithoutPants` | `true` | 角色没有穿 `Pants` 时是否依然显示视觉腿（保持 `true` 可兼容空白测试场景） |
| `PreferredPantsName` | `"UniformPants"` | 若你的制服系统会添加特定名称的 `Pants`，填写其名称可优先同步 |

---

## 四、进阶：自定义 ViewModel 模板（可选）

默认情况下脚本会在运行时自动构造标准 R6 腿部模型。如果你想使用特殊尺寸或带靴子 Mesh 的自定义视觉腿，只需在 `ReplicatedStorage` 中放置：
- `ViewModel`（`Model`，内含 `Humanoid`、`HumanoidRootPart`、`Left Leg`、`Right Leg`、`Pants`）
- `RayPart`（`BasePart`，尺寸 `0.2, 0.2, 0.2`、`Transparency = 1`）

脚本会自动检测并优先克隆你的自定义模板。

---

## 五、常见问题排查

- **进游戏后腿没动，Output 提示 `R6 legs not found`**：请确认体验已切换为 R6 角色，而不是 R15。
- **角色穿着自定义制服换装后腿部贴图没跟上**：确保你的制服系统是将 `Pants` 实例直接放在角色 `Character` 下；若存在两条 `Pants`，把制服那条命名为 `UniformPants`（或修改 `Config.PreferredPantsName`）。
- **和我自己的布娃娃/尸体系统冲突怎么办**：脚本已自动把视觉模型与射线件设为 `Archivable = false`，且在 `Humanoid.Died` 时自动还原原腿透明度并清理辅助件，通常无需额外处理。
