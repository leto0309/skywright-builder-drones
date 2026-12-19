<img src="skywright.png" width="112" align="right" alt="Skywright Builder Drone">

# Skywright Builder Drones · 云筑无人机

[**Download 1.2.3 JAR · 下载模组**](https://github.com/leto0309/skywright-builder-drones/releases/download/v1.2.3/skywright-neoforge-1.21.1-1.2.3.jar) · [Releases · 历史版本](https://github.com/leto0309/skywright-builder-drones/releases) · [Report a bug · 反馈问题](https://github.com/leto0309/skywright-builder-drones/issues) · [中文说明](#中文说明)

Give a fleet of flying drones a `.litematic` file and the materials to build it. Start with one drone and connect up to 16 per dock. They split the work, reach high blocks without scaffolding and resume after you reload the world.

**Minecraft Java 1.21.1 • NeoForge 21.1.268 or later in the 21.1 series • Java 21**  
The interface, job status and warnings follow your Minecraft language. Choose English, Simplified Chinese or Traditional Chinese in **Options → Language**. Other languages use English for Skywright and keep the game's own item names. Each player can choose independently.

**Back up your world before clearing terrain.** Unrestricted clearing can permanently remove builds and ores without ordinary drops, including blocks where the schematic specifies air. Check the origin and preview first. Containers and spawners are protected by default. Forced removal requires a second confirmation. The drones cannot recreate a lost spawner.

### First flight

1. Put the release JAR in `mods` and your own `.litematic` in `schematics`. On a server, install the mod on both sides and place the same schematic at the same relative path in the server's `schematics` folder. No schematic is uploaded automatically.
2. Place a Skywright Dock outside the build area. Leave the top clear. Right-click the dock with each Builder Drone to connect it, then right-click with an empty hand.
3. Enter the filename with its extension and the origin coordinates. If you use Forgematica, select and enable one placement, then click **Read Placement** to read its file, origin, rotation and mirror. Forgematica is optional.
4. Choose clearing and drainage settings before clicking **Import & Count**. **Materials** lists missing materials. Put supplies in **Storage** (54 slots) or a chest or barrel underneath. Creative players can enable **Infinite** for unlimited supplies.
5. Click **Start / Resume**. Keep the file in place, stay in the same dimension within 128 blocks of the dock and keep the work area loaded.

### Building underground

For an existing spawner farm, align the schematic with the real spawner and leave it protected. Enable **Drain** before import to collect extra water and lava sources. Supply empty buckets and leave space for filled ones. Temporary seals may remain where liquid flows in from outside. Stop the inflow and repeat the import and build with drainage enabled to clear those seals.

### Limits

- Supports `.litematic` format versions 4–7, up to 4 MiB and 131,072 cells including air. Keep every part of the build within 96 blocks of the dock on each axis.
- Common vanilla blocks, water sources and bubble columns are supported. Complex blocks can need manual work. Entities, container contents and block entity data are skipped.
- Use single-player or a trusted server with permission to build. Test claim protection on a backup first.
- **Drone Skins** opens the appearance preview. Drag in a PNG skin or a supported cuboid Blockbench `.bbmodel`. Your choice is local to your client.

### Crafting recipes · 合成配方

Each row below is one row of the 3 × 3 crafting grid. I = iron ingot · 铁锭, C = copper ingot · 铜锭, R = redstone dust · 红石粉, B = barrel · 木桶, G = gold ingot · 金锭.

| Row | Skywright Dock · 调度台 | Builder Drone · 施工无人机 |
| --- | :---: | :---: |
| Top · 上 | `I R I` | `C I C` |
| Middle · 中 | `C B C` | `R G R` |
| Bottom · 下 | `I I I` | `C I C` |

### Flight Dock · 飞行调度台

![Flight Dock in English with a sample job](dock.png)

*Sample job with simulated counts · 演示任务，数量为模拟值*

### Drone preview · 游戏内外观

| Default Kestrel · 默认红隼 | Imported PNG · 自定义配色示例 |
| :---: | :---: |
| ![Kestrel](kestrel.png) | ![Polar](polar.png) |

## 中文说明

**适用 Java 版 Minecraft 1.21.1、NeoForge 21.1.268 及以上的 21.1 系列和 Java 21。** 请下载上方的 JAR。GitHub 自动生成的压缩包只含本页说明和展示素材。

在「选项 → 语言」切换游戏语言，界面、状态和警告会跟随本机设置。支持英文、简体中文和繁体中文。其他语言下云筑使用英文，原版物品名沿用游戏翻译。联机时各自设置，所有人使用同一个 JAR。

一台调度台可以接入 1 到 16 台施工无人机。它们会分工搭建你的 `.litematic` 蓝图，飞到高处放方块，退出世界后还能续建。实际速度取决于飞行距离、供料和工序。

**清理前请备份存档。**「无限制清理」会拆掉与蓝图不符的建筑和矿石，包括蓝图中的空气格，普通清理没有掉落，无法撤销。请核对原点和预览，优先选择「保留特殊方块并启动」。箱子和刷怪笼默认受保护，强拆需另行确认。误拆的天然刷怪笼无法用蓝图恢复。

1. 把 JAR 放进 `mods`，自备的蓝图放进游戏实例的 `schematics`。联机时服务端和客户端均需安装，服主也要把蓝图放在服务端相同的相对路径下。
2. 在工地范围外放好调度台，台顶留空。手持无人机逐台右键接入，再空手右键打开调度台。
3. 输入含后缀的文件名和原点坐标，或在 Forgematica 中选中并启用一份投影，点「读取选中投影」。无需安装投影模组也能手填。
4. 选择清理模式和「自动排液」，点「导入并统计」。按「材料清单」把物资放入 54 格内置仓库或台下箱子。回收水源和岩浆源要准备空桶和剩余空间。创造玩家可以开启「创造无限」。
5. 点「启动 / 继续」。保留原蓝图文件，留在同一维度的调度台 128 格内，并保持工地区块加载。若外部有水或岩浆流入，先封住源头，再开着排液重新导入并启动，回收残留的止液膜。

支持格式版本 4 至 7，文件最大 4 MiB，含空气最多 131,072 格，各轴离台不超过 96 格。复杂方块可能需要手放。不会复制实体、箱内物品或刷怪数据。建议在单机或可信的小型服务器使用，先在副本测试领地保护兼容性。

「无人机外观」可导入 PNG 或以立方体搭建的 Blockbench 模型，外观只对本机生效。

## Distribution · 发布说明

Free download · 免费使用 · 保留所有权利，模组源码不公开。分享时请转发本项目页面。

**All Rights Reserved.** You may download and play the released mod for free. Source code is private. Please share the project page with other players.

The creator designed the construction workflow and tested it on a working spawner farm. OpenAI Codex generated most of the implementation and the model and texture scripts, and assisted with the documentation. The icon is a stylized render of the included drone. The screenshots show the in-game interface. The dock preview uses a sample job with simulated counts. The mod runs without an AI service.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
