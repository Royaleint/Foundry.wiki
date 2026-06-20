# Foundry.Settings

Part of the [Foundry](Home) API reference.

> New to WoW addons? [Start here →](Getting-Started)

Foundry.Settings is a thin bridge over Blizzard's options-panel registration
surface. It encapsulates the dual-path register idiom — modern `Settings.*`
API on current clients, `InterfaceOptions_AddCategory` as a forward-compat
fallback — so you call one factory and get a controller that handles both
paths. It is not a widget factory, not an options framework, and not a
SavedVariables owner. You build and populate your panel frame; Foundry owns
only the registration and the resulting Blizzard category object.

> **API version:** Foundry.Settings is API version 1. Assert it with
> `F:RequireModule("Settings", 1)` if your addon needs the module present at a
> minimum version. (This is the module's version; the library as a whole is
> `F.API_VERSION`.)

---

## 1. Mission

The registration idiom every addon needs looks the same everywhere: try the
modern `Settings.RegisterCanvasLayoutCategory` + `Settings.RegisterAddOnCategory`
pair, fall back to `InterfaceOptions_AddCategory` if the modern surface is
absent, and store the resulting category for later. Both paths are pcall-sensitive
and easy to get subtly wrong (wrong registration order, re-calling
`RegisterAddOnCategory` for subcategories, double-registration from multiple
callsites). Foundry.Settings encapsulates that idiom into a single factory so
you write it once and it is tested, validated, and correct.

What the module does: registration, path selection, the duplicate-refusal
registry, and a clean `:Open()` for the category you registered.

What the module does not do: create frames, lay out controls, own
SavedVariables, provide localization, manage profiles, or wire `OnCommit` /
`OnDefault` / `OnRefresh` callbacks. Those all stay on your panel frame, where
Blizzard designed them to live.

---

## 2. `F.Settings:New(config)` — the factory

```lua
local F = _G.Foundry_1_0

local panel = CreateFrame("Frame", "MyAddonSettingsPanel")
panel.name = "My Addon"

local settings = F.Settings:New({
    title  = "My Addon",   -- required: player-facing category title
    frame  = panel,        -- required: the panel frame to register
    parent = nil,          -- optional: parent Settings controller (subcategory), or nil
    name   = "My Addon",   -- optional: duplicate-refusal key (defaults to title)
})
```

`:New` returns a controller object. The controller owns the registered Blizzard
category and the `name` key in Foundry's live-registry. No event frame is
created; Settings registers no WoW engine events.

### Config fields

| Field | Type | Required | Meaning |
|---|---|---|---|
| `title` | non-empty string | yes | Player-facing category title. Passed as the second argument to `Settings.RegisterCanvasLayoutCategory` (modern). On the legacy path, `InterfaceOptions_AddCategory` reads the sidebar label from `frame.name`, which the caller must set on the frame before passing it — Foundry does not write `frame.name` from `title`. |
| `frame` | frame | yes | Your panel frame. Foundry registers it but does not create or mutate it. Must be a table with a `GetObjectType` method (i.e. a real frame). |
| `parent` | Foundry.Settings controller or nil | no | When a live (non-destroyed) Settings controller is supplied, Foundry registers a subcategory under it. See §5. |
| `name` | non-empty string | no | The duplicate-refusal key stored in Foundry's module-level live registry. Defaults to `title` when omitted. Freed when the controller is `:Destroy()`-ed. |

### Atomic validation

Validation is atomic. `:New` inspects every field before calling any Blizzard
API. If any field is invalid, Foundry calls `F:RaiseDevError(...)` with a
`"Settings:New: ..."` prefix and returns without registering anything. Prior
registrations by other controllers are never touched.

Validation order:

1. `title` — must be a non-empty string.
2. `frame` — must be a table that has `GetObjectType` (i.e. a real WoW frame).
3. `parent` — if supplied, must be a live (non-destroyed) Foundry.Settings controller; nil is also accepted.
4. Duplicate-key check — if the resolved `name` (defaulting to `title`) already belongs to a live controller, the call is refused.

### Duplicate-refusal registry

Foundry keeps a module-level table of all `name` keys owned by live controllers.
A second `:New` with a key already in that table is refused and leaves existing
registrations untouched. The key is freed only when `:Destroy()` is called on the
controller that owns it. The registry persists for the module's lifetime and is
not cleared per-event or per-session; this matches the persistent `ownedNames`
approach used in Foundry.Lifecycle.

---

## 3. Path selection

Foundry selects the registration path by feature detection, not version checks
or pcall:

