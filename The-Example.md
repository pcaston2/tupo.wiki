#The Example

The example is a state on the host which needs to be passed to the device and properly configured there for accurate play.

|ID|Card|Type|Priority|Played State|Alive|
|----|----|----|--------|------------|-----|
|0|Barracus|Commander|0|Turn 0|Yes|
|1|Lightning Cannon|Fortress||Turn 0|No|
|2|Corrosive Spore|Fortress|1|Turn 0|Yes|
|3|Chainslicer|Assault|2|Turn 1|Yes|
|4|Tempest Keep|Structure|3|Turn 3|Yes|
|5|Anvil|Assault||Turn 5|No|
|6|Cyberpod|Assault|4|Hand||
|7|Iron Maiden|Assault|5|Hand||
|8|Lead Dozer|Assault|6|Hand||
|9|Chainslicer|Assault|7|Deck||
|10|Missile Silo|Structure|8|Deck||
|11|Judgement Nova|Assault|9|Deck||
|12|Iron Maiden|Assault|10|Deck||
|13|Chainslicer|Assault|11|Deck||

Here we see various cards in play already and some of them are dead. There are cards in hand and cards in the deck. Let's assume the deck is shuffled thusly:

|ID|Card|Type|Priority|Played State|Alive|
|----|----|----|--------|------------|-----|
|13|Chainslicer|Assault|11|Deck||
|12|Iron Maiden|Assault|10|Deck||
|9|Chainslicer|Assault|7|Deck||
|11|Judgement Nova|Assault|9|Deck||
|10|Missile Silo|Structure|8|Deck||
This can be accomplished with a [modern Fisher-Yates Shuffle](https://en.m.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle) run in series.

