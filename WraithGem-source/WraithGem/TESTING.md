# First-run test checklist

This plugin was written without a Paper server to run it on, so test it once before an event.
Use a local Paper 1.21.8 server and two accounts (or one account and a second player). Run
`/wraith give` for the gem, and `/wraith cooldown reset` between tries.

## Starts up
- [ ] The server starts with no errors and the console says WraithGem enabled
- [ ] `/wraith give` gives a white and gray gem with the tooltip (Passives, Ability, Powers, Soulbound)
- [ ] The action bar shows the three icons with "Ready!"

## Passives
- [ ] Holding the gem: max health becomes 15 hearts (`/wraith status`)
- [ ] Hero of the Village shows in the effect list and doesn't run out
- [ ] Falling from a height does no damage
- [ ] Hitting a player with full-charge swings sometimes shows crit sparks and does double damage
- [ ] `/wraith take <you>` puts health back to 10 hearts and removes the effect

## Trust (second player)
- [ ] Player B is hit by every power
- [ ] `/wraith trust B`: none of the powers affect B, and the Hearth heals B
- [ ] `/wraith untrust B`: B is a target again

## Left: Penance
- [ ] Hit B: B can't move for 3 seconds (can still look and fight back)
- [ ] Hit B 5 times during the freeze: at the end B takes 5 hearts, then is thrown about 15 blocks
- [ ] B can't ender pearl out while frozen
- [ ] The action bar shows Active during the freeze, then a cooldown

## Left: Halo Rush
- [ ] Hit the air twice quickly: you fly, spinning like a riptide, steering with your view
- [ ] Touching B: B takes 3 hearts and you stand up
- [ ] Touching B while B holds up a shield: no damage, the shield loses durability
- [ ] Missing for 5 seconds: you land, cooldown starts
- [ ] If there is no spinning animation, the console has one warning (flight should still work)

## Middle: Reckoning
- [ ] Double right click with the gem in the offhand: B is pulled toward you
- [ ] When B reaches you: explosion, B takes 4 hearts
- [ ] B standing at the edge of the radius takes less
- [ ] B's ender pearls and wind charges are on cooldown afterwards, with no chat message

## Right: Heaven's Dive
- [ ] Right click the air: you fly like Halo Rush, leaving a white particle trail
- [ ] Fly low and skim the ground: after 1.5 seconds on the ground the dive stops and the cooldown starts
- [ ] Dive into B: B takes 3 hearts and you are thrown back up, then dive again without clicking
- [ ] After the third hit, or after any miss, the cooldown starts. The HUD never shows a counter.

## Right: Sanctified Hearth
- [ ] Right click the top of a block: a campfire appears and the ground nearby turns to magma/netherrack/basalt
- [ ] You (and trusted B) are healed and your armor is mended inside the radius, and take no fire/magma damage
- [ ] An untrusted player inside burns constantly
- [ ] The campfire takes about 2 seconds to break with an axe (longer without)
- [ ] After 20 seconds (or when broken) the ground is put back exactly
- [ ] Stop the server while one is up, start it again: the ground is put back (console says so)

## Config menu
- [ ] `/wraith config` opens the menu, every page opens
- [ ] Change a cooldown, press Save: "Saved and applied", and the HUD uses it

## Soulbound
- [ ] `/wraith soulbound off`, then `/wraith give`: the new gem can be dropped and put in chests; `on` locks it again
- [ ] With soulbound on, the gem can't be dropped, put in a chest, or lost on death (it comes back on respawn)
