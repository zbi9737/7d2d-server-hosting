# 7 Days to Die Dedicated Server Hosting: Plans, Real Costs, Mods, Crossplay, and How to Choose

If you want a **PC server for vanilla co-op or a serious overhaul pack**, 7D2D.net is a strong place to start: its entry plan is **$5.99/month for 8 slots**, its control panel is built specifically around *7 Days to Die*, and it offers one-click installations for major mod packs. If you want **console crossplay without checking configuration compatibility first**, or a plan with a clearly published amount of RAM, another host may fit better.

I earn a commission if you buy through my links. That does not change the prices you pay, and it gives me a good reason to point out the restrictions before you spend money rather than after your first renewal.

**Ready to order?** [👉 Open 7D2D.net and choose your server plan](https://7d2d.net?fpr=li-878011). The recommendations below explain which size to pick and where the important catches are.

## 7D2D.net plans and current prices

These are the four plans currently displayed on the official 7D2D.net product page. Prices are in US dollars per month. The listed player counts are recommendations on the product page; the pre-sales FAQ says you control maximum slots in the panel and can raise them if performance allows.

| Plan and monthly price | Players and world size | Key differences | Purchase link |
| --- | --- | --- | --- |
| **S — $5.99/month** | 8 slots; maximum world size **6K** | Support Tier 4, CPU Priority 4. Best suited to a small vanilla group. | [ Order the S plan through 7D2D.net](https://7d2d.net?fpr=li-878011) |
| **M — $9.99/month** | 16 players; maximum world size **10K** | Support Tier 3, CPU Priority 3. The recommended starting point for Darkness Falls and a sensible step up for modded co-op. | [ Order the M plan through 7D2D.net](https://7d2d.net?fpr=li-878011) |
| **L — $17.99/month** | 32 players; maximum world size **12K** | Support Tier 2, CPU Priority 2. Intended for larger groups and heavier modpacks, with larger compatible world imports. | [ Order the L plan through 7D2D.net](https://7d2d.net?fpr=li-878011) |
| **XL — $29.99/month** | 64 players; maximum world size **16K** | Support Tier 1, CPU Priority 1. Aimed at big overhaul servers and communities that need the largest listed world sizes. | [ Order the XL plan through 7D2D.net](https://7d2d.net?fpr=li-878011) |

The support and CPU priority numbers are labels, **not response-time guarantees**. The terms describe support as “best effort,” with priority affected by both the plan tier and the issue. Service problems receive higher priority than game-tweaking questions from lower-tier subscribers.

### What every plan is designed to include

Across its plans, 7D2D.net emphasizes the same management experience rather than selling essential tools only on expensive tiers:

- A custom control panel with console access, scheduled tasks and save management
- Automated installation and pre-set configurations
- Map generation and tested map presets
- Automated backups; its pre-sales material specifies **daily backups on M, L and XL**
- One-click installation for **Darkness Falls, Asylum, Undead Legacy and War3zuk**
- Static IPs, RCON access and branding-free servers
- DDoS protection and an advertised 99.9% uptime target
- Bare-metal Linux hosts using Intel Xeon or AMD EPYC processors, NVMe storage and, at the host level, up to 384 GB of RAM

Available deployment regions include **Canada, US-East, US-West, the United Kingdom, France and Australia**. More specific pre-sales information identifies US-West as Portland and Australia as Sydney. Pick the location closest to most of your players, especially if several people join from different countries. Changing regions later is possible, but your world does **not** transfer automatically; you have to upload it again by FTP.

### Two details to check before paying

**First, per-plan RAM is not published.** The sales page says “uncapped RAM/disk” and describes the memory installed in its bare-metal hosts, but that is not the same as promising each customer a fixed 8 GB, 16 GB or other guaranteed allocation. That matters when comparing it with hosts that sell strictly by RAM. If you are migrating a large world or running several resource-heavy mods, ask pre-sales what memory usage their setup supports for your workload and get the answer in writing.

**Second, the documentation is not completely consistent about FTP on S.** The main product page lists FTP/RCON access among its general features, while the pre-sales FAQ says FTP and world imports are unlocked from **M**, and its plan comparison highlights daily backups and FTP on **M/L/XL**. For S, assume a simple, self-contained small world is fine, but do not buy it specifically to import an existing save or manage everything through FTP without confirming that capability first.

If importing a world or using Darkness Falls is central to your purchase, **M is the cleanest starting point**. [👉 Check the M plan and current order terms on 7D2D.net](https://7d2d.net?fpr=li-878011).

## Which plan should you actually choose?

### S: best for a small vanilla world, not the cheapest way to test a huge modpack

Choose S if your group has roughly eight players or fewer, you are playing Navezgane or a modest Random Gen world, and you are not building around a major overhaul. Its 6K maximum world size is plenty for many private co-op maps.

The reason to pay more is not simply “more players.” Darkness Falls adds progression systems, enemies and other content, and increases server workload. 7D2D.net explicitly recommends that pack from **Plan M upward**. Buying S for a heavy pack because it is cheaper can turn a small saving into a migration project.

### M: the best default for a modded group

M is the $9.99/month middle ground: 16 recommended players, a 10K maximum world size and a higher listed support and CPU priority than S. It also clears the FTP/import and daily-backup requirements described in the pre-sales FAQ.

For a group of four to ten players who thinks it *might* install Darkness Falls later, the extra **$4/month over S** is usually easier to justify than moving an established save after discovering the smaller plan is a poor fit. You do not need M merely because you use a few lightweight server-side XML modlets; it earns its price when world size, imports, player count or overhaul workload matters.

### L and XL: buy for a real community, not a hopeful player count

L makes sense when you expect around 32 regular participants or need a 12K world and heavier modpack capacity. XL is for the top of the listed scale: 64 recommended players, a 16K world and the highest listed priority labels.

Neither plan makes a modpack magically cheap to run on the client. Large overhauls also affect players’ PCs, and every participant generally needs the matching mod version. Before moving from M to L, check whether your actual bottleneck is server resources, a badly tuned world, mod compatibility or simply too many people building and exploring far apart.

## Mods, overhauls and version updates: where servers succeed or fail

7D2D.net’s biggest advantage over a generic game host is its focus on curated, **version-pinned modpacks**. The goal is to keep the server build aligned with the *7 Days to Die* build your group runs. That is more useful than offering an unlabelled “one-click install” that leaves you wondering whether it matches your clients.

Still, understand the division of responsibility:

- **Small XML modlets** that only change game data can often run on the server alone.
- **Mods that add models, sounds or code**, and full overhauls such as Darkness Falls, generally need to be installed by every player at the same version as the server.
- Overhaul servers commonly require **Easy Anti-Cheat to be turned off**, which also makes them incompatible with normal crossplay requirements.
- Mods are version-specific. A server update can break a pack even when the host itself works perfectly.
- Back up before changing the game version, mod version or world settings. A new Random Gen seed creates a new map and should not be treated as a casual edit to an existing world.

7D2D.net also lists support for packs including War3zuk, Undead Legacy and Sorcery, with staff guidance available for FTP-based installation. One-click availability and manual support are not identical: War3zuk, in particular, is described as version-sensitive, so matching client and server builds matters even when installation itself is automated.

### The game-update policy deserves your attention

The terms do **not** promise immediate compatibility with every new game release. The service must be compatible with the version available when you buy; after an update, the company says it will try to provide compatibility, with allowed time frames of **up to 8 hours for a minor release** and **up to 5 working days for a major release**, such as its example of moving from 2.6 to 3.0.

For a vanilla group that can wait a few days, that is manageable. For a community running a large overhaul, it is often sensible anyway: the overhaul itself may not support the new game build immediately. This is also why 7D2D.net’s ability to offer an older stable version can matter. Confirm which branch your group wants before ordering, and do not update a production server merely because a new stable build exists.

## Can PC and console players use the same server?

They can in supported crossplay configurations, but **mods and crossplay are fundamentally different choices**. Crossplay is limited by the game to **eight players**, and the dedicated-server requirements include:

- `ServerMaxPlayerCount` set to **8 or lower**
- `ServerAllowCrossplay` set to `true`
- `EACEnabled` set to `true`
- `IgnoreEOSSanctions` set to `false`
- Vanilla server files rather than overhaul files
- A world size of **8192 or smaller**

Some other game settings also have crossplay restrictions, and the server’s game version must be compatible with the clients joining it. PC players can generally participate under those crossplay rules, but they cannot keep Dark­ness Falls or another overhaul running on the same server and expect console players to join.

7D2D.net’s product page does not make crossplay its headline feature in the way some generalist hosts do. Its S plan’s 8-slot recommendation and 6K world size fit within the basic slot and world-size limits, but that alone is not proof that your desired crossplay setup will be supported on the exact build you need. [👉 Ask 7D2D.net pre-sales about your console crossplay setup before ordering](https://7d2d.net?fpr=li-878011), including your console platforms, required game version and whether EAC and the required settings can be enabled on the plan.

If crossplay is non-negotiable and you want a provider that advertises it directly on its 7 Days to Die sales page, compare that explicit support before paying a lower modded-server price here.

## How 7D2D.net compares with other ways to host

Prices below are published monthly figures from the respective providers, but the packages are **not like-for-like**: some sell slots, some sell RAM, and world-size or mod-pack restrictions differ.

| Option | Relevant published price | Where it is stronger | Where it is weaker or less suitable |
| --- | --- | --- | --- |
| **7D2D.net** | S at $5.99; M at $9.99; L at $17.99; XL at $29.99 | Specialist panel, version-pinned packs, one-click overhauls, broad regional coverage and clear world-size tiers | No fixed RAM figure per plan; crossplay is not its clearest selling point; S FTP/import documentation needs clarification |
| **Host Havoc** | $10/month for 8 slots | Explicitly advertises crossplay, stable and experimental branches, and one-click Darkness Falls, War of the Walkers, Ravenhearst and Asylum; 8–64 slot selection and 14 locations | Higher entry price, and its crossplay configuration still requires vanilla files, EAC on, no more than 8 slots and a world no larger than 8192 |
| **PiglinHost** | $14/month for 4GB RAM; $17.50 for 5GB; $21 for 6GB | RAM-based plans, no per-slot charges, off-site automatic backups, detailed crossplay settings documentation and one-to-one Discord support | Its published 7 Days to Die RAM tiers top out at 6GB, and its sales material advises that busier or larger worlds may need more resources |
| **TheGameHosting** | 8GB at $6.96/month; larger RAM tiers also listed | Clear RAM increments, no slot fees, full `serverconfig.xml` access and high-clock AMD hardware | Its own guidance says 7 Days to Die needs at least 8GB on its plans; locations are limited to Dallas and Amsterdam |

A lower number on a price comparison can be misleading. A $6.96 plan with 8GB of RAM and a $5.99 plan with no published RAM allocation are answering different questions. Likewise, a $14 plan that handles crossplay cleanly can be better value than a $9.99 modded plan for a group that never intends to install a mod.

Choose 7D2D.net when **overhaul support, world management and PC-focused convenience** are the priorities. Choose a crossplay-specialist configuration or a host with explicit crossplay support when console players are the priority. Choose a RAM-labelled plan when you need an easily comparable memory specification for a migration.

## Renting versus running your own dedicated server

The official dedicated server is free on Steam as **App ID 294420**. Renting is not buying access to a special version of the game; it is paying someone else to operate the machine and much of the maintenance.

For self-hosting on Windows or Linux, the broad hardware guidance is a fast quad-core processor around **3.2GHz or higher** and **8–16GB of RAM**, with more memory for large packs such as Darkness Falls. No GPU is required. The world lives in memory, and Blood Moon hordes can be CPU-bound, so a very old low-clocked processor is a poor foundation even if it has plenty of RAM.

The basic setup is:

1. Install SteamCMD and download the server anonymously:

   text
   steamcmd +login anonymous +app_update 294420 validate +quit
   

2. Edit `serverconfig.xml`, including `ServerName`, `ServerPassword`, `ServerPort`, `ServerMaxPlayerCount`, and the world settings `GameWorld` and `WorldGenSeed`.
3. Forward the game ports on your router and firewall: TCP/UDP **26900**, plus UDP **26901–26903**.
4. Put modlets or overhauls in the server’s `Mods` folder, and install any client-required mods on every player’s machine.
5. Keep the server running as a Windows service or inside screen/tmux on Linux.

After that, you handle game updates, stable-versus-experimental branch mismatches, save backups, crash restarts, security and DDoS exposure. Home hosting can also be complicated by CGNAT or DS-Lite when you cannot forward ports normally.

One often-misunderstood detail makes private servers more forgiving: **a 7 Days to Die dedicated server pauses the in-game clock when player count drops to zero**. Renting a server that stays online 24/7 does not cause Blood Moons to arrive while nobody is playing. Your group can log in on different days without losing extra in-game days between sessions.

Renting mainly buys time and operational convenience. If you already have an always-on machine, enjoy administering Linux and do not mind maintaining updates, self-hosting can be perfectly reasonable. If you want a map generated, a mod pack installed and a backup system available without touching XML, the $5.99–$9.99 entry range is inexpensive compared with the time involved. [👉 Compare 7D2D.net’s managed plans with your self-hosting setup](https://7d2d.net?fpr=li-878011).

## Moving an existing world to a rented server

Do not start by deleting your local save or letting a new Random Gen map overwrite your plans. Use a full copy and test it before inviting the group.

1. Stop the source server cleanly and make a local backup of the current world.
2. Confirm the plan includes the file access you need; for 7D2D.net, verify FTP/import access, particularly if you are considering S.
3. Connect with an SFTP client and upload the complete `Saves/GameName` folder, preserving its internal directory structure.
4. In `serverconfig.xml`, set `GameName` to the exact name of the uploaded save.
5. Make sure the hosted server and save use compatible game versions. A world created on another branch is not automatically safe to load on the current one.
6. Start the server and read the console log before players join.
7. Keep the original save untouched until you have loaded, explored and tested the hosted copy.

Regions are a separate issue. Moving from one 7D2D.net region to another requires uploading the world again rather than expecting the control panel to migrate it for you.

## Backups, refunds and renewal terms in plain English

The advertised feature set includes automated backups, with daily backups specifically stated for M, L and XL in pre-sales material. Backups are valuable, but they are not a substitute for your own occasional off-server copy. Before a major mod or game update, keep a local archive as well.

On billing:

- Payments are processed through **Stripe**, with recurring billing associated with your Supercraft account.
- Billing periods offered are **1, 3, 6 or 12 months**, depending on what you select at purchase. Check which term and renewal price appear in your order rather than assuming every term bills monthly.
- Subscriptions renew automatically until cancelled. The pre-sales FAQ describes cancellation under **Manage → Cancel Subscription**.
- New customers receive a **2-day refund window**, described elsewhere as 48 hours, for their first purchase. It does not apply to recurring payments, and a customer is entitled to only one refund.
- Refunds are not available for terms violations. Stripe or PayPal operating fees are not returned by the processors and may reduce the amount you receive.
- Refund processing is stated as usually taking **1–5 working days**, and a refunded service can be terminated immediately. The terms also state that refund requests submitted more than one day after cancellation will be rejected, so do not cancel first and postpone the refund request.

The terms also describe the service as provided “as is,” without a warranty, and allow interruptions. Read that alongside the advertised 99.9% uptime: **99.9% is a service claim, not a promise of compensation for every interruption**. Regular backups and sensible maintenance remain important.

## My recommendation by buyer type

- **Small vanilla PC group:** Start with **S at $5.99/month**. Its 8-slot recommendation and 6K maximum world size match this use case, provided you do not need unconfirmed FTP features.
- **Group interested in Darkness Falls:** Start with **M at $9.99/month**. That follows the host’s own recommendation and adds the higher world limit, 16-player recommendation and the pre-sales-confirmed FTP/import and daily-backup features.
- **Larger modded community:** Use **L** for around 32 recommended players or **XL** for a substantially larger community and 16K world requirements. Confirm memory expectations for your specific pack before paying.
- **Existing-world migration:** Favor **M or higher**, back up locally and check game-version compatibility before uploading.
- **PC and console crossplay group:** Do not order blindly on price. Crossplay restricts you to eight players and vanilla, EAC-enabled settings, and 7D2D.net does not present crossplay as prominently as its overhaul hosting.
- **Buyer who needs a guaranteed RAM number:** Compare a RAM-labelled plan elsewhere or obtain a clear written answer from 7D2D.net before ordering.

For most readers searching this term to run a modded PC world with friends, **M is the safest balance of price and flexibility**, while S is a sensible purchase when you are confident the server will stay small and vanilla. [👉 Choose your 7 Days to Die plan on 7D2D.net](https://7d2d.net?fpr=li-878011).
