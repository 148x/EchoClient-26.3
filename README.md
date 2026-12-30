# EchoClient 26.3

![EchoClient](https://github.com/user-attachments/assets/a752454f-4d89-463a-9925-1114525f0823)

EchoClient — a Minecraft **26.3** Fabric client mod, ported from the 1.21.11 Yarn source.

## Port status

**Port complete** — compiles, builds, and boots with the mod loaded on Minecraft 26.3.

- `gradlew compileJava` — 0 errors
- `gradlew build -x verifyPatchedLibrary` — builds `build/libs/EchoClientSrcByLorex.jar`
- `gradlew runClient` — boots with EchoClient loaded, all mixins apply

The full boot-by-boot migration log is in [PORT-STATUS.md](PORT-STATUS.md); the change summary is in [RELEASE-NOTES.md](RELEASE-NOTES.md).

## Modules

| Category | Examples |
| --- | --- |
| Combat | AimAssist, AutoCrystal, AutoAnchor, AutoClicker, AutoMace, Backtrack, Criticals, Hitboxes, TriggerBot |
| Movement | Speed, Velocity, Sprint, Step, HighJump, KeepSprint, NoSlow, Timer |
| Render | ESP, Chams, Xray, FullBright, Trails, Trajectories, Ambience, Coordinates |
| Utility | AutoTotem, AutoTrap, ElytraSwap, FastUse, PearlCatch, PotRefill |
| World | AutoTool, Scaffold, ChestStealer, Tunneler |

## Requirements

- Minecraft 26.3
- Fabric Loader 0.20.1+
- Fabric API 0.170.0+26.3
- Java 25

## Build

```bash
./gradlew build -x verifyPatchedLibrary
```

Output: `build/libs/EchoClientSrcByLorex.jar`

`verifyPatchedLibrary` is skipped in this port — the script it references was never committed. A full build without `-x` may need `python3` on `PATH`.

## Known limitations

- Legacy native dialog bridge (crash/error dialogs) is disabled — 26.3 replaced tinyfd with `MessageBox`.
- Hand-chams outline color override no longer applies to model-part submissions that bypass `SubmitNodeStorage.submitModel`.
- SVG assets must be lowercase — 26.3 enforces strict `Identifier` path validation.

## Credits

- Original source: Lorex & Joy
- 1.21.11 → 26.3 port: [148x](https://github.com/148x)
