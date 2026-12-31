# CALAMITY（Roblox · JJK 咒术题材 RPG）事实来源表

- 抓取日期：**2026-12-31**（北京时间 UTC+8）。下文若写 2026-12-18、2026-12-23、2026-12-24、2026-12-25 或 2026-12-28，表示该条仍是当时快照，本次未重测该机制表。
- 本次复核窗口：任务说明快照约 **2026-12-31 02:18 UTC / 10:18 UTC+8**；本仓库复读约 **2026-12-31 02:22–02:23 UTC**。实时在线、访问量、群组成员、Discord 人数会随读取时刻变化。
- 消歧义：本表只针对 **Sushi Deluxe Studios 开发的 Roblox 咒术回战题材 RPG，当前官页标题为「CALAMITY [RELEASE]」**（2026-12-25 标题为「CALAMITY [CLOSED ACCESS]」，2026-12-24 及更早标题为「CALAMITY [EARLY ACCESS]」）。以下同名对象**全部排除**：Terraria Calamity Mod、Auras of Calamity（Roblox 光环抽取游戏，有自己的 codes）、Calamity Island、Calamity Corp、Calamity's Ruin、Jujutsu Infinite / Jujutsu Zero 的「Calamity」更新、`@rblxCALAMITY` X 账号（实为另一个多人恐怖游戏「CALAMITY TESTING」）、以及 place 74265324610355「Calamity.」（Hario 群组的灾难生存游戏）。搜索接口另返回 universe 10778109871「Calamity [Beta]」（place 90147069740870），**不是**本表主游戏。
- 可信度标记：**[官方API]** = Roblox/Discord 官方接口直接读取；**[官方Trello]** = 已核验的官方 Trello 看板原文；**[二手]** = 粉丝站或第三方兑换码汇总；**[冲突]** = 来源之间不一致。
- 红线：本表没有编造任何兑换码或数值；视频口播数值一律视为未验证素材。Trello 卡片上的掉率/概率按原文收录，不外推成未写出的数字。粉丝站写的「发售时承诺兑换码 / 补偿码」本次未在官方简介或官方 Trello 上核到原文，**不得**写成官方承诺。

## 1. 官方基础信息

