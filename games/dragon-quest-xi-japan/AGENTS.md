# AGENTS.md: Dragon Quest XI (Japan) cheats

Addresses are in the decompressed ExeFS `.code`, loaded at `0x00100000`. Every word changed here is the same in the Japanese code and in the English translation's.

There is no `code.ips`. The translation ships its own `code.bps`, and a game gets one code patch, so a second one here would switch one of the two off. Cheats work next to it.

## Draw Distance: People

`0x00222468` tests a character's bounding sphere against the camera's planes at `0x00837F54`, 16 bytes each: 0 to 3 are the sides, 4 is far, 5 is near. `0x00222688` is `mov r1, #0`, the first plane. `mov r1, #5` leaves only the near plane, so a character is skipped only when it's behind the camera. Land and sky don't go through this function.

Cost with everyone at the start of the game drawn: 1.86 ms to 1.99 ms a frame on a PC.

## Wider Camera

The camera manager is at `0x334EA288`, with the number of the active camera at `+0x6C`. Number 13 is the camera you walk around with. Each frame `0x002AEDE4` to `0x002AEE40` copies the active camera's position and lens angle into the manager. `0x002AEE3C` (`E590008C`) reads the angle, 0.6807 rad, and jumps to a routine at `0x00724190` to `0x007241B8` instead. For camera 13 it multiplies the angle by the last word of the routine: 1.2244, 1.4347 or 1.8106, which makes the view 125%, 150% or 200% as wide.

It's changed on the way to the manager, so nothing feeds back into the camera, and conversations and cutscenes (other numbers) stay as they are. Culling uses the manager's angle, so what comes into view is drawn. The widescreen routine ends at `0x00724190`, so the two work together.

## No Outlines

The outline is a second, larger model part (`*_MS_Outline`). `0x0057C230` sets its width each frame as base width x depth x (-1/240) / projection scale, about one 3DS pixel at any distance. The `-1/240` is the float at `0x0057C39C` (`BB888889`); 0 makes the width 0.

## Widescreen

The camera's aspect is 5:3 (`3FD55555`) at `0x002ADFA0`, `0x002AF864` and `0x006644DC`: 16:9 is `3FE38E39`, 19.5:9 is `400AAAAB`, 21:9 is `40155555`. The game copies it to the camera when it makes one, so a save state from before keeps 5:3.

The picture is still 400x240. The emulator has to stretch the top screen to the same shape.

The rest of each cheat keeps 2D in its normal shape once the picture is stretched. It's one routine in the empty end of the code section (`0x00724040` to `0x00724190`, zero in both languages), reached from three places. `k` is the new width over 400: 1.4 for 21:9, 1.0667 for 16:9.

- `0x001D8B04`, the projection of a layout: a layout 400 wide is projected as 400 x k wide. The bottom screen's are 320 wide, so they stay. It has to be every top screen layout: the last projection set in a pass is used for all of it, so leaving some out puts the others back.
- `0x0057CFF8`, in the function that turns a world position into a screen position (`0x0057CEF8`): x is moved k times as far from the centre on the top screen (`r3` = 0). Marks and balloons stay on their characters.
- `0x00538A60`, the end of the pane constructor: pictures and frames that fill the top screen get k times the width, so no gap shows at the sides. They are picked by size (400 or more by 236 or more, 400x160, and tiles of 200x240 and 200x120) and by name for the 16 trim pieces around a parchment page. In the 723 layouts of the English files it changes 35 top screen layouts and none for the bottom screen. The title logo is left out (512 wide, x = 2).

## Films in widescreen

`0x001DB87C` sets the rectangle a recorded film is drawn in. Each widescreen code makes it narrower by `k`, so the film keeps 5:3 with black bars at the sides.

19.5:9 is the same set of codes with `400AAAAB` as the aspect.

## 60 FPS

The main loop starts at `0x00101FE0`. Each pass runs the game's update with `s16` (1/30) and a second update twice with `s17` (1/60).

- `0x00102050` and `0x001021B4`: pass `s17` instead of `s16` (`EEB00A48` to `EEB00A68`)
- `0x00102394`: the second of the two 1/60 updates, to `nop`
- the wait, `0x61A7`, becomes `0x208D`

