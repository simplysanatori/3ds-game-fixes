# Dragon Quest XI (Japan)

39 cheats for the 3DS version. They work with the Japanese game and with World Tree Translation's English mod.

## English mod

[World Tree Translation](https://github.com/World-Tree-Translation/DragonQuestXI3DSTranslation) translated the game into English. Their mod and these cheats work together: every piece of game code the cheats change is the same in both versions, and I test with the English mod on.

Get the mod from their page. It isn't in this repo.

The story text is the official English script from Dragon Quest XI S. I compared all 5,554 cutscene lines with S. About 99 in 100 have the same words. Most of the rest are in Tickington, where the 3DS version has its own StreetPass story.

## Voices

The films have no voices on the 3DS. [Yggdrasil Dub](https://github.com/simplysanatori/yggdrasil-hd-converter#yggdrasil-dub) adds the English or Japanese ones from your own PC copy of Dragon Quest XI S.

## Cheats

### View

- **Wider Camera: 125%, 150% and 200%**: a wider camera view, as if the camera is zoomed out. NPCs, buildings, trees and the rest of the map are drawn in the wider view too. Conversations keep their own camera. Only use one at a time.
- **Draw Distance: People (Azahar VR)**: only useful in [Azahar VR](https://github.com/simplysanatori/AzaharVR). The game only draws people inside its own camera's view, so when Camera Distance is turned up, the edges of the picture stay empty until you walk closer. With this on, everyone in front of the camera is drawn.
- **No Outlines**: takes the black outlines off character models.
- **Widescreen (16:9)**, **Alternate Widescreen (19.5:9)** and **Ultrawide (21:9)**: the camera sees more to the left and right. Menus, text, films and the marks over people's heads keep their normal shape. 19.5:9 fits most phones. Only use one at a time.

### 60 FPS

There are two cheats, one for exploring and one for battles. Both are experimental.

- **60 FPS**: everything outside battles, at normal speed. Films stay at 30.
- **Battle Speed: 2x**: battles at 60 FPS. The game ties battle speed to the frame rate, so they also run about twice as fast. Leave it off to keep battles at 30 and normal speed.

### EXP, gold and items

- **EXP x2, x3, x4, x8, x16** and **Gold x2, x3, x4, x8, x16**: more EXP or gold from every battle. Only use one of each at a time.
- **Max Gold**: keeps your gold at 9999999.
- **Gold Never Decreases**: spending gold takes nothing away. Money you put in the bank still moves there.
- **Max Mini Medals**: keeps your mini medals at 999.
- **Max Casino Tokens**: keeps your tokens at 9999999.
- **Items Never Run Out**: using an item keeps it. Selling it or giving it away still takes it.
- **All Recipe Books**: gives you all 105. They stay in your save after you turn the cheat off.
- **Max EXP**: everyone reaches level 99 after the next battle.
- **Max Skill Points**: everyone has 999 skill points to spend. If you turn it off after spending more than you earned, you have 0 left.

### Battles

- **Party: HP Never Decreases** and **Party: MP Never Decreases**: in battle only. Turn HP off for a battle the story wants you to lose.
- **Everyone Can Equip Everything**: weapons, shields, armour and accessories. In 3D battles, someone with a weapon they have no moves for fights with their bare-handed moves. Take that gear off before you turn the cheat off, or 3D battles can freeze.
- **Always Critical Hits**: for your side's attacks, not for spells.
- **Always Strike First**: monsters don't get a turn in the first round.
- **Monsters Always Drop Items**: every monster drops both of its items, the common one and the rare one. The game still gives you three at most per battle, and some story battles have their own prize.
- **2D Mode: No Random Battles**

### Speed enhancements

- **Move Speed: 1.5x and 2x**: running, walking and riding. Only use one at a time.
- **Instant Text**: text boxes fill at once. Battles get a little faster too.
- **Forge: Focus Never Drops**: hammering takes no focus.

No master code is needed.

## Use

In Azahar VR: **Mods** > **Cheats**. In Azahar or Citra, copy `cheats/0004000000199200.txt` into the `cheats` folder.

- After you turn a cheat off, restart the game. EXP, levels and medals you already have stay in your save.
- Turn a widescreen cheat on before you start the game. Loading a save state from before it was on keeps the old shape.
- The widescreen cheats need the top screen stretched to the same shape. In Azahar VR, set **Aspect Ratio** to the same shape. **Automatic** works too, but the title screen and its menus look squeezed until the first 3D scene.

## Pictures

The normal camera, then Wider Camera at 125%, 150% and 200%.

![The same place seen by the four cameras](images/wider-camera.jpg)

Camera Distance at 160%, without and with Draw Distance: People. Look at the top of the stairs.

![The top of the stairs, empty and then with people](images/draw-distance.jpg)

With black outlines, then with No Outlines.

![Four people and a dog, with and without black outlines](images/no-outlines.jpg)

The menu open in 5:3, then in Ultrawide (21:9).

![The same place in 5:3 and in 21:9](images/ultrawide.jpg)

## Game

- Japan `0004000000199200`, the cartridge version, without an update
- Tested in Azahar VR on a PC, with the English translation, in Cobblestone and in the first battle at the start of the game

## Credits

60 FPS builds on [Kenzie-1377's work](https://github.com/Kenzie-1377/dqxi-3ds-english-patch) (MIT).

The places for EXP, gold, Max Gold, Always Critical Hits, Always Strike First, Max EXP, Max Skill Points, Max Mini Medals, Max Casino Tokens, Everyone Can Equip Everything, No Random Battles and Focus Never Drops come from codes shared on the [3DS cheat code wiki](https://wikiwiki.jp/3ds_codes/) and [koeiretro's blog](https://koeiretro.hatenablog.com/entry/2020/12/13/200000), both in Japanese. I don't know who found them first. The idea for Monsters Always Drop Items is from there too.