| 项目 | 值 | 来源 | 可信度 |
|---|---|---|---|
| 当前主游戏页 | `CALAMITY [RELEASE] ` → https://www.roblox.com/games/113191753203169/CALAMITY 。2026-12-25 标题为 `CALAMITY [CLOSED ACCESS] `；2026-12-24 标题为 `CALAMITY [EARLY ACCESS] ` | 任务快照 games API；本仓库 2026-12-31 复读 `https://games.roblox.com/v1/games?universeIds=10771959469` 与 develop API `name` | [官方API] |
| Place ID / Universe ID | Place **113191753203169** / Universe **10771959469** | https://apis.roblox.com/universes/v1/places/113191753203169/universe ；develop API `rootPlaceId` | [官方API] |
| 开发者 | **Sushi Deluxe Studios**（群组 819859458，已认证）。任务快照成员 **1,045,755**（已过 100 万）。本仓库 2026-12-31 02:22 UTC 复读 **1,046,271**；02:23 UTC 再读 **1,047,057** | https://groups.roblox.com/v1/groups/819859458 | [官方API] |
| 类型 | RPG / Action RPG；服务器上限 15 人 | 2026-12-31 games API `genre_l1: RPG` / `genre_l2: Action RPG` / `maxPlayers: 15` | [官方API] |
| 创建时间 | 2026-10-19 18:37 UTC（北京时间 10-20 02:37） | develop API `created` `2026-10-19T18:37:19.74Z` | [官方API] |
| 最近更新 | 任务快照与本仓库 2026-12-31 复读 games API `updated`：**2026-12-30T22:52:03.876Z**（**北京时间 12-31 06:52**）。develop API 同窗口 `updated` 仍为 **`2026-12-28T01:02:25.667Z`**，与 games API 不一致，正文以 games API 为准并记录该差异 | 任务快照 games API；本仓库 games API 与 develop API | [官方API] **[冲突]** |
| 官方简介 | 仍为：`CALAMITY is a Open World Voxel Jujutsu Kaisen Game.` / `💻 \| All Devices` / `Developed by Sushi Deluxe Studios`。无兑换码。原文语法按官方接口照录 | 任务快照 games API description；本仓库 games API 与 develop API `description` 同文 | [官方API] |
| 体验可见性 | develop API：`privacyType: Public`，`isActive: true`，`isArchived: false`。公开 games API：`price: null`，`isContentRestricted: false` | https://develop.roblox.com/v1/universes/10771959469 ；games API | [官方API] |
| 价格 / 准入 | **免费完整发售。** games API `price: null`。游戏已离开付费 Early Access / Closed Access | 任务快照与本仓库 2026-12-31 games API | [官方API] |
| 实时在线 | 任务说明快照约 **178,107**（约 02:18 UTC）。本仓库 2026-12-31 02:22 UTC 复读 **177,974**；02:23 UTC 再读 **177,874** | 任务快照 games API `playing`；本仓库 games API | [官方API] |
| 访问量 / 收藏 | 任务说明快照访问量 **25,436,363**、收藏 **151,779**。本仓库 2026-12-31 02:22 UTC 复读访问量 **25,451,443**、收藏 **151,905**；02:23 UTC 再读访问量 **25,458,488**、收藏 **151,952** | 任务快照 games API；本仓库 games API `visits` / `favoritedCount` | [官方API] |
| 好评率 | 本仓库 2026-12-31 02:22 UTC 复读 **361,761 👍 / 11,833 👎 ≈ 96.8%**；02:23 UTC 再读 **361,601 👍 / 11,831 👎 ≈ 96.8%**。12-28 快照约 90.1%，完整发售后票数结构已变，不得沿用旧百分比 | https://games.roblox.com/v1/games/votes?universeIds=10771959469 | [官方API] |
| 其他两个官方页面 | ① universe 10781936114 ② universe 10787103821。2026-12-31 games API 仍返回 title unavailable / content restricted，playing 与 visits 为 0 | universe 映射 API | [官方API] |
| Early Access 通行证 | id **2130770337**，名称 `Early Access`。**`isForSale: false`，`price: null`**。`updated` 仍为 **`2026-12-24T19:10:14.303Z`**。描述仍为 “Play Calamity during early access. Unlocks on your Roblox account.” | https://apis.roblox.com/game-passes/v1/universes/10771959469/game-passes?passView=Full&pageSize=50 | [官方API] |
| 仍在售的通行证 | Private Server **100 Robux**（id 2127410442，`isForSale: true`）。Colored Black Flash **150 Robux**（id 2123562189，`isForSale: true`；描述：黑闪改成咒力颜色，可在 Store 开关；未承诺加伤害）。**新增** Emotes **99 Robux**（id **2133665145**，`isForSale: true`，`created` **`2026-12-26T21:11:56.13Z`**；描述：解锁 emote wheel，含舞蹈、姿势、坐下及其音乐，账号每个栏位可用） | 同上 game-passes API | [官方API] |
| 另外两个 universe 的 EA 通行证 | 2026-12-23：`isForSale: false`，`price: null`。12-18 记录的 800 Robux 已不能当作现价。本次未重读这两张通行证 | 对应 universe 的 game-passes API | [官方API] |
| 徽章 | 主 universe 公开徽章接口返回 **0 个徽章**（2026-12-31 复读） | https://badges.roblox.com/v1/universes/10771959469/badges | [官方API] |
| 虚拟活动 | 2026-12-28 为空列表。2026-12-31 复读出现公开活动 **UPDATE 1**：`description` / `displayDescription` 均为 `New Content`，`subtitle` / `displaySubtitle` 均为 `???`，`startUtc` **2027-01-02T22:30:21.665+00:00**，`endUtc` **2027-01-06T22:33:21.665+00:00**，`createdUtc` **2026-12-30T00:00:24.613+00:00**。活动正文没有首领、掉落或兑换码细节，**不得**把 UPDATE 1 写成已公布的 patch notes | https://apis.roblox.com/virtual-events/v1/universes/10771959469/virtual-events | [官方API] |
| Early Access 日期 | 2026-12-16 开始付费 Early Access。2026-12-25 进入 Closed Access | 12-18 通行证文字「available December 16th」；12-25 官方简介 | [官方API 文字 + 二手] |
| 当前准入 | **免费完整发售已上线。** 官页标题 `CALAMITY [RELEASE]`，`price: null`，体验 `Public` / `isActive: true`。Early Access 通行证仍不可购买 | 官方 games API；develop API；game-passes API | [官方API] |
| 正式公测时刻 | 官方 API 确认 2026-12-28 01:02 UTC 前后游戏已公开、免费、标题为 RELEASE。粉丝站 `robloxcalamity.wiki/release-date/`（Updated December 28, 2026）写免费发售于 **2026-12-27 20:00 EST / 2026-12-28 01:00 UTC** 开放，并称该时刻来自官方 release trailer。本仓库未独立重读该预告片，**精确到分钟的开放时刻按二手收录**，不得写成官方 API 原文 | 官方 API `updated`；https://robloxcalamity.wiki/release-date/ | [官方API] 确认已发售；精确时刻 [二手] |
| 官方 Discord | **https://discord.gg/calamitygame**，服务器名 CALAMITY，「the #1 roblox jjk game」。本仓库 2026-12-31 复读 **269,154 成员 / 113,937 在线** | https://discord.com/api/v10/invites/calamitygame?with_counts=true ；官方 Trello `Discord & Game Link` 卡片 | [官方API] + [官方Trello] |
| 官方 Support Discord | Trello 卡片列出 **https://discord.gg/k3qHKnpX8Q**，说明为 support / questions / reports / assistance。2026-12-23 Discord invite API 返回 **Invite is expired**（code 50270）。2026-12-24 再读返回 **404**。2026-12-25 再读返回 **Invite is expired**（code 50270）。2026-12-28 再读仍返回 **Invite is expired**（code 50270），HTTP 404。2026-12-31 再读仍返回 **Invite is expired**（code 50270），HTTP 404。正文可记录该 URL 来自官方 Trello，但不得写成当前仍可加入 | Trello 卡片；https://discord.com/api/v10/invites/k3qHKnpX8Q?with_counts=true | [官方Trello]；邀请状态 [官方API] **[冲突/失效]** |
| 官方 Trello | **https://trello.com/b/K8NvypWm/calamity-official**。看板名 `Calamity Official`，描述 `Official Trello for the calamity Roblox game`，`dateLastActivity` **2026-12-31T00:30:33.028Z**（Finger Bearer 卡片更新时刻）。本仓库 2026-12-31 读取 JSON 为 **285** 张未关闭卡片、9 张已关闭。新增列表含 `MATERIALS (CRAFTING)` 与 `POINTS OF INTEREST`。`Discord & Game Link` 卡片链到主 Discord、Support Discord、群组 `https://www.roblox.com/communities/819859458/Sushi-Deluxe-Studios#!/about`、游戏页。看板仍无 Codes 列表。`GAME INFORMATION` 卡片仍链到 EA place `86116326628319`，与当前主 place `113191753203169` 不是同一条，正文不得把该 EA 链接写成现役入口 | https://api.trello.com/1/boards/K8NvypWm?fields=name,dateLastActivity&lists=open&list_fields=name&cards=open&card_fields=name,desc,idList,dateLastActivity ；https://trello.com/b/K8NvypWm.json | [官方Trello] |
| Fandom | roblox-calamity.fandom.com 已关闭（粉丝站 12-15 记录） | https://robloxcalamity.org/wiki/ | [二手] |
| Reddit / TikTok | r/Calamity_Roblox；TikTok @calamityrblx | 12-18 粉丝站记录，本次未重测 | [二手] |

