By using the command **dragonball/scouter**, one can see the power level of an individual unit.

Using it without an argument will give you the standard weighted battle power, which is equivalent to their current ki level squared divided by 2500.

Using it with the -citizens argument will give you the weighted battle powers of all of your citizens.

Using it with the -all argument will give you the weighted battle powers of all units on the map who have one.

Using it with the -accurate argument will replace the weighted battle power simply with the unit's willpower+focus+endurance, which is the basic initial calculation for ki. This is the unit's current potential, not counting transformations or multipliers (so a super saiyan will still have an -accurate level of 10,000 even when they actually have 510,000 ki and a battle power of 104,040,000).

Using it with the -legacy argument will give you the earlier battle power calculation, which was based on body size, exhaustion, attributes, windedness and other things.