```lua
local function hasModernSettings()
    return type(_G.Settings) == "table"
        and type(_G.Settings.RegisterCanvasLayoutCategory) == "function"
        and type(_G.Settings.RegisterAddOnCategory) == "function"
end
```

**Modern path** (when `hasModernSettings()` is true):

For a root controller (`parent` is nil):

```lua
local category, layout = Settings.RegisterCanvasLayoutCategory(frame, title)
Settings.RegisterAddOnCategory(category)
```

`Settings.RegisterAddOnCategory` is called **once for the root only**. The
`layout` return value is discarded by Foundry and is **not** stored on the
controller or exposed via `:GetNativeHandles()`. If you need the `layout` anchor
(for pinning controls to the canvas), call `Settings.RegisterCanvasLayoutCategory`
yourself and capture its return values directly — Foundry.Settings does not
surface this. The layout anchor pattern is outside Foundry.Settings' scope.

For a child controller (`parent` is a live Settings controller):

```lua
local subcategory, subcategoryLayout =
    Settings.RegisterCanvasLayoutSubcategory(parent._category, frame, title)
```

`Settings.RegisterAddOnCategory` is **not** called again for the child.

**Legacy path** (modern absent, `InterfaceOptions_AddCategory` is a function):

```lua
InterfaceOptions_AddCategory(frame)
```

The function reads `frame.name` for the sidebar label. Called the same way for
both root and child (legacy does not support visual parent-nesting; a child
registers as a sibling).

**Neither present:** `F:RaiseDevError("Settings:New: no supported options-registration API on this client")` — registration is refused. Foundry does not silently no-op.

**Error strategy:** feature detection handles the *absence* case. If the chosen
path is present but the call itself errors, Foundry lets the error surface rather
than wrapping in a blanket pcall. This matches the Foundry house style: fail
loudly in dev builds so real Blizzard errors are not swallowed.

> **§3.1 note — legacy path:** On all currently-runnable supported flavors
> (Classic Era 1.15.x, Pandaria Classic 5.5.x, Retail), `InterfaceOptions_AddCategory`
> is nil. The modern `Settings` path is used exclusively on every client you can
> actually run today. The legacy branch in Foundry.Settings is forward-compatibility
> insurance only — it is covered by the headless test stub and has no in-game
> Gate-2 verification path.

---

## 4. Controller methods

Every method refuses on a destroyed controller with
`F:RaiseDevError("Settings:<Method> called on a destroyed controller")`.

### `:Open()`

Opens the Blizzard settings panel to this controller's category.

**Modern path:**

```lua
Settings.OpenToCategory(self._category:GetID())
```

`categoryID` is a number obtained from `category:GetID()`. The category object
is not passed directly. This call is taint-safe from an insecure `OnClick`
handler — Blizzard's own XML callers use it directly. No `C_Timer.After`
defer is needed.

**Legacy path:**

```lua
InterfaceOptionsFrame:OpenToCategory(self._frame)
InterfaceOptionsFrame:OpenToCategory(self._frame)  -- called twice
```

Called twice to absorb the first-call quirk where `InterfaceAddOnsList_Update`
has not run and the initial call does not scroll to the category.

**Neither path available:** returns `false, "unsupported-open"`. This branch is
defensive dead code — `:New` refuses construction (via `F:RaiseDevError`) when
neither API is present, so a live controller always has a valid `mode` and this
path cannot fire in practice.

### `:GetCategoryID()`

Returns the numeric category ID usable with `Settings.OpenToCategory`.

- **Modern (root or child):** `self._category:GetID()` → number. Both root and
  child category objects expose `:GetID()` with the same contract (confirmed
  in-game: a subcategory object returns a number, e.g. `35`).
- **Legacy:** returns nil (no equivalent numeric ID exists on the legacy surface).

### `:GetNativeHandles()`

Returns a fresh table containing the live Blizzard objects this controller owns.
A fresh table is returned on every call; mutating the returned table does not
corrupt controller state. The Blizzard objects inside are live references.

| Key | Value |
|---|---|
| `frame` | The registered panel frame (the frame you passed to `:New`). |
| `category` | The Blizzard category or subcategory object (modern); nil on legacy. |
| `categoryID` | `category:GetID()` as a number (modern); nil on legacy. |
| `mode` | `"settings"` (modern path) or `"interface-options"` (legacy path). |

Use this when you need to reach a Blizzard object Foundry.Settings does not
wrap — for example to hand the `category` to another API that expects it
directly. Note: the `layout` anchor returned by `RegisterCanvasLayoutCategory`
is discarded by Foundry and is not reachable through this method; see §8 and
§3 for the correct approach to that case. Called on a destroyed controller,
`:GetNativeHandles` refuses like every other post-Destroy call and returns nil.

