# Contributing to Vanilla Reimagined

Thanks for helping out! Bug reports, mod suggestions and pull requests are all welcome — open an [issue](https://github.com/BX-Team/Vanilla-Reimagined/issues) or talk to us on [Discord](https://discord.gg/qNyybSSPm5).

This guide explains how the modpack is built and how to change it.

## What is Riven?

[Riven](https://github.com/BX-Team/Riven) is our Minecraft launcher and modpack toolkit. Besides launching the game, it is the tool we use to author this pack — it replaces packwiz.

The whole pack is described by one file, `riven.json`: Minecraft and Fabric versions, and every mod with its exact version, file hashes and download URL. Riven resolves dependencies, checks for conflicts and exports the pack to `.mrpack`, which is what we publish on Modrinth.

> [!IMPORTANT]
> `riven.json` is never edited by hand. Change it through the `riven` CLI or the launcher's developer mode, so hashes, dependencies and formatting stay correct.

## Getting Riven

Download the launcher from the [Riven releases](https://github.com/BX-Team/Riven/releases/latest) (Windows, macOS, Linux), or run it with Nix:

```bash
nix run --accept-flake-config github:BX-Team/Riven
```

The same `riven` binary is both the launcher (no arguments) and the CLI (with a subcommand). Full documentation is at [bxteam.org/docs/riven](https://bxteam.org/docs/riven).

## Repository layout

```
riven.json            the pack: versions and every mod
overrides/            config files shipped with the pack (when there are any)
  common/             for client and server
  client/             client only, e.g. config/sodium-options.json
  server/             server only
assets/               README images
.github/workflows/    publishing to Modrinth
```

`.riven/` (cache), `dist/` and `exports/` are build output and are not committed.

## Working with the pack

Run these from the repository root.

### Look around

```bash
riven list              # every mod; [client] = client only, (dependency) = pulled in by another mod
riven list --tree       # the mods we chose, with what they require
riven list --outdated   # mods that have a newer compatible version
riven why sodium        # which mods need this one
riven check             # missing dependencies, conflicts, wrong loader
```

### Add a mod

```bash
riven add zoomify                 # Modrinth slug, project id or a search query
riven add zoomify --side client   # set where it is installed: client, server or both
```

Dependencies are added automatically. Mods should come from Modrinth whenever possible; Riven also accepts a GitHub repository, a direct file URL or a local file.

### Remove a mod

```bash
riven remove zoomify    # also removes dependencies nothing else needs
```

### Update mods

```bash
riven update --dry-run   # preview what would change
riven update             # update everything that is not pinned
riven update sodium      # update one mod
riven pin sodium         # keep a mod at its current version
riven unpin sodium
```

### Change configs

Default configs live in `overrides/`. Most configs in this pack are client-side, so they go to `overrides/client/` with the same path they have in the game directory, for example `overrides/client/config/sodium-options.json`.

The easiest way to produce them is to play with the pack, tweak the settings in game and copy the resulting files from the instance's `config/` folder. The launcher's developer mode can do this for you (see below).

### Developer mode in the launcher

Everything above is also available in the launcher: **Settings → Advanced → Developer mode**, then open this repository with the `</>` button. You get the mod table with add/update/remove, the dependency tree, a config editor for `overrides/`, git, and a **test instance** that runs the pack exactly as it is in your working copy — and can pull changed configs back into `overrides/`.

### Test your changes

Always run `riven check` before committing. To play the pack, either start the test instance from developer mode, or export it and import the file into any launcher:

```bash
riven export mrpack     # writes exports/vanilla-reimagined-<version>.mrpack
```

## Pull requests

- Keep one logical change per PR (e.g. "add Zoomify" or "update configs for Sodium").
- Commit `riven.json` together with any `overrides/` it relates to.
- Explain why a mod is added or removed — what it improves, and that it works with the rest of the pack.
- Don't bump the pack version; maintainers do that on release.

## Versioning

The version format is `<MC version>-x.y.z`:

- `x` — mod list revision (a mod was added or removed)
- `y` — config revision (a default config was changed)
- `z` — mods were updated, nothing else changed

With every new Minecraft version `x.y.z` resets to `1.0.0`.

## Releasing (maintainers)

1. Set the new version. Because of the `<MC version>-` prefix, pass it explicitly:

   ```bash
   riven bump 26.3-1.0.1
   ```

2. Commit with a message that starts with `release:`. The commit body becomes the changelog on Modrinth and GitHub:

   ```
   release: 26.3-1.0.1

   Updated Sodium and Iris.
   ```

3. Push to `master`. The [Publish Modpack](.github/workflows/publish.yml) workflow runs `riven check`, exports `Vanilla Reimagined-<version>.mrpack`, and publishes it to [Modrinth](https://modrinth.com/modpack/vred) and as a GitHub release.

### Moving to a new Minecraft version

Riven does not have a command for this yet. Until it does, this is the one case where `riven.json` is edited by hand: change `minecraft`, `loader.version` (the Fabric Loader build) and, if the new version needs it, `java.major`. Then:

```bash
riven update            # move every mod to a build for the new version
riven check
riven bump <MC version>-1.0.0
```

`riven update` stops at the first mod that has no build for the new version and names it. Remove or replace that mod (`riven remove <id>`) and run `riven update` again.