游戏当前为 **CALAMITY [RELEASE]**，免费完整发售。Paid Early Access 与 Closed Access 均已结束，Early Access 通行证仍不可购买。不得把 12-28 或 12-30 的 API 时间戳写成一份新的 patch notes：Trello Changelogs 卡片仍停在 12-22。12-30/12-31 官方 Trello 已补上首领、Raid、制作护符、首领材料与四套新服装，正文只收录卡片原文。官方虚拟活动 UPDATE 1 只写了 `New Content` / `???`，不得扩写成未公布机制。粉丝站列出的篮球场、Early Access 补偿道具等，本次仍未在官方 Trello 或官方简介核到，正文不得当作已验证机制。

## 2. 兑换码（Codes）

| 核查来源 | 日期 | 结论 |
|---|---|---|
| Destructoid https://www.destructoid.com/calamity-codes/ | 任务说明：Updated December 30, 2026。本仓库 2026-12-31 页面抓取读到 Updated December 30, 2026 | 「There are no active codes.」「There are no expired codes.」「We haven't found a CALAMITY code system just yet.」 |
| Beebom https://beebom.com/calamity-codes/ | 任务说明：Updated December 29, 2026。本仓库 2026-12-31 复读 | 「the game doesn't have a code redemption system at the moment」；无码。该页评论区仍问 “are you enjoying the early access”，准入状态以官方 API 为准，不采用该页旧状态 |
| Pro Game Guides https://progameguides.com/roblox/calamity-codes/ | 任务说明：Updated December 30, 2026。本仓库 2026-12-31 页面抓取读到 Updated December 30, 2026 | 「There are currently no active or expired codes.」标题现为 `[RELEASE]` |
| calamitycodes.com https://calamitycodes.com/ | Last checked December 30, 2026, 14:20 UTC；本仓库 2026-12-31 复读 | 「0 working codes」。该站已写 full release is open。兑换步骤若仍含未确认按钮猜测，**不得抄进本 wiki** |
| robloxcalamity.wiki https://robloxcalamity.wiki/codes/ | Updated December 31, 2026；本仓库 2026-12-31 复读 | 「No codes yet — checked December 31, 2026」。该页另写开发者曾承诺发售码与补偿码；本仓库未在官方简介或官方 Trello 核到该承诺原文，**不得**写成官方事实 |
| robloxcalamity.org https://robloxcalamity.org/codes/ | 页面仍写 checked December 15, 2026；本仓库 2026-12-28 复读，本次未重抓 | 「0 Calamity codes listed」。该站数字整体停在 12-15，只作「仍无码」旁证，不作现价、现人数或当前准入来源 |
| 官方 Trello https://trello.com/b/K8NvypWm/calamity-official | 2026-12-31 读取看板 JSON，285 张未关闭卡片；`dateLastActivity` 为 2026-12-31T00:30:33.028Z | 卡片名与描述中 **0** 处提及 codes / redeem / promo |
| Roblox 官页简介 | 2026-12-31 | 「CALAMITY is a Open World Voxel Jujutsu Kaisen Game.」等三行，无码 |
| MrGuider / BloxArchive / calamitygame.wiki | 仍为 2026-12-18 记录，本次未重抓页面 | 当时均为无有效码 |

**结论：可核验的 Active Codes = 0 个；Expired Codes = 0 个；游戏内兑换入口 = 未确认。** 2026-12-31 复核未发现新码。完整发售上线、12-30 游戏更新、Trello 首领/Raid 更新本身都不是兑换码。

- 易混码：TheReturn、Summer2026、Sorry4TheWait 属于 **Auras of Calamity**，在本游戏无效。
- 兑换步骤：目前只能写「尚未确认兑换入口」，**不得**照抄通用 Settings 步骤，也不得抄 calamitycodes.com 的未确认按钮猜测。
- codes 页策略：`codes:` 数组留空；最后核查日期 **2026-12-31**；官方等待渠道写主 Discord + 已核验官方 Trello。Support Discord 只作为 Trello 列出的 URL，并注明 12-23 邀请过期、12-24 邀请接口 404、12-25 再次返回邀请过期、12-28 仍返回邀请过期、12-31 仍返回邀请过期。

