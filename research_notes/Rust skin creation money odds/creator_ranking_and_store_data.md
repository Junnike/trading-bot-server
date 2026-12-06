# Rust (Facepunch, Steam appid 252490) accepted-skin creators, item types and store revenue signals: SCMM API data (pulled 2026-12-06)

Method and sources in one paragraph. The earlier pass said scmm.app was JavaScript-rendered and unreadable. The real data lives in a public JSON API at `https://api.scmm.app/api/...` (no key needed for reads), documented at [SCMM API Quickstart](https://rust.scmm.app/docs) and [Items reference](https://rust.scmm.app/docs/reference/items). The docs say the old `rust.scmm.app/api/*` v1 paths were retired. All numbers below were computed by me from raw downloads taken on 2026-12-06 (raw JSON in `/tmp/claude-0/s/203111285164/scratchpad/raw/`, scripts in `/tmp/claude-0/s/203111285164/scratchpad/scripts/`). The endpoints used:
- **E1 catalogue**: `GET https://api.scmm.app/api/item?pageSize=500&page=1..14`. Returned `total` 6,776 accepted items, all with a `timeAccepted` date; the 6,776 `guid` values are unique. Of these, 6,144 carry a Steam `creatorId`, 6,181 carry a `workshopFileId`, and the rest (about 632) are Facepunch-made or non-workshop items with no creator, which I exclude from creator stats.
- **E2 workshop submissions**: `GET https://api.scmm.app/api/workshop?pageSize=100&page=1..23`. It pages by week (26 weeks per page) and returned 592 weeks and 44,174 tracked submissions from 2015 to 2026-W49, with `creatorId`, `createdOn` and `acceptedOn` (null if not accepted). 6,149 have `acceptedOn`.
- **E3 store rotations**: `GET /api/store?pageSize=200` listed 530 rotations (the "General" permanent entry plus weekly rotations since 2015-07-16).
- **E4 per-rotation sales**: `GET /api/statistics/store/{rotationId}/itemRevenue` and `.../itemSales`, fetched for 529 rotations (one, `2024-02-15-2227`, returned 404 for both).
- **E5 types**: `GET /api/item/types`.
- Failed or dead endpoints: `rust.scmm.app/swagger/v1/swagger.json`, `rust.scmm.app/api/store` and `rust.scmm.app/api/item/types` all returned 404 (the old v1 paths were retired). The `sort` and `order` parameters on `/api/item` are unreliable for paging (name-sort ties shuffle between pages), but `guid` dedupe showed the plain `page=1..14` pull was complete. I did not need Steam Workshop pages, rustlabs, steamdb or skinport, so those were not tried. The proxy refused no host.

Important caveats that apply everywhere:
1. "Accepted" here means SCMM lists the item as accepted into the game's item definitions. This includes items from Twitch drops (637), loot-crate drops (3,202 flagged) and so on, not only items sold in the store (`isTwitchDrop`, `isLootCrateDrop` fields in E1).
2. Per-creator submission totals come from E2, which only tracks what SCMM crawled. Early years look under-covered: 2018 shows 1,863 tracked submissions against 4,462 in 2017 and 5,250 in 2023. Acceptance rates for old creators are therefore biased upward, so I also give a 2022-2026 window.
3. Revenue figures are SCMM model outputs, not Facepunch or Valve payout statements (see the earnings section).

## Top 10 creators by accepted Rust skins: names, Steam profile, counts, dates, acceptance rate

### Takeaway
A ranking is now available. badtRIP (362), LittleRanger (275) and Milho Frito (243) lead 450 creators who have ever had a skin accepted. The best acceptance rates among creators with at least 10 accepted items are Bugs (27/27), Lisa (12/12) and TGG (26/34) lifetime, but the 100% figures are probably tracking artefacts (see caveats). Among large creators, badtRIP (164/301 = 54.5% for 2022-mid 2026) and Diva Dan (50/99 = 50.5%) stand out.

### Cited Findings
Counts are items with that `creatorId` in E1 ([catalogue endpoint](https://api.scmm.app/api/item?pageSize=500&page=1)). Profile links use `https://steamcommunity.com/profiles/<SteamID64>`. Submitted/accepted for the "all tracked" columns come from E2 ([workshop endpoint](https://api.scmm.app/api/workshop?pageSize=100&page=1)). The "2022-26" columns count only submissions created 2022-01-01 to 2026-06-30 (to avoid under-tracked early years and still-pending recent items).

| # | Creator | Steam profile (SteamID64) | Accepted (E1) | First accepted | Latest accepted | Tracked submissions (E2) | Rate all tracked | Accepted/submitted 2022-26 | Rate 2022-26 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | badtRIP | [76561198026370090](https://steamcommunity.com/profiles/76561198026370090) | 362 | 2017-01-03 | 2026-12-05 | 939 | 362/939 = 38.6% | 164/301 | 54.5% |
| 2 | LittleRanger | [76561198283162043](https://steamcommunity.com/profiles/76561198283162043) | 275 | 2017-08-10 | 2026-12-03 | 637 | 275/637 = 43.2% | 111/251 | 44.2% |
| 3 | Milho Frito (shown as "Milho Frito ッ") | [76561197983858939](https://steamcommunity.com/profiles/76561197983858939) | 243 | 2015-08-20 | 2026-12-05 | 948 | 243/948 = 25.6% | 116/278 | 41.7% |
| 4 | Mishka | [76561198035849663](https://steamcommunity.com/profiles/76561198035849663) | 200 (E2 shows 201) | 2016-12-23 | 2026-12-03 | 468 | 201/468 = 42.9% | 60/215 | 27.9% |
| 5 | xtab (account 1) | [76561198218106369](https://steamcommunity.com/profiles/76561198218106369) | 129 | 2015-10-09 | 2017-11-10 | 455 | 129/455 = 28.4% | no tracked 2022+ submissions | n/a |
| 6 | JohnnyO1dBoy | [76561198816414851](https://steamcommunity.com/profiles/76561198816414851) | 120 | 2018-03-29 | 2026-06-11 | 332 | 120/332 = 36.1% | 37/91 | 40.7% |
| 7 | La Crampe | [76561197968300719](https://steamcommunity.com/profiles/76561197968300719) | 119 (E2 shows 118) | 2016-12-23 | 2026-11-26 | 410 | 118/410 = 28.8% | 27/148 | 18.2% |
| 8 | Duck | [76561198132532033](https://steamcommunity.com/profiles/76561198132532033) | 113 | 2020-08-13 | 2026-12-03 | 313 | 113/313 = 36.1% | 76/204 | 37.3% |
| 9 | MDE | [76561198062363451](https://steamcommunity.com/profiles/76561198062363451) | 111 | 2017-01-05 | 2026-11-19 | 512 | 111/512 = 21.7% | 21/105 | 20.0% |
| 10 | Diva Dan | [76561198072146551](https://steamcommunity.com/profiles/76561198072146551) | 109 | 2018-10-11 | 2026-05-28 | 273 | 109/273 = 39.9% | 50/99 | 50.5% |

- Same dataset, next ranks: Veys 106 (rank 11), Y9J 99, Robstar 92, Vitalik 91, TonyaeR 90, Andrey 88, Shedmon 88, StabbyMcStabface 80, Slan 78, Odissey 77, Jesin 74 (E1).
- xtab has a second account, [76561198426091361](https://steamcommunity.com/profiles/76561198426091361), with 54 accepted (2017-11-19 to 2018-08-02; 54/108 = 50.0%). Combined 129 + 54 = 183, which would rank 4th if the two accounts are the same person. I have no source confirming they are the same person, so the table keeps them separate (E1).
- Several of the profiles flagged in the earlier pass appear here with counts: Diva Dan 109, Shedmon 88, MDE 111 (E1). The earlier pass's Hexeth does not appear at all in the top 50 of E1 (not looked up individually).
- Top 3 by acceptance rate, minimum 10 accepted, lifetime (E2, [workshop endpoint](https://api.scmm.app/api/workshop?pageSize=100&page=1)): 127 creators qualify.
  - Bugs 27/27 = 100.0% (SteamID 76561197960692228)
  - Lisa ("Lisa (not active)") 12/12 = 100.0% (76561198194207850)
  - TGG 26/34 = 76.5% (76561197983213351); next Relic 20/33 = 60.6%, buttbeard 31/54 = 57.4%.
- Top 3 by rate, 2022-01 to 2026-06 submissions, minimum 10 accepted (80 creators qualify): Bugs 12/12 = 100.0%, TGG 13/17 = 76.5%, badtRIP 164/301 = 54.5% (then Uncle 12/23 = 52.2%, Diva Dan 50/99 = 50.5%). A 2024-01 to 2026-06 window with a minimum of 8 accepted puts Slan first at 42/58 = 72.4% and Diva Dan at 18/25 = 72.0% (E2).
- Overall tracked acceptance across all creators: 6,149 accepted / 44,174 tracked submissions = 13.9% (E2). By submission year: 2022 13.7%, 2023 11.3%, 2024 12.1%, 2025 10.7% (676/6,301), 2026 12.0% (647/5,378, includes still-pending items) (E2). The median lifetime rate among the 127 creators with 10 or more accepted is 17.9% (E2).

### Inferences
- A 100% rate for Bugs and Lisa most likely reflects the crawler tracking only items it saw accepted for those accounts (survivorship in the tracker), not real perfect records. Treat their rates as unreliable; the first dependable high-rate creators are TGG, badtRIP, Slan and Diva Dan.
- Volume leaders tend to have rates of 25% to 55%, 2 to 4 times the platform average of about 12-14%. This is consistent with Facepunch favouring creators with a track record, but the data show correlation only (creators with good output stay and submit more).
- SCMM counts `isAccepted` items by creator on the Steam profile, so collaborations may credit one name only; the actual people behind a name could be teams. I have no source on that.

### Gaps
- Per-creator Workshop total submissions as shown on Steam itself were not read; the denominator is SCMM's crawl, not Steam's own count.
- No Steam-side confirmation that "accepted" in SCMM equals what Facepunch regards as accepted for every old (2015-2017) item.
- Hexeth (earlier pass: 14 accepted) was not looked up in this run.

## Concentration of acceptance and newcomers per year

### Takeaway
Acceptance is concentrated but not a monopoly. The top 10 creators hold 29.0% of the 6,144 creator-attributed accepted skins, the top 50 hold 63.6% and the top 100 hold 80.4%. 450 distinct creators have ever had a skin accepted; 51 got their first acceptance in 2025 and 36 in 2026 so far (to 2026-12-06).

### Cited Findings
All from E1 ([catalogue](https://api.scmm.app/api/item?pageSize=500&page=1)), 6,144 accepted items with a `creatorId`:
- Top 10 = 1,781 items = 1,781/6,144 = 29.0%. Top 50 = 3,906 items = 63.6%. Top 100 = 4,938 items = 80.4%.
- Distinct creators ever accepted: 450 (E1). E2 gives 454 creators with at least one `acceptedOn` (small difference from crawl timing).
- Distribution by items per creator: 156 creators have exactly 1 accepted item (34.7% of 450), 39 have 2, 78 have 3-5, 50 have 6-9, 127 have 10 or more, 80 have 20 or more (E1).
- First accepted item year (newcomers per year): 2015: 38, 2016: 46, 2017: 64, 2018: 25, 2019: 23, 2020: 15, 2021: 31, 2022: 42, 2023: 36, 2024: 43, 2025: 51, 2026: 36 (E1). E2 gives 2025: 53, 2026: 36, matching within the crawl difference.
- Distinct creators with at least one acceptance in a given year: 2024: 144 (682 items), 2025: 174 (848 items), 2026: 165 (882 items to 2026-12-06) (E1; these item counts include non-creator items so they differ slightly from the type tables below).
- Accepted items by year (creator-attributed, E1): 2015 69, 2016 153, 2017 732, 2018 542, 2019 434, 2020 437, 2021 565, 2022 546, 2023 586, 2024 645, 2025 703, 2026 732.
- Revenue concentration in the store (modelled, see earnings section): over the last 24 months the top 10 creators account for 30.6% of modelled author revenue (218 creators had store items); all-time 32.7% (372 creators) (E4).

### Inferences
- Newcomers to the accepted list run at roughly 36-51 per year, and 2025 was the busiest recent year. Since 2018 that is about 25-50 new names each year, roughly 15 times fewer than the 600-700 accepted items per year, so most acceptances go to repeat creators.
- The long tail is real: more than a third of everyone ever accepted has exactly one skin.

### Gaps
- "First acceptance" is based on the earliest accepted item in SCMM, so creators who changed accounts count as newcomers; I could not detect alt accounts (e.g. xtab).
- The 2026 count is partial (year-to-date) and later-accepted items may add newcomers.

## Accepted skins by item type (overall and last 12-24 months)

### Takeaway
Doors, boxes and weapons dominate all-time: Assault Rifle (342), Sheet Metal Door (299), Large Wood Box (297), Garage Door (254) and Hoodie (223). The recent mix has shifted toward Garage Doors, beds, turrets, furnaces and newly skinnable items, while clothing such as Hoodie and Pants nearly vanished from the store.

### Cited Findings
All-time, creator-attributed accepted items by `itemType`, n = 6,144, 119 distinct types (E1 [catalogue](https://api.scmm.app/api/item?pageSize=500&page=1)):

| Rank | Item type | Accepted (all-time) | Share |
|---|---|---|---|
| 1 | Assault Rifle | 342 | 5.6% |
| 2 | Sheet Metal Door | 299 | 4.9% |
| 3 | Large Wood Box | 297 | 4.8% |
| 4 | Garage Door | 254 | 4.1% |
| 5 | Hoodie | 223 | 3.6% |
| 6 | Metal Facemask | 205 | 3.3% |
| 7 | Semi-Automatic Rifle | 185 | 3.0% |
| 8 | Pants | 181 | 2.9% |
| 9 | Furnace | 179 | 2.9% |
| 10 | Metal Chest Plate | 168 | 2.7% |
| 11 | Road Sign Kilt | 135 | 2.2% |
| 12 | Road Sign Jacket | 130 | 2.1% |
| 13 | Sleeping Bag | 129 | 2.1% |
| 14 | Coffee Can Helmet | 123 | 2.0% |
| 15 | Wood Storage Box | 123 | 2.0% |

Also: Hatchet 104, Wooden Door 103, LR300 102, MP5A4 102, Semi-Auto Pistol 99, Boots 98, Hunting Bow 91, Rock 89, Crossbow 87, Double Barrel 85, Sheet Metal Double Door 85, Thompson 85, Python 85, Armored Door 80 (E1). Steam categories: Weapon 2,250, Misc 2,155, Clothing 1,198, Armor 541 (E1 `steamcat` tag).

Last 12 and 24 months, two views:

(a) By `timeAccepted` (E1; 778 items in the last 12 months to 2026-12-06, 1,485 in the last 24):

| Type | Last 12 mo | Last 24 mo | All-time |
|---|---|---|---|
| Garage Door | 40 (5.1%) | 80 (5.4%) | 254 |
| Assault Rifle | 27 (3.5%) | 67 (4.5%) | 342 |
| Sheet Metal Door | 26 (3.3%) | 54 (3.6%) | 299 |
| Bed | 25 | 42 | 42 |
| Auto Turret | 22 | 22 | 22 |
| Tactical Gloves | 22 | 23 | 23 |
| SKS | 21 | 21 | 21 |
| Electric Furnace | 19 | n/a in top list | 19 |
| Armored Door | 17 | n/a | 80 |
| Large Wood Box | 14 | 49 (3.3%) | 297 |
| Large Backpack | n/a | 42 | 48 |
| Wood Storage Box | 17 | 42 | 123 |

(b) By first store rotation date (E4 joined to E1 via `storeItemGuid`; skins only): last 12 months 685 skins, last 24 months 1,259 skins. Top types over 24 months: Garage Door 66, Assault Rifle 47, Sheet Metal Door 44, Wood Storage Box 40, Bed 36, Large Wood Box 36, Large Backpack 33, Boots 31, Semi-Auto Rifle 28, Metal Chest Plate 27, Metal Facemask 27, Furnace 25, Fridge 23, Pants 23, Semi-Auto Pistol 22, Hoodie 22, Locker 21. Last 12 months: Garage Door 33, Bed 23, Sheet Metal Door 23, Assault Rifle 21, Tactical Gloves 19, Auto Turret 18, SKS 18, Electric Furnace 18, Armored Door 17, Furnace 16, Wood Storage Box 16, Metal Chest Plate 14, Metal Facemask 14.
- Median store rotation size is 10 items (E3/E4); recent weekly rotations hold 12-14 items (e.g. 2026-12-03 had 13 priced entries in E4).
- Rare types (E1): 19 types have 5 or fewer accepted items; Tank Top, Metal horizontal embrasure, Metal Vertical embrasure and Rug Bear Skin have 1 each; Breakable and Armored Triangle Ladder Hatch have 2; Hide Skirt, Hide Halterneck, Armored Ladder Hatch, Ladder Hatch have 3.

### Inferences
- Types that were only recently made skinnable (Auto Turret 22 of 22 accepted in the last 12 months, SKS 21 of 21, Electric Furnace 19 of 19, Salvaged Axe 15 of 15, Small Backpack 15 of 15, Barbeque 14 of 14, Tactical Gloves 22 of 23) show Facepunch opening new item types and the community filling them quickly.
- Clothing is the classic type but is now sparse in the store: Hoodie has 223 accepted all-time but only 23 in the last 24 months by acceptance date and 22 by store date; Pants 181 vs 24. This fits the earlier pass's one-week sample (no clothing) and suggests clothing has given way to deployables, doors and boxes (inference from counts).

### Gaps
- Item-type categories like "Miscellaneous"/"Miscellanous" (typo variants) and "DLC" exist in the catalogue; I did not merge them.
- The earlier pass's list of types (Sleeping Bag, Hoodie, Pants, Metal Facemask, Metal Chest Plate, Large Wood Box, Garage Door) is now quantified, but there is no per-year type table beyond the 12/24-month windows.

## Tag-level patterns: glow, collections, store prices

### Takeaway
At least 20% of accepted skins are flagged glow (1,241 of 6,144), concentrated in doors, boxes and furnaces; 69% belong to a named collection (4,261 items in 821 collections). Store prices cluster at $1.99 and $2.49.

### Cited Findings
- Glow (E1 `hasGlow`, an SCMM image-analysis flag): true 1,241, false 3,937, not analysed (null) 966, of 6,144 creator-attributed items. Among analysed items glow share = 1,241 / (1,241 + 3,937) = 24.0%. By acceptance year the glow share of all items is 2022 27.3%, 2023 22.4%, 2024 32.1%, 2025 23.6%, 2026 29.4% ([catalogue](https://api.scmm.app/api/item?pageSize=500&page=1)).
- Glow by type (glow count / accepted total): Garage Door 166/254, Large Wood Box 151/297, Furnace 149/179, Sheet Metal Door 125/299, Sheet Metal Double Door 60/85, Wood Storage Box 58/123, Armored Door 42/80, Locker 38/57, Sleeping Bag 38/129, Wooden Door 31/103 (E1).
- 591 items have "glow" in their Workshop title (E1 `nameWorkshop`), an independent text-based marker.
- Named collections (E1 `itemCollection`): 4,261 of 6,144 items (69.4%) are in a named collection; 821 distinct collections. Collection sizes: 335 collections with 2 items, 129 with 3, 90 with 4, 62 with 5, and 110 with 10 or more. Largest: No Mercy 50, Neon Storage 41, Pirate 40, Tempered 39, Abyss 38, Hell 36, MODERN MILITARY 33, Rainbow Pony 32, Redemption 30, Blackout Skin 29.
- In the last 24 months of store skins (E4 joined to E1; 1,259 skins): 369 flagged glow (29.3%, with 782 not analysed, so this is a lower bound) and 933 (74.1%) in a named collection.
- Store price distribution for items first listed in the last 24 months (E4/E1 `storePriceUsd`): $0.99: 91; $1.49: 163; $1.99: 415; $2.49: 434; $2.99: 138; $3.49: 30; $3.99: 9; $4.99: 1 (and one $0.25 outlier). Median price by type: $2.74 Auto Turret and Armored Double Door; $2.49 for Assault Rifle, Garage Door, Sheet Metal Door, Large Wood Box, Bed, SKS, Thompson, MP5, Locker, Fridge, Semi-Auto Rifle; $1.99 for Metal Facemask, Metal Chest Plate, Furnace, Wood Storage Box, Large Backpack, Small Backpack, Semi-Auto Pistol, Tactical Gloves, Road Sign Jacket/Kilt; $1.49 for Hoodie, Pants and Coffee Can Helmet; $0.99 for Boots and Road Sign Gloves; $1.74 for Hide Poncho (E4/E1).
- Glow vs revenue (modelled author revenue per store skin, items launched 2024-12-06 to 2026-11-05): glow median $8,057 (n = 351) vs not-flagged median $5,157 (n = 844); in-collection median $6,106 (n = 889) vs standalone $5,553 (n = 306) (E4/E1). Model caveat below.

### Inferences
- Glow is a prominent theme in doors, boxes and furnaces but rare in weapons and clothing, despite the Facepunch wiki discouraging bright or glowing designs ([Getting Skin Accepted](https://wiki.facepunch.com/rust/Getting_Skin_Accepted), cited by the earlier pass). Glow is clearly accepted, and glow items out-earn non-glow items in the model, though the non-glow group includes unanalysed items, and glow correlates with item type, so this is not a clean causal result.
- Sets matter: roughly 7 in 10 accepted items sit inside a collection, and the three largest collections are weapon or storage sets.

### Gaps
- `hasGlow` is null for 966 items overall and 782 of the last 24 months of store skins, so true glow share could be higher.
- There is no data on rejected items' tags, so glow or set acceptance rates cannot be computed.

## Sales and earnings signals

### Takeaway
SCMM publishes per-store-item estimated sales and an author-revenue figure. The model prices every item at supply estimate x store price and credits the author 22.5% of that gross (25% of the amount after 10% sales tax). On that basis a typical recent store skin grossed about $24-26k, with a modelled author share of about $5.4-5.8k (10th percentile about $2.6k, 90th about $14k, maximum about $48k). These are modelled, not paid-out figures.

### Cited Findings
Source for everything in this section: E4 `GET /api/statistics/store/{rotationId}/itemRevenue` and `/itemSales` ([example: 2026-12-03-1857 itemRevenue](https://api.scmm.app/api/statistics/store/2026-12-03-1857/itemRevenue), [itemSales](https://api.scmm.app/api/statistics/store/2026-12-03-1857/itemSales)), joined to E1 by `storeItemGuid`. Amounts are US dollars; the API returns integer hundredths.
- Field definitions seen in the response: `salesTax`, `authorRevenue`, `platformRevenue`, `publisherRevenue`, `total`. Example: Nuke Vibe SKS has total 723,962, salesTax 72,396, authorRevenue 162,892, platformRevenue 97,735, publisherRevenue 390,939 (hundredths), and its itemSales entry shows 3,638 estimated sales (`supplyTotalEstimated`); 3,638 x $1.99 = $7,239.62, which matches `total`.
- Across 5,977 item-rotation rows, `authorRevenue / total` ranged 0.22499 to 0.22502 (median 0.22500). Sales tax = 10% of total, and 162,892 / (723,962 - 72,396) = 0.25000. So the author share is a fixed model parameter (25% of net after tax), not an observation.
- The same item can repeat identical figures in several rotations (94 items appeared in more than one rotation, with identical totals), so the figures are cumulative per item. I de-duplicated per store item (5,517 distinct items, 5,339 with revenue above zero, 5,196 with a creator).
- Estimated per-skin results (skin items only, de-duplicated, modelled author revenue):

| Window (by first store date) | n | Author $ p10 | p25 | Median | Mean | p75 | p90 | Max | Gross $ median | Est. units median |
|---|---|---|---|---|---|---|---|---|---|---|
| All time | 5,196 | 383 | 1,884 | 4,334 | 5,744 | 7,655 | 12,439 | 103,875 | 19,261 | 10,632 |
| Since 2025-01 | 1,229 | 2,642 | 3,815 | 5,778 | 7,280 | 9,085 | 14,100 | 48,327 | 25,679 | 12,073 |
| Last 12 mo (since 2025-12-06) | 685 | 2,559 | 3,614 | 5,392 | 6,753 | 8,528 | 12,627 | 36,162 | 23,964 | 10,872 |
| Last 24 mo (since 2024-12-06) | 1,259 | 2,653 | 3,819 | 5,805 | 7,263 | 9,040 | 14,032 | 48,327 | 25,800 | 12,095 |
| 2021 | 450 | 4,236 | 5,941 | 8,712 | 11,375 | 14,091 | 21,362 | 103,875 | 38,719 | 20,079 |
| 2024 | 512 | 2,838 | 3,953 | 5,956 | 7,113 | 8,874 | 12,927 | 39,146 | 26,473 | 13,137 |
| 2025 | 601 | 2,762 | 3,983 | 6,169 | 7,768 | 9,702 | 14,727 | 48,327 | 27,420 | 12,950 |
| 2026 (to Dec 6) | 639 | 2,485 | 3,619 | 5,398 | 6,796 | 8,457 | 12,688 | 36,162 | 23,991 | 10,873 |

- Median modelled author revenue has fallen from $8,712 (2021) to $5,398 (2026), and median estimated units from 20,079 to 10,873 (same table), while the rotation grew from about 10 items (median over all rotations) to about 12-14.
- Best-selling store items 2025-2026 by modelled author revenue (E4): Heat Seeker MP5 (Veys, 2025-05-22, $2.99): gross $214,787, author $48,327, 71,835 est. units; Heat Seeker SKS (Veys, 2026-02-05, $2.99): $160,718 / $36,162 / 53,752; Ghost Furnace (Fleit, 2025-10-23, $1.99): $148,743 / $33,467 / 74,745; Neon Electric Furnace (Duck, 2026-05-07, $2.49): $141,581 / $31,856 / 56,860; Jungle Ivy rug (Mishka, 2025-05-01, $2.49): $138,377 / $31,135 / 55,573; Neon Lunar Serpent Garage Door (2025-01-23, $2.99): $137,752 / $30,994 / 46,071; Sinotype Ore large box (Odissey, 2025-08-07, $2.49): $132,361 / $29,781 / 53,157; Hazma Garage Door (arin, 2026-01-08, $2.49): $132,047 / $29,711 / 53,031; Sinotype Tools (Odissey, 2025-08-14): $130,244 / $29,305 / 52,307; Heat Seeker SAR (Veys, 2025-05-15, $2.99): $125,475 / $28,232 / 41,965.
- All-time best: Tempered Thompson (Milho Frito, 2021-02-04, $4.99): gross $461,665, author $103,875, 92,518 est. units; then Whiteout Chestplate and Facemask (MDE, 2021-04-09, $2.49) at about $44k author each (E4).
- By type, last 24 months, median modelled author revenue per skin (n of at least 8): Large Wood Box $13,491 (n = 36), Garage Door $12,326 (n = 66), Armored Double Door $10,889 (n = 10), Sheet Metal Double Door $9,702 (n = 17), Thompson $8,952, MP5A4 $8,882, Electric Furnace $8,154, Assault Rifle $7,307, Sheet Metal Door $7,401, Furnace $7,280, Bed $6,433, Metal Facemask $6,197, Wood Storage Box $5,330, Semi-Auto Pistol $5,100, Hoodie $3,624 (n = 23), Pants $3,689 (n = 24), Boots $2,577 (n = 31), Bucket Helmet $2,202, Sandbag Barricade $1,992 (E4/E1). Total modelled author revenue in 24 months for Garage Door: $849,581 across 66 skins.
- Creator level (modelled, all store skins, E4/E1): all-time top creators by author revenue are badtRIP $1,746,337 (273 store skins), LittleRanger $1,383,444 (261), Milho Frito $1,170,043 (155), Duck $1,111,885 (93), MDE $1,021,908 (107), Veys $785,831 (92), Odissey $745,767 (77), Mishka $730,080 (175). Over the last 24 months: Odissey $471,442 (32 skins), badtRIP $352,327 (39), LittleRanger $320,259 (56), Veys $316,719 (21), Mishka $261,133 (37), Y9J $239,483 (38), Duck $237,815 (27), RR3 $229,100 (20), ZINK $201,416 (21), XOLODNO $191,454 (18). The all-time modelled total is $29,845,456 across 372 creators; the 24-month total is $9,144,626 across 218 creators.
- Latest rotation (2026-12-03-1857): 13 items, modelled gross $206,007, modelled author $46,352 (E4). The week's rotations in late Oct 2026 were much larger (45 entries, $1,084,649 gross for 2026-10-29-2014 including packs/event content).
- Subscriber timelines (E4 `/subscribers`) and top-seller position history (`/topSellers`) exist for each rotation; I downloaded one example (2026-12-03-1857: Abyss SAP rose from 72 to 1,199 subscribers in the first 3 hours) but did not tabulate them.

### Inferences
- A per-skin gross revenue range, labelled as an estimate: Low = about $2.6k author (p10), Median = about $5.4-5.8k author (about $24-26k gross), High = about $14k (p90) up to $36-48k (best-sellers). Method: modelled gross = estimated units x store price; author = 25% x (gross less 10% sales tax); recent windows from E4 de-duplicated per item.
- This model conflicts with the earlier pass's unverified third-party claim of at least $4.7M total earned by creators. SCMM's modelled author total is about $29.8M, over 6 times that. The 25% share was labelled unconfirmed by the earlier pass, and SCMM estimates sales from supply counts, which may include units acquired outside the store, so I would treat $29.8M as an upper-bound model. I did not confirm either number against a Facepunch or Valve statement.
- Because supply totals accumulate, the newest items (last 1-3 weeks) are not final, so the 12-month table understates mature results for those items.
- Median modelled author revenue per skin of about $5-6k, with only 12-14 slots a week and 36-51 new creators a year, supports the view that store acceptance is a lottery with a decent but unevenly shared prize.

### Gaps
- No Facepunch or Valve statement of the revenue-share percentage was found here; SCMM's 25% net share is its own model parameter (visible only as the fixed ratio above).
- `supplyTotalEstimated` is SCMM's estimate of items in existence (owners known + estimated), not a store sales count reported by Facepunch.
- Packs and bundles were not separated out from single skins, except that rows with no creator were excluded (143 de-duplicated items).
- Subscriber counts per item and top-seller rank histories were not aggregated.
- Revenue per creator splits (co-credited items) are unknown: each item is credited to one `creatorId`.
