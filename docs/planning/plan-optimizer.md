# Plan optimizer

The **Plan optimizer** is the last card under a calculated plan. It reads your plan and lists suggestions in plain text. A badge shows whether it is looking at an **OC** or a **CCR** plan.

It never changes anything. If a suggestion makes sense for your dive, change the gas or cylinder yourself in **Gas & cylinders** at the top of the page and calculate again.

| Marker | Meaning |
|---|---|
| ⚠️ | Something to fix, such as a gas that runs short or a density above the limit |
| 💡 | An idea that could improve the plan |
| ✅ | Already within your limits |

## On open circuit

- **Bottom gas** — whether it can carry more O₂ at your depth, and whether it is too dense or hypoxic at the surface.
- **Deco gases** — whether an earlier first switch or a richer last gas would help.
- **Gas switches** — where adding helium keeps the nitrogen jump smaller. See [ICD](../concepts/icd-and-hpns.md).
- **Gas volumes** — how much of each cylinder you use, including the reserve, and turn pressures as a cross-check.

## On CCR

### Diluent

- **Flush** — the diluent's PPO₂ at your deepest point should be below your bottom setpoint. Otherwise a flush can't bring a high loop PPO₂ down. If it isn't, the optimizer suggests an O₂ percentage.
- **Loop density** — if it is above 5.2 g/ℓ, the optimizer says how much helium would bring it down. See [Gas density](../concepts/gas-density.md).

### Bailout gases

- **Short gases** — which gas runs short and by how much.
- **Breathability** — whether a gas would be hypoxic or too rich where the ascent needs it.
- **Density** — each bailout gas on open circuit at the deepest point where you breathe it.
- **Deep bailout O₂** — whether it can carry more O₂ within your working PPO₂ limit.
- **Switched-off cylinders** — whether ticking one would make the bailout sufficient, or shorter by 2 minutes or more.
- **Unused or oversized cylinders** — gas you could leave behind or carry in a smaller cylinder.
- **Gas switches** — where helium would keep the switch inside the rule of fifths.

### A different bailout set

The app also tries combinations of gases on your exact dive. It shows one in a single line when:

- your bailout is **not sufficient** — it suggests the set with the fewest cylinders; or
- your bailout is sufficient, but another set makes the ascent **at least 15 % shorter** with no more cylinders.

For example:

> 💡 A set that would cover this bailout: 19/50 from 60 m (1 × 11.1 ℓ), 50/15 from 21 m (1 × 11.1 ℓ), 100/0 from 6 m (1 × 11.1 ℓ). Bailout TTS 50 min. Based on 207 bar fills with 10% reserve.

How it gets there:

- The cylinder size and fill come from your largest bailout cylinder. Without one, it uses 11.1 ℓ at 207 bar.
- It adds 10 % to the gas needed.
- The deepest gas stays within your **max working PPO₂**, the others within your **max deco PPO₂**.
- Every gas gets enough helium to stay at or below 5.2 g/ℓ.
- Extra helium keeps each switch inside the rule of fifths. If no set works that way, it tries again without this rule and says so.

If the set needs more than four cylinders, the app adds that this is more than one diver carries and calls for staged or team bailout.

In **group** bailout mode, the optimizer shows what happens if one diver uses the whole listed set. It does not check whether the gas is enough for the team.

!!! warning "Suggestions, not a plan"
    The optimizer does not know your training, your team, your conditions or what gas you can get. Treat a suggestion as something to think about, and check the resulting plan against a trusted desktop planner before you dive it.
