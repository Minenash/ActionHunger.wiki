[int]`constantRegenRate` - How often the constant regen is applied in ticks (default 80 - 4 secs)
<br>[float]`constantRegenAmount` - How much health is regened when constant regen is applied (default 0 - disabled)

  [int]`constantHungerRate` - How often the constant hunger is applied in ticks (default 80 - 4 secs)
<br>[float]`constantHungerAmount` - How much exhaustion is added when constant hunger is applied (default 0 - disabled)

  [int]`foodRegenRate` - How often regen from food is applied in ticks (default 80, aka 4 secs)
<br>[float]`foodRegenHealthMultiplier` - Multiplier on how much regen you get from food regen (default 1 - disabled)
<br>[float]`foodRegenExhaustionMultiplier` - Multiplier on how much exhaustion you get from food regen (default 1 - disabled)

**Dynamic Regen:**
<br>A multiplier placed on the regen rates based on the player's health. The exact formula depends on which curve you use. All of them use steps as an increment.
<br>_Step Formula:_
<br>`step = (20 - playerHealth) * dynamicRegenRateMultiplier + 1`
<br>_Formulas for specifc curves:_
<br>`DISABLED` - 1 (no change)
<br>`LINEAR` - step
<br>`QUADRATIC` - step^2
<br>`EXPONENTIAL` - e^step

[curve]`dynamicRegenRateCurve` - The curve mentioned above (default `DISABLED`)
<br>[float]`dynamicRegenRateMultiplier` - Stretches or Compresses the curve used (default 1)