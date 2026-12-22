<img src="skywright.png" width="112" align="right" alt="Skywright Builder Drone">

# Skywright Builder Drones · 云筑无人机

[**Download 1.3.1 · 选择加载器下载**](https://github.com/leto0309/skywright-builder-drones/releases/tag/v1.3.1) · [Releases · 历史版本](https://github.com/leto0309/skywright-builder-drones/releases) · [Report a bug · 反馈问题](https://github.com/leto0309/skywright-builder-drones/issues) · [中文说明](#中文说明)

Give a fleet of flying drones a `.litematic` file and the materials to build it. Start with one drone and connect up to 16 per dock. They split the work, reach high blocks without scaffolding and resume after you reload the world.

**Minecraft Java 1.21.1 · Java 21**  
Install one Skywright JAR for your loader. Use the same loader and JAR on the server and every client. Fabric and Quilt share a JAR and both need Fabric API. You can build from a filename and coordinates without any projection mod.

| Download 1.3.1 · 下载 | Loader tested · 实测加载器 | Required mod · 必装模组 | Projection display · 投影显示 |
| --- | --- | --- | --- |
| [Fabric / Quilt](https://github.com/leto0309/skywright-builder-drones/releases/download/v1.3.1/skywright-fabric-1.21.1-1.3.1.jar) | Fabric 0.18.4 / Quilt 0.30.2 | [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) 0.116.19+1.21.1 | Litematica 0.19.61 + MaLiLib 0.21.10 |
| [Forge](https://github.com/leto0309/skywright-builder-drones/releases/download/v1.3.1/skywright-forge-1.21.1-1.3.1.jar) | Forge 52.1.22 | None · 无 | Built-in outlines · 内置轮廓 |
| [NeoForge](https://github.com/leto0309/skywright-builder-drones/releases/download/v1.3.1/skywright-neoforge-1.21.1-1.3.1.jar) | NeoForge 21.1.268 | None · 无 | Forgematica 0.4.3 + MaFgLib 0.4.3 |

**Forge** includes a block outline preview. Enter a filename and origin, then click **Show preview**. Shift-click to rotate by 90° or Ctrl-click to change the mirror setting. Cyan outlines mark missing blocks and orange outlines mark conflicts. Use **Import & Count** to update the job.

The interface, job status and warnings follow your Minecraft language. Choose English, Simplified Chinese or Traditional Chinese in **Options → Language**. Other languages use English for Skywright and keep the game's own item names. Each player can choose independently.

**Back up your world before clearing terrain.** Unrestricted clearing can permanently remove builds and ores without ordinary drops, including blocks where the schematic specifies air. Check the origin and preview first. Containers and spawners are protected by default. Forced removal requires a second confirmation. The drones cannot recreate a lost spawner.

### Find the new Creative tab in 1.3.1

Open the Creative inventory and look for the orange Builder Drone icon. The **Skywright Builder Drones** tab puts the Skywright Dock first and the Builder Drone second. Use the arrows above the inventory if you have several pages of tabs. Both items remain available in Tools & Utilities and Search.

### First flight

1. Put the release JAR in `mods` and your own `.litematic` in `schematics`. Install the same Skywright version on all clients and the server. When a multiplayer guest imports a plan, the dock receives block and region data directly from that client. No manual file copy is needed.
2. Place a Skywright Dock outside the build area. Leave the top clear. Right-click the dock with each Builder Drone to connect it, then right-click with an empty hand.
3. Enter the filename with its extension and the origin coordinates. With Litematica or Forgematica, select and enable a placement, then click **Read Placement** to read its file, origin, rotation and mirror.
4. Choose clearing and drainage settings before clicking **Import & Count**. **Materials** lists missing materials. Put supplies in **Storage** (54 slots) or a chest or barrel underneath. Creative players can enable **Infinite** for unlimited supplies.
5. Click **Start / Resume**. Keep the file in place, stay in the same dimension within 128 blocks of the dock and keep the work area loaded.

### Build with a friend

1. Set the plan and origin at your dock, then click **Import & Count**. Importing is enough to share a plan. You can leave the fleet idle.
2. Open **Share & Team → Invited**. Have your friend stand near the dock in the same dimension. Use the arrows to find their name and select **View only** or **Build together**. Sharing starts off. **Nearby** lets everyone within 96 blocks see the plan, but only approved builders can operate the dock.
3. To see the shared placement, install the projection mods in the table on the receiving client or use the built-in Forge preview. The placement uses the imported origin, rotation and mirror. It disappears when the player leaves range or loses view access. Changing your local selection leaves the shared plan alone. Pause and reimport to update it.
4. Builders can deposit **and withdraw** supplies, connect drones, check the material list, pause work and start ordinary jobs. **Only the owner can recall the pooled drones**, replace the plan, cancel work, start Full Clear or Infinite jobs and approve demolition. The owner must stay within 128 blocks in the same dimension. Watch progress on the dock or in the upper left while the shared job runs.

The dock remembers access settings across imports. Check the list before switching builds. **Private** disables all grants and keeps the list. In **Nearby**, revoking a builder still leaves them able to see the plan. Use **Invited** to restrict viewing. Share only designs you have permission to distribute.

![Share and Team controls with an example player](team.png)

### Building underground

For an existing spawner farm, align the schematic with the real spawner and leave it protected. Enable **Drain** before import to collect extra water and lava sources. Supply empty buckets and leave space for filled ones. Temporary seals may remain where liquid flows in from outside. Stop the inflow and repeat the import and build with drainage enabled to clear those seals.

### Limits

- Supports `.litematic` format versions 4–7, up to 4 MiB, 4,096 regions and 131,072 cells including air. Keep every part of the build within 96 blocks of the dock on each axis.
- Common vanilla blocks, water sources and bubble columns are supported. Complex blocks can need manual work. Entities, container contents and block entity data are skipped.
- The Creative tab and drone construction were tested in single-player on all four loaders. Multiplayer across separate machines and third-party claim protection remain unverified.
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

**1.3.1 新增独立创造模式分类。** 打开创造背包，找到橙色施工无人机图标。点击「云筑无人机」后，第一排依次是云筑调度台和施工无人机。装有多个模组时可用背包上方的箭头翻页。原版「工具与实用物品」和搜索入口仍可使用。

**适用于 Minecraft Java 版 1.21.1 和 Java 21。** 按加载器选一个云筑 JAR，联机时服务器与客户端使用相同的加载器和安装包。Fabric 和 Quilt 共用一份文件，均需安装 Fabric API。仅用文件名和坐标施工，无需投影模组。 GitHub 自动生成的压缩包只含本页说明和展示素材。

**Forge** 版输入文件名和原点后点「显示轮廓」。按住 Shift 点击可旋转 90°，按住 Ctrl 点击可切换镜像。青色框表示缺少方块，橙色框表示位置冲突。确认后点「导入并统计」更新任务。

在「选项 → 语言」切换游戏语言，界面、状态和警告会跟随本机设置。支持英文、简体中文和繁体中文。其他语言下云筑使用英文，原版物品名沿用游戏翻译。联机时各自设置，所有人使用同一个 JAR。

一台调度台可以接入 1 到 16 台施工无人机。它们会分工搭建你的 `.litematic` 蓝图，飞到高处放方块，退出世界后还能续建。实际速度取决于飞行距离、供料和工序。

**清理前请备份存档。**「无限制清理」会拆掉与蓝图不符的建筑和矿石，包括蓝图中的空气格，普通清理没有掉落，无法撤销。请核对原点和预览，优先选择「保留特殊方块并启动」。箱子和刷怪笼默认受保护，强拆需另行确认。误拆的天然刷怪笼无法用蓝图恢复。

1. 把 JAR 放进 `mods`，自备的蓝图放进游戏实例的 `schematics`。联机时服务端和客户端均需安装同版云筑。访客导入时直接发送蓝图区域和方块数据，服主和朋友都不用另拷文件。
2. 在工地范围外放好调度台，台顶留空。手持无人机逐台右键接入，再空手右键打开调度台。
3. 输入含后缀的文件名和原点坐标，或在 Litematica 或 Forgematica 中选中并启用一份投影，点「读取选中投影」。无需安装投影模组也能手填。
4. 选择清理模式和「自动排液」，点「导入并统计」。按「材料清单」把物资放入 54 格内置仓库或台下箱子。回收水源和岩浆源要准备空桶和剩余空间。创造玩家可以开启「创造无限」。
5. 点「启动 / 继续」。保留原蓝图文件，留在同一维度的调度台 128 格内，并保持工地区块加载。若外部有水或岩浆流入，先封住源头，再开着排液重新导入并启动，回收残留的止液膜。

### 一起施工

1. 台主设定蓝图和原点后点「导入并统计」。默认关闭共享，只分享调度台已导入的蓝图。无需先开工。
2. 点「共享协作 → 仅限受邀」，让朋友来到调度台附近，用左右箭头选名字，点「仅查看」或「协作施工」。选择「附近可见」会向同一维度 96 格内的所有玩家展示投影，施工仍需单独授权。
3. 查看方按上表安装对应的投影模组并开启投影渲染，Forge 版直接使用内置轮廓。投影自动对齐原点、旋转和镜像，离开范围或失去查看权限就会移除。自己的其他投影保持原样。要更新共享内容，暂停任务并重新导入。
4. 协作者可以**存取仓库物品**、查材料、接入无人机、暂停施工和启动普通任务。**接入的无人机由台主统一收回。** 换图、取消、启动无限制清理或创造无限任务及确认拆除都由台主操作。施工时台主仍须在同一维度、距台 128 格内。共享施工进度可在调度台和画面左上角查看。

授权随调度台保存。换蓝图前请核对名单。「关闭共享」会停用权限并保留名单。在「附近可见」模式撤权后，对方仍可查看，限制查看请切换至「仅限受邀」。请只分享你有权分发的作品。

![共享协作界面，玩家与数量为演示数据](team-zh.png)

支持格式版本 4 至 7，文件最大 4 MiB，最多 4,096 个区域，含空气最多 131,072 格，各轴离台不超过 96 格。复杂方块可能需要手放。不会复制实体、箱内物品或刷怪数据。四种加载器都已在单人世界测试创造模式分类与无人机施工。尚未验证双机联机及第三方领地保护。建议在单机或可信的小型服务器使用，先在副本测试领地保护兼容性。

「无人机外观」可导入 PNG 或以立方体搭建的 Blockbench 模型，外观只对本机生效。

## Distribution · 发布说明

Free download · 免费使用 · 保留所有权利，模组源码不公开。分享时请转发本项目页面。

**All Rights Reserved.** You may download and play the released mod for free. Source code is private. Please share the project page with other players.

The creator designed the construction workflow and tested it on a working spawner farm. OpenAI Codex generated most of the implementation and the model and texture scripts, and assisted with the documentation. The icon is a stylized render of the included drone. The screenshots show the in-game interface. The dock preview uses a sample job with simulated counts. The mod runs without an AI service.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
