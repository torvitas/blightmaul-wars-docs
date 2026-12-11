# How a match works

## The goal

Two teams play against each other: **Top** and **Bottom**, with up to three players each.
Each team has a fortress at the far end of its half of the map.

Creeps come at both teams in waves. They walk through your half to your fortress.
Build towers along their way and kill them before they get there.

A fortress has a **gate** and, behind it, the **keep**.
When a team's keep falls, that team has lost.
There is no last wave: the waves grow stronger until one keep falls.

## The map and the creeps' way

![The map: the way of the creeps to both fortresses](images/map/route.png)

The map is drawn from above, like the minimap in the game.
Top is the upper half, Bottom the lower one.

| On the map | What it is |
| --- | --- |
| Blue line and arrows | the way of the creeps that come at the Top team |
| Orange line and arrows | the way of the creeps that come at the Bottom team |
| Blue or orange ground | where that team builds: the two side columns and the far row of its half, and the space in front of its fortress |
| Yellow hatched box | 8 × 4 squares right in front of the gate. Nothing can be built there. |
| Grey-green band across the middle | the centre corridor. Nothing can be built there. |
| Black with green edges | the plateaus. Your yard is up there: your sawmill, your workers and your houses. Creeps never go there. |
| Red band | the end of the creeps' way, in front of the fortress wall |

The numbers mark the way of the creeps, here for the Top team.
The Bottom team's way is the same, mirrored.

1. The creeps of a wave appear in the middle of the centre corridor.
2. They run to both ends of the corridor. There they turn into the two side columns of the half they attack. Half of a wave takes the left column, half the right one.
3. At the outer corner they turn into the far row.
4. In the middle of the far row the two columns meet. The creeps turn towards the fortress.
5. They stop at the gate and beat on it.
6. When the gate has fallen, they walk on through the courtyard and beat on the keep.

In the game a green X on the ground marks the turning points 2, 3 and 4.
The creeps run up to each of them.

**Your maze.** Creeps walk around towers and walls.
So you can build a maze that makes their way longer, and your towers get more time to shoot.
Never close the way completely:

* If one side column is closed, the creeps of that side go round through the other column.
* If there is no way at all, the creeps attack the towers in their way until there is one.

**Flying creeps** fly over towers and walls. A maze does not hold them up.

## Before the first wave

1. **Game setup.** Everybody chooses a team. The game's version stands under the game's name. The host can switch on "Play vs the Duke" here (see [the Duke](#playing-against-the-duke) below).
2. **Choose your builder.** Every player picks one of the nine [builders](builders/README.md). The clock is already running while you choose.
3. **Build.** You have 45 seconds before the first wave. You start with 30 gold, 10 wood and two workers.
4. **The horn** sounds, and the first wave comes.

You can already buy sends before the horn. They go out with the first wave.
Once every player has picked a builder, **Call next wave** can start the first wave early (see [voting](economy.md#call-next-wave)).

## Waves

* Wave 1 brings the first creep of the send list, wave 2 the second, and so on. See [Creeps and waves](creeps.md).
* Every wave comes at both teams at the same time: 24 creeps at each team, 12 on each side column.
* Waves 21 and 22 are **boss waves**: 12 bosses at each team, 6 on each side.
* After wave 22 the list starts again, and every wave is stronger than the one before.
* The next wave comes 5 seconds after both teams have killed the last one. It never waits longer than 45 seconds.
* Wave 5 (Drake) and wave 14 (Matured dragon) are **flying** waves, and so are waves 27 and 36 in the next round, and so on. Every builder has one tower made for flyers: the first one on the second page of its build buttons.

### Traits and boss rules

From wave 5 on, most waves have a **trait**: Armoured, Fast, Dividing or Mending.
Bosses have a **rule** instead: Shaker, Stunner or Ghost.
The status bar at the top of the screen names the next wave and its trait. Point at it to see what the trait does. Click it to open the list of waves.
The [creeps page](creeps.md#traits-and-rules) lists them all.

## Experience and builder talents

Every creep your team's towers kill gives **experience**: as much as its bounty.
The experience of a kill is shared equally among all builders of the team, bots too.
So it does not matter who of you kills a creep.
Tomes from the shop and the reward of a boss you called are yours alone.

About every two waves your builder gains a **level**.
Then the game says "Choose a talent" and offers three, drawn at random.
A **builder talent** holds for all your towers of one kind, or for all your towers, until the end of the match.
There is no last level.

Builder talents are not the same as a tower's own talents. A tower gets those when you raise its level with gold.
See [Building](building.md#levels-and-talents-of-a-tower).

## The end of a match

When a keep falls, the match is decided, and the **results** open:

* who has won, in which wave, and how long the match took;
* a row for every player, bots too: builder and level, creeps killed, damage done by their towers, gold and wood earned, towers and what they are worth, creeps sent and how many got through, bosses called and won;
* for each team how many creeps got through and how many waves it killed without a leak;
* highlights: the tower that did the most damage, the biggest single hit, the tower with the most kills, the longest run of waves without a leak, the worst wave, who sent the most, and each keep's health through the waves.

Below them everyone chooses: **Play again** or **End the match**.
If more than half of the players choose Play again, the match starts again with the same players and teams.
Otherwise the match ends, and the results stay on the screen.
There is no hurry: the question waits until a choice has its majority.
Only after five minutes does the match end by itself; the last 30 seconds are counted down.
**Look at the map** puts the results aside, the **Results** button brings them back.

### One more wave

The winners have a third button: **One more wave**.
If more than half of the winning team's players choose it, the match goes on for them.
If you won alone against the Duke, one click is enough. Bots never vote.

* The waves keep coming on the winners' half, and their numbers count on. The fallen half stays quiet.
* Nobody can send creeps any more: there is nobody to send them to.
* Income, the next-wave vote and bosses are the winners' alone. The other team may stay and watch.
* The win stays yours, however it ends.

It ends when your own keep falls, or when you press the small **End the match** button under the challenge.
Then the results open again, for the whole match, with the wave you held until, and everyone chooses once more.

## Playing against the Duke

The game has computer players: **the Duke** and his three bots.

* In the game setup the host can switch on **Play vs the Duke**. Only the host can, and only during the setup.
* The Duke's three bots take the other team. All players, at most three, play together on the host's team.
* The bots pick their builders at random. They build mazes, raise their towers, send creeps, strengthen their fortress and rebuild a fallen gate.
* They play by the same rules as you and get no extra gold.
* Each bot is named after its builder, like **Pyrrha (Bot)**.
* They tease you in all chat when something happens: a leak, a boss, a falling fortress, the end of the match. The host can switch **Bot chat** off in the setup, under Play vs the Duke.

**Playing alone without the Duke.** The fortress of a team nobody plays on cannot be hurt.
So you can start a match alone and learn the game at your own pace.
It ends when your own keep falls.
