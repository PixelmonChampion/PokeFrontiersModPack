# PokéFrontiers pack

The mods you need to play on PokéFrontiers: Cobblemon, the PokéFrontiers mod, and a small set of speed and quality mods. Minecraft 1.21.1 with Fabric Loader 0.20.1.

The `dev` branch is the **dev channel**. It follows the dev server: every change to the PokéFrontiers mod lands here within minutes. Public releases come later on Modrinth and CurseForge.

## Dev channel: install once, update on every start

The game checks this pack each time it starts and downloads anything new, so you never install updates by hand.

You need [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest) from its releases page.

### Prism Launcher (recommended)

1. **Add Instance** → Minecraft **1.21.1** → Mod loader **Fabric 0.20.1** → **OK**.
2. Right-click the instance → **Folder**, open `.minecraft` (start the instance once if it's missing), and put `packwiz-installer-bootstrap.jar` there.
3. Right-click the instance → **Edit** → **Settings** → **Custom commands**. Tick it and set **Pre-launch command** to:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/PixelmonChampion/PokeFrontiersModPack/dev/pack.toml
   ```

4. Launch. A small window downloads the mods, then the game starts.

### Modrinth App

1. **Create** a profile: Minecraft **1.21.1**, **Fabric**, loader **0.20.1**.
2. Open the profile's folder and put `packwiz-installer-bootstrap.jar` there.
3. Profile **Settings** → **Launch hooks** → **Pre-launch**:

   ```
   java -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/PixelmonChampion/PokeFrontiersModPack/dev/pack.toml
   ```

4. Launch.

The CurseForge app can't run a pre-launch command, so use Prism or the Modrinth App for the dev channel.

## For the team

- The pack is kept with [packwiz](https://packwiz.infra.link/). Each mod is a small `.pw.toml` file in `mods/` with its Modrinth and CurseForge ids.
- `mods/pokefrontiers.jar` is updated automatically from the code repo whenever the PokéFrontiers mod changes on `dev`.
- Build a Modrinth pack with `packwiz modrinth export`, and a CurseForge pack with `packwiz curseforge export`.
