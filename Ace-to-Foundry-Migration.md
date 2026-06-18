# Ace-to-Foundry Migration Guide

Part of the [Foundry](Home) API reference.

Foundry is not an Ace3 clone. It replaces the common addon plumbing authors
usually reach for Ace3 to solve: slash commands, WoW events, addon lifecycle,
SavedVariables, and modern scrolling lists.

The goal is a smaller native-first layer, not perfect API compatibility. Migrate
one surface at a time, keep your addon working between steps, and migrate saved
data last.

---

## Before You Start

Make Foundry available before your addon code. For packaging details, see
[Packaging Foundry](Packaging-Foundry).

In Lua, bind the runtime:

```lua
local ADDON_NAME = ...

local F = _G.Foundry_1_0
if not F then
    error("MyAddon requires Foundry-1.0. Please install or enable it.")
end
```

When a module is required, assert the module and API version up front:

```lua
local Commands = F:RequireModule("Commands", 1)
```

Recommended migration order:

1. Commands
2. Events
3. Lifecycle
4. Lists
5. DB

DB is last because SavedVariables mistakes are the easiest way to hurt users.

---

## AceConsole -> Foundry.Commands

Foundry.Commands replaces `RegisterChatCommand`, slash aliases, subcommand
dispatch, generated help, guard checks, and teardown.

It does not replace AceConfig command integration, option-table parsing, or typed
argument parsing.

Full reference: [Foundry.Commands](Foundry-Commands)

### Before

```lua
local MyAddon = LibStub("AceAddon-3.0"):NewAddon("MyAddon", "AceConsole-3.0")

function MyAddon:OnInitialize()
    self:RegisterChatCommand("myaddon", "SlashCommand")
    self:RegisterChatCommand("ma", "SlashCommand")
end

function MyAddon:SlashCommand(input)
    input = input or ""
    local cmd, rest = input:match("^(%S*)%s*(.-)$")
    cmd = (cmd or ""):lower()

    if cmd == "" then
        self:OpenOptions()
    elseif cmd == "debug" then
        self.db.profile.debug = not self.db.profile.debug
        self:Print("Debug " .. tostring(self.db.profile.debug))
    elseif cmd == "scan" then
        self:Scan(rest)
    else
        self:Print("Unknown command.")
    end
end
```

### After

```lua
local Commands = F:RequireModule("Commands", 1)

MyAddon.commands = Commands:New({
    name = "MyAddon",
    slashes = { "/myaddon", "/ma" },
    description = "MyAddon commands.",
    defaultHandler = function()
        MyAddon:OpenOptions()
    end,
    unknownMessage = function(input)
        return "Unknown command: " .. input .. ". Type /myaddon help."
    end,
})

MyAddon.commands:Register({
    name = "debug",
    help = "Toggle debug mode.",
    handler = function()
        MyAddon.db.profile.debug = not MyAddon.db.profile.debug
        print("Debug " .. tostring(MyAddon.db.profile.debug))
    end,
})

MyAddon.commands:Register({
    name = "scan",
    args = "[filter]",
    help = "Run a scan.",
    handler = function(rest)
        MyAddon:Scan(rest)
    end,
})
```

### Gotchas

- `help` is reserved for generated help.
- Subcommand handlers receive the remaining argument string, not `self, input`.
- Foundry refuses duplicate slash names instead of overwriting them.
- Multi-word commands are registered as flat names, for example
  `name = "debug vertical"`.
- If your AceConsole command opened AceConfig options, keep that behavior in the
  handler for now; Foundry.Settings does not exist yet.

---

## AceEvent -> Foundry.Events

Foundry.Events replaces AceEvent's WoW event registration surface:
`RegisterEvent`, `RegisterUnitEvent`, unregistering, and one-shot event
handlers.

It does not replace AceEvent messages, AceComm, CallbackHandler, or your addon's
internal pub/sub bus.

Full reference: [Foundry.Events](Foundry-Events)

### Before

```lua
local MyAddon = LibStub("AceAddon-3.0"):NewAddon("MyAddon", "AceEvent-3.0")

function MyAddon:OnEnable()
    self:RegisterEvent("PLAYER_ENTERING_WORLD", "OnEnteringWorld")
    self:RegisterEvent("BAG_UPDATE_DELAYED")
end

function MyAddon:OnEnteringWorld(event, isInitialLogin, isReload)
    self:Refresh()
end

function MyAddon:BAG_UPDATE_DELAYED(event)
    self:RefreshBags()
end
```

