# WarZone Caucasus – Dynamic Sector Campaign

**Pre-release: [v4.65](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v4.65) (2026-12-23) · Latest full release: [V4.56](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/V4.56) · DCS World · Caucasus · Dynamic PvE / PvPvE**

![WarZone Caucasus logo](assets/images/WarZoneLogo.png)

WarZone Caucasus is a persistent single-player and multiplayer campaign by **IRON87ITA**, played on an open map. All 71 land zones are in play from the start, and AI activity follows the front lines and the number of players.

## What’s new in v4.65

- 71 land zones, with 32 new small inland zones. The four LL / ML outposts are removed.
- Three victory goals per side.
- Two ground fronts: the coast and the Georgian Military Road.
- Supply lines: cut off zones get no repairs, reinforcements or cargo orders.
- AI CAS and SEAD attack the nearest enemy zones, also from captured airfields.
- Units in small zones spawn in dedicated areas, away from trees and buildings.
- AI stays active with Game Master, Tactical Commander, JTAC or Observer slots.
- Fixed: AI flights returning early for fuel, QRA pairs removed before takeoff.
- New kneeboard.
- Campaign saves from V4.53 onward still work.

See the [v4.65 release notes](docs/releases/v4.65.md) for the download checksum and test status.

## Highlights

- 71 land zones open from the start
- Three victory goals per coalition
- Two ground fronts and supply lines
- Persistent campaign progression
- Player-scaled enemy air forces
- CAP, BARCAP, CAS, SEAD and strike missions
- Enhanced adaptive AI activity with coalition-specific F10 tempo controls
- Friendly AI escorts and opposing AI intercept/attack tasks
- Direct SEAD attacks with mixed weapons and bounded retries
- Explicit bingo-fuel return to the nearest friendly runway
- Moving ground columns with continued advances and bounded route recovery
- Dynamic AI commander and F10 commander menu
- Player shop and support-purchasing system
- Persistent purchased ground units and MQ-9/JTAC assets
- Friendly-zone and map-marker deployment
- Forward helicopter operations, FARPs and FOB support
- Tanker, AWACS, JTAC and GCI support
- Integrated briefing and kneeboard
- Single-player and multiplayer compatible

## Campaign structure

BLUE starts with 31 zones and RED with 27. The other 13 start neutral. Any neutral zone can be captured in any order.

| Coalition | Hold these zones at the same time to win |
| --- | --- |
| BLUE | Sukhumi-Babushara, Gudauta and Gori |
| RED | Sochi Port, Sochi-Adler and Beslan |

A zone stays supplied while friendly zones link it to one of its coalition's hubs. All zones remain in play after a victory.

## Dynamic operations

Players can launch or support multiple mission types through the campaign systems:

- Combat Air Patrol and BARCAP
- Close Air Support
- Suppression of Enemy Air Defences
- Strike missions
- Dynamic counterattacks
- Ground-force purchases and deployment
- MQ-9 / JTAC support
- Tanker and AWACS operations

Enemy air and ground dispatcher activity scale with the total number of active players. In AUTO, the dispatcher allows up to 3 combat flights and 2 columns per coalition for solo/duo play, increasing to 8 combat flights and 4 columns at 7+ players. Up to 1 AWACS and 2 tankers are available in addition. Zone defenses retain their intended operational strength.

Open **F10 Other → WZ Flight** for new missions, AI escorts, enemy AI intercepts, the current task, cancellation and AI control. Open **F10 Other → WZ Team** for zones, tankers, quick reaction patrols and coalition resources.

Choose **Escort AI** to protect a live friendly flight, or **Enemy AI** to intercept or attack an opposing group. Standard escort requires five minutes airborne within 5 NM; cargo escort requires confirmed delivery and at least 60 seconds nearby. Assigned-group tracks and catalogs update every 30 seconds. Personal bonuses require safe RTB.

Combat AI receives role tasking after takeoff. Regular CAP covers its assigned friendly sector, BARCAP patrols the Central Air Corridor, and reactive CAP investigates an alert. Combat flights return at 30% internal fuel or earlier if measured burn requires more reserve. A flight whose recovery runway changes hands can divert to another friendly airfield.

The [AI control and task guide](docs/AI_CONTROL_AND_TASKS.md) was written for v4.49, so some F10 menu names differ.

## Persistence

Campaign progress is saved between mission and server restarts. Version 4.47 adds a dedicated persistence layer for assets purchased through the player shop.

Purchased units now retain:

- Surviving members of partially damaged groups
- Saved position and heading
- Coalition and country information
- MQ-9 / JTAC deployment state
- Permanent removal after destruction

Shop units remain separate from the standard ZoneCommander respawn tables, preserving zone defence, capture, counterattack and garrison behaviour.

Version 4.65 uses the same save file as every version since V4.53. Saves from v4.51 and earlier belong to the previous sector campaign and are not loaded. AI tempo selections and live AI task assignments apply to the current mission session.

## Release and source-code status

The newest mission is the [v4.65 pre-release](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v4.65). See the [changelog](CHANGELOG.md) for earlier releases.

The `main` branch also contains [Web Command Center source code](web/README.md) and Lua integrations for telemetry and web-based mission acceptance. These remain **separate source integrations and are not embedded in the v4.65 `.miz`**.

The v4.65 mission passed archive, script and simulated campaign checks. In-simulator flight testing is pending.

Historical packaging note: the older v4.45 release includes a `V4_55.miz` filename whose published SHA-256 matches the v4.45 asset. That filename does not establish a newer build.

## Installation and update

1. Download `WarZone_IRON87_CAUCASO_DYNAMIC_SECTOR_MODERN_V4_65_EN.miz` from the [v4.65 pre-release](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v4.65).
2. Stop the current WarZone mission or dedicated server.
3. Replace the previous mission with the new `.miz` file.
4. Back up and keep the existing compatible persistence file.
5. Start the mission and continue the campaign.

No campaign reset is required when upgrading from V4.53 or later.

## Community

- YouTube: [@Iron87Ita](https://www.youtube.com/@Iron87Ita)
- Discord: `iron87`

Feedback and campaign reports are welcome through [GitHub Issues](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/issues).

## Disclaimer

This is an unofficial community mission for DCS World. DCS and related product names are trademarks of Eagle Dynamics SA. This project is not affiliated with or endorsed by Eagle Dynamics.


