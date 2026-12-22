# Captivity Events — 1.5.7 Port Sources, Alpha 0.1.0

See `DISCLAIMER.txt` for testing limits, support policy and credits.

## Dependencies

- Runtime: Bannerlord **1.5.7**, Harmony **2.4.3.249**, ButterLib **2.12.0**, UIExtenderEx **3.0.3**, MCM **5.13.1**. StoryMode/CustomBattle are optional; CE event packs are separate.
- Build: **.NET SDK 8**, net48 reference assemblies and Mono.Cecil (restored through NuGet).
- The included `captivity-events-1.4.7-compatibility-addon` supplies the original CE binary/resources and safety-layer source.
- Run `CaptivityEvents157Port/build.cmd` with the game directory as an optional argument. Output: `CaptivityEvents157Port/Module/zCaptivityEvents`; no game files are installed automatically.

## Changes

- Added `Source/Compat` and a reproducible Cecil patcher in `Source/Patcher`.
- Mapped legacy incident enums to the new trigger/type API; retargeted the cooldown patch to `IncidentManager.IncidentResolved`, preserving native event dispatch.
- Replaced removed captivity/hideout calls and added `isInitiallySelected=false` to two clan-card constructors.
- Rebuilt the 1.4.7 safety layer; updated Harmony/MCM references and manifest dependencies.
- Added isolated checks in `Tests/RuntimeChecks`; results are in `Validation`. The frozen playable copy is in `TestedModule`.

## Unchanged

- Event XML/assets, balance, module ID, CE assembly identity and CE type names.
- No full CE source reconstruction, new gameplay, content-pack edits or comprehensive legacy bug fixes. The included source reproduces the port; it is not the complete original CE source code.
