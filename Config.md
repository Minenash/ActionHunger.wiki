**Option**|**Type**|**Default**|**Description**
-----:|:-----:|:-----:|:-----
constantRegenRate|Integer|80 ticks / 4 secs|How often the constant regen is applied (in ticks)
constantRegenAmount|Float|0 (disabled)|How much health is regened when constant regen is applied (in health points)
 | | | 
constantHungerRate|Integer|80 ticks / 4 secs|How often the constant hunger is applied (in ticks)
constantHungerAmount|Float|0 (disabled)|How much exhaustion is added when constant regen is applied
 | | | 
foodRegenRate|Integer|80 ticks / 4 secs|How often regen from food is applied in ticks
foodRegenHealthMultiplier|Float|1 (disabled)|Multiplier on how much regen you get from food regen
foodRegenExhaustionMultiplier|Float|1 (disabled)|Multiplier on how much exhaustion you get from food regen
 | | | 
dynamicRegenRateCurve|Curve|`DISABLED`|The curved used for Dynamic Regen (read *Dynamic Regen*)
dynamicRegenRateMultiplier|Float|1|Stretches or Compresses the curve used (read *Dynamic Regen*)

**Dynamic Regen:**
<br>A multiplier placed on the regen rates based on the player's health. The exact formula depends on which curve you use. All of them use steps as an increment.
<br>_Step Formula:_
<br>`step = ((20 - playerHealth) * dynamicRegenRateMultiplier) + 1`
<br>_Formulas for specifc curves:_
<br>`DISABLED` - 1 (no change)
<br>`LINEAR` - step
<br>`QUADRATIC` - step^2
<br>`EXPONENTIAL` - e^step

Want the regen rate when you're at the lowest health to be x times longer than what it would be with full health, and want it to have equal steps along the way?
<br>Set `dynamicRegenRateCurve` to LINEAR
<br>Set `dynamicRegenRateMultiplier` using this formula: `(xTimesLonger - 1)/ 20`