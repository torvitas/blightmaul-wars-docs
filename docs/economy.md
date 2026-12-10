# Gold, wood and sends

You have two kinds of money:

* **Gold** buys towers and their levels, walls, houses, plates, workers and their upgrades, scrolls and tomes, and a new gate.
* **Wood** buys sends, stronger sends and the fortress's upgrades.

The status bar at the top of the screen shows your gold, income, wood and food.

```mermaid
flowchart LR
    gold[Gold] -->|buys| towers[Towers]
    gold -->|buys| workers[Workers and houses]
    workers -->|bring| wood[Wood]
    wood -->|buys| sends[Sends]
    wood -->|buys| fortress[Fortress upgrades]
    sends -->|raise| income[Gold income]
    fortress -->|raise| income
    income -->|every wave| gold
    towers -->|kill creeps: bounty| gold
```

## Gold

* You start with 30 gold.
* Your **income** is paid once per wave, when the wave's first creep appears. It starts at 25 gold. Nothing is paid before the first wave.
* Every creep your towers kill pays its **bounty** to you, the owner of the tower.
* Sends and the fortress's upgrades raise your income for the rest of the match.

## Wood and workers

* You start with 10 wood and two **workers**.
* Workers are little wisps in your yard on the plateau. They walk between the forest and your **Sawmill** and bring 2 wood with every trip.
* Select your sawmill to buy more workers and to make them better. Only you can press its buttons. All of it is paid in gold.

| Sawmill button | What it does | Price |
| --- | --- | --- |
| Worker | one more worker | 50 gold, then 10 more for each further one |
| Efficiency | 15% less time at the tree for each level | 60 gold, five levels, each twice the one before |
| Walking speed | 15% faster for each level | 50 gold, five levels, each twice the one before |
| Carrying capacity | 1 more wood a trip for each level | 80 gold, five levels, each twice the one before |

**Food.** Every worker takes one food. You have food for four.
A **House** (60 gold, on the third page of your build buttons) gives room for three more workers.
Houses stand in your own yard.
If you sell a house, the workers it made room for stop working until there is room again.

## Sends

Open **Send creeps** to buy creeps that attack the other team.

* A **send** is two creeps, one for each side column of the other team's half.
* The green number is its price in wood. The yellow number is the gold income it adds, for the rest of the match.
* Cheap sends give the most income for each wood. Dear sends hit the other team harder.
* Sends are **kept in stock**. The number at the right is how many you can buy now. One more comes back after a while: every 12 seconds for the cheapest creep, every 75 seconds for the dearest.
* What you buy waits in the staging area beside the centre corridor. Both teams can see it. It goes out with the next wave.
* Sent creeps hit the fortress harder than the creeps of a wave.

All creeps and their prices, income and stock are on the [creeps page](creeps.md#sends).

### Auto-send cheapest

The switch **Auto-send cheapest** sends for you. While it is on, your wood goes into sends by itself:
once a second, the cheapest send you have in stock, as many as you can pay.

**Keep** sets how much wood auto-send leaves alone. Its steps are the prices of the fortress's levels: 20, 40, 80 and so on.
Set it to save for a fortress upgrade or for stronger sends.

Auto-send is off at the start of every match.

### Stronger sends

At the bottom of the **Send creeps** panel you make all the creeps you send stronger. They are paid in wood. Each level costs twice the one before, and there is no last level.

| Button | Each level | First level |
| --- | --- | --- |
| Vigor | +20% health | 40 wood |
| Mending | +0.5% of their health back every second | 30 wood |
| Fury | +25% damage to the fortress | 40 wood |

The waves stay as they are.

## Bonuses

**A wave without a leak.** When your team kills all creeps of a wave before any of them gets through, every player of the team gets a bonus:
gold (20% of what the wave's creeps pay, shared among the team) and wood (1 for every four waves begun, at most 6).
Creeps that players send do not count, so the other team cannot take this bonus away from you.
What a leak is: see [the fortress](fortress.md#leaks-and-breaches).

**Help for the player behind.** Once in a match, from wave 8 on, the player of each team who is furthest behind can get gold.
That happens if they have earned less than 60% of the others' average. They get a quarter of what is missing.

## Call next wave

The button **Call next wave**, left of the status bar, asks for the next wave at once. Press it again to take your vote back.

* The wave comes when more than half of the players of each team agree. A player alone decides alone.
* It waits while the running wave is still appearing, and while creeps of two waves are alive ("Too many creeps").
* **Reward:** every player gets wood. The earlier the call and the later the wave, the more wood. A call that saves less than 10 seconds gives none.
  Called right after a wave has appeared, that is about 3 wood at wave 1, 31 at wave 10 and 68 from wave 22 on.

## Call a boss

The button **Call a boss** sends one boss at your own fortress. It walks along the side column nearest to your yard.

* From wave 5 on.
* The boss is as tough as about ten creeps of the running wave and hits the fortress like eight of them. In a boss wave, it is as tough as eight of its bosses and hits like four. It has the next boss rule.
* It pays no bounty itself. But if a tower of your team kills it, you choose one of three **rewards**: gold, wood, or experience for your builder.
* The reward grows with the wave. The button shows it.
* One boss at a time. You can call the next one three waves after the last, once it is gone and you have chosen your reward.
* Not while your fortress has less than a quarter of its health.

## Tougher creeps

The switch **Tougher creeps** makes the waves at your team harder and richer.

* While it is on, two of the twelve creeps of each side column have 1.5 times the health and pay 1.6 times the bounty.
* Each player of your team who switches it on adds two more.
* From wave 5 on, and never for bosses.
* The bounty goes to whoever kills the creep. The creep does not hit the fortress harder.