Films and battles have to stay at 30. Every layout animation moves by a fixed amount each pass (`0x0053FFD4`), and battles wait for those, so at 60 a battle runs about twice as fast. The routine at `0x00724258` to `0x007242AC` and `0x00724FD0` to `0x00724FFF` picks the game's own values when either of these is true:

- a film is open: the word at `[0x007BE2E0] + 0xC` isn't 0
- the game is in a battle: the byte at `[[0x007BE300] + 8] + 0x3C` is 1 (0 is walking around, 2 is a scene)

Checked against 30 FPS over 15 seconds: 126 timers in seconds move the same amount. Six run at double rate: `0x340DFF70`, `0x340E0E1C` and four frame counters at `0x335FB1F4` and `0x335FBE3C`. Walking for 1.5 seconds covers 6.94 m in both.

It's in two pieces: the translation's v1.1 uses `0x007242C0` to `0x00724FCF` (v1 started at `0x007243C0`), so 60 FPS v0.3 and older overwrite its code.

## Battle Speed

Sets the wait at `0x00104ECC`, and the one in the 60 FPS routine at `0x00724FE8`, from `0x61A7` to `0x208D` while the battle byte is 1, and back after.

## Speed, text and items

- Move Speed: the float at `0x007A724C` is multiplied by 7 m/s for running (`0x00634C3C`) and 1.75 m/s for walking (`0x00634D74`). Mounts use it too.
- Instant Text: `0x00615074` reads the text speed (`E5D02418`), and becomes `mov r2, #1`.
- Items Never Run Out: using an item rolls the chance that it's used up (`+0x45` of its record). `0x00611B30` is the bag's and `0x00190430` a person's own, and both read 0 now. Selling and giving go through other code.
- All Recipe Books: 105 halfwords at `0x0082B470`, items `0x0A19` to `0x0A81`. `FFFF` is an empty place.

## EXP and Gold

`0x002DBE3C` returns the EXP of a battle and `0x002DCC28` the gold. Each adds up the monsters in `r6`, starting from what earlier waves of the same battle gave (`+0x56B8` and `+0x56B4` of the battle object), copies it to `r7` for the party bonus, and works out the result from both.

- EXP: `0x002DBF80` is the copy (`mov r7, r6`), `0x002DBF90` a spare `nop`
- Gold: `0x002DCD70` and `0x002DCD80`, the same two instructions

Both become shifts: `r7` and `r6` times 2, 4, 8 or 16, or `add rX, r6, r6, lsl #1` for 3. The codes going around change `0x002DBF5C` and `0x002DCD4C` (the sum for each monster) instead, which leaves out the earlier waves and can't do x3.

Checked by running both functions on their own in a CPU emulator with three made-up monsters, a 50% party bonus and an earlier wave, and in the first battle: 6 EXP and 6 gold became 12, 18, 24, 48 and 96. A second EXP code does nothing while one is on, because its guard no longer matches.

Max Gold writes `0x00828C20`, the gold you carry.

Gold Never Decreases: `0x00613FC0` adds a signed amount to the gold. `0x00613FDC` stores the result when the amount is negative, and becomes a `nop`. The bank has its own two functions (`0x006125A8` stores the gold after a deposit), which are left alone.

## HP and MP

A party member in battle has max HP and MP at `+0x30` and `+0x32`, current HP and MP at `+0x34` and `+0x36`. The class table at `0x00759AD0` points to the function that changes HP (`0x00759B0C`, `0x001CC558`) and MP (`0x00759B10`, `0x001CCA84`). Both take a signed amount in `r1`. The cheats point the table at `0x007241C0` and `0x007241D0`, which turn a negative amount into 0 and go on to the original. Healing works as usual. Spells cast from the menu outside a battle don't use this function.

In the first battle the hero ends with 22 HP instead of 19.

## Other battle and party cheats

