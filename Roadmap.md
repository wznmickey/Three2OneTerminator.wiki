# Roadmap

## General

![picture1.png](https://i.loli.net/2021/07/13/K2knbPaYprGmoFg.png)
![picture2.png](https://i.loli.net/2021/07/13/wiLCsrpT1z8Eva6.png)

## Milestone division

In MVP, the `Start->Setup->Build new games->game running` , `Game data-> CP based part of update CPs -> update viewing` is the first to do.(Before 15 July) Then is `Game data-> Update CR`.(Before 16 July)

In Alpha part, the other part of gaming and debugging.(Before 18 July)

In Beta part, mods and saving part and debugging.(Before 23 July)

In RC and Final part, debugging.(Before the game day & the start of summer break)

## Project Structure

### Code

Msg is defined to transfer between each status above.

In Model

- List area
- Global CPs (List of CPdata)
- List CR
- Help text

In area

- Viewing data
- Local CPs (List of CPdata)
- area self CP effect

In CR

- Viewing data
- CR location
- CR self CP effect

In CPdata

- CP name
- CP data
- CP self effect

Because the continuous of three Upper letter may confuse the meaning of CP data, the d is in lower.

### Asset

#### Picture

Area map: Use svg, several kbs.

#### Music

No music.

#### Text

Default config file: several kbs.
