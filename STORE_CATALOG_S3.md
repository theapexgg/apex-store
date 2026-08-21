# Season 3 Store Catalog

Paste-ready SKUs for Tebex panel + delivery commands. Theme redesign lives in this repo; packages are configured in Tebex.

**Featured row (homepage modules):** Season Starter · Gladiator · IMMORTAL

---

## Categories (panel)

Create / rename to flat top-level (no Pantheon / Colosseum / Emperor / Senator):

1. Ranks
2. Bundles
3. Crate Keys
4. Pass & Boosters
5. Cosmetics & Vaults
6. Gift Cards

Unpublish: Emperor Rank, Senator Rank, APEX LEVEL BOOSTER, 4× Spring Crate Key.

---

## Ranks (permanent for the season)

| Package | EUR | LuckPerms (console) |
|---------|-----|---------------------|
| Warrior Rank | 5.99 | `lp user %name% parent set warrior` (+ vault/donator perms your LP tree already grants) |
| Vanguard Rank | 12.99 | `lp user %name% parent set vanguard` |
| Serpent Rank | 24.99 | `lp user %name% parent set serpent` |
| APEX Rank | 44.99 | `lp user %name% parent set apex` |
| IMMORTAL Rank | 69.99 | `lp user %name% parent set immortal` *(Phase 2 — inherits apex; vault 8 needs plugin)* |

### Upgrade packages (diff pricing)

| From → To | EUR |
|-----------|-----|
| Warrior → Vanguard | 6.99 |
| Vanguard → Serpent | 11.99 |
| Serpent → APEX | 19.99 |
| APEX → IMMORTAL | 24.99 |

Upgrade commands: remove lower group / `parent set` the higher group (same as buying the rank outright).

### Store bullets (copy)

**Warrior** — Prefix · 3 vaults · Warrior kits · 1.25× MobCoins · 54-slot EC  
**Vanguard** — `/nick` · `/reclaim` · 4 vaults · 3% shop · 1.5× MobCoins  
**Serpent** — `/chatcolor` · 5 vaults · 6% shop · 2× MobCoins · stronger weekly kit  
**APEX** — Kill $ ×1.25 · 6 vaults · 10% shop · best weekly (P2U2) · spawn fly  
**IMMORTAL** — Everything APEX · 8 vaults · exclusive tag · Pass included · *Zero combat power over APEX. Pure status.*

Footer on every rank: *Does not grant god gear. Diamond from kits stays weekly-capped.*

---

## Bundles

| Package | EUR | Contents / delivery |
|---------|-----|---------------------|
| Season Starter | 14.99 | `/pass grant %name%` + 3 Warzone/Spring keys + Rename Token |
| Gladiator | 19.99 | Vanguard LP + `/pass grant %name%` |
| Serpent Coil | 29.99 | Serpent LP + `/pass grant %name%` |
| APEX Warlord | 49.99 | APEX LP + `/pass grant %name%` + 3 Warzone keys |
| Warzone Prep (rotate) | 9.99 | 2 keys + kill-money booster + team-token booster |

---

## Crate Keys

| Package | EUR |
|---------|-----|
| Warzone / Spring Key ×1 | 2.49 |
| Warzone / Spring Key ×5 | 9.99 |
| Warzone / Spring Key ×10 | 17.99 |
| APEX Key ×1 | 7.99 |
| APEX Key ×3 | 19.99 |

Use your existing crate key give commands (same as current Spring / APEX key packages).

---

## Pass & Boosters

| Package | EUR | Delivery |
|---------|-----|----------|
| APEX+ Battle Pass | 9.99 | `/pass grant %name%` |
| XP Bottle Pack ×5 | 4.99 | `giveitem xpbottle_5k` ×5 (or your bottle id) |
| MobCoin Booster Pack ×3 | 5.99 | `giveitem mobcoin_booster` ×3 |

---

## Cosmetics & Vaults

| Package | EUR | Delivery |
|---------|-----|----------|
| Rename Token | 2.99 | `giveitem rename %name%` |
| StatTrak Token | 3.99 | `giveitem stattrak %name%` |
| S3 Chat Tag | 4.99 | tag voucher / `/tags give` |
| Crate Open Cosmetic | 4.99 | LP cosmetic perm |
| +1 Vault | 4.99 | `lp user %name% permission set apex.vault.bonus.N true` (limit 2/account) |

---

## Gift Cards

€10 / €25 / €50 — existing Tebex gift card products. Use for weekly store-credit prizes.

---

## Launch sale (optional)

15% off ranks through Sun Aug 24 (SOTW weekend). Featured modules stay Starter / Gladiator / IMMORTAL.