## 3. 2026-12-22 官方 Trello Changelogs（原文）

来源：官方 Trello 卡片 `Changelogs`，`dateLastActivity` `2026-12-22T13:45:53.606Z`。2026-12-24 复读，卡片未再改。以下为卡片原文，不补数值。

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

说明：更新日志写的是 `Technique Extinguishment`；技巧列表卡片名是 `Cursed Technique Extinguishment`。World Cutting Slash 只出现在这条 changelog，技巧列表未把它写成独立术式，正文不得擅自归到 Shrine 或其他术式。2026-12-28 与 2026-12-30 的官方接口时间戳已跳动，但 Changelogs 卡片仍停在 12-22，**不得**把 12-24、12-25、12-28 或 12-30 的 API 时间戳写成一份新的 patch notes。

## 4. 官方 Trello 其他可核验摘要

可信度：以下名单来自官方看板公开 JSON，属于 **[官方Trello]**。列表标题带 `(WIP)` 的，按看板自己的未完成标记处理。卡片描述若只有图片、没有文字配方，正文只写名称，不编材料数量。

### 4.1 BOSSES | RAIDS | MAMMOTH (WIP)

2026-12-30/31 重读。列表仍带 `(WIP)`。12-28 表里的掉率已被 12-30 卡片改写，**不得**继续写 Hanami's Bud 10%、Jogo's Fur Colar 10%、Choso's Vest 10%、或 “set 每槽 1 件保底” 的旧句。Toji 卡片名现为 **Toji Fushiguro**，不再是 Toji Zen'in。

| 分组 | 名称 | 卡片文字（有则照录） | 卡片时间 |
|---|---|---|---|
| Raid Boss | Finger Bearer | Drops: Sukuna’s Finger - 1-3% ( First defeat gives one guaranteed )。Fight him on the 10th wave of Finger Bearer Raid | 2026-12-31T00:30:33Z |
| Raid Boss | Ogi Zen'in | Courage Ember: 100% for 1, 35% for a second。Can be fought at the final wave of “Ton Room” | 2026-12-30T22:03:30Z |
| Veil Boss | Ryomen Sukuna | Find him near Fuyumine Cave。Uses Shrine。Sukuna’s Set: 40% each piece, guaranteed。Sukuna’s Scarf: 20%。Once all pieces have been obtained, drops Y$3500 | 2026-12-31T00:14:14Z |
| Veil Boss | Hanami | Hanami’s Set: 40% each piece, guaranteed。Hanami’s Bud: 20%。Once all pieces have been obtained, drops Y$3500。Location can be tracked in journal | 2026-12-30T22:55:06Z |
| Veil Boss | Jogo | Jogo’s Set: 40% each piece, guaranteed。Jogo’s Fur Colar（看板拼写）: 20%。Once all pieces have been obtained, drops Y$3500。Volcano Heart: 100% for 1, 35% for a second。Journal 可追踪 | 2026-12-30T22:58:02Z |
| Veil Boss | Choso | Choso’s Set: 40% each piece, guaranteed。Choso’s Vest: 20%。Once all pieces have been obtained, drops Y$3500。Journal 可追踪 | 2026-12-30T22:55:39Z |
| Challenge Boss | Megumi Fushiguro | Find him in the Detention Centre。Uses Ten Shadows。Once defeated, he summons the **Eight-Handled Sword Divergent Sila Divine General Mahoraga**。Once Mahoraga is defeated, Megumi’s body is brought back up from the shadows. and drops his Seal。Megumi’s Set: 50% each piece, guaranteed。Once both pieces have been obtained, drops Y$3500。Scrap of Shadow: 100% for 1, 35% for a second | 2026-12-31T00:14:24Z |
| Challenge Boss | Satoru Gojo | Talk to him at Jujutsu High (Curse Level 50)。Uses Limitless。Gojo’s Set: 40% each piece, guaranteed。Gojo’s Blindfold: 20%。Once all pieces have been obtained, drops Y$3500。Sliver of Infinity: 100% for 1, 35% for a second | 2026-12-31T00:14:27Z |
| Challenge Boss | Hiromi Higuruma | Talk to him in Kuchiba to fight him。Uses Deadly Sentencing。Higuruma’s Set: 50% each piece, guaranteed。Once both pieces have been obtained, drops Y$3500。Attorney Badge: 100% for 1, 35% for a second | 2026-12-31T00:14:31Z |
| Challenge Boss | Mei Mei | Mei Mei’s Set: 50% each piece, guaranteed。Bound Crow Feather: 100% for 1, 35% for a second。Once all pieces have been obtained, drops Y$3500。Journal 可追踪 | 2026-12-30T22:59:42Z |
| Challenge Boss | Maki Zen'in | Maki’s Set: 50% each piece, guaranteed。Soul Split Katana: 1% Chance。Journal 可追踪 | 2026-12-30T22:59:36Z |
| Challenge Boss | Naoya Zen'in | Naoya’s Set: 50% each piece, guaranteed。Frozen Frame: 100% for 1, 35% for a second。Tanto: 10% drop。Once all pieces have been obtained, drops Y$3500。Journal 可追踪 | 2026-12-30T22:59:55Z |
| Challenge Boss | Toji Fushiguro | Once all pieces have been obtained, drops Y$3500。Location can be tracked in journal。卡片未写具体掉落件数或地点名 | 2026-12-30T23:00:56Z |
| Challenge Boss | Yuta Okkotsu | Once all pieces have been obtained, drops Y$3500。Location can be tracked in journal。卡片未写具体套装掉率 | 2026-12-30T22:57:13Z |