### After

```lua
local Events = F:RequireModule("Events", 1)

MyAddon.events = Events:New("MyAddon")

MyAddon.events:Register("PLAYER_ENTERING_WORLD", function(event, isInitialLogin, isReload)
    MyAddon:Refresh()
end)

MyAddon.events:Register("BAG_UPDATE_DELAYED", function(event)
    MyAddon:RefreshBags()
end)
```

### Gotchas

- Handlers receive `event, ...`; Foundry drops the native frame argument.
- Each controller allows one handler per event. To replace a handler, unregister
  it first.
- Use `RegisterUnit` for unit-filtered events.
- Use `RegisterOnce` for one-shot events.
- If two feature modules both need the same event, prefer one Events controller
  per module, or fan out yourself from a single registered handler.
- If your addon uses `RegisterMessage` / `SendMessage`, keep that system or
  migrate it separately; Foundry.Events is only for WoW frame events.

---

## AceAddon Lifecycle -> Foundry.Lifecycle

Foundry.Lifecycle replaces the common startup handling around `ADDON_LOADED`,
`PLAYER_LOGIN`, and `PLAYER_LOGOUT`.

It does not replace AceAddon modules, runtime enable/disable state, dependency
ordering, or `OnDisable`.

Full reference: [Foundry.Lifecycle](Foundry-Lifecycle)

### Before

```lua
local MyAddon = LibStub("AceAddon-3.0"):NewAddon("MyAddon", "AceEvent-3.0")

function MyAddon:OnInitialize()
    self:InitDB()
end

function MyAddon:OnEnable()
    self:RegisterEvent("PLAYER_ENTERING_WORLD")
    self:BuildUI()
end

function MyAddon:OnDisable()
    self:UnregisterAllEvents()
end
```

### After

```lua
local Lifecycle = F:RequireModule("Lifecycle", 1)

MyAddon = MyAddon or {}
MyAddon.lifecycle = Lifecycle:New(MyAddon, ADDON_NAME)

MyAddon.lifecycle:OnAddonLoaded(function(owner)
    owner:InitDB()
end)

MyAddon.lifecycle:OnLogin(function(owner)
    owner:StartRuntime()
    owner:BuildUI()
end)

MyAddon.lifecycle:OnLogout(function(owner)
    owner:FlushRuntimeState()
end)

function MyAddon:StopRuntime()
    if self.events then
        self.events:Destroy()
        self.events = nil
    end
end
```

### Gotchas

- Lifecycle adopts your table; it does not create or decorate your addon object.
- Hooks are one-shot.
- `OnAddonLoaded` is the right place to initialize SavedVariables-backed state.
- `OnLogin` catches up if `PLAYER_LOGIN` already fired.
- `Destroy` unsubscribes from future phases; it does not fire logout.
- There is no `OnDisable` replacement. Feature enable/disable behavior should
  live in your own module code, usually with Events controllers you can destroy
  or unregister.

---

## Scrolling Lists -> Foundry.List

Foundry.List replaces the boilerplate for a simple modern ScrollBox linear list.

It does not replace grids, trees, column tables, secure lists, FauxScrollFrame
fallbacks, or custom scrolling architectures.

Full reference: [Foundry.List](Foundry-List)

### Before

```lua
local rows = {}

local function Update()
    FauxScrollFrame_Update(MyScrollFrame, #rows, 10, 24)

    for i = 1, 10 do
        local row = _G["MyAddonRow" .. i]
        local index = i + FauxScrollFrame_GetOffset(MyScrollFrame)
        local data = rows[index]

        if data then
            row.Text:SetText(data.name)
            row:Show()
        else
            row:Hide()
        end
    end
end
```

### After

