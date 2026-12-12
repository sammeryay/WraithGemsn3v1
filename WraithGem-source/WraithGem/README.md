# WraithGem (Season 3)

The reworked Wraith Gem: a soulbound gem with **5 powers, 4 passives, a trust list and an in-game config menu**.
Built the same way as the Dragon Gem plugin (same item, HUD, config and build process).

Needs **Paper 1.21.7 or newer** (the config menu uses Paper's dialog API) and Java 21.

## Controls

| Slot | Input | Power |
|---|---|---|
| **Left** | Hit a player, gem in main hand | **Penance** |
| **Left** | Double left click the air, gem in main hand | **Halo Rush** |
| **Middle** | Double right click, gem in **offhand** | **Reckoning** |
| **Right** | Right click the air, gem in main hand | **Heaven's Dive** |
| **Right** | Right click the top of a block, gem in main hand | **Sanctified Hearth** |

The two variations of Left share one cooldown, and so do the two of Right. The names are all in `config.yml`.

### Penance (hit a player)
Freezes the target in place like shackles for 3 seconds. Every hit you land on them while they're frozen counts
(the hit that freezes them is hit 1). Right before the fling they take **1 heart per hit**, then they are thrown
**3 blocks per hit** up and the way you're facing. 5 hits = 5 hearts and about 15 blocks.

### Halo Rush (double hit the air)
The riptide spin: you fly for 5 seconds, steering with where you look. Touch an untrusted player and they take
3 hearts and you stand back up. If you touch nobody, you just land after 5 seconds. **A raised shield blocks it**
(and loses durability).

### Reckoning (middle)
Pulls everyone in the radius toward you. The first person to reach you (or the end of the 5 second timer) sets off
the explosion: 4 hearts for anyone pulled all the way in, less the farther away they are. Everyone in the radius
then has **ender pearls and wind charges on cooldown for 5 seconds**, with no message, whether they used them or not.

### Heaven's Dive (right, air)
The same flight as Halo Rush, with a **white particle trail** behind you. Every time you **hit a player** you are
launched back up into the air and dive again on your own (a right click during the short rise dives right away),
**3 dives in total**. If you **touch the ground for 1.5 seconds** the dive stops, and so it does if you miss or get
blocked. The HUD never shows a counter, just "Active". Rise power, rise time, ground time and trail color are all in
`config.yml` and the config menu.

### Sanctified Hearth (right, ground)
Places a campfire. The ground within 5 blocks turns into magma, netherrack and basalt. You and your trusted players
are healed (health **and** armor) while inside the radius and can't be hurt by the fire or magma; everyone else
standing in it burns constantly. The campfire takes 2 seconds to break with an axe (6 without).
It lasts 20 seconds, then the ground is put back.

## Passives
- **Random double crit**: a chance on each fully charged hit to do double damage
- **Fall damage immunity**
- **15 permanent hearts** (30 health points) for as long as you own the gem
- **Permanent Hero of the Village**

## Trust
`/wraith trust <player>`, `/wraith untrust <player>` (or `trust remove <player>`), `/wraith trusted`.
**Trusted players are immune to everything the gem does** (all five powers, the bonus crit damage) and the Hearth
heals them. Everyone else is a normal target. Each holder has their own list.

## Config menu
`/wraith config` (admins) opens a menu with a page for each area: the left powers, Reckoning, Heaven's Dive,
the Hearth, the passives, and general / HUD / particles. Every cooldown, duration, damage and radius is on a slider.
Pressing **Save** writes `config.yml` and applies it right away.

## Commands
| Command | Who | What |
|---|---|---|
| `/wraith trust \| untrust \| trusted` | everyone | the trust list |
| `/wraith give [player] [amount]` | admin | give the gem |
| `/wraith take <player>` | admin | take the gem, their hearts and Hero effect with it |
| `/wraith config` | admin | the config menu |
| `/wraith soulbound <on\|off>` | admin | make the gem soulbound or not |
| `/wraith status [player]` | admin | gem, cooldowns, max health, Hearths |
| `/wraith cooldown reset [player]` | admin | clear cooldowns (handy for testing) |
| `/wraith reload` | admin | reload config.yml |

`/wg` also works. To limit the admin commands to certain names, fill in `give-restricted-to` in `config.yml`.

## Building
Same as the Dragon Gem: push this folder to a GitHub repo, open the **Actions** tab, click the latest run and
download the **WraithGem-plugin** artifact (the jar) and **WraithGem-ResourcePack**. You can also run
`mvn package` locally.

Put the jar in `plugins/`, **delete `plugins/WraithGem/config.yml` if you change the defaults** (the server never
overwrites an existing one), and restart. Don't use `/reload`.

## Resource pack
`resourcepack/` holds the item model, the gem texture (128x128) and the three icons (`gem_left`, `gem_middle`,
`gem_right`, font characters U+E000 to U+E002). The gem uses the normal Minecraft item model, so its sides are
the ridged ones, with the Fire Gem's hand settings.

To add icons for the individual variations later, add glyphs to `font/icons.json` and put them in the
`icons.line-*` entries of `config.yml`.

## Notes
- **Riptide spin animation**: Paper has no API for it, so the plugin calls the server's own method through
  reflection. If a future version renames it, flights still work but without the spinning (one warning in the console).
- The Hearth saves what it changes in `plugins/WraithGem/hearths.yml` and puts the ground back on startup
  if the server ever crashed with one up.

## Event idea: The Redemption Trial
The earlier seasons hunted one person. This one flips it: **the most violent players become the hunted.**

1. **Judgment**: a vanilla scoreboard (`playerKillCount`) counts kills. At the start, the 3 players with the most
   kills are named the **Condemned**: glowing, announced in chat.
2. **The Trial (45 minutes)**: each Condemned carries a **Gilded Chain** (a named, soulbound item). Everyone else is
   a **Judge** and hunts them. When a Condemned dies, their killer takes the chain.
3. **The Shrine**: at minute 45 a beacon lights at spawn. Anyone holding chains has 5 minutes to deposit them there.
4. **The Verdict**: every chain deposited is one ticket in a draw. The winner gets the gem (`/wraith give`), so a
   Judge who hunted well can win, and a Condemned who survived can too. The winner's kill count is wiped.