12-18 粉丝名单里的 Mammoth Curse、Reaper Mantis、Spider Mother、Frost Sovereign、Giant Centipede、Ditch Crawler **未出现在这张 WIP 首领列表**。正文若继续保留那些名字，必须标明它们来自早期粉丝整理，不是这张官方列表。

Hanami 卡片仍未写 Cursed Warehouse。2026-12-30 新增的 `Cursed Warehouse Raid` 兴趣点卡片写的是永不结束的咒灵波次、保护金库咒物，**没有**写 10 波后出 Hanami。12-18「Cursed Warehouse 10 波然后 Hanami」只能保留为早期粉丝说法，并标明与现行官方 Raid 卡片冲突。Ogi 卡片仍写最终波 “Ton Room”；同日 `Ton Room Raid` 卡片写 15 波、第 15 波出 Ogi Zen'in，这两句现在可以互相印证，但仍不要改写成未写出的地图坐标。

Sukuna’s Finger 的 1-3% 是 Finger Bearer 卡片掉落，不是 Sukuna's Vessel 那条「每个 boss 1-3%」。两条都按原文保留，不得合并成一张掉落表。

### 4.2 CRAFTING（2026-12-31 重读）

- Charms（旧 8 张 + 新 5 张）：Nail Charm、Infinity Charm、Lens Charm、Hound Charm、Verdict Charm（均为 `2026-12-31T00:27–00:28Z`，描述为空）、Shell Charm、Whetstone Charm、Frame Charm、Ring Charm、Brother's Charm、Volcano Charm、Seed Charm、Ember Charm。
- Weapons：Soul Split Katana、Inverted Spear of Heaven、Kamutoke、Playful Cloud、Mei Mei's Axe、Chain of a Thousand Miles、Katana、Rapier、Glock、Tanto、Glaive Staff、Bow。
- 旧制作卡片描述目前是 `image.webp`；新 5 张护符描述为空。**没有文字材料表**。不得从截图或空卡片臆造配方。
- 12-18 展示名单里的 Dagger、Dual Pistols、Sukuna's Dagger 未出现在这张 CRAFTING 武器名单。两份名单来源不同，不要合并成“官方完整武器库”。
- WEAPONS 列表卡片另写获取途径（照录，不补掉率）：Kamutoke「Or as a drop from Sukuna Boss」；Soul Split Katana「Or as a drop from Maki boss」；Inverted Spear of Heaven、Chain of a Thousand Miles、Playful Cloud「Or as a drop from Toji boss」。这些句子没有写出百分比。

### 4.3 SPECIALS（`Sukuna's Vessel (0.25%)` 于 2026-12-23T21:57:02Z 更新）

| 稀有度 | 卡片概率 | 特质 |
|---|---|---|
| Mythic | 0.5% | Six Eyes 0.25%；Sukuna's Vessel 0.25% |
| Legendary | 4.5% | Chosen by The Sparks、Overwhelming Reserves、Soul Perception、Prodigy，各 1.25% |
| Rare | 20% | Locked In、Electric CE、Rough CE，各 6.67% |
| Uncommon | 25% | Curtain Call、Vendetta、Emotional，各 8.33% |
| Common | 30% | Onguard、Calm、None，各 10% |

Sukuna's Vessel 卡片 2026-12-23 新增置顶机制原文（照录）：

> **You start with no shrine moves and get them with the more fingers you eat.** (1-3% chance drop for every boss if you possess the special)

其余卡片原文要点（照录，不改写数值）：At 20% health, wake Sukuna once every 15 minutes；cursed energy, RCT efficiency and half your health come back（卡片拼写为 bock）；a third bar holds his Shrine，Shrine stronger with every finger you eat and heal 75% hp at 20 fingers。Shrine users get no third bar, and their Shrine deals 1.5% more damage for each finger, up to 30% at 20。Locks you out of the NO CURSED ENERGY path。

正文可写：持有该 Special 时，每个 boss 有 1-3% 几率掉手指；开局没有 shrine moves，吃的手指越多才逐步获得。不得把 1-3% 外推成具体掉落表，也不得编造手指上限以外的数字。卡片已写 20 fingers。

Six Eyes 卡片：Everything costs 40%（Perma Death 60%）less cursed energy；Sense 远 100%（Perma Death 150%）。Locks you into the GOJO clan and out of the NO CURSED ENERGY path。

12-18 粉丝来源写过 Unmatched Prodigy；官方 Specials 列表写的是 **Prodigy (1.25%)**。概率以 Trello 为准，旧粉丝百分比继续视为冲突/过时。

### 4.4 PATH 卡片（非 12-22 changelog，但是官方机制原文）

- No Cursed Energy：换成更强的身体；sure-hits and veils can't read you；curses barely feel you；cursed tools hit far harder。NO TECHNIQUE, NO CHARGE, NO CURSED ARTS, NO SENSE, NO BLACK FLASH。
- Barely Any Cursed Energy：+20 STRENGTH +20 AGILITY +10 DEFENSE；CURSED TOOLS HIT 15% HARDER；CARRY 5 TOOLS；可后期任务觉醒成完整 Heavenly Restriction。NO TECHNIQUE。

