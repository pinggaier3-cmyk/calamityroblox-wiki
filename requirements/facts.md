# CALAMITY（Roblox · JJK 咒术题材 RPG）事实来源表

- 抓取日期：**2026-12-23**（北京时间 UTC+8）。下文若写 2026-12-18，表示该条仍是 12-18 快照，本次未重测。
- 本次复核窗口：2026-12-23 约 10:23–10:30 UTC+8。实时在线、访问量会随读取时刻变化。
- 消歧义：本表只针对 **Sushi Deluxe Studios 开发的 Roblox 咒术回战题材 RPG「CALAMITY [EARLY ACCESS]」**。以下同名对象**全部排除**：Terraria Calamity Mod、Auras of Calamity（Roblox 光环抽取游戏，有自己的 codes）、Calamity Island、Calamity Corp、Calamity's Ruin、Jujutsu Infinite / Jujutsu Zero 的「Calamity」更新、`@rblxCALAMITY` X 账号（实为另一个多人恐怖游戏「CALAMITY TESTING」）、以及 place 74265324610355「Calamity.」（Hario 群组的灾难生存游戏）。
- 可信度标记：**[官方API]** = Roblox/Discord 官方接口直接读取；**[官方Trello]** = 已核验的官方 Trello 看板原文；**[二手]** = 粉丝站或第三方兑换码汇总；**[冲突]** = 来源之间不一致。
- 红线：本表没有编造任何兑换码或数值；视频口播数值一律视为未验证素材。Trello 卡片上的掉率/概率按原文收录，不外推成未写出的数字。

## 1. 官方基础信息

| 项目 | 值 | 来源 | 可信度 |
|---|---|---|---|
| 当前主游戏页 | `CALAMITY [EARLY ACCESS] ` → https://www.roblox.com/games/113191753203169/CALAMITY | https://games.roblox.com/v1/games?universeIds=10771959469 | [官方API] |
| Place ID / Universe ID | Place **113191753203169** / Universe **10771959469** | 同上 | [官方API] |
| 开发者 | **Sushi Deluxe Studios**（群组 819859458，已认证，成员 **437,464**，2026-12-23 读取） | https://groups.roblox.com/v1/groups/819859458 | [官方API] |
| 类型 | RPG / Action RPG；服务器上限 15 人 | games API | [官方API] |
| 创建时间 | 2026-10-19 18:37 UTC（北京时间 10-20 02:37） | games API | [官方API] |
| 最近更新 | **2026-12-22 09:47:29 UTC**（**北京时间 12-22 17:47**） | games API `updated` | [官方API] |
| 官方简介 | 仅一句 **「John Calamity」**（无机制说明，无兑换码） | games API description | [官方API] |
| 实时在线 | **28,552**（10:23 UTC+8）；稍后复读 **28,511** / **28,552**。任务说明中的 28,678 是更早一次 12-23 快照 | games API `playing` | [官方API] |
| 访问量 / 收藏 | 约 **5,023,134–5,023,426** 访问 / **39,882–39,886** 收藏（同窗口多次读取）。群组游戏接口 `placeVisits` 同窗口为 **5,023,134**。任务说明中的 5,018,224 / 5,019,352 是更早一次 12-23 快照 | games API；https://games.roblox.com/v2/groups/819859458/games?accessFilter=Public&limit=50 | [官方API] |
| 好评率 | **22,218 👍 / 2,329 👎 ≈ 90.5%**（2026-12-23） | https://games.roblox.com/v1/games/votes?universeIds=10771959469 | [官方API] |
| 其他两个官方页面 | ① universe 10781936114 ② universe 10787103821。2026-12-23 games API 均返回 title unavailable / content restricted，playing 与 visits 为 0 | universe 映射 API | [官方API] |
| Early Access 通行证价格 | **主页面 400 Robux**，仍在售。Private Server **100 Robux**。Colored Black Flash **150 Robux**（描述：黑闪改成咒力颜色，可在 Store 开关；未承诺加伤害） | https://apis.roblox.com/game-passes/v1/universes/10771959469/game-passes?passView=Full | [官方API] |
| 另外两个 universe 的 EA 通行证 | 2026-12-23：`isForSale: false`，`price: null`。12-18 记录的 800 Robux 已不能当作现价 | 对应 universe 的 game-passes API | [官方API] |
| 徽章 | 三个 universe 的公开徽章接口均返回 **0 个徽章** | https://badges.roblox.com/v1/universes/<id>/badges | [官方API] |
| 虚拟活动 | 主 universe 返回空列表 | https://apis.roblox.com/virtual-events/v1/universes/10771959469/virtual-events | [官方API] |
| Early Access 日期 | 2026-12-16 | 12-18 通行证文字「available December 16th」 | [官方API 文字 + 二手] |
| 正式公测 | 「EA 后约一周」只有 1 位创作者（Sentra）说法，官方未公布 | https://robloxcalamity.org/release-date/ | [二手·单一来源] |
| 官方 Discord | **https://discord.gg/calamitygame**，服务器名 CALAMITY，「the #1 roblox jjk game」，**153,447 成员 / 63,745 在线**（2026-12-23 10:23 UTC+8） | https://discord.com/api/v10/invites/calamitygame?with_counts=true ；官方 Trello `Discord & Game Link` 卡片 | [官方API] + [官方Trello] |
| 官方 Support Discord | Trello 卡片列出 **https://discord.gg/k3qHKnpX8Q**，说明为 support / questions / reports / assistance。2026-12-23 Discord invite API 返回 **Invite is expired**（code 50270）。正文可记录该 URL 来自官方 Trello，但不得写成当前仍可加入 | Trello 卡片；https://discord.com/api/v10/invites/k3qHKnpX8Q?with_counts=true | [官方Trello]；邀请状态 [官方API] **[冲突/失效]** |
| 官方 Trello | **https://trello.com/b/K8NvypWm/calamity-official**。看板名 `Calamity Official`，描述 `Official Trello for the calamity Roblox game`，`dateLastActivity` **2026-12-22T23:46:32.644Z**。`Discord & Game Link` 卡片链到主 Discord、Support Discord、群组 `https://www.roblox.com/communities/819859458/Sushi-Deluxe-Studios#!/about`、游戏页 | https://trello.com/b/K8NvypWm.json | [官方Trello] |
| Fandom | roblox-calamity.fandom.com 已关闭（粉丝站 12-15 记录） | https://robloxcalamity.org/wiki/ | [二手] |
| Reddit / TikTok | r/Calamity_Roblox；TikTok @calamityrblx | 12-18 粉丝站记录，本次未重测 | [二手] |

