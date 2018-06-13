## Stats
This is how the stats are calculated;

Hit Points:\
           ( (IV + 2 * BaseStat + (EV/4) ) * Level/100 ) + 10 + Level

Attack, Defense, Speed, Sp. Attack, Sp. Defense:\
           (((IV + 2 * BaseStat + (EV/4) ) * Level/100 ) + 5) * Nature Value

A pokemon's base stat is based on what pokemon species it is. The nature value is either 1, 0.9, or 1.1

## damage calculation
((((2 * Level / 5 + 2) * AttackStat * AttackPower / DefenseStat) / 50) + 2) * STAB * Weakness/Resistance * RandomNumber * Modifiers

the attack/defense stat is the pokemon's attack/defense or special attack/defense based on the type of move being used. however this number will also include stat boosts and other modifiers from items or abilities\
the attack power is based on the move being used\
the STAB is 1.5 if the move being used is the same type as the pokemon\
weakness/resistance is 0.25, 0.5, 1, 2, or 4 based on the moves type and the target pokemons type\
the random number is a random float from 0.85 to 1.0\
the modifiers are what ever other modifiers there are from items, abilities, and so on. there can be quite a few
