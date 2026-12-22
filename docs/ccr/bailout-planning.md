# Bailout planning

On a closed-circuit rebreather, **bailout** is the open-circuit gas you breathe if the loop becomes untrustworthy — a flooded scrubber, a controller failure, a hypoxic or hyperoxic loop, anything that means you can no longer breathe the unit. From that moment you are an open-circuit diver, and you must still complete your full decompression obligation on the gas you carry.

AeroPlus Deco plans for exactly that. It **recomputes the whole decompression schedule on open circuit** using your bailout gases, and tells you for **each gas** whether you carry enough to reach the surface.

!!! warning "Why this is its own calculation"
    The decompression you owe on open circuit is **not** the same as the loop schedule. On the loop you breathe an optimal high-PPO₂ mix at every stop, so you off-gas quickly. On open circuit you breathe fixed cylinder mixes, the inert load is higher, and the obligation grows. Reusing the loop TTS for bailout would **understate** the gas and time you actually need. AeroPlus Deco re-runs the plan on the bailout gas instead — so the bailout numbers are usually longer and gassier than the loop figures, and that is correct.

## Bailout mode

In the **Closed Circuit Setup** card, **Bailout** can be set to:

| Mode | Meaning |
|---|---|
| **Independent** | Every diver carries enough open-circuit gas to self-rescue from the worst point of the dive. AeroPlus Deco builds a full open-circuit bailout decompression schedule for this case. |
| **Group / team** | The team shares bailout, so a single diver's cylinders need not cover the entire obligation alone. The app doesn't build a per-diver schedule or judge the volume, but it still warns if the listed gases leave a depth uncovered. |

The bailout decompression schedule described on this page is produced in **independent** mode — the most conservative assumption. **Group** is the default when you first switch a plan to CCR, so choose Independent if you want the schedule.

## Using the diluent as bailout

A common minimal-bailout setup (Halcyon Symbios and similar) is to breathe the **diluent open-circuit** through the bailout valve as your deep bailout gas. Enable this with:

> ☑ **Diluent doubles as OC bailout**

You find it in the **Closed Circuit Setup** card, under *Bailout planning*, just below the Independent and Group buttons. It is off by default and saved for each plan. A new plan takes over the tick and the diluent reserve from the plan you had open, so a chest-mount diver sets it once. Changing it afterwards affects only the plan you are in.

A new plan also copies the cylinder pressures. If you don't refill between dives, enter the actual pressure for the next dive; otherwise the app counts bailout gas you no longer have.

| Your unit | Setting |
|---|---|
| Chest mount, where large back cylinders feed the loop and also serve as bailout | Tick it |
| Rebreather with a small diluent cylinder and separate bailout cylinders | Leave it unticked. The diluent is then left out of the bailout completely |

When ticked, AeroPlus Deco adds your diluent to the bailout gas pool and breathes it open-circuit — no setpoint, no oxygen boost, just the raw diluent mix at depth. A **diluent reserve** (default 50 bar) is held back, since the diluent has already done work keeping the loop topped up on the way down. The bailout card shows the pressure that is left **after** this reserve: a cylinder filled to 230 bar appears as 180 bar.

