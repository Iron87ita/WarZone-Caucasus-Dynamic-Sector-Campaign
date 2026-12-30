# WarZone Caucasus – Dynamic Sector Campaign

**Latest mission release: [v5.8](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v5.8) (2026-12-30) · DCS World · Caucasus · Dynamic PvE / PvPvE**

![WarZone Caucasus, player campaign for DCS World](assets/images/WarZone_Caucasus_Cover.jpg)

WarZone Caucasus is a dynamic single-player and multiplayer campaign by **IRON87ITA**. You choose an aircraft and fly one mission at a time. Your result moves the front, and AI aircraft support you. BLUE and RED are both playable.

## What’s new in v5.8

- Player campaign: choose an aircraft and fly one mission at a time. Your result moves the front, and AI aircraft support you.
- Three proposals that suit your aircraft: CAS, SEAD, ESCORT, DEFENSE or AIRLIFT.
- Life, difficulty and defenses of every zone on the F10 map. At 35% life the garrison surrenders and a transport occupies the zone.
- Resources and 13 factories pay for repairs, zone levels, CAP flights and counterattacks.
- Airport air defenses on four levels, up to SA-10 or Patriot.
- Enemy CAP with random aircraft, number, base and area. Counterattacks are announced 6 to 9 minutes before.
- 26 FARPs, 13 for each side, with dynamic slots for helicopters.
- Dynamic slots on CVN-73, USS Tarawa and Admiral Kuznetsov. The BLUE ships are now off Sochi.
- Ground command menu for Tactical Commander, JTAC and Game Master slots.
- HIMARS and ballistic missile batteries fire at enemy zones.
- Messages to both sides when an attack on a zone begins.
- New briefing and 12-page kneeboard.
- New save file. V4 campaigns are not read or changed.

See the [v5.8 release notes](docs/releases/v5.8.md) for the download checksum and test status.

## How it works

1. **Choose.** Twenty seconds after you enter your aircraft you get three missions that suit it.
2. **Destroy.** Every zone shows its life, difficulty and defenses on the F10 map. At 35% life the garrison surrenders.
3. **Occupy.** A friendly transport takes the open zone. You can escort it.
4. **Grow.** Zones, airports and factories earn resources for repairs, better defenses, CAP flights and counterattacks.

| Mission | Task | Credits |
| --- | --- | --- |
| CAS | Destroy vehicles, depots and factories in a zone | from 80 |
| SEAD | Destroy the SAM radars of an airport | from 100 |
| ESCORT | Protect a transport or a strike flight | from 140 |
| DEFENSE | Stop an enemy column on the road | 110 |
| AIRLIFT | Fly supplies to a zone, transports only | 150 |

Credits are personal and paid after landing. Kills earn more. The shop sells armor, air defenses, cargo flights, HIMARS and ballistic missile batteries.

Open **F10 Other → WZ Flight** for missions, the shop, sensors and logistics. Open **F10 Other → WZ Team** for zones, resources, tankers, FARPs and ground command.

## Campaign structure

The map has 71 land zones: 21 airports and 50 other zones. BLUE starts with 35, RED with 32, and four are neutral.

| Coalition | Hold these zones at the same time to win |
| --- | --- |
| BLUE | Sukhumi-Babushara, Gudauta and Gori |
| RED | Sochi Port, Sochi-Adler and Beslan |

Zones that lose every link to a friendly supply hub are cut off and get no repairs.

Airports gain one SAM group at each level. The other zones hold vehicles, artillery and a depot, and some hold a factory.

| Level | RED | BLUE |
| --- | --- | --- |
| 1 | SA-15 and AAA | Roland, C-RAM and AAA |
| 2 | SA-3 | NASAMS |
| 3 | SA-5 | Hawk |
| 4 | SA-11 or SA-10 | IRIS-T or Patriot |

## Ground command

Tactical Commander, JTAC and Game Master slots use **WZ Team → Ground command**. They can send a column to an enemy zone, block a counterattack, order artillery fire and place a JTAC team that lases targets on code 1688. The coalition shares one account of command credits. These slots need DCS: Combined Arms.

## Requirements

- DCS World 2.9 and the Caucasus map
- At least one flyable aircraft or helicopter
- No mods
- Optional: Combined Arms for the ground slots, Supercarrier for CVN-73

## Installation

1. Download `WarZone_IRON87_CAUCASO_PLAYER_CAMPAIGN_V5_8_EN.miz` from the [latest GitHub release](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/latest).
2. Copy it to `Saved Games\DCS\Missions`.
3. Open it from Mission, or load it on your server.
4. Choose a side and an aircraft in the dynamic slots at an airport, FARP or ship.
5. Open **F10 Other → WZ Flight → Choose mission**.

The Game Master slots have no password. Set your own in the Mission Editor before you host.

## Saving the campaign

DCS blocks file access for missions by default. Without this step the campaign works, but it starts again every time, and a message tells you so.

1. Close DCS.
2. Open `Scripts\MissionScripting.lua` in the DCS installation folder with a text editor.
3. Put two dashes (`--`) before the lines `sanitizeModule('io')` and `sanitizeModule('lfs')`.
4. Save the file and start DCS.

Repeat this after each DCS update. This change gives every mission you run access to your files, so run only missions you trust.

The save is in `Saved Games\DCS\Missions\Saves\Modern`. V5 has its own save file, so a V4 campaign stays as it is and does not continue in V5.

## Release and source-code status

The current downloadable mission is [v5.8](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v5.8). Earlier V5 builds, up to V5.6, ran in DCS 2.9.34 in single player. The V5.8 file passed archive, script and simulated campaign checks. Its flight test in DCS and a multiplayer test are pending.

[v4.65](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v4.65) is the last version of the V4 campaign, where AI flights fight most of the war. It stays available, and the [AI control and task guide](docs/AI_CONTROL_AND_TASKS.md) applies only to V4. See the [changelog](CHANGELOG.md) for earlier releases.

The `main` branch also contains [Web Command Center source code](web/README.md) and Lua integrations for telemetry and web-based mission acceptance. These remain **separate source integrations and are not embedded in the v5.8 `.miz`**.

Historical packaging note: the older v4.45 release includes a `V4_55.miz` filename whose published SHA-256 matches the v4.45 asset. That filename does not establish a newer build.

## Community

- YouTube: [@Iron87Ita](https://www.youtube.com/@Iron87Ita)
- Discord: `iron87`

Feedback and campaign reports are welcome through [GitHub Issues](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/issues).

## Credits

Mission by IRON87ITA, based on ZoneCommander by Dzsekeb. It uses MOOSE, MIST (Speed, Grimes, lukrop), AIEN (chromium), EWRS and the Splash Damage script. Thanks to their authors.

## Disclaimer

This is an unofficial community mission for DCS World. DCS and related product names are trademarks of Eagle Dynamics SA. This project is not affiliated with or endorsed by Eagle Dynamics.


