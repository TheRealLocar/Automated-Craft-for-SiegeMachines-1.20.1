[README.md](https://github.com/user-attachments/files/28573215/README.md)
# ⚙ Forge Ahead – Auto Crafter
### Minecraft 1.20.1 | Forge 47.2.x

Automatically craft any recipe as long as you have the materials in your inventory.

---

## Features
- **Recipe browser** – searchable list of every craftable recipe in the game (including modded ones)
- **Crafting availability indicator** – green dot = you have the materials, red dot = you don't
- **Auto-craft** – fires every second while enabled, consuming ingredients and adding results to your inventory
- **Craft Once** – manually trigger a single craft
- **Keybind** – default `Y`, rebindable in Controls menu

---

## How to Build

### Requirements
- Java 17 JDK
- Internet connection (Gradle downloads Forge MDK automatically)

### Steps

```bash
# 1. Clone / extract this folder
cd forgeahead

# 2. Generate the Forge environment (first run only, ~5 min)
./gradlew genEclipseRuns   # or genIntellijRuns

# 3. Build the mod jar
./gradlew build

# 4. Find your jar here:
#    build/libs/forgeahead-1.0.0.jar
```

### Install
1. Copy `build/libs/forgeahead-1.0.0.jar` into your `.minecraft/mods/` folder.
2. Make sure **Forge 1.20.1-47.2.x** is installed.
3. Launch Minecraft.

---

## Usage
| Action | Default |
|---|---|
| Open GUI | `Y` |
| Select a recipe | Click it in the list |
| Start/stop auto-craft | Click **▶ Start Auto-Craft** |
| Craft one time manually | Click **🔨 Craft Once** |
| Close | `Escape` |

- The **green dot** next to a recipe means you currently have all the ingredients.
- When auto-craft is **on** (shown in the status bar) the mod checks every second and crafts automatically if possible.
- Results go into your inventory; if it's full they drop at your feet.

---

## Compatibility
- Works with any mod that registers standard shaped/shapeless crafting recipes.
- Special crafting recipes (anvil repair, banners, etc.) are intentionally excluded.

---

## License
MIT – free to use, modify, and redistribute.
