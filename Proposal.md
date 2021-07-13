# Proposal

## Experience

The player will feel duty-bound during the game. crisis happens and the players will take the role of a leader, tring to use limited critical resources to save the areas.

## Mechanical

Features with `*` are advanced, meaning that it may apparently add to the complexty of the game, which is provided to decision makers of silverFocs team to decide and choose.

### Noun explanation

The details may be further changed to fit the story.

- area : the minimum unit of places the player is responsible for. There are 5-15 areas for which the player will be responsible. 9 areas in default. Different (or some) areas have different buff in CP and CR.*
- CP : control points that will be used to judge the player.
    - Global (Same in every areas) : CT(citizen trust), ES(external safety), DM(disposable money) ... (The player can use mods to add.)
    - Local (Different in different areas) : CS(citizen savings), CF(citizen freedom), RS (regional safety), PP(population), IR(infection rate) ... (The player can use mods to add.)
    - CR ：critical resourses that can move from one area to another area that can affect CP.
    - Scientist : reduce DM, reduce IR, increase RS, increase CT
    - Doctor : reduce IR, increase CT, increase PP
    - Foods : reduce DM, increase RS ,increase PP
    - Military : reduce ML, increase CT, increase OS
    - Traffic : spread Local CP to linked areas, increase DA
    - Mine : increase ML, increase DA, increase CS
    - Industrial products : reduce CS, increase CF, increase IR
    - Police : reduce the spread of DA *
    - Sin : reduce all local CP but IR, increase no local CP but IR , spread all local CP (controlled by the computer rather than the player) *
    - ... (The player can use mods to add.)


### Running
- Win if DA is zero, lose if any other CP is zero .
- The player can move CR to different areas.
- CP will be updated every tick based on 1) CR, 2) CP
    - 1) The effect of CR:
        - Add CP and reduce CP.
        - Spread CP to all the linked areas.
        - Add CP.
        - Reduce CP.
        - Ban the spread of 2 .*
    - 2) The effect of CP:
        - ML increase related to CS and PP.
        - AS and DA will effect each other.
        - Low CF increase RS.
        - High CT increase OS. And vice versa.
        - ... (The player can use mods to add.)*
- CR can be upgraded.*
- The CP showed on the screen will have roughly 10% error with the real CPs to increase the difficulties.*
- A tutorial maybe necessary.*

### Mods

All CP and CR are loaded by mod file. Both the assets made by Three 2 One and the assets made by community. Advantage: Divide the logic part and story part, reduce the difficulty of developing.

### Saving

A saving is provided through a json file. No encryption will be applied because anti-cheating is not quite important in this stand-alone game.

Both Mods and Saving are developed with file package.

## Drawing

![picture.png](https://i.loli.net/2021/07/05/rozQE1GOXSC8tZ6.png)

Left part: The area.

Right part: The CPs.

When the user choose one area, the right part will show the local CPs and global CPs.

The area will also have a color binded to the infection rate(IR).

## Name

Virus fighting

## Story

### Main

Ring ring. It's time to get up. On your way to the office, you recalled what happened yesterday.

A dangerous virus came several days ago. The leader of the country died from the virus yesterday. You, second in command, took the role of the leader of the country today. Now it's your job to ensure the country's safety by dispatching the resources. 9 areas consist of the whole country. Also, CAK, the feud country next to your country, is planning an attack on your country.

Upon your arrival at your office, you noticed the report on your desk. Luckily, you are not on your own. Your assistant keeps collecting data of each area across the whole country and then process them into several Control Points. You can dispatch the resources based on those CPs. Different resources corresponds with different Control Points.

The first file concerns global Control Points.

First line, citizen trust is decreasing, meaning that citizens are losing confidence in the government. Next line, ES(external safety): Intelligence shows that CAK is planning to steal the medical resources to cover their lack. Keep them from the land of the country.Third line, DM(Disposable Money). Money is all.

The following is the file introducing different areas and its local Control Points.

However, there's no time for you to go through it all by yourself now under such urgent circumstances. Thus the assistant provides a map showing the basic information for you. And you can always click Control point to get details. Generally, you might be prone to end up bankrupt if you acted too extravagant with your DM(Disposable Money) and a certain loss of CP(Control Points) may also lead to the threat on ES(External Safety). So you really have to find a perfect balance between all the requirements for governing a city to keep the infection rate under control.

Start working now. Stop infections. Do not let your citizen down.

### Tips

1. When some area has high IR : Remember: Your mission is to maintain the stability of the government and to save as many people as possible. So You may have to abandon some areas strategically to keep the government or save people in other areas.  
2. When the player click a certain CP: Show the detail of the CP. The following are the local CPs. They will effect each other. For example. High CS(citizen savings) will increase DM and high CF(citizen freedom) leads to increasing of IR and reducing of Rs(regional safety) such as robbing, stealing. Also, PP(population) and IR(infection rate) are what you need to focus on.

## Roadmap

### General

![picture1.png](https://i.loli.net/2021/07/13/K2knbPaYprGmoFg.png)
![picture2.png](https://i.loli.net/2021/07/13/wiLCsrpT1z8Eva6.png)

### Milestone division

In MVP, the `Start->Setup->Build new games->game running` , `Game data-> CP based part of update CPs -> update viewing` is the first to do(Before 19 July). Then is `Game data-> Update CR`.(Before 20 July)

In Alpha part, the other part of gaming and debug.(Before 22 July)

In Beta part, mods and saving part and debug.(Before 25 July)

In RC and Final part, debug.(Before the gameday & the start of summer break)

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
Area map: Use svg, several kbs
#### Music
No music.
#### Text
Default config file: several kbs.
## Risk Assesment
### Time assign
In MVP, the `Start->Setup->Build new games->game running` , `Game data-> CP based part of update CPs -> update viewing` is the first to do(Before 19 July). Then is `Game data-> Update CR`.(Before 20 July)

In Alpha part, the other part of gaming and debugging.(Before 22 July)

In Beta part, mods and saving part and debugging.(Before 25 July)

In RC and Final part, debugging.(Before the gameday & the start of summer break)

### Risk and fallback

#### File related features (mods,saves)
- Risk: Not successfully use the file package of elm to complete necessary file operation.
    - Fallback plans1 : Use HTML input element as upload and HTML text as download.(Zining Wang have developing experience of HTML Dom before, so it may be easier than using file operation.)
    - Fallback plans2 : Only provide several default config letting the player to choose.
#### CP related features 
- Risk1: 
    - Not have enough time to balance the effect of the action of CPs.
    - Fallback plans1 : Use less CPs to reduce the complexity of the balance.
    - Fallback plans2 : Not balance them well, using difficulties or let player to input to solve the proble.
- Risk2: 
    - Some mechanical action with CP may be difficult to develop.
    - Fallback plans1 : Simplify the  mechanical action by letting each area independent more.
    - Fallback plans2 : Remove some mechanical action.
#### Drawing features
- Risk: The whole viewing structure may be hard.(No one have well knowledge and genius experience in css and svg designing.)
    - Fallback plans1: reduce the complexity of the viewing by reducing the area part drawing.
    - Fallback plans2: Use default components rather then fancy components.
    - Fallback plans3: Omit self-fit viewing.