群组游戏接口里主 universe 的 `updated` 字段仍显示 `2026-12-17T04:23:45.243Z`，与 games API 的 `2026-12-22T09:47:29.158Z` 不一致。最近更新以 games API 为准。

## 2. 兑换码（Codes）

| 核查来源 | 日期 | 结论 |
|---|---|---|
| Destructoid https://www.destructoid.com/calamity-codes/ | Updated December 22, 2026；本仓库 2026-12-23 复读 | 无活跃码、无过期码；「We haven't found a CALAMITY code system just yet」 |
| Beebom https://beebom.com/calamity-codes/ | Updated December 22, 2026；本仓库 2026-12-23 复读 | 「the game doesn't have a code redemption system at the moment」；无码 |
| Pro Game Guides https://progameguides.com/roblox/calamity-codes/ | 页面仍标注 Updated December 18, 2026（正文写 12-17）；本仓库 2026-12-23 复读 | 「no confirmed active CALAMITY codes」；「no active or expired codes」 |
| calamitycodes.com https://calamitycodes.com/ | Last checked December 22, 2026, 03:20 UTC；本仓库 2026-12-23 复读 | 「0 working codes」。该站兑换步骤含未确认的「Codes button」猜测，**不得抄进本 wiki** |
| 官方 Trello https://trello.com/b/K8NvypWm/calamity-official | 2026-12-23 读取看板 JSON，250 张未关闭卡片 | 卡片名与描述中 **0** 处提及 codes / redeem / promo |
| Roblox 官页简介 | 2026-12-23 | 只有「John Calamity」，无码 |
| MrGuider / BloxArchive / calamitygame.wiki | 仍为 2026-12-18 记录，本次未重抓页面 | 当时均为无有效码 |

**结论：可核验的 Active Codes = 0 个；Expired Codes = 0 个；游戏内兑换入口 = 未确认。**

