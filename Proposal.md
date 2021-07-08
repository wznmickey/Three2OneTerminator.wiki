# Proposal
## Experience 
The player will feel duty-bound during the game. A crisis happens and the player will take the role of being a leader, tring to use limited critical resources to save the areas.
## Mechanical 
Features with `*` are advanced, meaning that it may apparently increase the complexty of the game, which is provided to decision makers of silverFocs team to decide and choose.

### Noun explanation
The deatail may be changed to fit the story.
- area : the minimum unit of places the player is responsible for. There are 5-15 areas that the player will be responsible for. 9 areas in default. Different (or some) areas have different buff in CP and CR.*
- CP : control points that will be used to judge the player. 
    - Global (Same in every areas) : CT(citizen trust), OS(outer safety), ML(money left) ... (The player can use mods to add.)
    - Local (Different in different areas) : CS(citizen savings), CZ(citizen freedom), AS (area safety), PP(population), IR(infection rate) ... (The player can use mods to add.)
- CR ：critical resourses that can move from one area to another area that can affect CP.
    - Scientist : reduce ML, reduce IR, increase AS, increase CT
    - Doctor : reduce IR, increase CT, increase PP
    - Industrial products : reduce CS, increase CZ, increase IR
    - Foods : reduce ML, increase AS ,increase PP
    - Military : reduce ML, increase CT, increase OS
    - Traffic : spread Local CP to linked areas, increase DA
    - Mine : increase ML, increase DA, increase CS
    - Police : reduce the spread of DA *
    - Sin : reduce all local CP but IR, increase no local CP but IR , spread all local CP (controlled by the computer rather than the player) * 
    - ... (The player can use mods to add.)


### Runing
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
        - Low CZ increase AS.
        - High CT increase OS. And vice versa.
        - ... (The player can use mods to add.)*
- CR can be upgraded.*
- The CP showed on the screen will have around 10% error with the real CPs to increase the difficulties.*
- A tutorial maybe necessary.*
### Mods
All CP and CR are loaded by mod file. Both the assets made by Three 2 One and the assets made by community. Advantage: Divide the logic part and story part, reduce the difficulty of developing.
### Saving
A saving is provided through a json file. No encryption will applied on it because anti-cheating is not quite important in this stand-alone game.

Both Mods and Saving are developed with file package.
## Drawing
![picture.png](https://i.loli.net/2021/07/05/rozQE1GOXSC8tZ6.png)

Left part: The area.

Right part: The CPs.

When the user choose one area, the right part will show the local CPs and global CPs.

The area will also have a color binded to the infection rate(IR).
## Story
### Main
Ring ring. It's time to get up. On your way to the office, you recalls what happened yesterday.

A dangerous virus comes several days ago. The leader of the country died beacuase of the virus yesterday. You, the second in command, starts to take the role of being the leader of the country today. Now it's your job to lead the country to safety by dispatching the resources. 9 areas consist of the whole country. Also, CAK, the feud country next to your country, is planning to attack you.

Now you arrive your office. On the desk is the report. Luckily, you are not fighting alone. Your assistant keeps collecting the data of each areas and the whole country and processing them into several CPs. You can dispatch the resources based on those CPs. Different resources can affect different CPs. 

The first file is about global CPs.

First line, CT(citizen trust)'s decreasing, meaning that citizens are losing confidence on the government. Next line, OS(outer safety): Intelligence shows that CAK is planning to steal the medical resources to cover their lack. Keep them from the land of the country.Third line,ML(money left). Money is important.

The following is the file introducing different areas and its local CPs. 

However, it's too urgent to view all of them. The assistant provides a map showing the basic infomation for you. You can always click the the a CP to get details.

Start working now. Stop infections. Do not let your citizen down.


### Tips

1. When some area has high IR : Remember: Your mission is to keep the government first and second to save as much people as possible. So You may have to abandon some areas to keep the government or save people in other areas.  
2. When the player click a certain CP: Show the detail of the CP. The following are the local CPs. They will effect each other. For example. High CS(citizen savings) will increase more ML and high CZ(citizen freedom) lead to increasing of IR and reducing of AS(area safety) such as rob, stealing. Also, PP(population) and IR(infection rate) are what you need to focus on.

