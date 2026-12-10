# Zones

## 2. A zone's data, explained

**Flow rate (L/min).** How much water comes out of the zone in one minute. It turns minutes into liters and back. Two ways to get it:
- *from the drippers*: number of drippers × liters/hour of each ÷ 60. For example 22 drippers at 2 L/h give 22 × 2 ÷ 60 = **0.73 L/min**;
- *by measuring*: put a dripper (or the end of the line) in a measuring jug for 5 minutes, divide the liters by 5 and, if you measured a single dripper, multiply by the number of drippers.

**Minimum and maximum duration.** Any result (formula or AI) is kept within these limits. The minimum avoids pointless 1-minute runs, the maximum protects you from a wrong value. The exception is the AI deciding 0 liters for a zone: then the zone stays closed.

**Coefficient.** A multiplier for the default formula: 1 = unchanged, 1.2 = 20% more water, 0.8 = 20% less. Handy for a zone that dries out before the others.

**Soil volume (L).** How much soil there is to wet. The AI uses it to size the liters: more soil, more water to reach the same moisture. To estimate it:
- rectangular planter: length × width × soil depth, in cm, ÷ 1000. For example 100 × 20 × 18 cm = **36 L**;
- round pot: 3.14 × radius × radius × depth, in cm, ÷ 1000;
- several pots on the same line: add up the volumes.

**Exposure.** Which side the zone gets the sun from (north, south, east, west). South and west dry out more, north less. The AI uses it; in the formula it is available as the `exposure` variable.

**Plants.** Write in your own words what grows in the zone, as precisely as you can: "rosemary, lavender and thyme in a planter", "tomatoes and basil", "lemon tree in a 50 cm pot", "freshly transplanted geraniums". The AI knows the water needs of common plants and doses accordingly: Mediterranean plants want little, vegetables, flowers and young plants more. You can also use them in the formula with the `plants` variable.

**Zone formula.** Optional: if you write one, it applies only to this zone and replaces the system's formula (see step 6).

**Several passes (optional).** At the bottom of the zone form there's a **Several passes (optional)** section, collapsed while the zone does a single pass. Use it when the water runs off instead of soaking in: clay or compacted soil, slopes, small pots that drain straight out of the bottom.
- **Passes:** how many parts to split the dose into (1 to 6). With 1 the zone waters in one go, as usual.
- **Pause between passes:** minutes with the valve closed between one pass and the next (15 by default), the time the water needs to sink in.

The total dose doesn't change: 24 minutes in 3 passes are 3 openings of 8 minutes. With water by liters, each pass delivers its share of the liters. In parallel each zone does its own passes with its own pauses. In sequence the first pass of every zone goes first, then the second and so on: one zone's pause is used to water the others, and it only waits if the others finish before the pause is over. During the pause the card shows *⏸ pause · pass 1/3* and the expected end, which includes the pauses. Self-learning watches the moisture after the last pass.