- 易混码：TheReturn、Summer2026、Sorry4TheWait 属于 **Auras of Calamity**，在本游戏无效。
- 兑换步骤：目前只能写「尚未确认兑换入口」，**不得**照抄通用 Settings 步骤，也不得抄 calamitycodes.com 的未确认按钮猜测。
- codes 页策略：`codes:` 数组留空；最后核查日期 **2026-12-23**；官方等待渠道写主 Discord + 已核验官方 Trello。Support Discord 只作为 Trello 列出的 URL，并注明 12-23 邀请接口返回过期。

## 3. 2026-12-22 官方 Trello Changelogs（原文）

来源：官方 Trello 卡片 `Changelogs`，`dateLastActivity` `2026-12-22T13:45:53.606Z`。以下为卡片原文，不补数值。

**[Cursed Spirit Manipulation]:**
- got a new skill and better visuals

**[Technique Extinguishment]:**
- reworked the angel vfx
- new jacob's ladder beam
- each cross can be parried on its own now
- curses 2 grades under you get exorcised instantly
- the cursed energy lock cancels ten shadows, vows and buffs now
- fixed the wings snapping back
- fixed jacob's ladder under roofs

**[Combat]:**
- heavenly restriction parry window nerfed a bit
- world cutting slash's max output can be unlocked now
- fixed skyfall and shade step killing you in walls
- fixed old vows

**[Items]:**
- reworked the quick use menu
- food can't heal you in fights anymore
- fixed weapon upgrades resetting when stored on other slots

**[Mobile]:**
- the mission panel takes up way less space
- the bounty board has a close button now

**[Controller]:**
- settings scroll all the way now
- parties now work on controller

说明：更新日志写的是 `Technique Extinguishment`；技巧列表卡片名是 `Cursed Technique Extinguishment`。World Cutting Slash 只出现在这条 changelog，技巧列表未把它写成独立术式，正文不得擅自归到 Shrine 或其他术式。

## 4. 官方 Trello 其他 2026-12-22 可核验摘要

可信度：以下名单来自官方看板公开 JSON，属于 **[官方Trello]**。列表标题带 `(WIP)` 的，按看板自己的未完成标记处理。卡片描述若只有图片、没有文字配方，正文只写名称，不编材料数量。

### 4.1 BOSSES | RAIDS | MAMMOTH (WIP)

12-22 更新过的卡片：`Maki Zen'in`、`Mei Mei`（均为 `2026-12-22T23:20` UTC）。名单：

| 分组 | 名称 | 卡片文字（有则照录） |
|---|---|---|
| Raid Boss | Ogi Zen'in | Courage Ember: Guaranteed drop, 1-2 each time。Can be fought at the final wave of “Ton Room” |
| Veil Boss | Hanami | Hanami's set 每槽 1 件保底；Hanami's Bud 10%。Journal 可追踪 |
| Veil Boss | Jogo | Jogo's set 每槽 1 件保底；Jogo's Fur Colar（看板拼写）10%。Journal 可追踪 |
| Veil Boss | Choso | Choso's set 每槽 1 件保底；Choso's Vest 10%。Journal 可追踪 |
| Challenge Boss | Mei Mei | Mei Mei's set 每槽 1 件保底。Journal 可追踪 |
| Challenge Boss | Maki Zen'in | Maki's set 每槽 1 件保底；Soul Split Katana 1%。Journal 可追踪 |
| Challenge Boss | Naoya Zen'in | Location can be tracked in journal |
| Challenge Boss | Toji Zen'in | Location can be tracked in journal |
| Challenge Boss | Yuta Okkotsu | Location can be tracked in journal |

12-18 粉丝名单里的 Mammoth Curse、Reaper Mantis、Spider Mother、Frost Sovereign、Giant Centipede、Ditch Crawler **未出现在这张 WIP 首领列表**。正文若继续保留那些名字，必须标明它们来自早期粉丝整理，不是这张官方列表。Hanami 页 12-18 写的「Cursed Warehouse 10 波」本次未在 Hanami 卡片上看到，不能用 Trello 去“证实”或“否定”该波数。Ogi 卡片写的是最终波 “Ton Room”，与 12-18 自动字幕「Zenin estate 15 waves」不是同一句来源。

### 4.2 CRAFTING（武器卡片 2026-12-22 更新）

