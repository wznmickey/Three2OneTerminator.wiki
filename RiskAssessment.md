# Risk Assessment

## Time assign

In MVP, the `Start->Setup->Build new games->game running` , `Game data-> CP based part of update CPs -> update viewing` is the first to do.(Before 15 July) Then is `Game data-> Update CR`.(Before 16 July)

In Alpha part, the other part of gaming and debugging.(Before 18 July)

In Beta part, mods and saving part and debugging.(Before 23 July)

In RC and Final part, debugging.(Before the game day & the start of summer break)

## Risk and fallback

### File related features (mods,saves)

- Risk: Not successfully use the file package of elm to complete necessary file operation.
  - Fallback plans1 : Use HTML input element as upload and HTML text as download.(Zining Wang have developing experience of HTML Dom before, so it may be easier than using file operation.)
  - Fallback plans2 : Only provide several default config letting the player to choose.

### CP related features

- Risk1:
  - Not have enough time to balance the effect of the action of CPs.
  - Fallback plans1 : Use less CPs to reduce the complexity of the balance.
  - Fallback plans2 : Not balance them well, using difficulties or let player to input to solve the problem.
- Risk2:
  - Some mechanical action with CP may be difficult to develop.
  - Fallback plans1 : Simplify the  mechanical action by letting each area independent more.
  - Fallback plans2 : Remove some mechanical action.

### Drawing features

- Risk: The whole viewing structure may be hard.(No one have well knowledge and genius experience in css and svg designing.)
  - Fallback plans1: reduce the complexity of the viewing by reducing the area part drawing.
  - Fallback plans2: Use default components rather then fancy components.
  - Fallback plans3: Omit self-fit viewing.
