# Commands & Permissions

## Commands

The main command is `/lofibox`. Available aliases: `/mb`, `/crate`, `/lbox`.

| Command | Permission | Description |
|---|---|---|
| `/lofibox give <box> <player> [amount]` | `lofibox.give` | Give a box item to a player |
| `/lofibox givekey <tier> <player> [amount]` | `lofibox.give` | Give a key item to a player |
| `/lofibox open <box>` | `lofibox.use` | Open a box as a player — admins bypass item and key requirements |
| `/lofibox preview <box>` | `lofibox.use` | Open the reward preview GUI |
| `/lofibox list` | `lofibox.use` | List all loaded box IDs and names |
| `/lofibox stats [player]` | `lofibox.use` | View your own open counts (or another player's with `lofibox.stats.others`) |
| `/lofibox reload` | `lofibox.reload` | Reload all configs and box definitions |
| `/lofibox editor` | `lofibox.editor` | Open the in-game box editor GUI |

---

## Opening Boxes

**As a player (normal flow):**
1. Hold the crate item in your main hand.
2. Right-click — the item is consumed and the spin opens.

**As an admin:**
- `/lofibox open <box>` opens the crate without consuming an item.
- Requires `lofibox.admin` or `lofibox.give` to give yourself a box item.

---

## Permissions

| Permission | Default | Description |
|---|---|---|
| `lofibox.admin` | op | Grants all permissions |
| `lofibox.use` | true | Open boxes, preview, list, view own stats |
| `lofibox.give` | op | Give box items to players |
| `lofibox.reload` | op | Reload configs |
| `lofibox.stats.others` | op | View another player's stats |
| `lofibox.bypass` | op | Bypass `permission-required` on rewards — always eligible for every reward |
| `lofibox.editor` | op | Open the in-game box editor GUI |

---

## LuckPerms Setup Example

To give all players in the `vip` group access to VIP-gated rewards:

```
/lp group vip permission set lofibox.vip true
```

No further setup is required — LofiBox reads permissions through the standard Bukkit API.

---

## NPC Integration (Citizens / other)

Use the console-triggered open command to hook into NPC click events:

```
lofibox give mythic %player_name% 1
```

Or give the box to the player so they can open it themselves.
