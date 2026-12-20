# Runbook

How to set up, change, publish and recover the pack. For *why* something is configured the way it is, see [decisions.md](decisions.md).

The mod list lives in `mods/*.pw.toml`, which is the source of truth. There is no hand-written mod list. Each change's reason goes in its **commit message**.

## Daily workflow

Every change follows this cycle:

1. Open a branch

    ```bash
    git switch -c <new-branch-name>
    ```

2. Make the change (see [Editing the pack](#editing-the-pack))

3. Refresh, commit and push

    ```bash
    packwiz refresh
    git add .
    git commit -m "<what changed and why>"
    git push origin <branch-name>
    ```

4. Merge onto `main`, then restart the server container so it fetches the pack

    ```bash
    git switch main
    git pull origin main
    git merge <branch-name>
    git push origin main
    ```

>**Both the server and the clients follow `main`, so `main` is both the test branch and the live branch. A separate `test` branch and test server is an open task (see decisions.md). Until then, test risky changes in a single-player copy of the pack first.**

>**Run `packwiz refresh` after ANY change to pack files (everything except `/docs`, `README.md` and the helper script, which `.packwizignore` excludes). Commit both `index.toml` and `pack.toml`: `pack.toml` stores the index's hash.**

>**Line endings: always normalize to LF *before* `packwiz refresh`, then commit. `.gitattributes` forces LF in the repo, but on Windows your working copy may still be CRLF. If refresh hashes the CRLF copy while Git commits the LF copy, clients see "Invalid mod file hash". Find affected files with `git ls-files --eol` (look for `i/lf` paired with `w/crlf`). A "CRLF will be replaced by LF" warning on `git add` is only a warning.**

## Editing the pack

### Adding a mod

```bash
packwiz mr add <mod-slug>
```

- `mr` searches Modrinth. Use `cf` for CurseForge (some CurseForge mods block third-party downloads, so prefer Modrinth).
- You can use search text in quotes instead of a slug: `packwiz mr add "mod name"`.
- Check the new `.pw.toml`'s `side` field. Client-only mods should say `side = "client"`; mods added from CurseForge may default to `both`.

### Removing a mod

```bash
packwiz remove <mod-name>
```

### Updating mods

Single mod:

```bash
packwiz update <mod-name>
```

All mods:

```bash
packwiz update --all
```

- Commit first, so `git diff` shows exactly what changed and `git checkout .` undoes a bad update.
- Packwiz has no dry-run flag. To preview, run `packwiz update --all` and answer **n** at the confirmation prompt.
- Update Create and its addons together, since a mismatched pair can crash on launch.
- **Updating terrain generation mods (Tectonic, Terralith, Nullscape, structure mods) can cause seams in already-generated terrain. Update them deliberately, not as part of `--all`.**
- If a new version breaks something, pin the mod so `--all` skips it: `packwiz pin <mod-name>` (reverse with `packwiz unpin <mod-name>`).

### Enabling and disabling a mod

Move its `.pw.toml` between `mods/` and `disabled_mods/`, then refresh, commit and push:

```bash
git mv mods/<mod>.pw.toml disabled_mods/
packwiz refresh
```

### Editing config files

>**Make all config changes in the pack's `/config` files. packwiz replaces the copy on the server and on clients only when the pack's version of that file has changed. Until then, edits made in game stay, so a player's settings can drift from the pack. When the file does change, the whole file is replaced and those edits are lost.**

- packwiz doesn't generate config files. Copy the file from the server's `config` folder into the pack first, then edit it.
- **Don't change a mod's settings through its in-game menu while connected to the server.** Create: Jetpack crashed the server doing this (the menu tried to sync the change using a server-only method). Edit the file in the pack instead.
- Some mods save in-game edits to `config/`, some to the world's `serverconfig/`, some into the world's `datapacks/`. Sort `/config` by date modified to find out which.
- Record *why* in the commit message. Only settings with a non-obvious reason go in decisions.md.

### Datapacks

Vanilla only reads datapacks from a world's save folder, not from the pack. Paxi loads datapacks from `config/paxi/datapacks/` for every world. Loaded packs appear in pink in `/datapack list`. Paxi needs YUNG's API.

Overrides should contain only the files that changed, not copies of the mod's whole datapack, so mod updates don't leave stale copies behind.

## Server

### Docker (Unraid)

Image `itzg/minecraft-server:java21` from Community Apps. Main settings:

- `TYPE=NEOFORGE`, `VERSION=1.21.1`, `EULA=TRUE`
- `PACKWIZ_URL=https://raw.githubusercontent.com/Joey-Schmoe/SchmoeCraft/main/pack.toml`. It must be the **raw** URL, not the `/blob/` page. The pack is downloaded or updated automatically on every start.
- `MEMORY`: set to `8G` at setup, may have changed since (see [To verify](#to-verify)).
- `LEVEL_TYPE`: **leave blank** (default world). Tectonic removes the Amplified and Large Biomes presets. The BetterX world type that an earlier setup used is gone along with BetterNether.
- The world folder is `schmoecraft`. Changing `LEVEL` creates a new world and keeps the old one.
- Whitelist is on. Players join through Tailscale (share the Minecraft node with players, not the whole tailnet).
- Only one container per data folder. Two containers sharing a folder will corrupt each other.
- Keep the container off when not in use.

GitHub's raw URLs cache for a few minutes. If the server doesn't see a push, or a hash error appears right after one, wait about 5 minutes before assuming something is broken. For testing, use a commit-pinned raw URL.

### Dedicated server (no Docker)

```bash
java -jar packwiz-installer-bootstrap.jar -g -s server <pack-url>
```

- `-g` runs without a graphical window.
- `-s server` installs only the mods marked for the server side.

### Console

In the Unraid Docker tab, open the container's **Console** and run:

```bash
rcon-cli
```

Commands go in without the leading slash (`chunky progress`, `whitelist list`, `op <name>`). Exit with `exit` or Ctrl+C.

## Client

Prism Launcher.

1. Create a new instance: Minecraft 1.21.1, NeoForge 21.1.265, Java 21, 6-8 GB of RAM.
2. Download [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap) into the instance's `.minecraft` folder.
3. Edit -> Settings -> Custom Commands -> Pre-launch command:

    ```text
    "$INST_JAVA" -jar packwiz-installer-bootstrap.jar <pack-url>
    ```

## World generation and pregeneration

>**Chunky and Distant Horizons (DH) must never both be active when the server starts. It crashes with a fatal "Chunky is not loaded" error (a known DH 3.3.x issue).**

>**Pregeneration locks in whatever generation-affecting mods existed when each chunk was made. Finish the mod list and world-gen config first, then back up, then pregenerate with no players online.**

The pregeneration tool is an **open decision** (see decisions.md). Chunky is currently in `disabled_mods/` and DH is active. Both methods are below.

### Option A: Chunky

1. Swap the mods: move `chunky.pw.toml` into `mods/` and DH into `disabled_mods/`, then refresh, commit, push and restart.
2. In `rcon-cli`:

    ```text
    chunky world <world>
    chunky center <x> <z>
    chunky radius <radius-in-blocks>
    chunky start
    ```

3. Follow progress with `docker logs -f <container-name>`.
4. When finished, swap back.

Chunky runs long. A 10,000-block radius hit a watchdog timeout at about 97%. Run in stages (5,000, then 7,500, then 10,000) or temporarily set `MAX_TICK_TIME=-1` on the container.

Don't sprint-fly while Chunky runs. It causes chunk pop-in and "moving too fast" rubber-banding that looks like a performance problem but isn't.

### Option B: Distant Horizons' own pregenerator

No mod swap needed. DH's radius is in **chunks**: divide Chunky's block radius by 16.

```text
dh pregen start <dimension> <x> <z> <radius-in-chunks>
dh pregen status
dh pregen stop
```

- Example syntax from a past session: `dh pregen start minecraft:overworld 0 0 157`. Confirm the argument format with tab completion.
- There is no pause or resume, only stop and restart.
- If converting an area Chunky already generated, match Chunky's actual center (`chunky selection`), not `0 0`. Chunky's square and DH's circle can leave gaps at the corners.
- DH's `distantGeneratorMode` decides whether it generates new terrain for any gaps or only converts existing chunks. Check the exact value names in DH's config.
- `/dh config common.threadPreset I_PAID_FOR_THE_WHOLE_CPU` maximizes generation speed. Set it back to a lighter preset once players are online.

## Backups and restore

**What is running:** the Simple Backups mod keeps three rotating backups in `simplebackups/` in the server folder. Before large changes, download a copy yourself.

**Prepared but not enabled:** a remote backup (copy to the SMB share). It stays off until it can be guaranteed to run only while the server is stopped, because backing up a live world can capture files mid-write.

**Restoring from a backup:**

1. Stop the container.
2. Extract the backup zip over the world folder (work on a copy first if unsure).
3. Fix ownership of the restored files to the container's user and group. Files restored from the Unraid terminal as root stay root-owned otherwise.
4. If Distant Horizons complains about its database, delete it and let it regenerate. It can be corrupted when a backup captures it mid-write.
5. Keep the broken world folder for bug reports and as a fallback.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Server crashes on startup with "Chunky is not loaded" | Chunky and Distant Horizons both active | Disable one (see [World generation](#world-generation-and-pregeneration)). |
| Pack fails to download; "Invalid mod file hash" | CRLF/LF mismatch, or GitHub's raw cache lagging after a push | Run `git add --renormalize .`, then `packwiz refresh`, commit and push. If the hashes already match, wait about 5 minutes. |
| `.packwizignore` appears to be ignored | It only takes effect when `packwiz refresh` runs directly, not through a wrapper that fails | Run `packwiz refresh` in the pack folder, confirm the file is gone from `index.toml`, commit `index.toml` and `pack.toml`. |
| Watchdog shutdown during Chunky pregen | Chunky ran a tick past `max-tick-time` | Run pregen in stages, or temporarily set `MAX_TICK_TIME=-1`. |
| Server crash: NullPointerException in Create's contraption collision (`mf.axis` is null) | Known Create 6.0.10 bug, fixed in an unreleased Create PR (planned for 6.0.11) | The Create Collision Crashfix mod is in the pack. **Remove it when Create 6.0.11 is released.** |
| Server crash right after saving a mod's settings in-game | In-game config sync used a server-only method (seen with Create: Jetpack) | Edit the config file in the pack. See [Editing config files](#editing-config-files). |
| Create recipes missing from EMI | EMI alone doesn't show Create's machine recipes | EMI for Create (client-side) is installed. Don't run JEI alongside EMI. |

## Reference

```bash
# Repair line endings
git add --renormalize .

# Show how Git sees line endings per file
git ls-files --eol

# Pack helper script (packwiz-refresh.ps1): just runs
packwiz refresh
```

## To verify

Delete this section once confirmed.

- Container `MEMORY`, `SIMULATION_DISTANCE` and Aikar flags. A past session recommended `SIMULATION_DISTANCE` of about 6 and `USE_AIKAR_FLAGS=TRUE`. It was never confirmed whether they were applied. Performance work is tracked in decisions.md.
- Container UID/GID. Files written by the running server are owned by `joey:1000`, which suggests it runs as 1000:1000, not the 99:100 from the original setup. Confirm the numbers with `ls -lhn` or `id` inside the container.
- Whether `minecraft-test` (the original empty test server) still exists.