这些是看板原文。12-22 changelog 只说 heavenly restriction parry window nerfed a bit，没有给出新的帧数或百分比。

### 4.5 Character Creation 卡片（官方点数上限）

Trello `Character Creation` 卡片（`dateLastActivity` `2026-12-21T22:12:56.231Z`）原文要点：

- Special、CE Color、Race 随机。
- 你有 **20 (Up to 30 with flaws)** 点，用于 Clans、Path、Technique、Perks。
- 除 appearance 外，选择后锁定，直到 wipe。

这与 12-18 粉丝整理的「20 点、九步创建」相容，并补上官方写明的 flaws 上限：最多到 30 点。

### 4.6 PERKS（17 张，16 张于 2026-12-23T18:29–18:35Z 更新/加入，`WAITS FOR IT` 为 2026-12-21）

效果与点数均照录官方卡片。斜体风味句不进机制表。`WAITS FOR IT` 的 Additional Notes 写的是 **N/A.**，不得补一个猜测点数。

| 名称 | 点数 | 效果（官方原文要点） | 卡片时间 |
|---|---|---|---|
| SOMEONE'S WATCHING | Cost 1 Points | When something starts a fight with you, you can see it through walls for 4 seconds. | 2026-12-23T18:29:33Z |
| EATS ANYTHING | Cost 1 Points | You get hungry twice as slowly. Every meal restores 15% of your health. | 2026-12-23T18:29:44Z |
| LEARNS THE HARD WAY | Cost 2 Points | Defeating an opponent above your own grade grants 60% more EXP. | 2026-12-23T18:31:32Z |
| SURPRISINGLY FAST WALKER | Cost 2 Points | Increases walking speed by 40%. | 2026-12-23T18:31:47Z |
| FEELING LUCKY | Cost 2 Points | There is a chance for a fight to start favorably, increasing your damage by 20% and restoring half of your cursed energy. There is also a chance for a fight to start unfavorably, reducing your damage by 10%. | 2026-12-23T18:32:03Z |
| 50 METERS IN 3 SECONDS | Cost 2 Points | The first moments of sprinting are 25% faster and consume no stamina. Stop sprinting for a short period to recharge this effect. | 2026-12-23T18:32:17Z |
| WORKS FOR MONEY | Cost 2 Points | Defeating curses and curse users rewards you with money. The reward depends on the opponent's grade. Rewards range from ¥60 to ¥700. | 2026-12-23T18:32:32Z |
| MY BEST FRIEND | Cost 2 Points | While near a party member, both of you deal 8% more damage. | 2026-12-23T18:32:47Z |
| HAVING FUN NOW | Cost 3 Points | Adrenaline activates at 40% health instead of 25%. While Adrenaline is active, you deal 15% more damage. | 2026-12-23T18:33:15Z |
| NEVER QUITE EMPTY | Cost 3 Points | When your cursed energy drops below 10% during combat, instantly restores 25%. Cooldown: 60 seconds. | 2026-12-23T18:34:00Z |
| WAITS FOR IT | N/A | Hold your guard for a moment without getting hit. The next attack against your guard consumes no posture. | 2026-12-21T15:02:09Z |
| SEVEN TO THREE | Cost 3 Points | Every seventh hit landed with your fists or weapon deals 60% more damage. | 2026-12-23T18:34:16Z |
| GORILLA BUILD | Cost 4 Points | Increases maximum health by 15%. Reduces knockback distance by 50%. Reduces sprint speed by 5%. | 2026-12-23T18:34:32Z |
| TOO STUBBORN TO FLINCH | Cost 4 Points | After getting hit three times in a row, your next hit cannot stun or knock you back. Cooldown: 8 seconds. | 2026-12-23T18:34:48Z |
| SAVES THE BIG ONE | Cost 4 Points | Avoid using your technique during combat for a short period. Your next technique becomes free and deals 30% more damage. | 2026-12-23T18:35:04Z |
| WON'T STAY DOWN | Cost 5 Points | Once per life, a lethal hit will not defeat you. Become invulnerable briefly and recover up to 25% health. | 2026-12-23T18:35:22Z |
| LATE PUNCH | Cost 5 Points | Every fourth hit is followed by a delayed strike. The delayed strike lands half a second later and deals 50% of the original hit's damage. | 2026-12-23T18:35:34Z |

### 4.7 FLAWS（16 张，全部于 2026-12-23T18:35–18:39Z 更新）

