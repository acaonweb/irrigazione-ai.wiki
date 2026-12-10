# Self-learning and dry soil alarm

## 8b. Self-learning: each zone finds its own dose

The formula (or the AI) gives a reasonable starting dose, but every pot behaves differently: soil, drainage, sun, how big the roots are. Self-learning fixes the dose on real results.

**How to turn it on.** In the zone form (*Reconfigure*) tick **Self-learning**, or use the switch in the zone's *Schedule* box on the card. It's off by default and set **zone by zone**. The zone needs a soil moisture sensor; without one the switch has no effect.

**What it does after each watering.**
1. It notes the moisture before opening the valve.
2. After closing, it watches the sensor for **3 hours** and keeps the highest value (the peak: water takes a while to soak in).
3. It compares the peak with the **target** (60% by default, *Self-learning target* in the options):
   - within ±5 points: fine, nothing changes;
   - below: next time more water, by up to 15%;
   - above: next time less water, by up to 15%.
4. The new factor multiplies the formula or AI minutes of the following cycles. It stays between ×0.5 and ×2, and the minutes always stay between the zone's minimum and maximum.

**When a cycle doesn't count:** if it rains during the 3 hours, if the sensor doesn't send any value, if the cycle was stopped before the end of the zone, or if it was a fixed-duration cycle (manual timer or `duration`), because there the factor isn't applied.

**Where to see it.** On the card, under the switch: factor, number of cycles learned and the last peak compared with the target (for example `×1.12 · 6 cycles · 52% → 60%`). The *Learned factor* sensor of each zone keeps its history. To start over, use the `irrigazione_ai.reset_learning` action on the zone's *Self-learning* switch. Turning self-learning off keeps the factor but stops applying it.

**Which target to choose.** 60% suits most potted plants with a capacitive sensor. Lower it (50–55%) for Mediterranean plants and succulents, raise it (65–70%) for vegetables and thirsty plants. If you want different targets per zone, use two systems.

## 8. Dry soil alarm

In the *Scheduling* step set the **threshold** (25% by default; 0 = off). If a zone with a sensor stays below the threshold for 5 minutes you get **one notification** on the *Other notifications* (step 4) and the zone's *Dry soil* binary sensor turns on. You get no further notifications until moisture rises at least 3 points above the threshold: a value hovering around 25% won't flood you with messages.
