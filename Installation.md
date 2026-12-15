# Installation

## Requirements

| Dependency | Required | Notes |
|---|---|---|
| Paper 26.4 | ✅ Yes | Needs Java 25. Spigot is not supported. Use LofiBox 1.6.0 for Paper 26.3, or 1.5.5 for Paper 1.21 |
| PlaceholderAPI | ❌ Optional | For stat placeholders |
| HeadDatabase | ❌ Optional | For HDB heads in boxes/rewards |
| LuckPerms | ❌ Optional | Uses standard Bukkit permissions — LP compatible out of the box |

---

## Steps

1. Download `LofiBox.jar` from the releases page.
2. Place it in your server's `plugins/` folder.
3. Start or restart your server.
4. LofiBox will generate the following structure:

```
plugins/LofiBox/
├── config.yml
├── messages.yml
├── boxes/
│   └── example.yml
└── stats/
```

5. Edit or create box files in `plugins/LofiBox/boxes/`.
6. Run `/lofibox reload` to apply any changes without restarting.

---

## Giving Players a Box

Use the give command to hand out crate items:

```
/lofibox give example PlayerName 1
```

Players right-click the item in their hand to open it.

---

## Optional Integrations

### PlaceholderAPI
No extra setup needed. If PAPI is present at startup, LofiBox registers its expansion automatically.

### HeadDatabase
No extra setup needed. LofiBox listens for HeadDatabase's `DatabaseLoadEvent` and initialises the hook once the database is ready. You can then use `head-database-id` in any box or reward item section.

### LuckPerms
No extra setup needed. Reward permission checks use the standard `player.hasPermission()` API, which LuckPerms hooks into automatically.
