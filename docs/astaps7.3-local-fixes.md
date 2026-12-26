# AstaPS7.3 本地源码修改

本仓库是 AstaPS 7.3.0 服务端源码，基于上游 [MeChen618/AstaPS](https://github.com/MeChen618/AstaPS) 的 `main` 提交 `7f650621d61892491e3ac00867ca64728f3050a1`，并保留当前本地服务端在游戏内验证时使用的源码修改。

本仓库只包含源码和构建所需文件，不包含编译产物 `grasscutter.jar`。`lib/` 下的 3 个小 jar 与 `gradle/wrapper/gradle-wrapper.jar` 是上游原有的构建依赖/包装器，不是本服编译输出。

## 1. 读取外部 `data/Banners.json`

文件：`src/main/java/emu/grasscutter/game/gacha/GachaSystem.java`

- 将 `DataLoader.loadBundledTableToList("Banners", GachaBanner.class)` 改为 `DataLoader.loadTableToList("Banners", GachaBanner.class)`。
- 这样服务端会读取 `data/Banners.json` 的运行时配置，而不是只读取打包在 jar 内的默认卡池表。

## 2. 捕获明光动画只在真正触发时显示

文件同上。

- 原先只要本次十连出现任意 5 星，`anyGold` 就会被置为 `true`，并传给 `PacketDoGachaRsp`，会错误地把普通 5 星当作捕获明光动画。
- 现在改为 `anyCapturedRadiance`：只有 `pull.capturedRadiance()` 为 `true` 时，才设置 `gachaItem.setIsFlashCard(true)` 并传回 `PacketDoGachaRsp`。

## 3. 角色没有能量技能时的空引用保护

文件：`src/main/java/emu/grasscutter/game/managers/energy/EnergyManager.java`

- `refillActiveEnergy()` 增加空值检查：`activeEntity`、`skillDepot`、`energySkill` 任一个为 `null`，或大招能量消耗不为正数时直接返回 `false`。
- `refillTeamEnergy()` 跳过空的队伍角色 / 空 `skillDepot` / 没有能量技能记录或消耗值为非正的角色，避免比如无元素旅行者等角色导致的空引用异常。
- 将 Lombok 的 `@Getter` 改为显式的 `isEnergyUsage()` 方法。

## 验证说明

这些修改来自当前 AstaPS 7.3.0 服务端运行期间实际使用并验证的本地源码热修。构建方式与上游文档相同：JDK 21 + Gradle wrapper。运行时还需要 MongoDB、7.3 游戏客户端和对应资源；资源仓库为 [OniiShimai/AstaPS-Resource7.3](https://github.com/OniiShimai/AstaPS-Resource7.3)。