Because the diluent is usually your *leanest* (most hypoxic) gas, the plan starts the bailout on the diluent and switches to richer carried gases as you ascend. If the diluent holds too little gas for its part, see [when a gas is too small](#when-a-gas-is-too-small).

## The bailout decompression schedule

The schedule is shown as an open-circuit stop table, in the same runtime-based format as the main deco plan:

```
→   60.0   22 min   +2     18/60 (dil)
↗   30.0   25 min   +3     18/60 (dil)
→   30.0   26 min   +1     18/60 (dil)
↗   21.0   29 min   +3     18/60 (dil)
⊙   21.0   30 min   +1     ⊙ 50/0
→   18.0   32 min   +2     50/0
→   15.0   35 min   +3     50/0
→   12.0   39 min   +4     50/0
→    9.0   46 min   +7     50/0
⊙    6.0   48 min   +2     ⊙ 100/0
→    6.0   69 min   +21    100/0
↗    0.0   71 min   +2     100/0
```

*Example: bailing out after 20 min at 60 m, with the 18/60 diluent as deep bailout plus 50 % and O₂.*

| Column | Meaning |
|---|---|
| **Arrow** | Ascent (↗), stop (→), or a gas switch (⊙) |
| **Depth** | Stop depth in metres |
| **Runtime** | Cumulative runtime, continuing from the dive — it starts at the dive's bottom-phase runtime at the moment of bailout, not from zero |
| **Duration** | Whole-minute time on that row, with any folded 3 m ascent included |
| **Gas** | The bailout gas being breathed; `(dil)` marks the diluent |

A few things about how the table reads:

- **The runtime continues from the dive.** Bailout is checked at the **end of each level** of the dive, at that level's real depth, and the card shows the worst case. So the Runtime column begins at that dive runtime rather than restarting at zero. The total bailout TTS (time from bailout to the surface) is the headline figure above the table.
- **3 m ascents are folded in.** A single 3 m step between stops is only a few seconds, so it isn't drawn as its own line — its time is rolled into the next stop's duration. A larger gap (where intermediate levels were skipped) keeps its own ascent (↗) line, and the first ascent to the first stop and the final ascent to the surface are always shown.
- **Durations are whole minutes**, derived from the rounded runtimes, so they always sum to the runtime without drift.

### Gas switches cost time

Every ⊙ row is a real open-circuit gas switch and is charged your configured **Gas switch time** — the pause while you change regulators and confirm the new gas. That pause is added to the runtime and to the gas required, exactly as it would be in the water.

### More than five hours

If the ascent takes more than **5 hours** on your bailout gases, the app stops and reports **not decompressible** instead of printing endless shallow stops. This happens when the only gas you have left for the shallow stops carries too much inert gas. More of the same gas doesn't solve it; a richer gas does.

## Bailout TTS vs maximum loop TTS

Two different time-to-surface figures appear for a CCR plan, and they answer different questions:

- **Bailout TTS** — how long it takes to surface **on open circuit** if you bail out now. This is the headline figure on the bailout card.
- **Maximum loop TTS** — the bailout-limited ceiling for staying **on the loop**, shown under the ascent trigger. Oxygen and scrubber are not modelled, so bailout gas is the only consumable that bounds it. See [maximum TTS on CCR](oxygen-and-scrubber.md#maximum-tts-on-ccr).

They are deliberately separate: one is your escape plan, the other is your loop endurance.

## Is your bailout enough?

AeroPlus Deco checks **every gas separately**. The bailout is only sufficient when all of these are true:

- each gas holds enough for its own part of the ascent;
- no gas is breathed where it is hypoxic or above your max deco PPO₂;
- at least one gas is breathable at the surface;
- the ascent finishes within 5 hours.

The card still shows total litres, but the total does not decide the result:

- **Required** — total open-circuit volume to surface from the worst point, including every gas-switch pause.
- **Available** — usable volume across the bailout cylinders in the schedule (and the diluent, less its reserve, if diluent-bailout is on).

If a gas falls short, the banner turns **red** and names it:

> 10/70 needs 2527 ℓ, carried 630 ℓ.

!!! info "Why a large total isn't enough"
    Picture a 120 m dive with a 3 ℓ cylinder of 10/70 and plenty of 18/45, 50 % and O₂. There may be enough litres in total, but you can't breathe the 18/45 until 78 m. The 10/70 has to last from 120 m to there, and it doesn't. Before **v2026-12-16a** the app compared totals only and could call such a set sufficient. Recalculate CCR plans you made with an older version.

Cylinders with the **same mix** count as one supply. Each cylinder is also drawn as a gas bar, so you can see which one does the work and where the margin is. Blue is gas used, grey is gas left. A gas that runs short is marked **OVER**. See [reading the output](../planning/reading-the-output.md) for the bar conventions.

!!! info "Why one gas can be nearly empty while another is nearly full"
    The app switches to the richest usable gas and stays on it, because that gives the shortest ascent. Most gas goes on the last long stop. Bailing out from 35 m with 22/10 and 50 %, you switch at 21 m. An 18-minute stop at 6 m then uses about 580 ℓ of the 50 % at 20 ℓ/min, while the 22/10 is hardly touched.

### When a gas is too small

If a gas can't cover its part, the app tries the ascent again **without that gas** and recalculates all stops. If the remaining gases get you to the surface, it uses that schedule and says which gas it left out. This usually means a longer ascent, because you stay on a leaner gas for longer.

If that doesn't work either, the result stays red.

## Surface and hypoxic-gas warnings

Bailout gas only helps if you can breathe it:

- **Nothing breathable at the surface** — if even your richest bailout gas has a PPO₂ below the hypoxic floor (default 0.18) at 0 m, the plan flags it in red. You need a richer gas to finish the ascent, so the bailout is not sufficient.
- **Hypoxic diluent** — if the diluent (used as bailout) is too lean to breathe shallow, the plan notes the approximate depth above which it is no longer safe, so you know you must already be on a richer gas by then.

This mirrors the **Diluent PPO₂** column in the runtime schedule — see [setpoints](setpoints.md#reading-setpoints-in-the-output).

### A hypoxic deep bailout gas

Deep dives need a lean bailout gas. At 120 m, 10 % O₂ is about the most you can breathe within PPO₂ 1.4, but a 10 % mix is hypoxic above about 8 m. You therefore need at least one other gas that takes over before that depth and is breathable to the surface.

The app checks the whole range from your maximum depth to the surface and names any gap, in both independent and group mode:

| Bailout gases | Result |
|---|---|
| 10/70 only | 0–7 m not covered |
| 10/70 + O₂ | 7 m not covered: the 10/70 is already hypoxic and O₂ is only usable from 6 m |
| 10/70 + 50 % (+ O₂) | Covered from 120 m to the surface |

Covering every depth is the first step. Each gas must also hold enough volume for its part of the ascent.

## Where to find it in the app

In CCR mode the bailout content has its own card (titled **Bailout**), below the gas plan and ascent trigger. The [Plan optimizer](../planning/plan-optimizer.md) follows it with suggestions. The full bailout schedule, the sufficiency banner, the per-cylinder bars, and any warnings are all there. The schedule is also included in the **print / PDF report**.

## Settings that feed the calculation

| Setting | Role in bailout |
|---|---|
| **Gas usage emergency** (emergency SAC) | Consumption rate for the whole bailout ascent, or only for the first minutes if you have limited the elevated rate. Your normal and deco rates then apply to the rest |
| **Bailout switch time** | The initial pause as you come off the loop onto OC bailout |
| **Gas switch time** | The pause at every subsequent OC gas switch |
| **Max deco PPO₂** | The depth at which each richer gas becomes usable |
| **Max working PPO₂** | The warning limit for the gas you breathe first, at depth |
| **Ascent speed** | Rate between stops |
| **Min surface PPO₂** | The hypoxic floor (0.18 or 0.16) used for the surface-breathability check, and for the bailout range in [Best mix](../tools/best-mix.md) |

## Caveats and limitations

!!! warning "Cross-check before you rely on it"
    The bailout schedule is a planning aid, not gospel. **Verify every bailout plan against a second planning source** before relying on it in the water. You are responsible for the plan you dive.

- **A short gas is all or nothing.** The app does not split a stop between a nearly empty cylinder and another gas. It uses a gas for its whole part, or leaves it out.
- **It assumes you execute perfectly.** The numbers assume you bail at the planned worst point, breathe at the emergency SAC, ascend at exactly the set rate, and hit every stop. Real emergencies are messier and real consumption is usually higher — plan conservatively.
- **Single failure.** Like rock bottom, the model covers one loop failure for one diver, and counts on every bailout gas you have selected. Cascading problems need more margin.

## Practical tips

- **Carry a useful deep bailout.** A very lean deep mix (e.g. 16/58) breathed open-circuit produces enormous, impractical shallow stops — it is a poor standalone bailout. Make sure your bailout progression includes gases rich enough to clear the obligation in sensible time.
- **Watch the first switch depth.** If your only breathable shallow gas comes on late, your deep bailout has to carry more of the dive — check its own bar in the Bailout card.
- **Re-check after any change.** Changing depth, bottom time, diluent, or bailout fill re-runs the schedule. Glance at the sufficiency banner each time.

!!! note "Open circuit is the fallback, not the plan"
    Sufficient bailout means you can probably get out if the loop fails — it does not make the loop failure safe. Train your bailout drills, keep your gas analysed and labelled, and treat the schedule as the minimum you must beat, not the target you aim for.