- Charms：Shell Charm、Whetstone Charm、Frame Charm、Ring Charm、Brother's Charm、Volcano Charm、Seed Charm、Ember Charm。
- Weapons：Soul Split Katana、Inverted Spear of Heaven、Kamutoke、Playful Cloud、Mei Mei's Axe、Chain of a Thousand Miles、Katana、Rapier、Glock、Tanto、Glaive Staff、Bow。
- 制作卡片描述目前是 `image.webp`，**没有文字材料表**。不得从截图臆造配方。
- 12-18 展示名单里的 Dagger、Dual Pistols、Sukuna's Dagger 未出现在这张 CRAFTING 武器名单。两份名单来源不同，不要合并成“官方完整武器库”。

### 4.3 SPECIALS（`Sukuna's Vessel (0.25%)` 于 2026-12-22 更新）

| 稀有度 | 卡片概率 | 特质 |
|---|---|---|
| Mythic | 0.5% | Six Eyes 0.25%；Sukuna's Vessel 0.25% |
| Legendary | 4.5% | Chosen by The Sparks、Overwhelming Reserves、Soul Perception、Prodigy，各 1.25% |
| Rare | 20% | Locked In、Electric CE、Rough CE，各 6.67% |
| Uncommon | 25% | Curtain Call、Vendetta、Emotional，各 8.33% |
| Common | 30% | Onguard、Calm、None，各 10% |

Sukuna's Vessel 卡片原文要点（照录，不改写数值）：At 20% health, wake Sukuna once every 15 minutes；cursed energy, RCT efficiency and half your health come back（卡片拼写为 bock）；a third bar holds his Shrine，Shrine stronger with every finger，heal 75% hp at 20 fingers。Shrine users get no third bar, and their Shrine deals 1.5% more damage for each finger, up to 30% at 20。Locks you out of the NO CURSED ENERGY path。

Six Eyes 卡片：Everything costs 40%（Perma Death 60%）less cursed energy；Sense 远 100%（Perma Death 150%）。Locks you into the GOJO clan and out of the NO CURSED ENERGY path。

12-18 粉丝来源写过 Unmatched Prodigy；官方 Specials 列表写的是 **Prodigy (1.25%)**。概率以 Trello 为准，旧粉丝百分比继续视为冲突/过时。

### 4.4 PATH 卡片（非 12-22 changelog，但是官方机制原文）

- No Cursed Energy：换成更强的身体；sure-hits and veils can't read you；curses barely feel you；cursed tools hit far harder。NO TECHNIQUE, NO CHARGE, NO CURSED ARTS, NO SENSE, NO BLACK FLASH。
- Barely Any Cursed Energy：+20 STRENGTH +20 AGILITY +10 DEFENSE；CURSED TOOLS HIT 15% HARDER；CARRY 5 TOOLS；可后期任务觉醒成完整 Heavenly Restriction。NO TECHNIQUE。

这些是看板原文。12-22 changelog 只说 heavenly restriction parry window nerfed a bit，没有给出新的帧数或百分比。

## 5. 核心机制与数据（12-18 粉丝整理，除非上节已用 Trello 覆盖）

来源：https://robloxcalamity.org/cursed-techniques/ 、/clans/ 、/bosses/ 、/builds/ 、/weapons/ 、/binding-vows/ 、/skill-tree/ 、/how-to-play/ 、/quests/ 、/updates/ ；交叉核对 https://calamitygame.wiki/techniques/ 、/clans/ 。官方 Trello 的 TECHNIQUES 列表标题仍带 WIP，且多数卡片没有点数，**不能用它替换 12-18 的点数表**。

### 5.1 角色创建（20 点 build points；九步：Life, Special, Appearance, Clan, Path, Technique, Perks, Flaws, Confirm）
- 生命规则：Infinite lives（死亡保留）/ Permadeath（3 条命、双倍经验，命用完角色删除）。
- Special：一次免费特质抽取。概率现以官方 Trello SPECIALS 为准（见 §4.3）。

### 5.2 术式 Cursed Techniques（12 个，创建时自选，不抽卡；两个粉丝站价格一致）

| 术式 | 原型 | 点数 | 稀有度 | 单一创作者评级（Biggleton 12-10） |
|---|---|---|---|---|
| Inverse | — | 3 | Common | E |
| Cursed Energy Discharge | Ryu | 5 | Common | A |
| Boogie Woogie | Todo | 6 | Uncommon | C（有队友时 B） |
| Disaster Flames | Jogo | 7 | Uncommon | 未明确 |
| Blood Manipulation | Choso | 10 | Rare | B |
| Projection Sorcery | Naoya | 10（Zenin 7） | Rare | B |
| Technique Extinguishment | Angel | 13 | Legendary | S |
| Cursed Spirit Manipulation | Geto | 15 | Legendary | S |
| Copy (Rika) | Yuta | 15 | Legendary | S |
| Ten Shadows | Megumi | 16（Zenin 12） | Legendary | S |
| Limitless | Gojo | 14（带「6 off」标签） | Mythic | A |
| Shrine | Sukuna | 18 | Mythic | A/S |

