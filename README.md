# Open Source Games Collection · 开源游戏合集

精选 66 款 GitHub 上的经典开源游戏与工具，按类型分类整理。每个项目以 **git 子模块（submodule）** 的形式挂在本仓库中，指向其官方上游仓库——本仓库只保存目录结构和索引，源码始终归各原项目所有，并可随时同步上游最新版本。

## 如何获取全部游戏源码

```bash
# 一次性拉取本仓库 + 全部 66 个项目
git clone --recurse-submodules https://github.com/szmark-sz/open-source-games-collection.git

# 已经 clone 了本仓库、想补拉子模块
git submodule update --init --recursive

# 把所有游戏同步到上游最新版
git submodule update --remote
```

> 提示：全部游戏合计体积较大（数十 GB），按需进入单个目录单独拉取也可以：
> `git submodule update --init 01-strategy-rts/OpenRA`

## 分类一览

| 分类 | 数量 | 说明 |
| --- | --- | --- |
| [策略与即时战略](#01-策略与即时战略-strategy--rts) | 11 | RTS、回合制策略与战术 |
| [射击与动作](#02-射击与动作-fps--action) | 13 | FPS 引擎与动作射击 |
| [角色扮演与 Roguelike](#03-角色扮演与-roguelike-rpg--roguelike) | 15 | RPG、地牢探索与体素沙盒 |
| [模拟经营](#04-模拟经营-simulation) | 8 | 建设、运输与自动化 |
| [竞速、音游与休闲](#05-竞速音游与休闲-racing--music--casual) | 7 | 赛车、节奏与派对游戏 |
| [棋类与益智](#06-棋类与益智-chess--puzzle) | 6 | 棋类平台、引擎与益智小游戏 |
| [平台与冒险](#07-平台与冒险-platformer--adventure) | 5 | 横版跳跃与动作冒险 |
| [游戏工具](#08-游戏工具-game-tools) | 1 | 解包、逆向等开发工具 |

星标数为 2026-12-10 的数据快照。

---

## 01 策略与即时战略 Strategy & RTS

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [OpenRA](https://github.com/OpenRA/OpenRA) | ★17,960 | C# | 开源即时战略引擎，复刻《红色警戒》《沙丘 2000》等早期 Westwood 经典，支持联机对战 |
| [OpenAge](https://github.com/SFTtech/openage) | ★14,675 | Python | 《帝国时代 2》引擎的开源复刻（需原版数据文件） |
| [韦诺之战 Wesnoth](https://github.com/wesnoth/wesnoth) | ★7,031 | C++ | 高奇幻回合制策略，官方战役内容极其丰富，社区活跃二十余年 |
| [战争地带 2100 Warzone 2100](https://github.com/Warzone2100/warzone2100) | ★4,088 | C++ | 末世背景 3D RTS，可自由设计载具的经典之作 |
| [Widelands](https://github.com/widelands/widelands) | ★3,148 | C++ | 受《工人物语》启发的经济型即时战略，物流链是核心玩法 |
| [OpenXcom](https://github.com/OpenXcom/OpenXcom) | ★2,265 | C++ | 经典战术游戏《X-Com: UFO Defense》的开源复刻（需原版数据文件） |
| [OpenDUNE](https://github.com/OpenDUNE/OpenDUNE) | ★1,705 | C | 《沙丘 2》重制——现代 RTS 类型的奠基之作 |
| [Freeciv](https://github.com/freeciv/freeciv) | ★1,643 | C | 开源版《文明》，从石器时代发展到太空时代的回合制帝国建设 |
| [TripleA](https://github.com/triplea-game/triplea) | ★1,602 | Java | 回合制策略与桌游引擎，玩法类似《轴心与同盟》 |
| [FreeOrion](https://github.com/freeorion/freeorion) | ★1,071 | C++ | 太空 4X 策略，探索、扩张、开发与征服银河 |
| [FreeCol](https://github.com/FreeCol/freecol) | ★735 | Java | 《殖民帝国》的开源复刻，在新大陆建殖民地并走向独立 |

## 02 射击与动作 FPS & Action

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [GZDoom](https://github.com/ZDoom/gzdoom) | ★3,135 | C++ | Doom 引擎功能增强版，Mod 生态庞大，大量同人游戏基于它开发 |
| [ioquake3](https://github.com/ioquake/ioq3) | ★2,889 | C | 《雷神之锤 3》引擎的社区维护版，众多射击游戏的根基 |
| [Teeworlds](https://github.com/teeworlds/teeworlds) | ★2,661 | C++ | 复古风多人射击，钩爪跑酷 + 射击的独特手感 |
| [Chocolate Doom](https://github.com/chocolate-doom/chocolate-doom) | ★2,463 | C | 追求原汁原味的 Doom 移植，连当年的小毛病都尽量保留 |
| [OpenJK](https://github.com/JACoders/OpenJK) | ★2,357 | C++ | 《星球大战：绝地学院 / 绝地放逐者》的社区维护版（需原版数据文件） |
| [vkQuake](https://github.com/Novum/vkQuake) | ★2,335 | C | 基于 Vulkan 的《雷神之锤》移植，画面现代、运行流畅 |
| [dhewm3](https://github.com/dhewm/dhewm3) | ★2,217 | C++ | 《毁灭战士 3》的跨平台移植 |
| [Unvanquished](https://github.com/Unvanquished/Unvanquished) | ★1,134 | C++ | 人类 vs 异形的 FPS/RTS 混合对战 |
| [Crispy Doom](https://github.com/fabiangreffrath/crispy-doom) | ★983 | C | 高清增强又不失原味的 Doom 移植 |
| [iortcw](https://github.com/iortcw/iortcw) | ★782 | C | 《重返德军总部》的社区维护版（需原版数据文件） |
| [ET: Legacy](https://github.com/etlegacy/etlegacy) | ★739 | C | 《德军总部：敌占区》的开源续作，多人团队射击 |
| [DXX-Rebirth](https://github.com/dxx-rebirth/dxx-rebirth) | ★648 | C++ | 六自由度太空射击《Descent》1/2 的现代移植 |
| [OpenTyrian](https://github.com/opentyrian/opentyrian) | ★618 | C | 纵版射击经典 Tyrian 的开源移植 |

## 03 角色扮演与 Roguelike RPG & Roguelike

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [Luanti](https://github.com/luanti-org/luanti) | ★13,950 | C++ | 原 Minetest，开源体素沙盒游戏平台，玩法全靠模组扩展 |
| [Cataclysm: Dark Days Ahead](https://github.com/CleverRaven/Cataclysm-DDA) | ★13,644 | C++ | 末世生存 Roguelike，载具、制造、变异等系统深度惊人 |
| [OpenDiablo2](https://github.com/OpenDiablo2/OpenDiablo2) | ★11,119 | Go | 《暗黑破坏神 2》的开源引擎重制（需原版数据文件） |
| [DevilutionX](https://github.com/diasurgical/DevilutionX) | ★10,095 | C++ | 《暗黑破坏神 1》的现代系统移植，支持联机与手柄 |
| [Endless Sky](https://github.com/endless-sky/endless-sky) | ★7,791 | C++ | 2D 太空探索、贸易与战斗，剧情驱动的开放银河 |
| [Veloren](https://github.com/veloren/veloren) | ★7,742 | Rust | 体素开放世界多人 RPG，画面与生态系统出色 |
| [粉碎像素地牢 Shattered Pixel Dungeon](https://github.com/00-Evan/shattered-pixel-dungeon) | ★6,938 | Java | 移动端 Roguelike 标杆，随机地牢 + 药水卷轴鉴定玩法 |
| [OpenMW](https://github.com/OpenMW/openmw) | ★6,828 | C++ | 《上古卷轴 3：晨风》的开源引擎重制（需原版数据文件） |
| [NetHack](https://github.com/NetHack/NetHack) | ★4,026 | C | Roguelike 鼻祖之一，自 1987 年持续更新至今 |
| [像素地牢 Pixel Dungeon](https://github.com/watabou/pixel-dungeon) | ★4,006 | Java | 像素地牢的原版，上面粉碎版的源头 |
| [Thrive](https://github.com/Revolutionary-Games/Thrive) | ★3,909 | C# | 从单细胞微生物一路演化到文明的进化模拟 |
| [Daggerfall Unity](https://github.com/Interkarma/daggerfall-unity) | ★3,610 | C# | 《上古卷轴 2：匕首雨》在 Unity 上的开源重制 |
| [地牢石汤 DCSS](https://github.com/crawl/crawl) | ★3,098 | C++ | Dungeon Crawl Stone Soup，硬核而讲究设计哲学的 Roguelike |
| [Pioneer](https://github.com/pioneerspacesim/pioneer) | ★1,957 | C++ | 受《Elite》启发的开放太空冒险，程序生成星系 |
| [HyperRogue](https://github.com/zenorogue/hyperrogue) | ★733 | C++ | 发生在双曲（非欧几里得）世界里的独特 Roguelike |

## 04 模拟经营 Simulation

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [Mindustry](https://github.com/Anuken/Mindustry) | ★30,093 | Java | 自动化工厂 + 塔防 RTS，传送带物流与防线建设的完美结合 |
| [OpenRCT2](https://github.com/OpenRCT2/OpenRCT2) | ★16,673 | C++ | 《过山车大亨 2》开源重制，加入联机与大量现代功能（需原版数据文件） |
| [OpenTTD](https://github.com/OpenTTD/OpenTTD) | ★8,577 | C++ | 《运输大亨》开源版，铁路、公路、航运与航空的物流帝国 |
| [CorsixTH](https://github.com/CorsixTH/CorsixTH) | ★4,773 | Lua | 《主题医院》开源复刻，经营一家荒诞的医院（需原版数据文件） |
| [OpenLoco](https://github.com/OpenLoco/OpenLoco) | ★1,985 | C++ | 运输模拟《Locomotion》的开源重制 |
| [Unknown Horizons](https://github.com/unknown-horizons/unknown-horizons) | ★1,568 | Python | 受《纪元》系列启发的殖民建设与经济模拟 |
| [Micropolis](https://github.com/SimHacker/micropolis) | ★1,147 | C | 初代《模拟城市》的开源版本，城市模拟的源头 |
| [LinCity-NG](https://github.com/lincity-ng/lincity-ng) | ★659 | C++ | 从村庄一路发展到未来都市的城市建设模拟 |

## 05 竞速、音游与休闲 Racing / Music / Casual

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [osu!](https://github.com/ppy/osu) | ★19,665 | C# | 风靡全球的节奏音游，点击、滑动与转盘的指尖狂欢 |
| [SuperTuxKart](https://github.com/supertuxkart/stk-code) | ★5,520 | C++ | 以开源吉祥物为主角的卡丁车竞速，道具大战欢乐十足 |
| [StepMania](https://github.com/stepmania/stepmania) | ★2,138 | C++ | 经典跳舞机音游引擎，支持海量自制谱面 |
| [UltraStar Deluxe](https://github.com/UltraStar-Deluxe/USDX) | ★1,329 | Pascal | 开源卡拉 OK 演唱游戏，麦克风打分对战 |
| [Rigs of Rods](https://github.com/RigsOfRods/rigs-of-rods) | ★1,315 | C++ | 软体物理载具模拟器，卡车、飞机、船舶都能开 |
| [YARG](https://github.com/YARC-Official/YARG) | ★1,178 | C# | 开源塑料吉他节奏游戏，《摇滚乐队》式玩法 |
| [Hedgewars](https://github.com/hedgewars/hw) | ★579 | Lua | 百战天虫式回合炮战，刺猬小队互轰 |

## 06 棋类与益智 Chess & Puzzle

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [lichess · lila](https://github.com/lichess-org/lila) | ★19,107 | Scala | 全球最大的免费开源国际象棋平台 lichess.org 的全站源码 |
| [Stockfish](https://github.com/official-stockfish/Stockfish) | ★17,703 | C++ | 目前最强的开源国际象棋引擎之一 |
| [2048](https://github.com/gabrielecirulli/2048) | ★13,523 | JavaScript | 2014 年风靡全球的数字合成益智游戏原版 |
| [Lc0 · Leela Chess Zero](https://github.com/LeelaChessZero/lc0) | ★3,317 | C++ | 神经网络国际象棋引擎，AlphaZero 式自我对弈学习 |
| [Hextris](https://github.com/Hextris/hextris) | ★2,451 | JavaScript | 六边形版俄罗斯方块，HTML5 快节奏益智 |
| [PokerTH](https://github.com/pokerth/pokerth) | ★715 | C++ | 开源德州扑克，支持单人 AI 与联机对战 |

## 07 平台与冒险 Platformer & Adventure

| 游戏 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [OpenLara](https://github.com/XProger/OpenLara) | ★5,170 | C | 经典《古墓丽影》的开源引擎，画面与操控现代化 |
| [SuperTux](https://github.com/SuperTux/supertux) | ★3,244 | C++ | 以 Linux 吉祥物 Tux 为主角的横版跳跃，致敬马里奥 |
| [doukutsu-rs](https://github.com/doukutsu-rs/doukutsu-rs) | ★1,335 | Rust | 独立游戏名作《洞窟物语》引擎的忠实重制 |
| [SDLPoP](https://github.com/NagyD/SDLPoP) | ★1,331 | C | 《波斯王子》初代的开源移植 |
| [Mari0](https://github.com/Stabyourself/mari0) | ★789 | Lua | 马里奥 + 传送门枪的创意混搭平台游戏 |

## 08 游戏工具 Game Tools

| 工具 | 星标 | 语言 | 介绍 |
| --- | --- | --- | --- |
| [CNGALTools](https://github.com/YeLikesss/CNGALTools) | ★311 | C++ | 国产 Galgame 逆向工程工具套件，30 多个引擎/制作组的封包解包与资源提取工具 |

---

## 说明

- 本仓库是**索引型合集**：每个游戏目录是一个 git 子模块，记录的是整理当日上游仓库的最新提交。
- 各游戏的版权与许可证归其原项目所有（GPL、MIT、Apache 等各不相同），使用、修改与分发请遵守各仓库自带的 LICENSE。
- 部分复刻/重制类项目（OpenXcom、OpenMW、OpenRCT2、CorsixTH 等）运行需要原版游戏数据文件，详情见各项目自己的说明。
- 想增删或换分类，开 issue 或 PR 即可。
