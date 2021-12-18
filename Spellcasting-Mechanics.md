## Introduction
The first step to learning Magick is to obtain a wand and a spell. The only way to currently get a wand or a spell is through commands, though this will change in the future. In order to get a wand and a spell, use the /cgive command.

## Wand Statistics
### Shuffle
Can be yes or no. If the wand is a shuffle wand it will go through the spells in its inventory in a random order.

### Spells/Cast
This represents the number of spells that the wand will cast during one cast cycle. This number is always smaller or equal to the capacity of the wand.

### Cast Delay
The time between each cast.

### Recharge Time
After all spells in the wand have been cast, the wand will enter its recharge state. This is the time it will take before it is ready to cast again.

### Mana Max
Each spell costs mana to cast. This number represents the maximum mana that can be used before a spellcasting cycle is cancelled.

### Mana Charge Speed
The speed at which mana is replenished to the wand, given in mana/sec.

### Capacity
The number of spells that the wand can contain.

### Spread
This number represents the potential random spread of the spells projectiles, measured in degrees. A positive spread causes inaccuracy. Negative spread does not cause inaccuracy, it instead mitigates any potential spread modifier of spells contained within the wand.

### Always Cast
A list of spells that the wand will always cast at the beginning of a spellcast cycle. Not yet implemented fully.