- 技能解锁示例：Cleave 需 curse level 12 + 45 output；Limitless 瞬移需 level 14 + 50 output。
- Ten Shadows 需逐个驯服式神：Rabbit Escape、Toad、Nue、Great Serpent、Ox、Max Elephant、Round Deer、Tiger Funeral、Mahoraga；Mizurri 称 12 月更新削弱了 Mahoraga（仍是单一创作者报告，12-22 changelog 未点名 Mahoraga）。
- 领域：Unlimited/Infinite Void（Limitless）、Malevolent Shrine（Shrine）、Mutual Authentic Love（Copy）等。
- 12-22 官方补丁只确认：CSM 新技能与更好视觉；Technique Extinguishment 多项重做/修复，且 cursed energy lock 会取消 Ten Shadows、vows、buffs。没有新的点数或伤害数字。

### 5.3 家族 Clans（10 项）与路径 Paths
- No Lineage 免费（+10% EXP）；Fujiwara / Sugawara / Okkotsu / Itadori / Kugisaki / Fushiguro 各 2 点；Kamo 5 点；Gojo、Zen'in 各 6 点。
- 路径点数仍是 12-18 粉丝表：Sorcerer 免费、No Cursed Energy 11 点（Zenin 8）、Barely Any Cursed Energy 4 点（Zenin 2）、Overwhelming Cursed Energy 6 点。官方 Trello PATH 卡片补充了机制原文，但没有写出这些点数。
- 阵营：Jujutsu Sorcerer / Curse User。官方 Trello 另有 Freelance 卡片。

### 5.4 成长
- 每 curse level：+2 curse points、+17 stat points，每 10 级额外 +6 curse points。
- 升级：攒 grade XP → 找不低于目标等级的术师切磋拿 vouch → 手机（N）Jujutsu Tech 打卡考核。grade XP：4→3 600、3→2 1,800、2→1 4,200、1→Special 16,000（单一来源）。属性上限：Grade 4 为 50、Grade 3 为 100、Grade 2 为 150（Zentii）。
- 神社 Shrine：Statistics / Skill Tree / Vows / 快速传送。
- 束缚 Binding Vows：付出换 links。12-22 changelog：fixed old vows；Technique Extinguishment 的 cursed energy lock 现在会取消 vows。

### 5.5 武器
12-18 展示名：Katana、Dagger、Dual Pistols、Bow、Tanto、Glock、Soul Split Katana、Inverted Spear of Heaven、Playful Cloud、Sukuna's Dagger；Kamutoke 卡片数值仍是当时的屏幕读数（伤害 8.4、速度 1.8/秒、距离 8.5 studs、破防 74、重击 22），本次未重读游戏内卡片。多数角色最多带 2 把武器（粉丝来源）。官方 CRAFTING 武器名单见 §4.2。12-22：quick use menu 重做；战斗中食物不能治疗；武器升级在存到其他栏位时被重置的问题已修。

### 5.6 PC 默认按键（二手，12-18）
Shift 冲刺、Alt 滑铲、J 感知、F 格挡/弹反、Q 闪避、R 破防/处决、C 聚咒力、E 互动、N 手机、M 地图、H 技能树帮助、Backspace 离开神社。12-22 只补充了 Mobile / Controller 的界面与队伍修复，没有给出新的键位表。

### 5.7 YouTube 热度（yt-dlp，12-18 读取，本次未重测）

见 12-18 表。需求信号仍在，但播放量不是 12-23 的值。

## 6. Google Suggest 长尾子词（2026-12-18，本次未重测）

- `calamity roblox` → discord, trello, **codes**, release date, game, **wiki**, jjk, discord jjk, **tier list**
- `roblox calamity` → **codes**, discord, trello, **wiki**, **ten shadows**, **builds**, **guide**, **weapons**, **cursed techniques**
- 官方 Trello 现已核验，`calamity roblox trello` 可以作为已证实入口，而不是“未找到看板”。
