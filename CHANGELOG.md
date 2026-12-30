# WarZone Caucasus – Changelog

## Release status (updated 2026-12-30)

- **Latest mission release:** [v5.8](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v5.8). Previous published mission: [v4.65](https://github.com/Iron87ita/WarZone-Caucasus-Dynamic-Sector-Campaign/releases/tag/v4.65), the last version of the V4 campaign.
- Web Command Center modules on `main` remain separate source integrations; their presence in the repository does not mean they are embedded in a released `.miz`.

## v5.8 – Player Campaign (2026-12-30)

Changes since V4.65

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

See the [v5.8 release notes](docs/releases/v5.8.md).

## v4.65 (2026-12-23)

Changes since V4.54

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

See the [v4.65 release notes](docs/releases/v4.65.md).

## v4.51 – Reactive CAP and Campaign Briefing (2026-11-18)

- Two-aircraft reactive CAP responds to player and AI tasking and detected attacks from the nearest eligible friendly airfield.
- Revised BARCAP airspace, NATO carrier placement, RF air tasking templates and support tracks. A hot-start BLUE Su-27 client slot is available at Sukhumi.
- F10 commands are grouped by flight and coalition. Eligible kills and completed player tasks include 10 additional personal credits.
- The 25-page kneeboard is free of version labels. The general, NATO and RF briefings describe the current mission.

See the [v4.51 release notes](docs/releases/v4.51.md).

## v4.50 – Central Air Corridor & Airlift Update (2026-11-11)

- **450 kt airlift.** Supply, Capture and F10 map-marker cargo flights for NATO and RF now use the same 450 kt speed at spawn and on the delivery route.
- **Central Air Corridor patrols.** Automatic CAP and BARCAP flights from both coalitions fly to the corridor and patrol it. The dispatcher assigns direct intercepts against airborne opposing AI within 30 NM while both aircraft are inside the corridor. Fighters return to patrol when the engagement ends.
- **Fixed fighter bingo at 30%.** The lowest-fuel aircraft in a flight triggers group RTB and clears any attack order. The flight heads to the nearest friendly runway and diverts if that runway changes hands.
- **Updated formations.** NATO CAP uses two-ship F-16C flights. RF uses two-ship J-11A flights in the west and two-ship MiG-29S flights in the east. NATO SEAD now uses the F/A-18C Hornet with AGM-88 HARMs.

See the [v4.50 release notes](docs/releases/v4.50.md).

## CAP / supply hotfix — replacement build (2026-11-04)

This replaces the previous v4.49 download under the same mission filename and release URL.

- Prioritize CAP dispatchers at friendly airfields near the assigned front, preventing distant western bases from consuming every shared CAP slot before northern bases are processed.
- Add a short retry delay when compatible parking is unavailable.
- Set the intended coalition and country explicitly for spawned combat and cargo aircraft.
- Validate cargo destination ownership before launch, before routing and throughout the flight. Supply aircraft serve friendly active, unlocked zones; capture aircraft serve eligible adjacent neutral zones.
- Cancel cargo flights if their destination becomes ineligible or their actual coalition differs from the requested coalition. Cargo origins must also be friendly in DCS.

The corrected CAP_SUPPLY_FIX mission is copied byte-for-byte to the standard v4.49 download filename. Only essential syntax, cargo-coalition guard and archive-integrity checks were performed for this hotfix; the previous 49-scenario suite was not rerun.

## v4.49 – Friendly Escorts, AI Combat & SEAD / Bingo RTB Fixes (2026-11-04)

- Published the author's supplied V4.49 mission while preserving its Mission Editor data, warehouses and other resources; aligned remaining current version/briefing labels to 4.49.
- Added friendly-flight escort/protection tasks alongside the existing enemy intercept/attack tasking. Friendly escorts and opposing intercepts can coexist on the same live AI group with separate claims, tracks and rewards.
- Added five-minute / 5 NM airborne escort checks and cargo-delivery escort checks requiring at least 60 seconds nearby, survival and presence at delivery. Bonuses remain pending until safe RTB.
- Reduced WARZONE MISSIONS to six main entries, separated Friendly AI and Enemy AI, moved coalition controls to Friendly AI > Operations, and added automatically refreshed paginated catalogs.
- Installed real role-specific mission routes/tasks after combat AI takeoff instead of relying on template routes matching the campaign target metadata. CAP/BARCAP intercept airborne threats; CAS attacks ground formations in the assigned area.
- Replaced SEAD search/orbit behavior with direct AttackUnit tasking, prioritizing live radar defenses and selecting compatible ARM or guided ground weapons. Added mixed F-16 AGM-88/AGM-65 and Su-34 Kh-31P/Kh-29T loads for dispatched clones.
- Bounded stalled SEAD attempts, radar-silence fallback and total sortie duration. Cleared objectives, incompatible/exhausted weapons and exhausted attempts order RTB rather than indefinite loitering.
- Added explicit group bingo monitoring using the lowest fuel among living airborne aircraft: 30% internal fuel, or earlier when measured consumption requires more return reserve.
- RTB clears attack/orbit orders and selects the nearest currently friendly airport, without departure-base preference. New targets cannot cancel RTB; loss of the landing base triggers diversion. FARPs/carriers are excluded for fixed-wing runway selection.
- Preserved the author's V4.49 Mission Editor selections, including JF-17 RED CAP templates, and retained the legacy stock-weapon template cleanup.
- Updated general, NATO and RF briefings in English, plus the player guide, release notes, validation report, version metadata and checksums.
- Passed archive checks, DCS Lua 5.1 compilation and 49 simulated scenarios against the publication copy. Live weapon employment, taxiing and landing still require in-simulator testing.
- Preserved persistence filenames/schema and the existing separate web-source integration scope.

See the [complete v4.49 notes](docs/releases/v4.49.md), [player guide](docs/AI_CONTROL_AND_TASKS.md) and [validation report](docs/releases/v4.49-validation.txt).

## v4.48 – Enhanced AI Activity, F10 Control & Dynamic AI Tasks (2026-11-02)

- Published the English `.miz` built from the supplied V4.47 Iron87Ita base.
- Added coalition-specific F10 AI tempo settings, reinforcement requests and halt/resume controls for campaign columns.
- Increased AUTO combat flight/column limits per coalition to 3/2 (1–2 players), 4/3 (3–4), 6/3 (5–6), and 8/4 (7+), plus up to 1 AWACS and 2 tankers.
- Added balanced CAP/CAS/SEAD capacity, earlier staggered departures and shorter respawn gaps; empty servers suspend new launches.
- Added player tasks against newly spawned opposing SEAD, CAS, CAP/BARCAP, support, cargo, recon, ground-defense and naval groups.
- Added exact-group briefings, paginated target lists, exclusive group assignments and assigned-group F10 tracking updated every 30 seconds.
- Added full-group destruction checks, withdrawal/despawn handling, one-time pending bonuses with assigned-group kill attribution, and disconnect/new-life claim cleanup.
- Added four ground dispatchers per coalition, continued advances after securing a sector, final off-road route legs, bounded stuck recovery and support for a surviving group after leader loss.
- Raised AIEN's tactical movement limit to 18 groups and reduced naval raid delays.
- Translated all new player-facing text and three AIEN diagnostics into English; updated briefing instructions and AI limits.
- Included an English guide, validation report and SHA-256 checksums.
- Preserved the supplied V4.47 persistence filename/schema; no migration is introduced. Live task assignments and AI tempo settings are session-specific.
- Passed DCS Lua compilation, simulated module/campaign API tests, language audit and ZIP integrity checks. No in-simulator flight session has been run.
- Web telemetry/task-control integrations remain separate repository source and are not embedded in this `.miz`.

See the [complete release notes](docs/releases/v4.48.md), [player guide](docs/AI_CONTROL_AND_TASKS.md), and [validation report](docs/releases/v4.48-validation.txt).

## Web Command Center additions (repository source; separate from mission releases)

- Added a Node.js Web Command Center, Lua telemetry bridge and strategic-sector dashboard.
- Added Lua task manager, task bindings to the existing player mission board, telemetry task export, and a web-to-DCS command-file queue for accepting tasks.
- Web integration requires the relevant Lua modules to be included and loaded in the mission, with the required DCS scripting I/O permissions. The standalone web files are not proof that these modules are present in the tagged v4.47 `.miz`.
- Public deployment requires additional access control for task-acceptance POST endpoints; the Node.js handler validates the selected online pilot and coalition but does not authenticate the browser user.

## v4.47 – Persistence & Dynamic Warfare Update (2026-09-20)

Version **4.47** focuses on improving campaign persistence and the reliability of dynamically deployed forces during long-running multiplayer campaigns.

### Fixed – Player Shop Unit Persistence

Units purchased and deployed through the player shop are now correctly included in the campaign persistence system.

Previously, shop units were spawned dynamically and existed normally during the mission, but they were not part of the standard ZoneCommander persistence data. As a result, purchased units disappeared after a mission or server restart.

This has now been corrected.

Purchased ground assets will now:

* Remain deployed after mission/server restart
* Restore their saved position and heading
* Preserve surviving units within partially damaged groups
* Be permanently removed from persistence when destroyed
* Continue operating normally after the campaign is reloaded

### MQ-9 / JTAC Persistence

MQ-9 Reaper / JTAC assets purchased through the shop are now also tracked by the persistence system.

Their deployment information is saved separately and reconstructed when the campaign is loaded again.

### Safe Integration with ZoneCommander

Shop persistence has been implemented using a dedicated persistence layer.

Purchased units are **not added to `ZoneCommander.built` or `remainingUnits`**.

This prevents interference with:

* Zone defense respawn
* Sector garrisons
* Ground dispatchers
* AI counterattack logic
* Zone capture mechanics
* Standard ZoneCommander unit restoration

The original WarZone respawn system therefore remains unchanged.

### Destroyed Unit Handling

Destroyed purchased units are automatically removed from the saved state.

This prevents destroyed shop assets from incorrectly returning after a server restart.

Multiple combat losses occurring within a short period are grouped into a single persistence update to avoid unnecessary save operations.

### Temporary Delivery Aircraft

Temporary aircraft used to deliver purchased forces are intentionally excluded from persistence.

Only the actual deployed combat/support assets are saved.

### Compatibility

Existing campaign save files remain compatible.

No campaign reset is required when upgrading to **v4.47**.

If no shop-unit persistence information exists in an older save file, WarZone simply starts with an empty purchased-unit registry while keeping the rest of the campaign state intact.

---

### Technical Improvements

* Added dedicated `shopSpawnedUnits` persistence state
* Added dynamic ground-group registration
* Added surviving-unit snapshots for purchased groups
* Added saved position and heading restoration
* Added coalition/country restoration
* Added MQ-9/JTAC persistence support
* Added automatic persistence updates after purchased-unit losses
* Added safe restoration after ZoneCommander initialization
* Prevented shop assets from entering standard zone respawn tables
* Preserved existing campaign persistence format and progression

---

### Recommended Server Update Procedure

1. Stop the current WarZone mission.
2. Replace the previous `.miz` with **WarZone Caucasus v4.47**.
3. Keep the existing WarZone persistence file.
4. Start the new mission.
5. Continue the campaign normally.

No campaign restart is required.

---

### WarZone Caucasus Dynamic Campaign

**Created by IRON87ITA**

Thank you to everyone testing the mission and reporting issues.

Your feedback continues to help improve WarZone and make the persistent campaign more reliable with every release.

## v4.46 – AI Ground Counterattack & Shop Persistence (2026-09-12)

* Fixed AI ground forces failing to continue offensive operations after the first campaign sectors.
* Reworked ground target selection to use the full sector connection network instead of the old limited progression chain.
* AI armored columns can now advance correctly across all 14 campaign sectors.
* Added proper ground counterattack/reclaim behavior: if a previously captured zone is lost, the opposing coalition can identify it as a valid target and attempt to retake it.
* Ground forces now deploy only from valid friendly zones directly connected to the selected target.
* Enemy-controlled zones are prioritized over neutral objectives where appropriate.
* Added automatic ground-front re-evaluation after sector captures, losses and new sector unlocks.
* Improved AI combat behavior for spawned armored groups with combat ROE and alert state applied where supported by DCS.
* Fixed shop-purchased units not surviving mission/server restarts.
* Player-purchased ground units are now saved in campaign persistence and restored automatically when the mission is loaded again.
* Saved shop units retain their unit type, coalition, position and heading.
* Destroyed shop units are removed from persistence and will not respawn after restart.
* MQ-9/JTAC assets purchased through the shop are also included in persistence.
* Temporary cargo/delivery aircraft are not persisted; only the deployed purchased asset is saved.
* Shop persistence saves immediately after successful deployment, preventing units from being lost if the server is restarted before the normal autosave cycle.
* Existing V4.44 / V4.45 persistence files remain compatible. No campaign reset is required.
* Corrected internal mission version references from V4.45 to V4.46.
* Updated briefing and kneeboard version information.
* Updated AI Ground Dispatcher and Persistence kneeboard information.
* Ground dispatcher limit aligned with the actual mission configuration: one active AI armored offensive group per coalition.

Campaign progression remains unchanged:

NATO:
Sector 3 → 2 → 1 → 6 → 7 → 8 → 9 → 10

RED:
Sector 3 → 4 → 5 → 11 → 12 → 13 → 14

IMPORTANT:
The persistence filename has intentionally not been changed in order to preserve compatibility with existing campaign progress.



## v4.45 – Extended Sector Campaign (2026-09-10)

### Campaign Progression

* Fixed campaign progression stopping after NATO captured Mozdok.
* Extended the dynamic campaign from 5 to 14 progressive sectors.

### NATO Campaign Path

`Sector 3 → 2 → 1 → 6 → 7 → 8 → 9 → 10`

### RED Campaign Path

`Sector 3 → 4 → 5 → 11 → 12 → 13 → 14`

### Strategic Expansion

Added new strategic fronts across:

* Northern Caucasus
* Krasnodar region
* Black Sea coast
* Georgia
* Abkhazia

### Dynamic Sector Activation

Sectors remain dynamically activated.

Only the current operational front and previously unlocked sectors are active.

### Persistence

* Added persistence self-healing to prevent the campaign from becoming stuck after a valid sector capture.
* Existing V4.44 / V4.37 persistence files remain compatible.
* No campaign reset is required.

### Scripting

* Fixed a potential `getGroup()` scripting error triggered by dynamically spawned static objects.

### Documentation

* Updated mission briefing.
* Updated kneeboard with the extended sector structure.

### Existing Systems

The following systems remain active:

* TAF / GCI
* Dynamic sector system
* WarZone Commander
* Existing V4.44 campaign features

### Important

Players continuing an existing NATO campaign that had already completed:

`Sector 3 → Sector 2 → Sector 1`

will automatically unlock **Sector 6** after mission startup.

Recommended build at the time:

`WarZone Caucasus MODERN V4.45 FINAL`

**Packaging clarification:** An additional file with `V4_55` in its name was attached to the v4.45 release. Its published SHA-256 matches the v4.45 mission file exactly, so the changelog no longer lists v4.55 as a newer stable release.


