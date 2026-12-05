# SourceView

Minecraft **1.21.11** · Fabric · **Sodium compatible** · Author: **ByBeratt**

Shows where the **source blocks of water and lava** are, with translucent boxes drawn in the world.

- `V` – toggle on/off (key can be changed in Controls → SourceView)
- `G` – open the SourceView menu (modern GUI)
- Menu: enable/disable, water/lava toggles, detection mode (feeding flow / all sources),
  style (solid / core / frame), radius, opacity, max boxes, colors, HUD panel, TR/EN language
- Settings are saved to `config/sourceview.json`

## Build
Needs JDK 21.

    ./gradlew build        (Windows: gradlew.bat build)

The jar is created in `build/libs/sourceview-1.0.0.jar` (not the `-sources` jar).
Put it in `.minecraft/mods` together with Fabric API (and Sodium if you like).