### `:Destroy()`

Marks the controller destroyed, frees the duplicate-refusal key from Foundry's
live registry, and releases internal references. Idempotent: a second
`:Destroy()` is a no-op.

`:Destroy()` does **not** promise to unregister the Blizzard category. Blizzard
provides no reliable unregister API for addon categories; the category remains
visible in the Settings panel after Destroy. The point of `:Destroy()` is
freeing Foundry's bookkeeping (the duplicate-refusal key, the controller
references) and preventing the destroyed controller from quietly half-working
via post-Destroy method calls.

---

## 5. Subcategories

Pass a live Settings controller as `parent` to register a subcategory:

```lua
local rootSettings = F.Settings:New({
    title = "My Addon",
    frame = rootPanel,
})

local subSettings = F.Settings:New({
    title  = "Advanced",
    frame  = advancedPanel,
    parent = rootSettings,   -- registers as a child of rootSettings
    name   = "My Addon.Advanced",
})
```

**Modern path:** Foundry calls
`Settings.RegisterCanvasLayoutSubcategory(rootSettings._category, advancedPanel, "Advanced")`,
which returns a subcategory object with a `:GetID()` method. This was confirmed
in-game (Gate 3 Q1): the return value is a table with `:GetID()` → number,
identical in contract to the root category object. `Settings.RegisterAddOnCategory`
is not called again for the child.

**Legacy path:** Foundry calls `InterfaceOptions_AddCategory(advancedPanel)` —
the same as a root registration. Legacy does not support visual parent-child
nesting; the child appears as a sibling in the sidebar.

**Validation:** the `parent` field must be a live (non-destroyed) Settings
controller. Passing a destroyed controller, or any other value that is not a
Foundry.Settings controller, is rejected atomically.

**Child methods:** `:Open()`, `:GetCategoryID()`, `:GetNativeHandles()`, and
`:Destroy()` all work on child controllers with the same contracts as root
controllers. On modern, `:GetCategoryID()` returns the child's own numeric ID;
`:Open()` calls `Settings.OpenToCategory(childCategory:GetID())`.

---

## 6. Teardown

```lua
settings:Destroy()
```

`:Destroy()` is the right call when you want deterministic cleanup of Foundry's
bookkeeping — for example when a feature module is disabled, or in tests that
create and tear down controllers. What it guarantees:

- The controller is marked destroyed; all further method calls are refused.
- The `name` key is freed from Foundry's duplicate-refusal registry, so the same
  name can be registered again by a new controller.
- Internal references to the frame and category object are released.

What it does not guarantee:

- The Blizzard category is not unregistered. Blizzard provides no reliable API
  to remove an addon category from the Settings panel; the entry remains visible
  for the session. If you need the panel entry gone, you are in territory Foundry
  cannot help with — file a request or use `:GetNativeHandles()` to reach the raw
  object and experiment.

If you simply drop your reference to the controller without calling `:Destroy()`,
Lua's garbage collector reclaims the controller table, but the duplicate-refusal
key stays live in Foundry's registry until the module is unloaded or `:Destroy()`
is explicitly called. For long-lived root registrations (the common case), this
is not an issue — you register once and keep the controller for the session.

---

## 7. Worked example

### Modern client (the common case)

Build your panel frame as you normally would. Call `:New` once from your addon's
`OnInitialize`. Store the controller. Drive `:Open()` from your button.

```lua
local F = _G.Foundry_1_0

local OptionsPanel = {}

function OptionsPanel:Initialize()
    -- Build the stub panel that appears in the Settings sidebar.
    -- The panel itself is just a redirect button; your real options
    -- frame is a separate, standalone frame.
    local panel = CreateFrame("Frame", "MyAddonSettingsPanel")
    panel.name = "My Addon"

    local label = panel:CreateFontString(nil, "ARTWORK", "GameFontNormalLarge")
    label:SetPoint("TOPLEFT", panel, "TOPLEFT", 16, -16)
    label:SetText("My Addon")

    local button = CreateFrame("Button", nil, panel, "UIPanelButtonTemplate")
    button:SetSize(190, 24)
    button:SetPoint("TOPLEFT", label, "BOTTOMLEFT", 0, -16)
    button:SetText("Open My Addon Options")
    button:SetScript("OnClick", function()
        OptionsPanel:Open()
    end)

    -- Register with Blizzard via Foundry.Settings.
    self.settings = F.Settings:New({
        title = "My Addon",
        frame = panel,
    })
end

function OptionsPanel:Open()
    -- Show your real options frame. The Blizzard Settings panel stays
    -- open in the background; Esc will dismiss it. If you want to open
    -- directly to the Blizzard category instead, call:
    --   self.settings:Open()
    -- Replace `myRealOptionsFrame` with a reference to your actual frame.
    myRealOptionsFrame:Show()
end
```