| 名称 | 点数 | 效果（官方原文要点） | 卡片时间 |
|---|---|---|---|
| BORED BY WEAKLINGS | Gives 1 Point | Defeating opponents below your own grade grants only one-third of the EXP. All other EXP gains are reduced by 10%. | 2026-12-23T18:35:56Z |
| USELESS WHEN HUNGRY | Gives 1 Point | You get hungry 50% faster. Below half hunger, you deal 15% less damage. | 2026-12-23T18:36:05Z |
| LOST YOUR GLASSES | Gives 1 Point | Without glasses equipped, your Sense (J) has only one-third of its normal range. | 2026-12-23T18:36:19Z |
| INFAMOUS | Gives 1 Point | You lose standing with clans twice as fast. You earn standing with clans only half as fast. | 2026-12-23T18:36:34Z |
| OUT OF BREATH | Gives 2 Point | Reduces stamina by 15%. When your stamina runs out, you cannot sprint or dash for 4 seconds. | 2026-12-23T18:37:06Z |
| OLD WOUNDS REOPEN | Gives 2 Point | Any hit that removes at least 8% of your health causes bleeding. Bleeding deals 30% more damage to you. | 2026-12-23T18:37:16Z |
| CURSES LOVE YOU | Gives 2 Point | Curses and curse users detect you from twice the usual distance. They prioritize attacking you over other targets. | 2026-12-23T18:37:30Z |
| OWES MEI MEI | Gives 2 Point | 25% of all yen you earn goes directly to Mei Mei. | 2026-12-23T18:37:42Z |
| ALWAYS LATE | Gives 3 Point | Reduces sprint speed by 15%. Your dash cooldown takes 35% longer to recover. | 2026-12-23T18:37:59Z |
| LEAKS CURSED ENERGY | Gives 3 Point | When your cursed energy is above 50%, you lose 1.5% of it every second. Curses and curse users can detect you from 50% farther away. | 2026-12-23T18:38:11Z |
| SLOPPY GUARD | Gives 3 Point | The first hit against your guard after raising it deals 2.5 times the usual posture damage. | 2026-12-23T18:38:27Z |
| BURNS IN THE SUN | Gives 4 Point | While outside during daylight, you take 25% more damage from hits. Being inside a Veil prevents this effect. | 2026-12-23T18:38:48Z |
| GLASS JAW | Gives 4 Point | You take 10% more damage from all hits. Heavy hits leave you slowed and unable to sprint for 2.5 seconds. | 2026-12-23T18:39:00Z |
| SPARKLESS | Gives 4 Point | You can never land a Black Flash. | 2026-12-23T18:39:11Z |
| BURNS OUT | Gives 4 Point | Using your technique 3 times within 8 seconds causes it to burn out. Your technique becomes unavailable for 5 seconds. | 2026-12-23T18:39:21Z |
| CAN'T FINISH IT | Gives 4 Point | When a person falls below 40% health, your hits against them deal 35% less damage. This effect does not apply to curses. | 2026-12-23T18:39:28Z |

### 4.8 POINTS OF INTEREST（2026-12-30 新增列表）

列表含分组卡 `RAIDS`、`TOWNS`、`ESTATES`，后两张只有标题，**没有城镇或宅邸名单**。Raid 卡片原文：

| 卡片 | 原文要点 | 卡片时间 |
|---|---|---|
| Finger Bearer Raid | 9 Waves of Curses in varying Grades ( Grade 2 - Special Grade)。10th Wave spawns the Finger Bearer | 2026-12-30T04:31:15Z |
| Star Religious Group Raid | Fight the Star Religious Members for 10 waves。Every 5th Wave brings the Bag Head Sorcerer, and his clones | 2026-12-30T04:08:58Z |
| Ton Room Raid | Fend off against the Zen’in Clan for 15 waves。Every 5th Wave brings a captain of the Kukuru Unit, stronger each time。15th wave spawns Ogi Zen'in | 2026-12-30T04:10:09Z |
| Disciplinary Pit Raid | Constant, Never-ending waves of Curses, varying in Grade。every 5th wave brings a stronger foe, and ends when you, and/or your party dies | 2026-12-30T04:42:10Z |
| Cursed Warehouse Raid | Constant, Never-ending waves of Curses, Varying in Grade。Protect the Cursed Objects and Tools in the vault, and the mission ends when you, and/or your party dies, or if all the Cursed Objects and Tools are successfully stolen。Every 5th wave brings a stronger foe | 2026-12-30T04:42:39Z |

### 4.9 MATERIALS (CRAFTING)（2026-12-30/31）

分组卡 `BOSS MATERIALS`。材料卡描述目前为空，正文只写名称，不编用途或配方数量：

- 新 11 张：Cracked Lens、Sliver of Infinity、Black Nail、Scrap of Shadow、Bound Crow Feather、Disaster Seed、Death Painting's Blood、Volcano Heart、Rika's Ribbon、Toji's Whetstone、Frozen Frame
- 另有 Courage Ember（`2026-12-31T00:23:52Z` 更新，描述仍空）

已在首领卡片写明掉落的材料：Volcano Heart（Jogo）、Scrap of Shadow（Megumi）、Sliver of Infinity（Gojo）、Bound Crow Feather（Mei Mei）、Frozen Frame（Naoya）、Courage Ember（Ogi）。其余材料卡**没有**对应首领掉落句，不得自行配对。

### 4.10 CLOTHING 新首领套装（2026-12-31T00:13Z）

四张新卡都有分件数值，照录：

| 套装 | 分件与数值 | 获取句 |
|---|---|---|
| Gojo's Set | Gojo’s Jacket: +19 Intelligence, +26 Barrier, +2 Warmth。Gojo’s Slacks: +19 Agility, +13 Barrier, +1 Warmth | Obtained by defeating Satoru Gojo |
| Sukuna's Set | Sukuna’s Kimono: +19 Strength, +26 Output, +1 Warmth。Sukuna’s Kimono Skirt: +16 Strength, +16 Output, +1 Warmth | 卡片未再写获取句；Sukuna 首领卡写掉落该套装 |
| Megumi's Set | Megumi’s Uniform: +22 Defense, +22 Output。Megumi’s Trousers: +19 Reserves, +19 Agility | 卡片未再写获取句；Megumi 首领卡写掉落该套装 |
| Higuruma's Set | Higuruma’s Jacket: +22 Intelligence, +22 Output。Higuruma’s Trousers: +19 Agility, +19 Barrier | 卡片未再写获取句；Higuruma 首领卡写掉落该套装 |

