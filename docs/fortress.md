# The fortress

Each team has one fortress, at the end of the funnel its lanes run into.
It has three parts:

* a **wall** across the mouth of the funnel, with the **gate** in its middle;
* the **courtyard** behind the gate;
* the **keep** at the end of the funnel.

When the keep falls, its team has lost.

The status bar at the top of the screen shows the health of both fortresses.
So do the team headings on the scoreboard.

## Gate and keep

| | Health | Mends | Shoots |
| --- | ---: | --- | --- |
| Keep | 2,000 | 2 health a second | 35 damage, one shot a second, range 800 |
| Gate | 200, a tenth of the keep's | as fast as the keep | no: only your towers defend it |

## What creeps do at the fortress

```mermaid
flowchart TD
    way[A creep reaches the end of its way] --> gate{Does the gate stand?}
    gate -->|yes| siege[It stops at the gate and beats on it. Not a leak.]
    siege -->|the gate falls| through
    gate -->|no| through[It walks through the gateway: a leak]
    through --> keep[It beats on the keep. The keep shoots back.]
    keep -->|the keep falls| lost[The team has lost]
```

* A creep that comes near the gate crosses the drawbridge, stops in front of the gate and hits it once a second. The team is told "Your gate is under attack!".
* A creep at a standing gate is **not a leak**. Your towers can still kill it there, and you get its bounty.
* When the gate falls, everyone of the team hears "Your gate has fallen! The creeps go for the keep."
  The creeps at the gate walk on through the courtyard to the keep and beat on it. The keep's gun shoots at them.

### Leaks and breaches

A creep that passes the line of a fallen gate has broken through: that is a **leak**.

* The team is told "Your fortress is under attack!".
* If the creep belongs to a wave, the team gets no [bonus](economy.md#bonuses) for that wave. Sent creeps do not take the bonus away.
* The creep stays at the keep and beats on it until it is killed.

## Upgrades

Select your keep to see its buttons. Every player of the team can press them.
Whoever buys pays the wood and gains gold income: 20% of the price.

| Button | Each level | Levels |
| --- | --- | --- |
| **Walls** | doubles the health of the keep and of its gate: 4,000, 8,000, 16,000 ... | the first costs 20 wood, each further one twice the one before |
| **Repairs** | doubles the health the keep and the gate mend every second: 4, 8, 16 ... | the same |
| **Guns** | doubles the damage of the keep's shots: 70, 140, 280 ... | the same |

There is no last level. The fortress also shows each upgrade: towers rise on the walls, steel goes onto the gate, guns onto the keep.

## Rebuild the gate

The keep's fourth button, **Rebuild the gate**, builds a fallen gate again, whole.

* It costs gold: 20 times the number of the wave. Rebuild early, it only gets dearer.
* Not while creeps stand in the gateway.
* Creeps that are already inside stay at the keep. Those still in front go back to the gate.