Call `OptionsPanel:Initialize()` from your lifecycle `OnInitialize`. Do not
call it at file scope — `CreateFrame` and `Settings.*` must not be called at
parse time.

### Adding a subcategory

```lua
local advPanel = CreateFrame("Frame", "MyAddonAdvancedSettingsPanel")
advPanel.name = "Advanced"

local label = advPanel:CreateFontString(nil, "ARTWORK", "GameFontNormalLarge")
label:SetPoint("TOPLEFT", advPanel, "TOPLEFT", 16, -16)
label:SetText("My Addon — Advanced")

self.advancedSettings = F.Settings:New({
    title  = "Advanced",
    frame  = advPanel,
    parent = self.settings,        -- child of the root controller above
    name   = "My Addon.Advanced",  -- distinct duplicate-refusal key
})
```

On modern clients, `advPanel` appears nested under "My Addon" in the Settings
sidebar. On legacy clients (see the §3.1 note in §3), it appears as a sibling.

---

## 8. What Foundry.Settings does not do

- **Widget and control helpers.** Checkboxes, dropdowns, sliders, and other
  controls are not provided. Build your panel frame with whatever approach you
  use for other frames. Foundry does not create or lay out panel content.
- **`OnCommit`, `OnDefault`, `OnRefresh` wiring.** Blizzard calls these optional
  methods on your panel frame when the user applies, defaults, or shows the
  category. Wire them directly on your frame before passing it to `:New`; Foundry
  does not intercept or proxy them.
- **SavedVariables.** Foundry.Settings owns no saved data. User settings
  persistence is Foundry.DB's domain, not Settings'.
- **Profile management.** Switching profiles, per-character vs global data, reset
  to defaults — all of this lives in your DB layer, not in Settings.
- **Localization.** The `title` you pass is your responsibility. Foundry passes
  it to Blizzard verbatim.
- **AceConfig compatibility.** Foundry.Settings does not consume AceConfig tables
  or auto-generate controls from a config definition. If you use AceConfig-3.0,
  keep using it; Foundry.Settings can co-exist (you would pass your AceConfig
  panel frame to `:New`, not replace AceConfig).
- **The `layout` / `subcategoryLayout` anchor objects.** `Settings.RegisterCanvasLayoutCategory`
  returns two values: `category, layout`. Foundry stores `category` and discards
  `layout`. The `layout` anchor is not held by the controller and cannot be
  reached through `:GetNativeHandles()`. If you need the layout anchor (for
  pinning controls to the canvas), call `Settings.RegisterCanvasLayoutCategory`
  yourself and capture both return values directly — or file a feature request
  to have Foundry.Settings expose this.
- **Silent fallback.** If neither `Settings.*` nor `InterfaceOptions_AddCategory`
  is present, Foundry refuses loudly rather than registering nothing silently.

---

## 9. Escape hatch: `GetNativeHandles()`

When you need a Blizzard object that Foundry.Settings does not expose through its
own API, drop to the native surface without removing the controller:

```lua
local handles = settings:GetNativeHandles()
-- handles.frame       == your panel frame
-- handles.category    == the Blizzard category/subcategory object (nil on legacy)
-- handles.categoryID  == category:GetID() as a number (nil on legacy)
-- handles.mode        == "settings" or "interface-options"
```

The returned table is a **fresh table** on every call. Mutating it does not
affect the controller. The objects inside (`frame`, `category`) are live
references to the real Blizzard objects; reading or calling methods on them does
reach the live state.

Common reasons to use this:

- You need the `category` object to pass to a third-party API that expects it
  directly (e.g. a settings-layout library).
- You want to call `Settings.OpenToCategory(handles.categoryID)` yourself rather
  than going through `:Open()`.
- You want to inspect `handles.mode` at runtime to branch on modern vs legacy.

If you find yourself reaching into native handles to work around a missing
controller method, that is a signal the missing method belongs in Foundry.Settings.
File a feature request instead of building a permanent workaround on top of the
escape hatch.

Called on a destroyed controller, `:GetNativeHandles` refuses like every other
post-Destroy call and returns nil.
