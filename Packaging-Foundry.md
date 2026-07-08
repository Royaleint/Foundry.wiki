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
## Interface: 120007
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

## Example .pkgmeta.wago

If Foundry is pulled as an external for an embedded Wago package:

```yaml
externals:
  Libs/Foundry-1.0:
    url: https://github.com/Royaleint/Foundry
    tag: <foundry-release-tag>

ignore:
  - .git
  - .github
  - .wiki
  - .worktrees
  - Tests
  - Dev
  - Foundry_Dev
  - README.md
  - CHANGELOG.md
```

Pin to a release tag. Do not embed a moving branch for public releases.

---

## Common Gotchas

- Use `foundry` as the CurseForge dependency slug.
- Use `<Script>` for `.lua` files.
- Use `<Include>` for Foundry's XML manifest.
- Keep `embeds.xml` before your addon's Lua files in the `.toc`.
- Keep `LICENSE` with embedded Foundry copies.
- Do not call `C_AddOns.LoadAddOn("Foundry-1.0")` from your addon to force-load
  Foundry.
- Do not rename the standalone folder; it should be `Foundry-1.0`.
- Your addon still needs its own current `## Interface` value. Foundry's TOC
  does not cover your addon.