```lua
local List = F:RequireModule("List", 1)

MyAddon.list = List:New({
    name = "MyAddonList",
    parent = MyAddonListContainer,
    template = "MyAddonListRowTemplate",
    extent = 24,
    spacing = 2,
    initializer = function(frame, elementData)
        frame.Text:SetText(elementData.name)
        frame.Icon:SetTexture(elementData.icon)
    end,
    resetter = function(frame)
        frame.Text:SetText("")
        frame.Icon:SetTexture(nil)
    end,
    managedScrollBarVisibility = true,
})

MyAddon.list:SetData({
    { name = "First row", icon = 134400 },
    { name = "Second row", icon = 134401 },
})
```

### Gotchas

- Rows must be an array of tables.
- Do not call `SetData` from inside the initializer.
- Your initializer must fully repaint a recycled row.
- Use `ForEachFrame` for in-place visual updates, such as repainting selection.
- Use `GetNativeHandles()` when you need to re-anchor the ScrollBox or scrollbar
  for a custom layout.
- If you still support a client without modern ScrollBox, keep a legacy path and
  gate List adoption.

---

## AceDB -> Foundry.DB

Migrate DB last. Back up real SavedVariables before testing a DB migration.

Foundry.DB replaces the common AceDB shape used by Foundry's real consumers:
`profile`, `char`, `global`, defaults, a shared default profile, migrations,
and logout-time default stripping.

It does not replace profile switching, namespaces, callbacks, wildcard defaults,
realm/class/faction sections, AceDBOptions, or a drop-in `LibStub("AceDB-3.0")`
shim.

Full reference: [Foundry.DB](Foundry-DB)

### Before

```lua
local defaults = {
    profile = {
        enabled = true,
        debug = false,
    },
    global = {
        cache = {},
    },
}

function MyAddon:OnInitialize()
    self.db = LibStub("AceDB-3.0"):New("MyAddonDB", defaults, true)
    self:RunMigrations()
end
```

### After

Construct Foundry.DB only after your addon has finished loading:

```lua
local Lifecycle = F:RequireModule("Lifecycle", 1)
local DB = F:RequireModule("DB", 1)

local defaults = {
    profile = {
        enabled = true,
        debug = false,
    },
    global = {
        cache = {},
    },
}

MyAddon = MyAddon or {}
MyAddon.lifecycle = Lifecycle:New(MyAddon, ADDON_NAME)

MyAddon.lifecycle:OnAddonLoaded(function(owner)
    owner.db = DB:New({
        name = ADDON_NAME,
        sv = "MyAddonDB",
        defaults = defaults,
        defaultProfile = true,
    })

    owner:RunMigrations()
end)
```

Use it like the AceDB sections you already know:

```lua
MyAddon.db.profile.debug = true
MyAddon.db.global.lastScan = time()
MyAddon.db.char.seenIntro = true
```

### Optional Schema Seam

If you want Foundry to own the version check, use `schema`:

```lua
owner.db = DB:New({
    name = ADDON_NAME,
    sv = "MyAddonDB",
    defaults = defaults,
    defaultProfile = true,
    schema = {
        version = 2,
        key = "global.schemaVersion",
        migrate = function(db, fromVersion)
            if fromVersion == nil then
                -- Adopt or repair an older unversioned save.
            elseif fromVersion < 2 then
                -- Step old data forward.
            end
        end,
    },
})
```

### DB Gotchas

- Back up real SavedVariables before migrating.
- `defaultProfile` must be the literal value `true`.
- `name` is your TOC addon name; `sv` is your SavedVariables global.
- Construct DB after your addon's `ADDON_LOADED`, not at file load time.
- If you use the schema seam, the schema key must be rooted under `global`.
- If you use the schema seam, keep the schema stamp out of defaults.
- Unsupported AceDB APIs fail loudly instead of pretending to work.
- If your addon uses AceDB profile switching, namespaces, callbacks, wildcard
  defaults, or AceDBOptions, DB migration is not a one-line swap.

---

## What To Leave Alone

Do not force everything through Foundry just because you are migrating some Ace3
surface.

- Keep LibDataBroker / LibDBIcon if you use minimap buttons or data objects.
- Keep CallbackHandler if you need a callback bus and already have one.
- Keep AceConfig / AceDBOptions until Foundry has a Settings module that covers
  your options UI.
- Keep raw Blizzard APIs for tiny one-off cases where a Foundry controller would
  add more ceremony than clarity.

Foundry is meant to be adopted incrementally. Replace the part that is causing
boilerplate first, verify it, then move to the next surface.