旧套装卡（Maki / Mei Mei / Jogo / Choso / Yuta / Hanami / Naoya / Toji）仍是图片，没有文字数值。ACCESSORIES 列表 12-31 未新增 Gojo’s Blindfold、Sukuna’s Scarf、Attorney Badge 卡片；这三件只出现在对应首领掉落句，没有单独饰品数值。

## 5. 核心机制与数据（12-18 粉丝整理，除非上节已用 Trello 覆盖）

来源：https://robloxcalamity.org/cursed-techniques/ 、/clans/ 、/bosses/ 、/builds/ 、/weapons/ 、/binding-vows/ 、/skill-tree/ 、/how-to-play/ 、/quests/ 、/updates/ ；交叉核对 https://calamitygame.wiki/techniques/ 、/clans/ 。官方 Trello 的 TECHNIQUES 列表标题仍带 WIP，且多数卡片没有点数，**不能用它替换 12-18 的点数表**。

### 5.1 角色创建（20 点 build points；九步：Life, Special, Appearance, Clan, Path, Technique, Perks, Flaws, Confirm）
- 生命规则：Infinite lives（死亡保留）/ Permadeath（3 条命、双倍经验，命用完角色删除）。
- Special：一次免费特质抽取。概率现以官方 Trello SPECIALS 为准（见 §4.3）。
- 官方 Character Creation 卡片写明 20 点，flaws 最多可到 30 点（见 §4.5）。Perks / Flaws 全表见 §4.6–§4.7。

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
- Sukuna's Vessel 与 Shrine 术式不是同一件事。Vessel 是 Special；持有 Vessel 时开局没有 shrine moves，要靠吃手指解锁（见 §4.3）。Shrine 术式用户没有第三条 bar，手指改为给 Shrine 加伤害。

### 5.3 家族 Clans（10 项）与路径 Paths
- No Lineage 免费（+10% EXP）；Fujiwara / Sugawara / Okkotsu / Itadori / Kugisaki / Fushiguro 各 2 点；Kamo 5 点；Gojo、Zen'in 各 6 点。
- 路径点数仍是 12-18 粉丝表：Sorcerer 免费、No Cursed Energy 11 点（Zenin 8）、Barely Any Cursed Energy 4 点（Zenin 2）、Overwhelming Cursed Energy 6 点。官方 Trello PATH 卡片补充了机制原文，但没有写出这些点数。
- 阵营：Jujutsu Sorcerer / Curse User。官方 Trello 另有 Freelance 卡片。

### 5.4 成长
- 每 curse level：+2 curse points、+17 stat points，每 10 级额外 +6 curse points。
- 升级：攒 grade XP → 找不低于目标等级的术师切磋拿 vouch → 手机（N）Jujutsu Tech 打卡考核。grade XP：4→3 600、3→2 1,800、2→1 4,200、1→Special 16,000（单一来源）。属性上限：Grade 4 为 50、Grade 3 为 100、Grade 2 为 150（Zentii）。
- 神社 Shrine：Statistics / Skill Tree / Vows / 快速传送。Sukuna's Vessel 卡片里的 “third bar holds his Shrine” 是该 Special 的第三条槽，不是城里那座升级神社。
- 束缚 Binding Vows：付出换 links。12-22 changelog：fixed old vows；Technique Extinguishment 的 cursed energy lock 现在会取消 vows。

### 5.5 武器
12-18 展示名：Katana、Dagger、Dual Pistols、Bow、Tanto、Glock、Soul Split Katana、Inverted Spear of Heaven、Playful Cloud、Sukuna's Dagger；Kamutoke 卡片数值仍是当时的屏幕读数（伤害 8.4、速度 1.8/秒、距离 8.5 studs、破防 74、重击 22），本次未重读游戏内卡片。多数角色最多带 2 把武器（粉丝来源）。官方 CRAFTING 武器名单见 §4.2。12-22：quick use menu 重做；战斗中食物不能治疗；武器升级在存到其他栏位时被重置的问题已修。

### 5.6 PC 默认按键（二手，12-18）
Shift 冲刺、Alt 滑铲、J 感知、F 格挡/弹反、Q 闪避、R 破防/处决、C 聚咒力、E 互动、N 手机、M 地图、H 技能树帮助、Backspace 离开神社。12-22 只补充了 Mobile / Controller 的界面与队伍修复，没有给出新的键位表。LOST YOUR GLASSES 卡片把 Sense 键写成 **J**，与这张二手表一致。

### 5.7 YouTube 热度（yt-dlp，12-18 读取，本次未重测）

见 12-18 表。需求信号仍在，但播放量不是 12-24 的值。

## 6. Google Suggest 长尾子词（2026-12-18，本次未重测）

- `calamity roblox` → discord, trello, **codes**, release date, game, **wiki**, jjk, discord jjk, **tier list**
- `roblox calamity` → **codes**, discord, trello, **wiki**, **ten shadows**, **builds**, **guide**, **weapons**, **cursed techniques**
- 官方 Trello 现已核验，`calamity roblox trello` 可以作为已证实入口，而不是“未找到看板”。
