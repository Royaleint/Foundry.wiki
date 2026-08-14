# Packaging Foundry With Your Addon

Part of the [Foundry](Home) API reference.

Foundry supports two release patterns:

- **CurseForge dependency**: CurseForge installs `Foundry-1.0` beside your addon.
- **Embedded copy**: your addon package includes Foundry under `Libs\Foundry-1.0`.

Most dual-platform addons should use one shared `.toc` and let platform metadata
decide how Foundry is delivered.

---

## Recommended Shared TOC

Use `OptionalDeps`, not `Dependencies`, in your addon `.toc`:

```toc
## Interface: 120100
## Title: MyAddon
## Version: @project-version@
## OptionalDeps: Foundry-1.0
## SavedVariables: MyAddonDB

embeds.xml
Core.lua
```

Why `OptionalDeps`?

- If standalone `Foundry-1.0` is installed, WoW loads it before your addon.
- If your package embeds Foundry, `embeds.xml` loads the embedded copy.
- If both exist, the first compatible copy owns `_G.Foundry_1_0`; later copies
  stand down.

Do not use `## Dependencies: Foundry-1.0` in a shared dual-platform TOC unless
every release channel guarantees standalone Foundry is installed separately.

---

## CurseForge: Require Standalone Foundry

On CurseForge, keep Foundry as a real required dependency in `.pkgmeta`:

```yaml
required-dependencies:
  - foundry
```

That tells CurseForge to install Foundry beside your addon.

Your addon code still accesses Foundry the same way:

```lua
local F = _G.Foundry_1_0
if not F then
    error("MyAddon requires Foundry-1.0. Please install or enable it.")
end
```

---

## Wago Or Embedded Builds

For embedded builds, include Foundry in your package:

```text
MyAddon/
  MyAddon.toc
  embeds.xml
  Core.lua
  Libs/
    Foundry-1.0/
      Foundry-1.0.xml
      Foundry.lua
      LICENSE
      Modules/
        Commands.lua
        Events.lua
        Lifecycle.lua
        DB.lua
        List.lua
        Settings.lua
        Tooltip.lua
        Menu.lua
```

Your `embeds.xml` loads Foundry before your addon code. If your pinned Foundry
tag contains `Foundry-1.0.xml`, use the manifest:

```xml
<Ui xmlns="http://www.blizzard.com/wow/ui/">
  <Include file="Libs\Foundry-1.0\Foundry-1.0.xml"/>
</Ui>
```

The manifest carries Foundry's runtime load order, so consumers do not need to
hand-maintain the module list.

Use the explicit script list only when embedding an older Foundry tag that does
not have `Foundry-1.0.xml`, and match it to the module list that tag actually
ships — the list below is the current one:

```xml
<Ui xmlns="http://www.blizzard.com/wow/ui/">
  <Script file="Libs\Foundry-1.0\Foundry.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\Commands.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\Events.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\Lifecycle.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\DB.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\List.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\Settings.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\Tooltip.lua"/>
  <Script file="Libs\Foundry-1.0\Modules\Menu.lua"/>
</Ui>
```

Use `<Script>` for Lua files. Use `<Include>` only for XML files.

---

## What The Manifest Contains

`Foundry-1.0.xml` is a small loader file shipped by Foundry:

```xml
<Ui xmlns="http://www.blizzard.com/wow/ui/">
  <Script file="Foundry.lua"/>
  <Script file="Modules\Commands.lua"/>
  <Script file="Modules\Events.lua"/>
  <Script file="Modules\Lifecycle.lua"/>
  <Script file="Modules\DB.lua"/>
  <Script file="Modules\List.lua"/>
  <Script file="Modules\Settings.lua"/>
  <Script file="Modules\Tooltip.lua"/>
  <Script file="Modules\Menu.lua"/>
</Ui>
```

Those paths are relative to the manifest's own folder. Your addon includes the
manifest; Foundry owns the internal file list — which is exactly why the
`<Include>` form above is preferred over hand-copying this list.

---

## Embedding Foundry As A Packager External

This is the known-good `externals:` block for the BigWigs packager (the one behind
the standard GitHub release actions and CurseForge/Wago packaging):

```yaml
externals:
  Libs/Foundry-1.0:
    url: https://github.com/Royaleint/Foundry
    tag: v1.0.100
```

Pin to a release tag (check [releases](https://github.com/Royaleint/Foundry/releases)
for the current one). Do not embed a moving branch for public releases.

Three things authors commonly trip on:

- **You name the folder, not the repo.** The left-hand key (`Libs/Foundry-1.0:`)
  is the checkout path. A default checkout of the repo would land in `Libs/Foundry`
  (the repository is named `Foundry`, unlike Ace3 repos whose URLs end in
  `AceLocale-3.0`-style names) — the key above is what gives you the conventional
  folder name.
- **The embedded folder name is cosmetic anyway.** Nothing in Foundry keys on the
  `Libs/` subfolder name; WoW only follows the path in your TOC or `embeds.xml`,
  and copy-sharing keys on `_G.Foundry_1_0`. `Libs/Foundry/Foundry-1.0.xml` works
  identically if you prefer it. Only the *standalone addon* folder must be named
  `Foundry-1.0` (see Common Gotchas below).
- **Your zip stays clean automatically.** The packager applies Foundry's own
  `.pkgmeta` ignore list when vendoring it as an external, so the embedded copy is
  just `Foundry.lua`, `Foundry-1.0.xml`, `Modules/`, and `LICENSE` — the repo's
  tests and docs never enter your package.

---

## Common Gotchas

- Use `foundry` as the CurseForge dependency slug.
- Use `<Script>` for `.lua` files.
- Use `<Include>` for Foundry's XML manifest.
- Keep `embeds.xml` before your addon's Lua files in the `.toc`.
- Keep `LICENSE` with embedded Foundry copies.
- Do not call `C_AddOns.LoadAddOn("Foundry-1.0")` from your addon to force-load
  Foundry.
- Do not rename the standalone folder; it should be `Foundry-1.0` (WoW's dependency
  and load-order machinery finds the standalone addon by folder name). The embedded
  `Libs/` subfolder name, by contrast, is cosmetic.
- Your addon still needs its own current `## Interface` value. Foundry's TOC
  does not cover your addon.
