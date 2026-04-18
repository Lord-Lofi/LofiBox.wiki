# HeadDatabase Integration

LofiBox has built-in support for [HeadDatabase](https://www.spigotmc.org/resources/headdatabase.14280/). You can use HDB heads as box items, as specific reward items, or draw **randomly from a custom search-based pool** — giving every spin a different head.

---

## Setup

No configuration is required. If HeadDatabase is installed, LofiBox detects it at startup and waits for the `DatabaseLoadEvent` before enabling the hook. Heads requested before the database loads fall back to the configured `material`.

---

## Specific Head by ID

Add `head-database-id` to any `item:` section. Works for both the box item and individual rewards.

```yaml
item:
  head-database-id: "3337"
  name: "<gold>✦ Treasure Crate ✦"
```

**Finding IDs:** Open `/hdb` in-game, find the head, hover over it — the numeric ID is in the lore.

---

## Random Head by Custom Category

This is the recommended approach for themed reward pools. Define your own named categories in `plugins/LofiBox/head-categories.yml` using search terms, then reference them by name in rewards.

### head-categories.yml

```yaml
categories:

  # Single search term
  starwars:
    search: "star wars"

  # Multiple terms — pool is the union of all matches
  fantasy:
    search:
      - "dragon"
      - "wizard"
      - "elf"
      - "dwarf"

  christmas:
    search:
      - "christmas"
      - "santa"
      - "snowman"
```

Search terms are matched **case-insensitively** against each head's **name and tags**. Multiple terms combine into one pool — a head matching any term is included (no duplicates).

### Using a Custom Category in a Reward

```yaml
rewards:
  random_starwars_head:
    weight: 5
    display-name: "<blue>Random Star Wars Head"
    item:
      head-database-category: "starwars"
      material: PLAYER_HEAD    # fallback if HDB unavailable
      name: "<blue>Mystery Head"
    actions:
      - "[message] <blue>You received a Star Wars head!"
```

Every spin draws a fresh random head from the pool — two players opening the same crate can receive completely different heads.

### Pool Building

Pools are built **once at startup** (after HDB's `DatabaseLoadEvent` fires) by iterating every head in HDB and filtering by your search terms. The cost is paid once; every spin just does a random list pick.

Run `/lofibox reload` to rebuild pools after editing `head-categories.yml`.

The startup log will show pool sizes so you can verify your search terms are working:
```
[HeadCategories] 'starwars' — 47 heads (terms: [star wars])
[HeadCategories] 'fantasy' — 312 heads (terms: [dragon, wizard, elf, dwarf])
```

---

## Random Head by HDB Category (Direct)

You can also reference HDB's built-in category names directly — no `head-categories.yml` entry needed. LofiBox falls back to this if no custom category matches.

Available values: `ANIMALS`, `MONSTERS`, `FOOD_DRINKS`, `HUMANS`, `HUMANOID`, `BLOCKS`, `DECORATION`, `PLANTS`, `ALPHABET`, `MISCELLANEOUS`

```yaml
item:
  head-database-category: "MONSTERS"
```

---

## Priority Order

When `head-database-category` is set, LofiBox resolves in this order:

| Priority | Source | Description |
|---|---|---|
| 1 | Custom category (head-categories.yml) | Search-term pool — most flexible |
| 2 | HDB CategoryEnum | Direct built-in HDB category by enum name |
| 3 | `material` fallback | Used when HDB is unavailable or returns nothing |

For the box item itself (`head-database-id` only — categories are rewards only):

| Priority | Key | Description |
|---|---|---|
| 1 | `head-database-id` | Specific head by ID |
| 2 | `item-data` | Base64 serialized custom item |
| 3 | `material` | Standard Bukkit material |

---

## Fallback Behaviour

If HeadDatabase is not installed, not yet loaded, a category returns no results, or an ID is invalid, LofiBox falls back to the `material` field. Boxes always load safely on servers without HeadDatabase.
