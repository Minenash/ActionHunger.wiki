20 ticks ≈ 1 second
**Option**|**Type**|**Default *(Vanilla)***|**Description**
-----:|:-----:|:-----:|:-----
constantRegenRate|Integer|80 ticks|How often the constant regen is applied (in ticks)
constantRegenAmount|Float|0|How much health is regened when constant regen is applied (in health points)
 | | | 
constantExhaustionRate|Integer|80 ticks|How often the constant exhaustion is applied (in ticks)
constantExhaustionAmount|Float|0|How much exhaustion is added when constant regen is applied
 | | | 
starvationDamageRate|Integer|80 ticks|How often damage applies when you have no hunger (in ticks)
starvationDamageAmount|Float|1|How much the player is damaged when starvation damage is applied (in health points)
 | | | 
foodRegenRate|Integer|80 ticks|How often regen from food is applied (in ticks)
foodRegenHealthAmount|Float|1 |How much regen you get from food regen
foodRegenExhaustionAmount|Float|1|Multiplier on how much exhaustion you get from food regen
foodRegenMinimumHunger|Integer|18| The minimum amount of hunger you need for food regen to apply
 | | | 
hyperFoodRegenRate|Integer|80 ticks|How often hyper-regen from food is applied (in ticks)
hyperFoodRegenHealthMultiplier|Float|1 |Multiplier on how much regen you get from food hyper-regen
hyperFoodRegenExhaustionMultiplier|Float|1|Multiplier on how much exhaustion you get from food hyper-regen
hyperFoodRegenMinimumHunger|Integer|20| The minimum amount of hunger you need for food hyper-regen to apply
 | | | 
dynamicRegenRateCurve|Curve|`DISABLED`|The curved used for Dynamic Regen (see *Dynamic Regen*)
dynamicRegenRateMultiplier|Float|1|Stretches or Compresses the curve used (see *Dynamic Regen*)

**FoodRegen vs HyperFoodRegen**
<br>In minecraft, there's two levels of healing you can get from food. This wiki page refers to them as hyper and normal.
* **Hyper** is when you have a full hunger bar and some saturation
  * `f = min(playerSaturation, 6)`
  * `heal = (f / 6) * hyperFoodRegenHealthMultiplier`
  * `exahustion = f * hyperFoodRegenExhaustionMultiplier`
* **Normal** is when yo have 18 or more hunger points
  * `heal = foodRegenHealthAmount`
  * `exahustion = foodRegenExhaustionAmount`

If the hyper level applies, then the normal doesn't 

**Dynamic Regen:**
<br>A multiplier placed on the regen rates based on the player's health. The exact formula depends on which curve you use. All of them use steps as an increment.
<br>_Step Formula:_
<br>`step = ((20 - playerHealth) * dynamicRegenRateMultiplier) + 1`
<br>_Formulas for specifc curves:_
* `DISABLED` - 1 (no change)
* `LINEAR` - step
* `QUADRATIC` - step^2
* `EXPONENTIAL` - e^step

Want the regen rate when you're at the lowest health to be x times longer than what it would be with full health, and want it to have equal steps along the way?
<br>Set `dynamicRegenRateCurve` to LINEAR
<br>Set `dynamicRegenRateMultiplier` using this formula: `(xTimesLonger - 1)/ 20`