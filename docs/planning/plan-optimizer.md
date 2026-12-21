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
- **Unused cylinders** — gas the ascent never uses, so you could leave it behind.
- **Oversized cylinders** — see [smaller cylinder](#a-smaller-cylinder) below.
- **Nearly empty cylinders** — a gas that uses more than 90 % of what you carry. If another selected gas can take over, the optimizer names it and shows how much is left: *"50/0 uses 90% of what you carry. If it runs low, you can go back to 22/10, which has 2007 ℓ left. Stops on it take longer."* If no other gas can, it says there is little margin.
- **Bailing out from the loop** — whether the first switch, from the loop to your deepest bailout gas, raises inspired nitrogen by 0.5 ata or more and goes over the rule of fifths. If so, it names a mix with enough helium. See [ICD](../concepts/icd-and-hpns.md).
- **Gas switches** — where helium would keep the switches between bailout gases inside the rule of fifths.

### A smaller cylinder

If a gas uses less than 40 % of what you carry, the optimizer may suggest less of it:

> 💡 22/10 uses only 13% of what you carry. A cylinder of two thirds the size still covers this bailout with 50 bar left, counting on all your selected bailout gases.

It only appears if a cylinder two thirds the size, filled to the same pressure, covers that gas's part of the bailout and still has 50 bar left. If you carry several cylinders of the same mix, it checks whether one fewer is enough.

The check counts on **every bailout gas you have selected**, including the diluent if **Diluent doubles as OC bailout** is ticked. It does not plan for losing one of them. To see what happens without a certain cylinder, untick it and look at the bailout again.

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
- Extra helium keeps each switch between gases inside the rule of fifths. The switch from the loop gets extra helium too if it raises inspired nitrogen by 0.5 ata or more. If no set works that way, it tries again without this rule and says so.

If the set needs more than four cylinders, the app adds that this is more than one diver carries and calls for staged or team bailout.

In **group** bailout mode, the optimizer shows what happens if one diver uses the whole listed set. It does not check whether the gas is enough for the team.

!!! warning "Suggestions, not a plan"
    The optimizer does not know your training, your team, your conditions or what gas you can get. Treat a suggestion as something to think about, and verify the resulting plan against a second planning source before you dive it.
