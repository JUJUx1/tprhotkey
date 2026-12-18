# TPR Hotkey (Fabric, Minecraft 26.2)

Client-side mod that binds a freely rebindable key to the server command `/tprgui`. The server plugin WaypointHomes v1.1.6+ provides that command and opens the teleport-request GUI.

## Why a client mod

Vanilla servers never receive Alt, bare letter keys, or left-vs-right Shift. Only a client can bind an arbitrary key and send a command. This mod registers a normal Minecraft key mapping, so you set the key in-game.

## Build

Requires JDK 25 and Gradle 9.7.1:

```
gradle build
```

Output: `build/libs/tprhotkey-1.0.0.jar`.

The project uses Fabric Loom's non-remapping plugin (`net.fabricmc.fabric-loom`) because Minecraft 26.x is unobfuscated — there is no `mappings` line on purpose.

## Install on the client

1. Install Fabric Loader `0.19.5` for Minecraft 26.2.
2. Install Fabric API `0.161.0+26.2`.
3. Put `tprhotkey-1.0.0.jar` in the client's `mods/` folder.
4. In game: Options → Controls → Key Binds → **TPR Hotkey** → set any key. Default is **R**.
5. Join the server and press the key. The teleport-request GUI opens.

Vanilla Controls only allows a single key per binding, not Alt+key chords. Bind Right Shift itself if that's the key you want. Modifier-only combos need a keybinding-overhaul mod.
