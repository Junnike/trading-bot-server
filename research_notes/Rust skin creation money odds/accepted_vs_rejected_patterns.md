# Accepted vs. Rejected Rust Workshop Skins: Patterns and Best Sellers (research as of 2026-12-06)

Note on evidence quality: this pass reached ~14 tool calls. Official Facepunch guidance was retrieved, and one weekly store snapshot. Most of the other key questions (creator post-mortems, per-item acceptance counts, sales estimates, multi-week rotation tabulation) could NOT be answered from sources reachable here (scmm.app store page is JS-rendered and returned only navigation; rusthelp.com returned HTTP 402; Reddit/YouTube not surfaced by search). Gaps are stated explicitly rather than filled. WebFetch results are summaries by a small model, so quotes below are paraphrases unless in quote marks as returned.

## Which item types are accepted most often / typical weekly rotation

### Takeaway
One 2026 weekly snapshot (12 skins, $1.49-$3.49) shows a broad mix: weapons dominate (6 of 12), the rest are deployables/storage/clothing-adjacent. No multi-week tabulation was obtainable, so frequency by type is not established.

### Cited Findings
- Weekly rotation snapshot (rotation changes every Thursday; undated on page but found in a Dec 2026 search that listed a Dec 3 refresh): 12 skins - Anti-Personnel Auto Turret ($1.49), Red Hot Furnace ($1.49), Abyss SAP ($1.99, "Abyss" collection), Brutal AR ($1.99), Nuke Vibe SKS ($1.99, "Nuke Vibe" collection), Predictor Hunting Bow ($1.99), Turtle Small Backpack ($1.99), Deep Freeze Armored Door ($2.49), King of Death Bed ($2.49), Opal Fragments Revolver ($2.49), Redemption Crossbow ($2.49, "Redemption" collection), Neon Embrasure Pack ($3.49, multi-item pack). Type counts: weapons 6 (SAP, AR, SKS, bow, revolver, crossbow), deployables 4 (turret, furnace, door, bed), backpack 1, pack 1. Each skin credited to 1-2 creators; 11 of 12 still in 7-day trade hold. — [RustPotato store](https://rustpotato.com/skins/store/)
- Another tracker for Dec 3, 2026 reports 12 skins priced $1.49-$3.49, led by "Opal Fragments Revolver"; a different tracker says 14 skins at $0.99-$2.99, so counts/prices disagree between trackers. — [search result summary: rusthelp.com/store](https://rusthelp.com/store), [rustpotato](https://rustpotato.com/skins/store/)
- A late-Nov 2026 catalogue listed "Lost Sector SMD" (sheet metal door) at $2.49. — [itemshop.gg/rust](https://itemshop.gg/rust) (search snippet only; not verified by fetch)
- Rotation described as weekly Thursdays (~3pm Pacific per one tracker; another says no official time is published) — treat time as unconfirmed. Store purchases carry a 7-day Steam trade/market hold. — [whenisforcewiperust.com](https://whenisforcewiperust.com/rust-item-store) (snippet)
- A 2023 s&box developer post claimed Rust has "a cycle of 5+ skins going in every week" (dated, unverified). — [sbox.game/f/gendev/927](https://sbox.game/f/gendev/927)
- Naming pattern: several skins are released as named collections across item types (Abyss, Nuke Vibe, Redemption), i.e. matching sets exist in the store. — [RustPotato](https://rustpotato.com/skins/store/)

### Inferences
- With ~12/week, weapons plus doors/deployables make up most slots in this one sample; clothing was absent that week, suggesting clothing slots are scarcer or rotate irregularly (n=1 week; weak).
- Collaborative credits (2 creators on most items) suggest teams (modeller/texturer or two artists) are common among accepted items (inference from credit lists only).

### Gaps
- No multi-week 2025-2026 tabulation; scmm.app store history could not be read (JS-rendered). Suggest the report-writer/next researcher use scmm.app API (rust.scmm.app/docs) directly.
- No data on item types that are rarely accepted.

## Facepunch official guidance (what they look for / reject)

### Takeaway
Official guidance is short and qualitative: fit the dirty/worn art style, stay within item tier, own the rights, avoid text, avoid near-duplicate designs, target under-skinned items, present the page well. There is no published checklist and Facepunch says outcomes are judgment calls.

### Cited Findings
- Official wiki "Getting Your Skin Accepted" (paraphrased by fetch tool): items should look dirty/worn to fit the game; highly colourful or glowing designs are discouraged though occasionally accepted; keep design within the item's tier (e.g. a burlap shirt styled as metal may be rejected as it could be mistaken for armour); only submit work you have rights to (game logos, celebrity photos, other games' items likely rejected); text discouraged as it cannot be localized; camo sometimes accepted but not many near-identical patterns; consider items with few skins; present the Workshop page well with description and extra screenshots. — [Getting Skin Accepted](https://wiki.facepunch.com/rust/Getting_Skin_Accepted)
- Search summary also reports the wiki says "no sure fire way" to get accepted and that Facepunch wants all items to have a decent number of skins. — [Getting Skin Accepted](https://wiki.facepunch.com/rust/Getting_Skin_Accepted)
- Workshop FAQ: if two artists submit similar ideas, the team picks the one that is "obviously the best," has "the most votes," or is "presented nicer"; artists without a previously approved item are favoured; community conduct can count against an artist. — [Workshop FAQ](https://wiki.facepunch.com/rust/Workshop_FAQ)
- Workshop FAQ: "All skins have limited runs"; removed after a long time or after earning too much; bright skins removed sooner so they stay rare; removed items can move into crates. Copyright judged case by case ("a matter of opinion a lot of the time"). — [Workshop FAQ](https://wiki.facepunch.com/rust/Workshop_FAQ)
- 2024 Charitable Rust contest rules (not the general store bar, but shows quality expectations): 100% original, "high quality, and hi-res with properly baked normals", no re-uploads, no offensive/sexual content, 5 submissions per creator. — [Community Update 261](https://rust.facepunch.com/news/community-update-261)

### Inferences
- The "dirty/worn, not bright" guidance conflicts with the visible popularity of neon/glow items (e.g. "Neon Embrasure Pack", "Red Hot Furnace" in store; Neon Dragon Garage Door on secondary market), so neon/glow is accepted but evidently selectively and, per FAQ, kept scarce. Reconcile cautiously.
- Vote count and presentation are explicit tie-breakers only among similar ideas; they are not stated as the primary gate.

### Gaps
- Could not retrieve exact wording about material maps (metallic/roughness/normal/emissive) or "readable from a distance"; the wiki fetch did not mention them. No official quote on pay-to-win camo or too-dark skins found.
- Wiki page dates/revision history not checked.

## Creator advice on why good submissions fail; importance of presentation, votes, sets

### Takeaway
Only official statements were obtained; no creator post-mortems were found (Reddit/YouTube not surfaced).

### Cited Findings
- Official: presentation ("presented nicer"), votes, and prior-approval status are tie-breakers (see above). — [Workshop FAQ](https://wiki.facepunch.com/rust/Workshop_FAQ)
- Store shows matching collections across item types (Abyss SAP, Nuke Vibe SKS, Redemption Crossbow). — [RustPotato](https://rustpotato.com/skins/store/)
- Unverified: a Steam forum commenter suggested starting with easier, common items (anecdotal, from search summary). — [Steam discussion](https://steamcommunity.com/app/252490/discussions/0/133258593403930970)

### Inferences
- Collections suggest sets help, but sample is too small to say submitting full sets raises odds.

### Gaps
- No quoted experienced-creator opinions on flat textures, thumbnails, timing, saturation. Needs Reddit/YouTube/Discord access.

## What sells best / prices / sales

### Takeaway
Store prices are low ($1.49-$3.49 in the sample); the high-value signal comes from the secondary market (Steam market/third-party), where doors, jackets, masks and weapons from past store runs trade high. Unit-sales estimates and creator earnings were not found.

### Cited Findings
- Store price range in the sampled week: $1.49 (turret, furnace), $1.99 (most weapons, backpack), $2.49 (armored door, bed, revolver, crossbow), $3.49 (multi-item pack). — [RustPotato](https://rustpotato.com/skins/store/)
- DMarket 2025 best-seller list (most purchased on DMarket, a third-party marketplace; "starting price" at time of article): Big Grin (clothing) $902.99; Alien Red (weapon) $122.05; Fire Jacket $444.99; Glory AK47 $248.10; Tempered Mask $160.99; Christmas Lights $134; Tempered MP5 $407.93; Forest Raiders Roadsign Pants $80.90; Neon Dragon Garage Door $362.90; Plate Carrier (Black) $66.75; Horror Bag $775.41; Punishment Mask $2,700; Frostbite $94.50; Forest Raiders Roadsign Vest $56.44; Forest Raiders Helmet $51.62. By the article's labels: Clothing x9, Weapon x3, Decoration x2, Deployable x1. — [DMarket 2025](https://dmarket.com/blog/rust-skins-best-sellers-2025/)
- A 2026 tier-list blog calls the Atomic Garage Door among the best Rust cosmetics (opinion, no sales data). — [BisectHosting](https://www.bisecthosting.com/blog/rust-skins-best-stats-camo-p2w-2026-tier-list)
- Facepunch had paid creators >$1M total as of Nov 2017, split/per-creator not stated; creators get "small allowance" per the German article (old, secondary). — [mein-mmo.de](https://mein-mmo.de/en/rust-zeigt-sich-spendabel-zahlt-1-million-dollar-an-skin-ersteller-aus-der-community,186933)
- Artists do not earn from crates or the marketplace (per FAQ); earnings come from the store sales. — [Workshop FAQ](https://wiki.facepunch.com/rust/Workshop_FAQ)
- Store items launched 18 Nov 2021 as non-tradeable originally ("will not be able to resold"); this has since changed per trackers (7-day hold then tradeable), so the 2021 post is outdated. — [Permanent store post](https://rust.facepunch.com/news/permanent-store); [whenisforcewiperust](https://whenisforcewiperust.com/rust-item-store)

### Inferences
- DMarket resale values reward rare/removed skins (clothing, doors, masks); this does not equal creator revenue, which depends only on original store sales (inference from FAQ: no crate/market cut).
- Clothing and doors appear to retain the highest long-term value, but creator income per item remains unknown.

### Gaps
- No per-skin store unit sales (scmm.app shows estimates but could not be read), no creator payout percentage, no data on which accepted skins earned most.
- DMarket list reflects purchases on that site only, not Steam/store sales.

## Toolchain and skill bar

### Takeaway
Facepunch's tool is an in-game editor for diffuse textures only; the official page doesn't state a bar beyond that, but the contest rules reference hi-res and baked normals, implying 3D-texturing competence is expected for competitive items.

### Cited Findings
- In-game workflow: Workshop > Create new item > select item > Edit textures > preview > name > publish; page documents diffuse texture editing, power-of-two sizes (256/512/1024, match original if unsure), keep default generated thumbnail (can't be enforced). — [Creating Skins](https://wiki.facepunch.com/rust/Creating_Skins)
- Devblog 132 (old): Garry describes integrated workshop where you download the default diffuse texture, edit in an image editor and update in-game. — [Devblog 132](https://rust.facepunch.com/news/devblog-132)
- Contest rules require "properly baked normals" and hi-res. — [Community Update 261](https://rust.facepunch.com/news/community-update-261)

### Inferences
- Pure 2D painting can get a diffuse-only skin made, but the quality bar for accepted items likely involves PBR maps (normal/metallic/emissive) - inference; not officially documented in what I could read.

### Gaps
- No data on learning time, Substance Painter/Blender usage rates, or emissive support specifics. Search for tutorials returned only generic Substance Painter material.

## Gaps/under-served niches, themes

### Takeaway
Only the official hint "items with few skins" was found.

### Cited Findings
- Official: consider items with few existing skins; Facepunch wants all items to have a decent number. — [Getting Skin Accepted](https://wiki.facepunch.com/rust/Getting_Skin_Accepted)
- In the sampled week, utility deployables (auto turret, furnace, bed, backpack) were accepted alongside weapons, i.e. non-weapon deployables are viable. — [RustPotato](https://rustpotato.com/skins/store/)

### Inferences
- Theme saturation (glow, camo, Halloween) is plausible but unverified.

### Gaps
- No evidence on over-saturated or commonly rejected themes, new DLC/building skin categories, or newly skinnable items. Workshop "accepted" filter and scmm.app item-definition archive are the best next sources.
