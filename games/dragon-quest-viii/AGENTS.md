# AGENTS.md: Dragon Quest VIII 60 FPS (Always On)

## The code

The community `[60 FPS]` cheat:

```
282A6FDA 00000000
DD000000 00000300   if L + R are held
082A6FDA 003C0000
D2000000 00000000
```

`0x082A6FDA` is in the game's heap. The 32-bit write puts `0x003C` (60) in the halfword at `0x082A6FDC` and zeroes the two bytes before it, which also covers the first line's byte write. Without the `DD` button check it writes every frame, so the game starts and stays at 60.

It's a heap value, not code, so there's no original instruction to guard with a type-5 compare. The file still ends with `D2000000 00000000`.

## USA and Europe

Sharkive's lists for `000400000018F100` (USA) and `000400000018F200` (Europe) are the same 245 code lines (USA has one more cheat). That includes the code patches of "Camera zoom out" at `0x001CD104`, `0x002013AC` and `0x0053BD80`, with the same original instructions in both, so the two `.code` files share their layout and the heap address is the same.

## Checked

- Europe 1.0 in Azahar VR on the Steam Frame: the frame log showed 60 new game pictures a second with no repeats, against 30 + 30 repeats without the cheat.
- USA: not run.