- Always Critical Hits: `0x00486570` is the result of the critical roll when it fails, 0 to 1.
- Always Strike First: `0x0019F1E8` copies who starts the battle, always 1.
- Max Casino Tokens: `0x0082BDEC`, 9999999 is the game's own limit (`0x0061251C` adds tokens and stops there).
- Max EXP: EXP is at `0x00804240`, `0x12EC` bytes per person, 8 people. The game works out the level after the next battle.
- Max Skill Points: `0x00629280` returns earned minus used points. Earned becomes 999, in the three instructions that were there.
- Max Mini Medals: `0x0082BDDC`, 999 is the game's own limit.
- 2D Mode, No Random Battles: `0x003BB9B0` skips the battle when the countdown isn't finished, and now always skips it.
- Forge: `0x00311D70` subtracts the focus of a move, and now keeps the old value.

## Monsters Always Drop Items

`0x00207DEC` rolls the drops at the end of a battle. For each monster it rolls the rare item (`+0xCC` of its record, odds at `+0xCE`), and the common one (`+0xCA`, odds at `+0xCF`) only when that fails. Odds of 7 mean the monster has no such item. The best three go to the result screen.

- `0x00208124`, `0x002083D0`: the branches taken when a roll fails, to `nop`
- `0x002082D0`: the branch that skips the common item after a rare one, to `nop`
- `0x00207EF0`: the size of the list, 16 bytes per monster. Two items per monster need 32.

Battles with a fixed prize (`0x0020D4C0`) don't come here. The first battle is one, so I tested with that turned off and normal slimes: 2 Slimedrops and 1 Medicinal Herb with the cheat, 1 Slimedrop without.

## Everyone Can Equip Everything

`0x0066C1A8` says if a person can use an item, from the mask at `+0x22` of the item's record. It now always returns 1.

That alone freezes 3D battles. Weapon moves are in `3d/motion/<model>_<kind>.pack`, and there are only packs for the kinds a person normally uses, so with any other kind the battle waits forever for a move that isn't there. Everyone has a pack for bare hands (`hnd`).

`0x0063675C` builds the name of the pack from the model's row (`r4`) and the kind (`r2`, 0 is `hnd`). `0x006367E8` calls a routine at `0x007241E0` to `0x00724220` that makes the kind 0 when the person has no pack for it. The last four words are the kinds each of the eight people has, one bit per kind, for the model rows 18 to 25: `pc001_001`, `pc001_002`, `pc003_001`, `pc002_001`, `pc001_004`, `pc006_001`, `pc002_002`, `pc001_003`.

The first battle normally shows the 2D side. To test in 3D I wrote 1 into the display mode it picks (`0x0019F408`, `0x0019FB4C`, `0x0019FB8C`, `0x0019FB98`, `0x0019FBB4`, `0x001A3580`, `0x001A35A4`, with `nop` at `0x0019F420`, `0x0019FB58`, `0x0019FBD8`).

## Not tested

- Later battles, cutscenes (apart from the opening) and the rest of the world, with any of these
- The casino, forge and Draconian Quest screens with the widescreen cheats
- Monsters with No Outlines
- The game in Japanese. The code these cheats change is the same.
- Any of these in a real headset
- Other emulators and a real 3DS
- Gold Never Decreases in a shop, MP Never Decreases with a spell, and Max Skill Points on the skill screen. I ran the game's own functions for these with the codes on, and the numbers were right.
- 2D Mode: No Random Battles and Forge: Focus Never Drops. I only read the code they change.
- Max EXP, HP Never Decreases and Max Skill Points on anyone but the hero
- Handing in mini medals with Max Mini Medals on, and spending tokens with Max Casino Tokens on
- Everyone Can Equip Everything on the equipment screen, and on anyone but the hero. I put the weapons in the hero's hands myself: all eight kinds the hero can't normally use got through a 3D battle.
- Monsters Always Drop Items on anything but slimes
- 60 FPS: the game runs at normal speed and I walk the same distance in the same time, but menu and window animations outside battles run faster, and a few of the game's frame counters run twice as fast. Something later on may be too quick.
- All Recipe Books at the forge. I only checked that all 105 are in the save.
- Move Speed in 2D mode
