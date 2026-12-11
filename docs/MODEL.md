# Interior Ballistics Estimator — Model Description

> Formal description of the **energy–efficiency model** used by the *Interior
> Ballistics Estimator*, its unknown parameters, and the calibration procedure.
> This is the model promoted for use; the legacy thermodynamic ODE clone (GRT) is
> kept only for pedagogical exploration and is known to under-predict pressure and
> velocity.

## 1. Scope and rationale

The estimator predicts **muzzle velocity** $v_0$ and (indicatively) **peak chamber
pressure** $P_\max$ for a small-arms cartridge load, plus an approximate
pressure/velocity curve along the bore.

It is a **lumped-parameter (0-D)** model — the model family that the field's review
literature [6] identifies as the standard for fast parametric work (vs the heavier
multiphase CFD codes), while noting that such 0-D models structurally cannot capture
pressure waves or flame-spread non-uniformity, so their **pressure output is inherently
indicative**. The same review also observes that the published models (0-D and CFD
alike) are **overwhelmingly built and validated for medium/large-calibre artillery**
(AGARD test gun) and that **small-calibre guns are under-served** — which is exactly why
transplanting an artillery-lineage combustion solver (GRT, QuickLOAD, TorShot) onto
small arms is ill-conditioned, and motivates the data-calibrated approach here.

This estimator deliberately does **not** integrate a burn-rate ODE. The reason is
structural: faithful 0-D solvers (QuickLOAD, Gordon's Reloading Tool) rely on a
propellant **form function** and an **energy-partition model** that are proprietary and
were never published (the GRT author is deceased). Attempts to calibrate the open
burn-rate ODE against published data plateaued at ~16 % RMS because a single burn
process couples velocity and pressure into an inconsistent ("over-peaked") pressure
curve. (The closed-form **Mayer–Hart** lumped model [2,7] is the closest published analogue
to the η_b/η_p approach used here; we implemented it as an independent cross-check — it
corroborates the velocity coupling at ~9 % RMS but is itself out of its formal validity
envelope for smokeless small-arms loads and is not a remedy for the pressure scatter. See
Appendix A and §6.)

The energy–efficiency formulation sidesteps this by **decoupling** the velocity and
pressure predictions into two physically interpretable efficiencies that are
**calibrated on manufacturer data** instead of derived from the unknown form
function.

## 2. Notation

| Symbol | Meaning | Unit |
|---|---|---|
| $m$ | bullet mass | kg |
| $C$ | propellant charge mass | kg |
| $m_e = m + C/3$ | effective mass (Lagrange approximation) | kg |
| $d$ | bore (groove) diameter | m |
| $A = \pi d^2/4$ | bore cross-sectional area | m² |
| $L_b$ | barrel length | m |
| $L_c$ | case length | m |
| $L = L_b - L_c$ | bullet travel in the bore | m |
| $V_0$ | effective chamber (case) volume | m³ |
| $\rho_b$ | propellant bulk (pour) density | kg/m³ |
| $Q_\mathrm{ex}$ | propellant specific energy (heat of explosion) | J/kg |
| $B_a$ | propellant vivacity coefficient | – |
| $v_0$ | muzzle velocity | m/s |
| $P_\max$ | peak chamber pressure | Pa |
| $E_k = \tfrac12 m_e v_0^2$ | muzzle kinetic energy | J |

## 3. Governing equations (formal model)

### 3.1 Velocity — ballistic efficiency $\eta_b$

The **ballistic efficiency** is defined as the fraction of the propellant's chemical
energy that appears as muzzle kinetic energy:

$$\eta_b \equiv \frac{E_k}{C\,Q_\mathrm{ex}} = \frac{\tfrac12 m_e v_0^2}{C\,Q_\mathrm{ex}}.$$

Solved for velocity:

$$\boxed{\,v_0 = \sqrt{\dfrac{2\,\eta_b\,C\,Q_\mathrm{ex}}{m_e}}\,}$$

$\eta_b$ is **geometry-free** — it depends only on masses, energy and burn
completeness — which is why velocity can be modelled across cartridges without bore
geometry.

> **Theoretical grounding (not just curve-fitting).** This definition is *not* an ad-hoc
> empirical convenience: it is exactly the muzzle-energy relation of the classical
> closed-form **Mayer–Hart** lumped model (Corner [2]; Mayer & Hart [7]). Their Eq. (22)
> can be written $E_m = C\,Q_\mathrm{ex}\cdot\eta_b^{\mathrm{MH}}$ with
> $\eta_b^{\mathrm{MH}} = 1 - e^{-(\gamma-1)r}\,[1-(\gamma-1)\varphi]^{-1}$ — i.e. the same
> "fixed fraction of the chemical energy reaches the muzzle" structure, with an analytic
> expression for that fraction in terms of the expansion ratio $r$ and loading $\varphi$.
> We replace that analytic fraction by a **data-calibrated $\eta_b$**. Computing it per-load
> from the Mayer–Hart constants instead is possible (we implemented it, Appendix A) but needs
> per-powder thermochemistry *and* a measured pressure, and is no more accurate (~9 % RMS) —
> so Mayer–Hart serves as the **theoretical scaffold of the retained approach** while the
> calibration supplies the working constants. Full derivation, the numerical check
> ($E_k/(C Q_\mathrm{ex})=0.285\approx\eta_b$) and a runnable cross-check are in **Appendix A**.

**Hybrid fallback (no $Q_\mathrm{ex}$/$B_a$).** Since the *effective* specific energy
$E_\mathrm{eff} = \eta_b\,Q_\mathrm{ex}$ is near-universal across smokeless powders
(≈ 1.1 MJ/kg, CV ~17 %), a powder with only its bulk density known can be predicted
from a fitted $E_\mathrm{eff} = a + b\,(\varphi/100)$:
$v_0 = \sqrt{2\,E_\mathrm{eff}\,C / m_e}$. Leave-one-powder-out shows this matches the
$\eta_b$ path (**10.1 % vs 9.8 %**) — the GRT-specific constants add almost nothing at
cold start. The tool uses the $\eta_b$ path when $Q_\mathrm{ex}$ and $B_a$ are present,
and the $E_\mathrm{eff}$ fallback otherwise (coefficients in `model_coefficients.json`).

In the fallback, **bulk density `pcd` is optional**: it enters only through the fill
ratio, which feeds the domain warnings and the (weak) pressure term — *not* the
velocity (a constant $E_\mathrm{eff}$ scores 10.05 % LOPO vs 10.06 % with the fill
term). When `pcd` is absent, fill defaults to a nominal 100 %, so a velocity estimate
needs only charge and bullet mass.

**Barrel-length scaling.** $\eta_b$ is geometry-free, so the equation above yields the
velocity **at the calibration (reference) barrel** $L_\text{ref}$ — the test-barrel length
the manufacturer data was measured at. The muzzle velocity at the *user's* barrel
$L_\text{user}$ is then obtained, for a **rifle** cartridge, with **Powley's rule** on the
expansion ratio, $v_0 \propto \sqrt{1 - R^{-1/4}}$, $R = 1 + A x / U$ ($x$ bullet travel, $U$ the
usable case capacity, the user's if entered; `VelocityModel.scaleByBarrelFor`), in the form of the
kwk.us calculator after Davis (1981). On 43 published cut-down series it beat a fixed exponent on
15 of 18 rifles, including the 6 barrels of two sources independent of the first experimenter
(sign test p = 0.004; [`BARREL_LENGTH.md`](BARREL_LENGTH.md)); the gain is small near the .308's
expansion ratio and large on magnums. Switched on 2026-10-11: the estimator's own validations
barely move, because manufacturer test barrels are close to the reference barrel (Lyman rifle
RMS 10.6 → 10.5 %, anchored leave-one-out 3.7 % unchanged); at a 16-inch user barrel the
displayed velocity drops by 1.3 % in the median, by up to 4.5 % on the largest magnums.
**Handgun** cartridges keep the empirical **power law** $v_0(L) = v_\text{ref}\,(L/L_\text{ref})^{k}$,
$k = 0.15$ on bullet travel (`VelocityModel.scaleByBarrel`), the median of 19 rifle series
(0.10–0.28; `scripts/barrel_exponent_fit.py`): no handgun cut-down series has been tested.
The former 0.27, credited to Powley/Litz, matched no measurement found; Powley's own rule is
$R^{-1/4}$ on the expansion ratio, not a power of barrel length.
A velocity the user *supplies* is displayed at the barrel it was measured on: a chronograph
`vmeas` as entered, a rifle anchor fitted from a chrono ladder scaled by the same law from the
barrel the ladder was fired with, kept with the anchor (2026-12-10). Neither feeds the pressure,
which always comes from the predicted velocity at $L_\text{ref}$ (§3.5, *User data*). Velocity
thus **rises with barrel length** (with diminishing returns) while peak pressure stays
barrel-independent — the physically correct pairing. Until 2026-12-10 the user's velocity was
scaled back to $L_\text{ref}$ and fed the pressure equation; the anchor did not keep its barrel,
so shortening the barrel after anchoring raised the pressure (.308 + RS52, 600 → 400 mm:
3599 → 3825 bar). Far from $L_\text{ref}$ (ratio outside
~0.6–1.7) the extrapolation is flagged and best confirmed at the chronograph.

**User case capacity (loading-density assumption, 2026-10-13).** When the user enters a usable
case capacity $V$ different from the nominal $V_n$, the prediction is first made at $V_n$ (anchor
or cold model), then scaled as for the charge of the same loading density in the nominal case:
with $r = V_n/V$, $E_\mathrm{eff} \times r^{\delta}$ and $\eta_p \times r^{\delta-\gamma}$, i.e. at equal
charge $v_0 \propto r^{\delta/2}$ and $P_\max \propto r^{\gamma}$ (local-law exponents, §3.5). A case 10 %
smaller thus gives +23 % pressure and +4.6 % velocity. Before this date the UI applied the
*cold* model's fill and expansion-ratio terms instead — a regression across cartridges and
powders, silent about volume within one cartridge: a case 10 % smaller *lowered* the displayed
pressure by 0.7 % (.308 + Varget). The legacy burn-rate solver (`legacy/grt_solver.js`, explicit
chamber volume) gives, at equal charge, $d\ln P/d\ln V$ = −2.1 to −2.3 and $d\ln v/d\ln V$ ≈
−0.4 to −0.5 (.308 + RS 52, 9 mm + RS 12); the assumption gives $-\gamma \approx -2.0$ and
$-\delta/2 \approx -0.43$. It is not validated on measurements, and the UI says so. Usable capacity
entered as *full* (empty case to the brim) is converted with 0.90 for a rifle (median of 21
Peterson-measured cartridges, `calibers/facteur_utile.py`) and 0.66 for a handgun (no source).

### 3.2 Peak pressure — piezometric efficiency $\eta_p$

The **piezometric efficiency** relates the (work-equivalent) mean pressure to the
peak pressure. Equating the work done on the projectile to its kinetic energy,
$\bar P\,A\,L = E_k$, and writing $\eta_p \equiv \bar P / P_\max$:

$$\boxed{\,P_\max = \dfrac{\tfrac12 m_e v_0^2}{\eta_p\,A\,L}\,}$$

Pressure therefore depends on bore geometry ($A$, $L$) and on $\eta_p$.

> **Peak pressure is evaluated at a reference (test-barrel) travel, not the user's barrel.**
> Peak chamber pressure forms in the first few centimetres of bullet travel (the Le Duc
> peak is at $x=b/2$) and is **physically almost independent of total barrel length**. But
> the identity above ($\bar P\,A\,L = E_k$ with $E_k$ frozen, since velocity is
> geometry-free, §3.1) would make $P_\max \propto 1/L$ — so lengthening the barrel would
> *spuriously* lower the predicted peak pressure. To avoid this artefact, $P_\max$ (and the
> $\ln R_e$ term in $\eta_p$) is computed at a **fixed reference travel** $L_\text{ref} =
> L_\text{test} - L_c$ — the cartridge's standard test-barrel length (`test_barrel_mm`,
> default 600 mm rifle / 122 mm handgun), which is also the geometry $\eta_p$ was calibrated
> at. Pressure is thus a function of charge/bullet/cartridge only; the user's barrel length
> drives velocity (via the separate Le Duc tool) and the displayed pressure/travel extent,
> **not** the peak-pressure number.

### 3.3 Auxiliary geometric quantities

- **Travel:** $L = L_b - L_c$ (bullet base assumed near the case mouth).
- **Fill ratio** (loading density proxy): $\varphi = \dfrac{C/\rho_b}{V_0}$ (reported in %).
- **Expansion ratio:** $R_e = 1 + \dfrac{A\,L}{V_0}$.

The effective chamber volume $V_0$ per cartridge is taken from a standard caliber
table (`data/calibers.json`); $Q_\mathrm{ex}$, $B_a$, $\rho_b$ per powder from
`data/powders.json`.

### 3.4 Pressure–travel curve (Le Duc layer)

For display, a two-parameter Le Duc profile $v(x) = \dfrac{a\,x}{b+x}$ is **anchored**
on the predicted pair $(v_0, P_\max)$. With $P(x) = \dfrac{m_c\,a^2 b\,x}{A\,(b+x)^3}$,
$m_c = m + C/2$, and peak at $x = b/2$, the constants $(a,b)$ are obtained in closed form from
$v(L)=v_0$ and $P_\max$. This layer adds **no new degrees of freedom**.

These are the formulas given by Alger [4] (*a* the velocity in a bore of infinite length, *b*
twice the travel to peak pressure, $P_\max = 4\,p\,a^2/(27\,g\,\omega\,b)$). **With the
projectile mass alone, the pressure they give is the *effective* pressure on the projectile
base.** Alger adds that the gas pressure at the base is somewhat higher still, and that the
chamber pressure where gauges read it is 15–20 % above the base pressure; Patterson [8] adds
12 %. The Lagrange gradient puts the breech pressure at $p_\text{base}(1 + C/2m)$ (Carlucci &
Jacobson [3], eq. 3.54, p. 71), 10–25 % above the base pressure for the rifle loads of the barrel-length test; with $m_c = m + C/2$
the curve is therefore a **chamber-pressure** curve, of the same kind as the C.I.P. or
manufacturer $P_\max$ it is anchored on. The effective mass $m_e = m + C/3$ of the energy model
belongs to the space-mean pressure (eq. 3.59) and was used here until 2026-10-11, which anchored
a chamber $P_\max$ 3–7 % too high; on 27 cut-down barrel series ([`BARREL_LENGTH.md`](BARREL_LENGTH.md))
the change lowered the median velocity error from 41.1 to 34.7 fps (reference) and from 37.0 to
31.4 fps (validation). After the peak the two-parameter curve falls below measured pressure: on a
single instrumented 5.56 × 45 shot, about 520 bar at the muzzle against 900 measured [9]. The layer is used for display only.

### 3.5 Local laws around an anchor: charge and bullet mass (2026-10-10)

Until 2026-10-10 an anchor was a constant pair (mean $E_\mathrm{eff}$, mean $\eta_p$). With the
energy constant, a given bullet followed $v_0 \propto \sqrt{C/m_e}$ and $P_\max \propto C$, and
$P_\max$ did not depend on bullet mass at all. The manuals say otherwise. Same bullet, start to
maximum load (medians of the per-bullet slopes):

| | model before | manuals |
|---|---|---|
| $v_0$ vs $C$ | $C^{0.5}$ | $C^{0.92}$ Western (6 083 bullets), $C^{0.93}$ Vihtavuori (4 550), $C^{1.04}$ Reload Swiss (849) |
| $P_\max$ vs $C$ | $C^{1}$ | $C^{2.7}$ Reload Swiss — the only guide measuring pressure at both charges (quartiles 2.2–3.1) |

Holding one bullet out and predicting it from the pair's other bullets (1 976 anchored pairs),
the anchored pressure was **9 % low at Reload Swiss maximum loads**, 16 % high at their
starting loads, **11 % low for bullets more than 16 % heavier** than the pair's mean, and 13 %
high for lighter ones — the low errors in the dangerous direction.

**Reference barrel.** Each published load is now brought back to the cartridge's reference
barrel (`test_barrel_mm`) before it enters an anchor: velocity by the barrel law of §3.1,
energy accordingly, and $\eta_p$ recomputed at the reference travel, since peak pressure does
not depend on barrel length. Until then an anchor kept the energy and $\eta_p$ of each source's
own barrel, while the tool reads them at the reference travel: a Reload Swiss 9 mm load measured
on 122 mm was read on the 102 mm test barrel, its pressure inflated by a quarter. Sources that
publish no barrel length are taken as they are, as before.

The anchor is now a **reference point** $(\bar C, \bar m)$, the geometric means of the pair's
charges and bullet masses, and

$$E_\mathrm{eff}(C,m) = \bar E\,(C/\bar C)^{\delta}(m/\bar m)^{\beta},\qquad
\eta_p(C,m) = \bar\eta_p\,(C/\bar C)^{\varepsilon}(m/\bar m)^{\zeta},$$

with $\varepsilon = \delta + 1 - \gamma$ and $\zeta = \beta - \alpha$ (since
$\eta_p = E_\mathrm{eff}\,C/(P_\max A L)$), so that $P_\max \propto C^{\gamma} m^{\alpha}$.
$\bar E$ and $\bar\eta_p$ are the geometric means of the pair's loads, each brought back to
the reference point first. Exponents (`scripts/fit_local_laws.js`, fixed-effects least squares,
block `local` of `model_coefficients.json`):

| | value | definition | estimated on |
|---|---|---|---|
| $\delta$ | 0.824 | $\partial\ln E_\mathrm{eff}/\partial\ln C$, same bullet | 21 890 loads, all sources |
| $\gamma$ | 1.948 | $\partial\ln P_\max/\partial\ln C$, same bullet | Reload Swiss (1 706 loads) |
| $\beta$ | 0.581 | $\partial\ln E_\mathrm{eff}/\partial\ln m$, between bullets of a pair and source, charge brought back by $\delta$ | 29 167 loads |
| $\alpha$ | 0.921 | $\partial\ln P_\max/\partial\ln m$, idem, charge brought back by $\gamma$ | 10 855 loads with pressure |

**Order matters.** Manufacturers' maximum loads all sit at the pressure ceiling, so between
bullets charge and mass move together ($C_\max \propto m^{-0.44}$, Western). Only $\gamma$
measured *within* a bullet separates the two effects; it is estimated first. Applying the
charge law without the mass law is worse than nothing (pressure RMS 15.0 → 22.5 %, light bullets
+27 %).

**Why $\gamma \approx 2$ and not 2.7.** The median per-bullet slope, 2.7, is the real slope of a
charge ladder (2.6–2.9 for the 85 % of bullets whose start–max spread is under 22 %; about a
hundred wide-spread Reload Swiss bullets pull the pooled estimate down to 1.99). But between two
bullets of the same weight the maximum charge also varies with construction (bearing surface,
monolithic bullets — the latter now declared by the user, § 3.6), which the model cannot see; a large $\gamma$ amplifies that scatter, and a
"hard" bullet at its own maximum then reads well below the limit — a false margin. Scan, $\alpha$
re-estimated for each $\gamma$, pressure, bullet held out:

| $\gamma$ | $\alpha$ | all: bias / RMS | RS max: bias / RMS | other max loads | under by >15 % |
|---|---|---|---|---|---|
| 1.00 | 0.48 | +0.2 / 10.4 % | −10.6 / 14.2 % | −0.1 / 8.0 % | 4.4 % |
| 1.50 | 0.69 | +0.3 / 11.6 % | −6.7 / 14.1 % | +0.1 / 10.2 % | 5.9 % |
| **1.99** | **0.90** | **+0.7 / 14.6 %** | **−2.5 / 16.8 %** | **+0.5 / 13.7 %** | **7.8 %** |
| 2.45 | 1.09 | +1.1 / 18.8 % | +1.8 / 21.6 % | +1.0 / 18.3 % | 9.8 % |
| 2.70 | 1.20 | +1.5 / 21.8 % | +4.3 / 25.0 % | +1.3 / 21.5 % | 10.8 % |

(`node scripts/fit_local_laws.js --scan`, data of 2026-10-13.) A small $\gamma$ fits held-out bullets at their own
maximum best, but leaves every ladder about 10 % low near its top; a large one gets ladders right
and multiplies the large under-predictions. The ordinary estimator (pooled least squares, 1.99)
is kept, without hand tuning: against the anchor it replaces, it is better on every line of the
table below. **A ladder's slope stays below the real one** (2.0 against 2.7):
beyond the published maximum, real pressure climbs faster than the displayed one, and the UI's
ladder table says so.

**Validation, bullet held out** (`node scripts/fit_local_laws.js`), as the tool computes it — at
the reference barrel — bias / RMS:

| | constant anchor at the sources' barrels (before) | local laws, reference barrel |
|---|---|---|
| velocity, all (27 344) | +0.3 / 4.5 % | +0.1 / 3.8 % |
| pressure, all (10 425) | −0.4 / 18.3 % | +0.6 / 14.5 % |
| — Reload Swiss start loads | +15.5 / 29.5 % | +5.7 / 18.8 % |
| — Reload Swiss maximum loads | **−9.2** / 19.1 % | −2.8 / 16.4 % |
| — other maximum loads | −1.0 / 17.0 % | +0.5 / 13.9 % |
| — bullets > 16 % heavier than the pair mean | **−11.3** / 17.0 % | 0.0 / 15.8 % |
| — bullets > 14 % lighter | +12.6 / 23.2 % | −0.4 / 16.4 % |
| pressure under-predicted by more than 15 % | 10.5 % | 7.9 % |

Two sets the anchors never see. **Lyman** (start and maximum velocities): rifle
$E_\mathrm{eff}$ agreement with the anchors 9.5 → 8.1 % RMS, bias −6.2 → −3.7 %, pairs off by
more than 15 %: 28 → 19; handguns 19.7 → 17.7 %, bias −14.1 → −7.9 %
(`scripts/lyman_crosscheck.js`). **ADI** (174 maximum loads with PSI on anchored pairs, pressure
at the reference barrel, `scripts/adi_crosscheck.js`): bias +4.2 → +1.6 %, RMS 16.9 → 16.0 %,
heavy bullets −8.1 → +6.7 %, light +15.2 → −2.4 %; under-predicted by more than 15 %: 3 → 6
loads of 174. Anchored velocity unchanged (6.3 % RMS). *Correction, 2026-10-13: ADI reprints Hodgdon
data — 226 of the 341 ADI rows on anchored pairs (IMR 8208 XBR, Benchmark) are identical to a Hodgdon
or Western row that feeds the anchors, so these "anchored" figures mostly compared data with itself.
`adi_crosscheck.js` now drops the copies and also brings predicted velocities to ADI's barrel (many
rows are fired in a 15 in. barrel against a 24 in. reference). Independent ADI rows on anchored pairs:
velocity +1.1 / 4.4 % RMS (115 rows, cold model on the same rows +1.6 / 6.7 %), pressure −0.8 / 7.8 %
(49 rows) — too few for the mass-bias figures above.*

**Refit, 2026-10-13.** The exponents were estimated again (`node scripts/fit_local_laws.js --write`)
after a day of data corrections: Vihtavuori rows filed under the wrong cartridge or lost (titles
with a decimal comma), lead bullets removed from the anchors (LoadData, Hodgdon, Western), Vectan's
starting velocities dropped — they are computed, $v \propto \sqrt{C}$ to 0.3 %, not measured —
and Nosler added to the rifle anchors where the other sources have fewer than three loads; and
Hodgdon's reprints of Western's Accurate/Ramshot data dropped (1 870 rows identical to a Western row,
filed under Hodgdon's barrel header: .357 Magnum 10 in. instead of Western's 6). Those copies had also
**leaked into the validation**: a bullet held out kept its Western twin in the training set, which made
the pressure look better (14.1 % RMS with them, 14.6 % without).
$\delta$ 0.824 → 0.856, $\gamma$ 1.948 → 1.992, $\beta$ 0.581 → 0.553, $\alpha$ 0.921 → 0.897.
Bullet held out: velocity 3.4 % RMS, pressure +0.7 / 14.6 %, under-predicted by more than 15 %
for 7.8 % of loads, 1st percentile −37 %; cold model 7.7 % and 25.4 %, 20.5 %, −42 %. The tool's
banner quotes these figures. Not tried: a charge exponent by pressure class — ladders of
low-pressure handgun cartridges (under 1 800 bar: .38 Special, .45 Colt) have a median
$\delta$ near 1.0, against 0.74–0.89 for the other handgun classes.

**Subsonic loads removed from mixed pairs (2026-10-15).** Rifle loads published below 340 m/s are
another regime: much lower $\eta_p$, which the local laws cannot link to the supersonic loads. Mixed into a
pair's anchor, they raised the pressure shown for its normal loads: .30-30 + Benchmark +118 %, .30-30 +
H4895 +65 %, .308 + Accurate 5744 +53 %, .308 + H322 +48 %; nine anchors by more than 10 %. This showed up
on ADI's online data, read that day as a test set: one .30-30 load came out at 124 000 psi for 41 400
published. `build_anchors.js` now marks them, and removes them from every pair that also has supersonic
loads (94 loads; 128 subsonic loads were in rifle anchors, the others are in purely subsonic pairs, such as
300 BLK + RS24, which keep them). `build_start_charges.js` drops a subsonic bullet from the window of a
mixed pair (3 windows). With the published exponents, unchanged, bullet held out: pressure +0.5 / **13.1 %**
(14.6 % before), under-predicted by more than 15 % for 7.5 % of loads (7.8 %), 1st percentile −35 %;
Reload Swiss maximum loads −2.9 %; velocity 3.3 % (30 166 loads); cold model 7.6 % (32 609) and 25.3 %,
20.2 %, −40 %.

**Refit tested, not applied (2026-10-15).** Re-estimated without the subsonic loads, the exponents move
($\gamma$ 1.99 → 2.24, $\alpha$ 0.90 → 0.98, $\delta$ 0.856 → 0.882, $\beta$ 0.553 → 0.567): part of the
gap between the pooled $\gamma$ and the median ladder slope came from these loads. With a bullet held out,
on the same loads, they do worse than the published exponents: pressure 13.1 → 14.4 % RMS, under-predicted
by more than 15 % for 8.3 % of loads instead of 7.5 %, 1st percentile −35 → −38 %; velocity 3.25 →
3.29 %. Only Reload Swiss maximum loads gain, in bias (−2.9 → −0.7 %) and in the share under-predicted
(10.8 → 9.1 %), not in RMS (16.2 → 18.3 %). ADI's online data, never in the anchors, agree: anchored
pressure 17.8 → 20.0 % RMS (88 loads, `adi_crosscheck.js adi_web.local.json`). One $\gamma$ serves both
the ladder of one bullet (slope 2.7) and the spread of maximum charges between bullets, all at the pressure
ceiling; the validation is mostly the latter (6 841 of its 8 319 pressures are maximum loads outside
Reload Swiss). The published exponents stay. `fit_local_laws.js --write` now writes only laws that worsen
none of velocity RMS, pressure RMS and the share under-predicted by more than 15 % (`--force` overrides).

**Two-slope pressure law, tested offline (2026-10-16, `scripts/fit_deux_pentes.js --variantes`).** Applied to rifles the same day, with a window per bullet weight: § 3.8.
$P = P_{\text{ceil}}(m)\,(C/C_{\max})^{\gamma_L}$: $C_{\max}$ is the bullet's published maximum charge,
$P_{\text{ceil}}$ the pressure of the other bullets' maximum loads in the pair, carried to the mass by
$\alpha_M = 0.060$ (fixed effects pair × source). Same loads and held-out bullet as above.

| | RMS | under by > 15 % | 1st percentile | RS max | handgun |
|---|---|---|---|---|---|
| published laws | 13.1 % | 7.5 % | −35 % | −2.9 / 16.2 % | 20.8 %, 19.6 % under |
| own maximum, $\gamma_L$ 2.24 | 9.2 % | 1.1 % | −16 % | +0.3 / 8.0 % | 14.3 %, 2.5 % |
| smallest maximum of same-mass bullets, $\gamma_L$ 2.24 | 20.5 % (bias +6.3 %) | 0.8 % | −13.5 % | +3.1 / 13.0 % | 37.7 %, 1.7 % |

Rifles alone: 8.9 % now, 6.5 % with the own maximum, 7.9 % (bias +2.3 %) with the same-mass one. $\gamma_L$
barely matters at the maximum; between 2.0 and 2.7 it trades the Reload Swiss starting loads (bias +9.6 →
−1.4 %) against their tail (1st percentile −43 → −65 %). The gain needs information the page does not
have: it knows one window per pair (typical mass), not the user's bullet. Applying it means serving a
window per bullet (or per mass), storing $P_{\text{ceil}}$ in the anchors, and keeping the present law for
bullets absent from the manuals. With the same-mass window, handgun pressures are over-predicted by 17 %
on average (bullets of one mass differ widely in maximum charge).

**Not applied to the cold model.** Two attempts, both rejected (pressure, all published
loads): charge and mass laws around the cartridge's typical fill and bullet mass, RMS
24.6 → 37.6 % — across powders, fill follows burning rate, not a charge ladder; mass law alone,
heavy bullets −1 → +21 %, light +9 → −15 %. The cold model had no mass bias to fix: its fill and
$B_a$ terms already compensate.

**Temperature.** A predicted velocity is corrected by Litz's generic sensitivity (§ velocity
tool), 1.8 fps/°C (0.55 m/s/°C), except for the nine Reload Swiss powders whose maker publishes a
coefficient (field `tc` of `powders.json`, block `COEFS_TEMPERATURE` of `scripts/import_catalog.js`,
since 2026-12-11): 0.20 m/s/°C for RS76 and RS80 up to 0.90 for RS62. Each was measured in a single
cartridge, averaged over several lots; in another cartridge it is an order of magnitude. Independent
tests of other powders vary too much from one cartridge and one test to the next (Varget: 0.03 to
0.48 m/s/°C) to give a value per powder. Pressure, which used to stay at its 21 °C value, now follows as for the equivalent
change of charge: $P \propto v^{2\gamma/(\delta+1)} \approx v^{2.14}$. This is an
**assumption** — no pressure-versus-temperature measurement is in the data.

**User data.** A measured velocity, or a rifle anchor (ladder), does **not** change the pressure,
which stays that of the prediction: the chronograph constrains the ballistic efficiency, not
$\eta_p$, as the page says. Until 2026-12-10 the code did otherwise on some paths: under the anchor
law and the cold model the pressure followed $v^2$ of the measured velocity (+5 % on the chronograph,
+10 % of pressure), under the two-slope law it did not, except where the anchor-law floor took over
(.308 + Varget, 168 gr: +5 % gave +7 %, −5 % nothing). Temperature corrects the predicted pressure
from 21 °C on every path; the velocity from where it holds: 21 °C if predicted, the ladder's
temperature for a rifle anchor (kept with it since 2026-12-10; it was taken as 21 °C), not at all if
measured. A user velocity above the prediction by more than the path's velocity RMS error
(manufacturer anchor ~3 %, cold ~7 %, generic energy 6 % rifle / 11 % handgun) raises a
*possible overpressure* alert (2026-12-10): it is a classic sign of a faster lot, a tight chamber
or neck. The alert gives an order of magnitude, $P\,(v_\text{user}/v_\text{pred})^{2\gamma/(\delta+1)}$,
the same assumption as for temperature, and turns red when that exceeds the limit; the displayed
pressure is unchanged. A rifle anchor is fitted with the same charge law $\delta$ around its own reference
charge, so its smoothed curve follows the measurements instead of rising as $\sqrt C$.

### 3.6 Monolithic bullets (2026-10-15)

A monolithic bullet (solid copper or brass) engraves harder, bears longer and, at equal weight, is
longer and sits deeper in the case. At equal charge it gives more pressure, so its published maximum
charge is lower. An anchor mixes both constructions, and the charge law ($\gamma \approx 2$) reads
that lower charge as a lower pressure: held out and predicted from the pair's other bullets, a
monolithic bullet came out **16 % low in a handgun** (56 % of its loads under-predicted by more than
15 %) and 2.8 % low in a rifle. The lead came from ChamberSim Reloaded (GitHub), which gives copper
bullets a higher start pressure.

**Classification.** `scripts/balle_monolithique.js` reads the bullet name of the sources that print
one: Hodgdon, Western and Vihtavuori. It retains the Barnes X family, TSX, TTSX, LRX, MRX, TAC-X and Banded
Solid, Hornady GMX, CX and MonoFlex, Nosler E-Tip, Lapua Naturalis, Lehigh, Cutting Edge, Hammer
and every "Solid". Reload Swiss, Lovex and Nosler print no bullet name, so their loads are not
classified.

**Effect at equal charge and bullet weight** (`scripts/fit_monolithique.js`). Fixed effects per pair ×
source, charge and mass brought back by the local laws:

| | $E_\mathrm{eff}$ | pressure | groups (pressure), positive |
|---|---|---|---|
| rifle, Hodgdon | +1.6 % | +5.3 % | 200, 156 |
| rifle, Western | −0.5 % | +1.9 % | 159, 110 |
| rifle, Vihtavuori | +0.6 % | — | |
| **rifle, retained** | **+0.4 %** | **+3.2 %** | 359, 266 |
| handgun, Hodgdon | +9.7 % | +23.0 % | 67, 62 |
| handgun, Western | +7.7 % | +27.8 % | 55, 46 |
| handgun, Vihtavuori | −9.5 % (18 groups) | — | |
| **handgun, retained** | **+4.8 %** | **+25.3 %** | 122, 108 |

Figures after the subsonic loads were removed from mixed pairs (§ 3.5). A single factor (+7.5 %) over-corrected rifles and under-corrected handguns. The anchors are now
built for a **lead-core** bullet (monolithic loads divided by the factor of their weapon type), and
the tool multiplies $E$ and $\eta_p$ back when the user selects "monolithic". Block `monolithique` of
`model_coefficients.json`: rifle $E$ × 1.004, $\eta_p$ × 0.973; handgun $E$ × 1.048, $\eta_p$ × 0.836.

**Validation, bullet held out, anchored pressure**, bias / RMS, share under-predicted by more than 15 %:

| | without factor | with factor |
|---|---|---|
| rifle, monolithic (770) | −2.8 / 8.7 %, 4.5 % | −0.4 / 8.3 %, 2.5 % |
| rifle, other bullets of anchors ≥ 25 % monolithic (729) | +0.8 / 6.9 % | −0.3 / 6.8 % |
| handgun, monolithic (207) | **−16.3** / 23.8 %, **56.0 %** | +2.4 / 20.9 %, 19.8 % |
| handgun, other bullets of anchors ≥ 25 % monolithic (179) | +7.5 / 19.3 % | −1.1 / 16.5 % |
| all loads (8 319) | +0.5 / 13.1 %, 7.5 % | +0.5 / 12.7 %, 7.0 % |

Cross-checked between sources. The factor measured on one source and applied to the other's
monolithic bullets gives, for handguns, Hodgdon −14.2 → +5.9 % and Western −18.7 → −1.4 %; for
rifles, Hodgdon −4.2 → −3.0 % and Western −1.9 → +2.3 %. The factor is estimated on the same loads,
but its size barely depends on the source.

**Cold model.** Its pressure moves little with charge, so it does not read a lower maximum charge
as a lower pressure. Within a pair, its monolithic-minus-other gap is +0.4 % for rifles (z = 0.7).
ADI rifle loads, outside anchors and calibration and nearly all on the cold path, give +0.3 % over
74 pairs. No factor is applied. For handguns it is −4.7 %
(z = −4.6; Hodgdon −5.6 %, Western −3.6 %): the cold $\eta_p$ is divided by `froidP` = 1.049. Applied
to the cold model, the anchored factor would have over-corrected it, by about 19 % for handguns.

**Not changed.** The local-law exponents were estimated with the monolithic loads included. Under the
two-slope law of § 3.8 (rifles), no monolithic factor is applied. Refitting
them with an indicator has not been tried; the plain refit was tested and rejected (§ 3.5, 2026-10-15).
The banner's figures come from `fit_local_laws.js`, without the factor. With the factor, and the
bullet declared, 7.0 % of loads instead of 7.5 % are under-predicted by more than 15 %.

### 3.7 Rifle fallback factor (2026-10-16)

Without an anchor and without powder constants ($Q_{ex}$, $B_a$), the velocity comes from the generic
energy $E_{\text{eff}} = e_0 + e_1\,\phi$, shared by rifles and handguns. Against every published load
(reference barrel, `scripts/fit_repli_carabine.js`), this fallback over-predicts rifle velocity by
+3.2 % (24 743 loads, RMS 6.7 %), while the cold $\eta_p$ under-predicts their pressure at the published
velocity by −4.8 %. The two errors cancel in the cold pressure. Handguns are centred (+0.7 %).

The block `repli_carabine` multiplies **both** the generic energy and the cold $\eta_p$ by one factor
$k = 0.943$ (geometric mean of published / predicted energy over those loads), for a rifle cartridge and
a powder without constants (`EnergyModel.repliCarabine`). Since $P = E\,C/(\eta_p A L)$, the cold
pressure is unchanged, load by load. The cold velocity drops by $\sqrt{k}$ (−2.9 %), and a pressure
computed from a known velocity (the user's chronograph, or an anchor without $\eta_p$) rises by $1/k$
(+6.0 %).

| | before | after |
|---|---|---|
| rifle fallback, cold velocity | +3.2 / 6.7 % | +0.2 / 5.8 % |
| rifle fallback, pressure at published velocity | −4.8 / 10.2 % | +1.0 / 9.7 % |
| whole cold model, velocity (32 609 loads) | +2.4 / 7.6 % | +0.2 / 7.0 % |
| whole cold model, pressure (8 948 loads) | +3.3 / 25.3 %, 20.2 % under by > 15 % | unchanged |
| anchor without $\eta_p$, simulated (5 046 loads, bullet held out) | −5.0 / 10.4 %, 9.6 % under by > 15 % | +0.8 / 9.8 %, 3.1 % |

Bias / RMS. Each source predicted with $k$ fitted on the others gains in velocity: Vihtavuori 6.2 →
5.1 %, Western 8.1 → 7.1 %, Hodgdon 5.8 → 5.6 %, Nosler 6.8 → 5.5 %, Sierra 7.1 → 6.0 %, Lovex 5.5 →
5.4 %. Data outside the fit, rifles: ADI's online data, cold velocity +2.8 / 7.6 → −0.2 / 6.9 %, pressure
at published velocity −5.2 → +0.6 %; Lyman 48th, cold velocity +6.9 / 10.5 → +3.9 / 8.6 %. Shooters
World is the exception: already centred in velocity, it moves to −4.2 / 6.3 % (from −1.4 / 5.0 %; 328
maximum loads, barrel not published, assumed 24 in.), while its pressure at published velocity goes
−9.1 → −3.6 %. Laboratory effects at published velocity, rifles (`pression_par_source.py`): Reload Swiss
+7.4 % (unchanged, $\eta_b$ path), Western −4.6 → +1.1 %, Hodgdon −2.9 → +3.0 %, ADI −4.9 → +0.9 %,
Lovex −9.2 → −3.7 %, Shooters World −9.1 → −3.6 %.

The anchors without $\eta_p$ concerned are rifle pairs anchored on velocity-only sources (Vihtavuori,
Nosler, Sierra, Alliant…) with a powder without constants: 1 168 of 2 597. Not applied to handguns, nor
to powders with constants (Reload Swiss, Vihtavuori: $\eta_b$ path, own calibration; their rifle
pressure at published velocity is already +8 %).

The same script simulates, by class, the pressure of a pair anchored without $\eta_p$ (anchor energy, cold
$\eta_p$, bullet held out); the page quotes these figures for such pairs, which until 2026-10-16 received the
cold model's message (~25 %, one load in five). Bias / RMS, share under-predicted by more than 15 %:
rifle, fallback +0.8 / 9.8 %, 3.1 % (1 168 anchors); rifle, powder with constants +9.2 / 19.8 %, 4.1 % (56);
handgun, fallback +7.8 / 22.2 %, 12.7 % (130); handgun, powder with constants +20.6 / 37.8 %, 9.4 % (2).
`fit_pressure_multibrand.js` rewrites $E_{\text{eff}}$
and $\eta_p$: after it, `fit_repli_carabine.js --write` must be run again (it says so).

### 3.8 Two-slope pressure law (2026-10-16: rifles, then handguns)

For a rifle pair whose anchor carries a pressure ceiling, and a bullet weight with a published window,
the page computes the pressure as (`EnergyModel.pressionDeuxPentes`, `scripts/fit_deux_pentes.js`)

$$P = P_c\,(m/m_c)^{\alpha_M}\,(C/C_{\max}(m))^{\gamma_L},$$

- $P_c$, $m_c$: geometric means of the pressure and bullet weight of the pair's published maximum loads
  with pressure (two at least), carried to $m_c$ by $\alpha_M = 0.060$ (slope of $\ln P$ on $\ln m$ among
  the maximum loads of one pair and one source); anchor fields `pc`, `mpc` (`build_anchors.js`);
- $C_{\max}(m)$: smallest published maximum charge for that weight (`build_start_charges.js`,
  `fenetres_masse` of `start_charges.local.json`, served to the page, gitignored): 5 010 windows for 905
  pairs. 13 windows have no starting charge (a Hodgdon maximum below every published start for that weight:
  .30 Carbine; or a weight whose only rows give no start);
- $\gamma_L = 2.241$: $d\ln P/d\ln C$ for a given bullet (pooled least squares, as $\gamma$ of § 3.5).

Pressure no longer depends on the velocity (predicted or measured) nor on $\eta_p$; the $\eta_p$ shown is
the one it implies. Case volume and temperature use $\gamma_L$ in place of $\gamma$. No monolithic factor:
the published maximum of the weight already carries the construction (monolithic rifle bullets, declared:
+5.2 % with the factor, +2.1 % without). Elsewhere (handguns, pairs without a ceiling, weights without a
window) the anchor law of § 3.5 applies. The ladder window is that of the entered weight when it exists, and
follows weight changes until the user edits it: it used to be the typical weight's, and 742 heavier weights
had a lower published maximum than the typical window (.308 Win. + Accurate 2520, 210 gr: 41.5 gr against
46.6 gr for the 165 gr typical bullet).

Validation, bullet held out (ceiling from the other bullets, window as served), bias / RMS, share
under-predicted by more than 15 %, 1st percentile:

| | anchor law | served |
|---|---|---|
| rifles (6 131) | 0.0 / 8.9 %, 3.2 %, −19 % | +2.3 / 7.9 %, 0.6 %, −12 % |
| … of which two slopes (6 057) | 0.1 / 8.9 %, 3.1 % | +2.4 / 7.9 %, 0.5 % |
| handguns (2 188), before their law below | +2.0 / 20.8 %, 19.6 % | same |
| all (8 319), rifles only | +0.5 / 13.1 %, 7.5 %, −35 % | +2.2 / 12.6 %, 5.6 %, −34 % |

**Hodgdon starting loads (2026-10-16, `scripts/essai_departs_hodgdon.js`, nothing applied).** The Hodgdon
manual prints the pressure of its starting loads too (extracted since that day). Per-bullet slope from start
to maximum, medians: pressure, rifles 2.76 at Reload Swiss (655 bullets) and 2.35 at Hodgdon (2 212); handguns
2.46 (172) and 1.75 (705); energy 1.19 and 0.85; start/maximum charge 0.869 and 0.910. The "2.7" the page and
the wiki gave as the manuals' slope was Reload Swiss alone; both are now quoted. Held out by bullet, the
served model predicts the Hodgdon starting loads, which it never saw, as well as the maximum loads: rifles
+1.4 / 8.3 %, 2.0 % under-predicted by more than 15 % (handguns 22.3 %, 27.7 %), an independent check of
$\gamma_L$ between start and maximum. Putting them into the anchors changes nothing for rifles (handguns 21.1 →
21.5 %); refitting the exponents with them ($\gamma$ = $\gamma_L$ = 2.067, $\delta$ 0.872, $\alpha$ 0.913) does
slightly worse overall (12.8 → 13.3 %; rifles 8.0 → 8.2 %, under-predicted 0.9 → 0.7 %). `ANCRES_DEPARTS_HODGDON=1`
makes `build_anchors.js` add them, for such trials only.

**Handguns (same day, `fit_deux_pentes.js`).** Handgun pressure under the anchor law was the weak point
(+2.0 / 20.8 %, 19.6 % under-predicted): its error came from the charge's distance to the anchor (more than
15 % below it: −23 %, 72.5 % under-predicted), bullets of one pair spanning wide charges at one ceiling.
Handgun-specific exponents helped a little (18.0 %), a low slope more (γ = 1: 13.6 %) but at the top of the
Reload Swiss ladders (−11 %, 37 % under-predicted). The two-slope law with the *smallest* maximum of the
weight over-predicted by 17 %; with the *mean* (geometric) of the weight's maxima, `ref: "moy"`, `cmoy` in
the windows, and the handgun ladder slope $\gamma_L$ = 1.773 (pooled least squares on handgun ladders;
Hodgdon's per-bullet median 1.75), it beats the anchor law everywhere. Ceiling and windows: 248 handgun pairs,
1 272 windows (served on the user's decision, as for rifles, without bullet names); rifles keep their smallest
maximum (bias +2.3 %, the cautious side; the mean would give 6.7 %, +0.7 %, 0.7 % under-predicted).

| handguns, bullet held out | anchor law | two slopes, mean maximum |
|---|---|---|
| all (2 188; 2 170 under the law) | +2.0 / 20.8 %, 19.6 %, −46 % | +1.3 / 12.5 %, 6.3 %, −34 % |
| Reload Swiss maxima (165) | +1.7 / 28.8 %, 21.2 % | +1.0 / 14.6 %, 11.5 % |
| Hodgdon starting loads, never seen | −1.9 / 22.3 %, 27.7 % | 0.0 / 12.8 %, 8.6 % |
| monolithic bullets, declared | × 1.253: +4.9 / 22.3 %, 18.4 % | × 1.098: +1.2 / 13.6 %, 15.9 % |

The monolithic factor under this law (`deux_pentes.handgun.mono` = 1.098, geometric mean of published /
predicted over 204 loads) replaces the anchor-law 1.253, which over-corrected (+15 %); no factor gave −7.9 %.
All pressures with manufacturer data: 13.1 → 9.3 %, under-predicted 7.5 → 2.1 %, 1st percentile −35 → −23 %.

**Pairs anchored without published pressure (same day).** 1 356 anchors (Nosler, Vihtavuori, Alliant, Sierra,
Norma, Hodgdon in CUP) have energy but no $\eta_p$; their pressure used the generic cold $\eta_p$. Their
windows give the published maxima, not the ceiling. Published maximum pressures sit at a fraction of the
cartridge's limit (`pmax_cip_bar`): geometric mean 0.941 for rifles, 0.953 for handguns (dispersion 11 and
18 %; Reload Swiss 0.85, Western 0.97 in rifles). `deux_pentes.plafond_limite` holds these fractions and
`EnergyModel.pressionPlafondLimite` the two-slope law with that ceiling. Alone it is worse for rifles (simulated
on the pairs that publish pressure: 11.9 → 15.5 %, though 3.2 → 0.1 % under-predicted); its geometric mean with
the anchor's pressure beats both: rifles 11.9 → 10.4 %, under-predicted 3.2 → 0.3 %, 1st percentile −23 → −12 %;
handguns 25.3 → 19.7 %, 12.1 → 8.2 %. The page uses that mean; charge slope and temperature exponent are the mean
of $\gamma$ and $\gamma_L$. 5 826 more windows are served (12 108 in all, without bullet names, on the user's
decision). The fraction is measured on the laboratories that publish pressure; for Vihtavuori and Nosler it
cannot be checked (the Vihtavuori cross-check against the C.I.P. limit, `vv_pressure_crosscheck.js`, found the
generic $\eta_p$ 8.6 % low at their maxima, which this ceiling corrects in part).

The page's pressure messages follow: two slopes, rifle ~8 %, one load in two hundred under-predicted by
more than 15 %, handgun ~13 %, one in sixteen; ceiling from the limit, rifle ~10 %, one in three hundred,
handgun ~20 %, one in twelve; anchor law with pressure, rifle ~9 %, one in thirty, handgun
~21 %, one in five. Until 2026-10-16 the anchor-law message said ~13 %, one in thirteen, for both, an average
set by the rifles.

> **Correction, 2026-10-17 (§ 3.10).** The validation above used the window *as served*, which counts the held-out
> bullet: for most weights it is the only published bullet, so its own maximum charge sets $C_{\max}(m)$ and its
> maximum load falls on the ceiling by construction. With the window of the *other* bullets of the weight, and on
> ADI's data, the two-slope law alone does worse than the anchor law for rifles; rifles now get the higher of the
> two. The figures and messages above are superseded by those of § 3.10.

### 3.9 Cold pressure with an estimated maximum charge (2026-10-16)

Without any manufacturer data for the pair, the tool does not know its maximum charge; cold pressure was at 25 % RMS,
one load in five under-predicted by more than 15 %. The cartridge has published maxima with other powders, the powder
with other cartridges. `scripts/fit_froid_max.js` fits, on the published maximum loads of the anchors,

$$\ln \phi_{\max} = a_c + b_p + s_{\text{type}}\,(\ln m - \overline{\ln m}_c)$$

(alternating least squares; block `froid_max`: `a`, `b`, `s`, `lm`, and `dom`, the case-volume range of the cartridges
of the same weapon type where the powder is published). `EnergyModel.chargeMaxEstimee` turns it into a maximum charge,
**never displayed**: it is not load data, only the reference of `pressionFroidMax`, the two-slope law with the ceiling
k × limit of § 3.8.

Validated by 10-fold cross-validation over *pairs* (the tested pair never in the fit): maximum charge to 5.4 % (rifles)
and 11.8 % (handguns). Two safeguards come from a case the validation cannot see, since it only holds published, hence
suitable, pairs. Accurate 1680, published in small rifle cases and in large straight handgun calibres (.460 S&W), was
estimated at 45 gr in the .308, which would have *lowered* the cold pressure from 2 535 to 2 011 bar.

- **Domain:** the case volume must lie within those of the same weapon type where the powder is published. This covers
  5 887 of the 18 993 cold pairs whose powder has an effect.
- **One-sided:** the page takes the geometric mean with the cold model only to *raise* it, `max(A, √(A·B))`.

| cold, in the domain, bullet held out | cold model | geometric mean | served (one-sided) |
|---|---|---|---|
| rifles (6 068) | +0.1 / 19.2 %, 19.1 % under | +0.8 / 14.8 %, 7.5 % | +4.0 / 17.8 %, 6.6 % |
| handguns (1 686) | +8.8 / 31.9 %, 23.0 % | +6.4 / 22.8 %, 14.4 % | +14.2 / 31.4 %, 11.8 % |

Shooters World and ADI powders have no effect (neither enters the anchors): the independent laboratories stay on the
cold model. Messages: rifle ~18 %, one load in fifteen; handgun ~31 %, one in eight. ADI's data, with its powders
carried to their Hodgdon equivalents, test this law out of sample (§ 3.10): rifles 20.8 → 19.4 %, under-predicted by
more than 15 % 13.0 → 1.9 % (623 loads, 64 pairs).

### 3.10 Independent test on ADI's data; corrected validation (2026-10-17)

**ADI powders carried to their Hodgdon names.** ADI (Thales Australia) states that Hodgdon sells several of its
powders under its own names, and gives the table (FAQ of 2021-02-24, read in the raw HTML): AR2207 = H4198,
AR2219 = H322, AR2206H = H4895, AR2208 = Varget, AR2209 = H4350, AR2213SC = H4831SC, AR2217 = H1000,
AR2225 = Retumbo, AR2218 = H50BMG, besides BM2, Bench Mark 8208 and Trail Boss, already aliased.
`data/powder_aliases.json` holds it as a separate `equivalences` block (the parsers do not read it; both keys
keep their own density). ADI enters neither the anchors nor any fit, so its loads, once carried over, test the
laws the page applies to these pairs. `scripts/adi_modele_servi.js` replays the page's computation (reference
barrel, 21 °C, monolithic option for the bullets `balle_monolithique.js` recognises) on ADI's loads in psi, guide and
online data merged, and drops what is not independent: 1 093 copies of a Hodgdon row (same cartridge, powder,
bullet weight and charge, and same velocity *or* pressure) and 36 subsonic rifle loads (another regime, out of the
anchors). 1 850 loads remain, 1 275 on a carried-over powder.

**Leak in the two-slope validation.** The window of § 3.8 counted the held-out bullet. For most weights it is the
only published bullet (.308 Win. + Varget: one bullet for 9 of 11 weights), so its own maximum charge sets
$C_{\max}(m)$, and its maximum load comes out at the ceiling by construction. On ADI, whose maxima differ from
Hodgdon's by ±10 % at equal pressure (6.5 Grendel: 5 % less powder; .300 RUM: 9 % less), the law alone
under-predicts one load in five. `fit_deux_pentes.js` now measures both windows: (1) as served, the case of a user
whose bullet is the published one; (2) that of the *other* bullets of the weight, for loads whose weight has one
(another bullet, or other components), which its `--write` guard now uses.

| bias / RMS, share under-predicted by more than 15 % | anchor law | two slopes alone | higher of the two (served, rifles) |
|---|---|---|---|
| rifles, window (1) (6 057) | +0.1 / 8.9 %, 3.1 % | +2.4 / 7.9 %, 0.5 % | +4.3 / 9.4 %, 0.4 % |
| rifles, window (2) (2 074) | −0.8 / 7.3 %, 2.9 % | +3.0 / 10.0 %, 2.7 % | +4.1 / 9.9 %, 1.4 % |
| rifles, ADI (154 loads, 41 pairs) | −1.5 / 13.3 %, 9.1 % | −2.3 / 15.3 %, 20.8 % | +1.4 / 15.3 %, 8.4 % |
| handguns, window (1) (2 170) | +2.0 / 20.8 %, 19.7 % | +1.3 / 12.5 %, 6.3 % (served) | +8.0 / 18.5 %, 5.1 % |
| handguns, window (2) (1 406) | +3.3 / 19.1 %, 16.8 % | +1.9 / 18.9 %, 12.7 % (served) | +7.8 / 21.2 %, 8.7 % |

The geometric mean of the two did best in RMS in-house (7.1 and 7.7 %) but under-predicted one ADI load in seven.
Rifles therefore get the higher of the two (`deux_pentes.rifle.plancher` = `"ancres"`,
`EnergyModel.pressionServieDeuxPentes`; charge slope and temperature exponent $\gamma$ when the anchor law wins).
Handguns keep the two-slope law alone, better than the anchor law with either window; no other laboratory checks it.
The ceiling from the limit (§ 3.8) holds with window (2): rifles 10.1 → 9.5 %, under-predicted 3.9 → 1.5 %
(published 0.3 %); handguns 24.3 → 21.5 %, 11.6 → 12.2 % (8.2 % published). On ADI (153 loads, 31 pairs): 14.9 →
11.4 %, 0.0 → 1.3 %.

All rifle loads with manufacturer pressure data, window (2): 9.9 %, 1.6 % under-predicted (anchor law 7.3 %,
3.0 %); handguns 18.8 %, 12.6 %. ADI, all rifle pairs with manufacturer data (125 pairs, 954 loads): 13.1 →
12.8 %, 4.1 → 4.2 % under-predicted, 1st percentile −20 %: the laws of 16–17 October change nothing there, while
the gap between laboratories (~13 %) exceeds the in-house one. ADI velocity at its own barrel, carried-over powders:
+0.7 / 5.2 %.

**Equivalences served (same day).** The page reads the `equivalences` block (`powder_aliases.json`, now with
ADI BM2, BM8208 and Trail Boss too): an ADI powder of the table takes the manufacturer data, windows and density of
its Hodgdon key, and the message says so (`cleDonnees` in `index.php`). On ADI's own rifle loads (157 pairs, 1 275
loads), ADI key → Hodgdon key: pressure +11.5 / 24.1 % → +8.1 / 17.2 %, under-predicted by more than 15 % 7.5 →
2.7 %; velocity 7.3 → 5.2 %. Pairs that Hodgdon publishes (103): pressure 24.8 → 13.1 %, velocity 7.3 → 3.1 %; the
others (54) gain through the estimated maximum charge (under-predicted 8.7 → 0.6 %). ADI's « Powder equivalents » page
(2024) is a chart of similar burning rates across nine makers (AR2208 beside Varget, IMR 4064 and AA 2520): it
establishes no identity and is not used. ADI publishes no bulk density; for some pairs the two keys disagree (BM2
980, Benchmark 906 kg/m³), and the page takes the Hodgdon one, consistent with the anchors.

The page's messages now quote window (2): two slopes, rifle ~10 %, one load in seventy under-predicted by more than
15 %, one in twelve against another laboratory's data; handgun ~19 %, one in eight; ceiling from the limit, rifle
~10 %, one in seventy, handgun ~22 %, one in eight. The banner: ~10 % for rifles, ~19 % for handguns with
manufacturer pressure data, one rifle load in sixty under-predicted by more than 15 %, one in twenty-five against
another laboratory's data.

### 3.11 Pressure ranges (2026-10-17)

The accuracy of the pressure goes from ~10 % (rifle, manufacturer pressure data) to ~31 % (handgun, cold); a single
figure hides it. Below the pressure, the page now shows the range where 8 published pressures in 10 fall in the same
situation (`scripts/fit_fourchettes.js`, block `fourchettes`, `EnergyModel.fourchettePression`). The situation is the
one that picks the accuracy message: two slopes, anchor law, ceiling from the limit, anchor without pressure (rifle or
handgun, fallback or constants powder), estimated maximum charge, cold. Its range is the 10–90 % quantiles of
published / computed pressure on the validations above, the tested item never in its own reference.

Those validations hold out a bullet, not a laboratory, and the user, with their components, is always another
laboratory. On ADI's loads the in-house ranges of the rifle pairs with data held only 42 % (two slopes) to 72 % of the
pressures, with up to 39 % above the top. Too few pairs are published with pressure by two sources (49 pairs, 135
loads) to measure that gap in-house. Wherever ADI has 100 loads or more, the served range is therefore the widest of the
in-house range, the ADI range of the situation and, for rifle pairs with data, an ADI range common to them.
Cross-validated over ADI pairs (`adi_modele_servi.js --plages`), this keeps 80.5–92.8 % of the pressures inside,
at most 10.2 % above the top; a common range alone left up to 22 % above.

| situation | in-house range | served | ADI inside / above |
|---|---|---|---|
| rifle, two slopes | 0.866–1.060 | 0.821–1.167 | 80.5 %, 9.7 % |
| rifle, anchor law | 0.917–1.104 | 0.833–1.170 | 84.7 %, 10.6 % |
| rifle, ceiling from the limit | 0.897–1.101 | 0.833–1.116 | 92.8 %, 2.0 % |
| rifle, anchor without pressure, fallback | 0.903–1.113 | 0.820–1.116 | 87.1 %, 2.7 % (both powder kinds) |
| rifle, estimated maximum charge | 0.813–1.150 | 0.763–1.150 | 86.0 %, 3.9 % |
| rifle, cold | 0.821–1.276 | same | 60.6 %, 14.1 % (99 loads, too few) |
| handgun, two slopes | 0.832–1.218 | same | no ADI data |
| handgun, cold | 0.647–1.352 | 0.599–1.541 | 80.0 %, 10.0 % (calibrated on them) |

Colour, percentage of the limit and alerts stay on the central pressure (Fabian's choice); an extra caution appears
when the top of the range exceeds the limit (the Hodgdon maximum of .308 Win. + Varget, 168 gr, 45 gr: 99 % of the
limit, top of the range 116 %). The load ladder does the same: colour on the central pressure, « ⚠ » on the rows whose
top of range exceeds the limit, and the range in its note. Not checked: handgun pairs with data against another
laboratory, and rifle cold pairs without a powder effect (99 ADI loads, 61 % inside).

*Figures of this table as of 2026-10-17, after the Western sections were split (`DATA_FORMAT.md`, « Western pressure
classes »): 337 .223 Rem. SAAMI loads, 95 standard-pressure 45-70 and 33 standard 45 Colt entered the anchors and the
cold-maximum fit. The served ranges did not move; the in-house ranges moved by at most 0.007, the ADI shares of the
estimated maximum charge by 0.2 point. The rifle cold row was already stale before that (63 loads, 52.4 %, from the
first version of this section): later changes of the same day had brought it to 99 loads, 61.6 %.*

**The same leak elsewhere (same day).** The Hodgdon starting loads of § 3.8 were predicted with the served window,
which counts their own bullet. With the window of the other bullets of the weight and the served configuration
(`essai_departs_hodgdon.js`, section 3 bis): rifles +1.9 / 11.6 %, 7.6 % under-predicted by more than 15 % (304
loads; own window +5.1 / 10.3 %, 1.1 %); handguns +1.1 / 23.3 %, 22.3 % (278; own window 12.8 %, 8.6 %). The starting
loads therefore do somewhat worse than the maxima, and much worse in handguns: the "as well as the maximum loads" of
§ 3.8 held only with the leak. The handgun monolithic factor (1.098) was measured on the loads it corrects;
cross-validated over pairs (each pair corrected by the factor of the others, 115 pairs), 13.6 % and 16.2 % under,
against 13.5 % and 16.2 % in-sample: no change.

## 4. Model unknowns

The model has exactly **two free (calibrated) unknowns**:

1. $\eta_b$ — ballistic efficiency (velocity);
2. $\eta_p$ — piezometric efficiency (pressure).

Around an anchor, four global exponents (§3.5) describe how both efficiencies move with charge
and bullet mass; they are constants of the model, not per-load unknowns.

Everything the proprietary solvers compute explicitly — burn rate, the 3-stage form
function, heat loss to the barrel, friction, gas leakage, the energy-partition /
effective-mass detail beyond Lagrange — is **absorbed into these two efficiencies**.
They are not derived from first principles here; they are **functions calibrated on
data** (Section 5). The Le Duc constants $(a,b)$ are *determined*, not free.

Empirically the two unknowns are bounded and stable, but not constant:

| Unknown | Mean | Spread (CV) | Driver |
|---|---|---|---|
| $\eta_b$ | ≈ 0.29 | ~17 % | rises with fill ratio; weak powder dependence |
| $\eta_p$ | ≈ 0.45 | ~21 % | falls with expansion ratio $\ln R_e$ |

### Design note — why only bullet mass (not a full projectile database)

QuickLOAD/GRT take detailed projectile inputs (length, bearing surface, seating).
This model deliberately uses **only bullet mass** (since 2026-10-10 it moves both velocity
and pressure on anchored pairs, §3.5), because:

- friction / engraving / bearing-surface losses are **absorbed empirically** into
  η_b, η_p (they are not modelled, by design);
- the only extra lever a projectile selection would give is a bullet-specific
  **chamber volume V0** (via seating depth) → fill ratio and Re.

Measured empirically on the calibration set (1700 loads), using each load's *exact*
V0 instead of the per-cartridge median changes the error by only **+0.12 pts RMS on
velocity** (9.56→9.44 %) and **+0.52 pts on pressure** (16.11→15.59 %) — negligible
against the model's intrinsic scatter.

**Re-checked on the larger Western set** (Accurate/Ramshot, with COAL + bullet type):
COAL/seating still barely moves velocity (8.7→8.6 %, ~1 pt on pressure, r ≈ 0.24).
Velocity residuals *do* differ by bullet category (bias −4 % soft/tip/mono … −9 %
FMJ/plinking, ~5 pt spread) — but that spread is mostly the **brand bias** (fixed by
the multi-brand $E_\mathrm{eff}$) and the **pistol/rifle class** confound, not pure
construction; and any genuine per-combo effect is **already captured by the anchors**
(`anchors.json`) where data exists. A per-bullet-type input would add a control for a
~2-3 pt, confounded residual. Mass stays the single bullet input.

## 5. Calibration procedure

### 5.1 Data

Joint $(v_0, P_\max)$ load tables from manufacturer guides — currently the
**Reload Swiss Guide 2025**: 850 charges, 54 cartridges, 14 RS powders (min & max
loads). The **raw tables are not redistributed** (publisher EULA); only the derived
coefficients are published (`data/model_coefficients.json`). A small cited fixture
(`data/reference_loads.json`) is kept for regression tests.

### 5.2 Per-load efficiencies

For each reference load, $\eta_b$ and $\eta_p$ are computed directly from their
definitions (Sections 3.1–3.2) using $Q_\mathrm{ex}$, $\rho_b$ from the powder file
and $d$, $L_c$, $V_0$ from the caliber table.

### 5.3 Regression model

Ordinary least squares (normal equations) fits each efficiency to physically chosen
covariates:

$$\eta_b = \beta_0 + \beta_1\,\tfrac{\varphi}{100} + \beta_2\,B_a,
\qquad
\eta_p = \gamma_0 + \gamma_1\,\tfrac{\varphi}{100} + \gamma_2\,\ln R_e.$$

Current fitted coefficients ($\eta_b$ on Reload Swiss; $\eta_p$ recalibrated
**multi-brand** on Reload Swiss + Accurate/Ramshot to remove the cross-brand bias —
see `scripts/fit_pressure_multibrand.js`). The fallback $E_\mathrm{eff}$ is **not**
fitted multi-brand: in production, powders with $Q_\mathrm{ex}$/$B_a$ (RS, VV) take the
$\eta_b$ path and **never** reach $E_\mathrm{eff}$, so averaging it over RS (whose mean
effective energy ≈ 1.11 MJ/kg) dragged it ~3 % below its real clientele — the
no-$Q_\mathrm{ex}$/$B_a$ powders (Accurate/Ramshot ≈ 1.27 MJ/kg). $E_\mathrm{eff}$ is
therefore calibrated on **measured loads of its own clientele** (Western), keeping the
(positive, physical) slope and recentering only the level to zero the velocity bias:
$$E_\mathrm{eff} = 1\,162\,805 + 77\,418\,(\varphi/100)\ \text{J/kg}.$$
This takes the fallback velocity bias on Accurate/Ramshot from $-3.2\%$ to $\approx 0\%$
(RMS 6.6 → 5.9 %). Because $P_\max \propto v_0^2$, this removed ~6 points of pressure
under-estimation — see §6 (the propagated velocity bias was the larger half of it).

$$\eta_b = 0.1628 + 0.1218\,\tfrac{\varphi}{100} + 0.0180\,B_a,$$
$$\eta_p = 0.6337 + 0.1943\,\tfrac{\varphi}{100} - 0.1825\,\ln R_e.$$

$\eta_p$ is fitted **source-equal-weighted over three datasets**: Reload Swiss + Accurate/
Ramshot **+ Vihtavuori at the CIP ceiling** (each max load is a $(v_0,P_\max\!=\!\text{CIP})$
pair; weight $1/n_\text{source}$ so the 3245 VV points do not swamp the others). Adding the
at-the-limit VV data pulls $\eta_p$ down (higher predicted pressure), trading a centred fit
for a **safer, more source-consistent** one — per-source pressure bias moves
RS $+4.9\!\to\!+9.8\%$, Western $-3.7\!\to\!+0.7\%$, **VV $-13.4\!\to\!-10.0\%$**, and the worst
$|\text{bias}|$ drops 13 → 10 %. Crucially the **dangerous high-fill zone** ($\varphi\ge95\%$)
improves $-8\!\to\!-6\%$; the cost is conservative over-prediction at low fill (the *safe*
direction). RMS is ~flat (21.4 → 21.1 %). Pressure stays **indicative**.

**Out of sample, the safe direction does not hold** (`scripts/pression_par_source.py`, 2026-10-13).
Pressure from the *published* velocity and the model's $\eta_p$, rifles: Reload Swiss +7 %, but
Hodgdon −3 %, Western −5 %, ADI −5 %, Lovex −9 %, Shooters World −9 % (positive = model above the
published pressure). The tool's full cold prediction (energy and $\eta_p$ from the model) is
under by more than 15 % for one load in five on the calibration sources, one in four on Lovex, ADI
and Shooters World together, one in three on Lovex and on Shooters World. The spread is a
**laboratory** effect: Reload Swiss and Lovex, both C.I.P., sit at the two ends; a common refit on
four laboratories (Reload Swiss, Western, Hodgdon, Lovex) leaves ADI at −4.6 % and Shooters World at
−7.5 %, and a spherical-powder term comes out at zero once fill and expansion ratio are refitted.
Nothing was refitted; the tool's banner now says one load in three for manufacturers whose data
were not used in the fit.

Adding further features (e.g. $Q_\mathrm{ex}$, charge/bullet ratio, expansion ratio
in $\eta_b$) improves the in-sample fit but **degrades generalization** and is
therefore omitted.

### 5.4 Validation — leave-one-powder-out (LOPO)

Generalization is judged by withholding an **entire powder**, fitting on the rest,
and predicting the held-out powder (1700 velocity points):

| Output | Cold-start (LOPO) |
|---|---|
| velocity | **~10 % RMS** (vs ~25 % for the raw GRT ODE) |
| peak pressure | **~16 % RMS** (with $\ln R_e$; ~22 % without) |

Expansion ratio does **not** reduce the velocity error — the residual cross-cartridge
variance in $\eta_b$ is irreducible at the global level with the available data.

### 5.5 Two-tier anchoring

Accuracy improves as data closer to the user's load becomes available:

| Tier | Information used | Velocity RMS |
|---|---|---|
| Cold start | global coefficients only | ~10 % |
| Anchored | manufacturer $(v_0,P_\max)$ for that cartridge × powder: a reference point plus the local laws of §3.5 (1 976 pairs, one load held out: 3.7 %) | ~4–5 % |
| User-anchored | user's own chronograph $v_0$ (efficiency recovered directly) | near-exact along the charge ladder |

This matches the tool's intent: the global model is a *cold prior*; supplying data
tightens it.

### 5.6 Published coefficients

`data/model_coefficients.json` stores the feature lists, fitted coefficients and the
reported LOPO RMS. The estimator loads these at runtime.

**It is produced by TWO passes, in this order**, then the local laws and the anchors. Running the
first alone leaves the model in the state §6.0 tested and rejected — better on its own training
set, unsafe elsewhere:

```bash
node scripts/03_fit_and_validate.js      # η_b, η_p, E_eff on Reload Swiss alone — INCOMPLETE
node scripts/fit_pressure_multibrand.js  # rewrites η_p (3 equiponderated sources) and E_eff
node scripts/fit_local_laws.js --write   # block `local` (§3.5); the first pass keeps it
node scripts/fit_repli_carabine.js --write  # block `repli_carabine` (§3.7), measured on E_eff and η_p above
node scripts/fit_deux_pentes.js --write  # block `deux_pentes` (§3.8)
node scripts/build_anchors.js            # anchors = reference points, read with `local` ; ceilings pc, mpc
node scripts/build_start_charges.js      # windows, typical and per weight (served, gitignored)
node scripts/fit_deux_pentes.js          # validation of what the page computes
```

The first pass writes a `_calage: "INCOMPLET…"` marker and prints a warning; the second
removes it. Check that key before trusting the file: on 2026-08-11 the first script was run
on its own "just to measure" and silently reverted the safety calibration.

Note that `fit_pressure_multibrand.js` rewrites **both** η_p *and* E_eff — the latter
recentred on the fallback's real clientele (powders without Qex/Ba). Its name understates
what it does.

## 6. Accuracy and limitations (safety)

- **Pressure is the weak output** ($\eta_p$ CV ~21 %, ~16 % LOPO) and is shown as
  **indicative only**. A load truly above the CIP limit can appear "safe".
- Velocity is reliable only **within the calibration envelope** (fill ratio roughly
  55–110 %); extrapolation is flagged.
- This is an **estimation aid, not a load-development authority**. Always verify any
  charge against official manufacturer data.

### 6.0 Why η_p is NOT refitted, even though far more data is now available (tested, rejected)

*The rifle fallback factor of § 3.7 (2026-10-16) does not undo this: it scales $\eta_p$ and the
generic energy together, so the cold pressure discussed here is unchanged, load by load.*

The model's coefficients are fitted on **Reload Swiss alone** (1700 charges), while Western
(2995 usable rows) and Lovex (563) also publish velocity **and** pressure. Widening the fit
looks like free accuracy. It is not. Reproduce with `node scripts/etap_refit_experiment.js`
(console only, writes nothing).

**The sources do not measure the same η_p.** Mean observed η_p:

| Reload Swiss | Western | Lovex | Hodgdon (2026-08-11) |
|---|---|---|---|
| **0.447** | 0.399 | 0.384 | 0.418 |

The only source used for calibration sits **12–16 % above** Western and Lovex — different
test rigs, cases and barrels, not noise.

**Fourth measurement, and it validates the compromise (2026-08-11).** The Hodgdon Annual
Manual (AM24, user-supplied — `hodgdonreloading.com` is behind Cloudflare) yields 4439 usable
rows, a set never seen by the calibration. Its η_p of 0.418 falls *between* Reload Swiss and
Western: RS is high, but not a lone outlier — four labs span 0.384–0.447, ±7.6 % about the
mean. And the **current published coefficients predict Hodgdon's pressure with a bias of
+0.6 % and RMS 15.4 %** — unbiased, and a *lower* RMS than on any of the three calibration
sources (RS 21.0, Western 21.5, VV-CIP 19.0). The deliberate "defect" of §6.0 is therefore
confirmed by an independent fourth laboratory; **η_p is still not refitted, now for a
positive reason rather than a defensive one.**

Because $P \propto 1/\eta_p$, fitting *cleanly* on Reload Swiss makes predicted pressures too
**low** everywhere else — the **unsafe** direction (the tool tells the handloader a charge is
milder than it is):

| coefficients | Reload Swiss | Lovex | Western |
|---|---|---|---|
| **current (published)** | +9.8 % / RMS 21.1 % | −7.8 % / 11.5 % | **−0.2 %** / 21.6 % |
| refit on RS | 0.0 % / **16.2 %** | −14.5 % (under-predicts 97 % of cases) | **−9.2 %** (83 %) |
| refit on RS + Lovex | +3.7 % / 17.1 % | −11.1 % (94 %) | −5.9 % / 22.9 % |

A "clean" refit zeroes the bias **on its own training set** and improves its RMS (21.1 → 16.2 %)
— while degrading safety everywhere else. The apparent *defect* of the published coefficients
(intercept 0.634 instead of 0.844) is exactly what compensates the Reload Swiss offset and
gives them a near-zero bias (−0.2 %) on Western, the largest independent set (2995 rows).

**Caveat, deliberately left alone.** The historical fit derives the case volume per row from the
fill ratio *published by Reload Swiss*, whereas the UI only has the nominal volume from
`calibers.json` — a genuine train/serve mismatch. It happens to cancel the source offset:
"fixing" it in isolation is the "refit on RS" row above, i.e. a safety regression. Do not touch
it without re-reading this section.

**Corollary — the pressure floor is structural.** Three manufacturers measuring the same
quantity disagree by ±14 %; no single model can be right on all three, and **no amount of data
will change that**. Same conclusion as the ODE route (§6.2). Pressure stays *indicative*.

### 6.1 A ceiling shared by every available tool — the data-driven reality

It is tempting to read this model's limits as the price of being "only empirical", and
to assume a physics-based solver (QuickLOAD, GRT, the MATLAB TorShot code, the artillery
codes IBHVG2 / STANAG 4367) would not share them. That assumption is wrong, and it is
worth stating plainly because it governs what any small-arms tool can honestly promise.

**Every available tool is data-driven — the engines differ, the dependence on calibration
data does not.** A 0-D burn-rate solver does not predict pressure from first principles.
Its decisive inputs are themselves *fitted to firings*: the propellant **form function**,
the **vivacity / burn-rate law** $r=\beta\,\bar P^{\,\alpha}$ (Vieille coefficients measured
in a **closed-bomb** test), the **impetus** and **covolume**, the **heat-loss fraction**,
and the **shot-start / bore-resistance** pressures. These are not knowable a priori for a
given commercial lot; they are reverse-engineered so the code reproduces reference data.
The published review of the field [6] makes the same point structurally: 0-D models cannot
represent pressure waves or flame-spread non-uniformity at all, so their pressure number is
a *calibrated interpolation*, not a derivation. Our η_b/η_p model simply makes that
calibration **explicit and auditable** (two efficiencies, published coefficients, stated
RMS) instead of burying it inside a proprietary, unpublished form function.

Consequently the **ceiling is common to all of them**, and it has four data-side causes
that no choice of engine removes:

1. **Measurement-scale divergence.** Reference pressures are produced by *different
   protocols* — **CIP** (transducer, drilled case) vs **SAAMI** (conformal/copper-crusher
   lineage), in different test barrels. The same cartridge reads differently on each. We
   measured this directly: η_p differs ~10 % between a CIP-sourced brand (Reload Swiss) and
   SAAMI-sourced brands (Accurate/Ramshot), and **no physical model can reconcile two
   measurement scales** — a solver calibrated on one is biased on the other exactly as we
   are (§6, decomposition).
2. **Reference data is itself noisy.** Two QuickLOAD runs for the *same* load disagree by
   **~8 % on pressure** (below). When the calibration target has ~8 % internal spread, no
   tool calibrated to it can claim better than indicative pressure.
3. **Lot-to-lot propellant variation.** Burn-rate and impetus drift between production lots
   by several percent — larger than many of the modelling refinements being argued over.
4. **The small-calibre gap.** The review [6] notes that the published models (0-D and CFD)
   are built and validated for **medium/large-calibre artillery** (AGARD test gun); small
   arms are under-served. A solver whose constants were tuned on artillery is *not* a
   first-principles authority when pointed at a 9 mm case.

**What this means for the product.** No currently available tool — empirical or
"physical" — can deliver a trustworthy *safety* verdict on an arbitrary untested load; all
of them are interpolators over calibration data of finite, scale-divergent, noisy quality.
The honest levers are therefore **not** a more elaborate combustion engine but: (i)
**transparency** about the calibration and its error; (ii) **anchoring** on data close to
the user's actual load (§5.5), which sidesteps the cross-brand/scale residual where it
matters; and (iii) **never** rendering a "safe" verdict from a cold prediction. This is the
design stance of the estimator, and it is a deliberate consequence of the analysis above —
not a limitation we expect to engineer away.

### 6.2 The legacy GRT ODE, tested on a GRT-perfect powder — and why it can't be faithfully rebuilt

A natural objection: the discrepancies might mean our *reimplementation* of GRT's solver
(`legacy/grt_solver.js`) is wrong, and a faithful rebuild would fix it. We tested this
directly using **Norma 202**, which GRT marks `Qlty=1` (its highest-confidence powder
calibration) and which ships a complete parameter set — vivacity $B_a$, $Q_\mathrm{ex}$,
$k$, covolume, and the full three-stage form-function parameters $a_0,z_1,z_2$. Feeding
those GRT-trusted constants into the legacy ODE and comparing to Norma's own velocities
(20 points, default $P_\mathrm{start}=150$, $P_\mathrm{friction}=100$ bar):

| Method on Norma 202 (Qlty=1) | velocity RMS | bias |
|---|---|---|
| **Legacy GRT ODE** (full GRT params) | **19.5 %** | **−19.4 %** |
| η_b surrogate | 8.3 % | −7.0 % |
| $E_\mathrm{eff}$ fallback | **5.0 %** | −0.5 % |

So even fed GRT's *best* constants, our ODE under-predicts velocity by ~19 % — exactly the
structural defect found in the original validation, now reproduced on a perfectly-calibrated
powder. This isolates the cause: it is **not** the data (the same loads are predicted to
5 % by the fallback) and **not** the η_b surrogate — it is our **reproduction of GRT's
combustion physics** (the parametric form $\varphi(z)$ and the energy-sharing model).

**Can the real model be sourced? No — investigated and closed (2026-06-24).**
- **Source code is closed.** Both GitHub repos (`GordonsReloadingTool/GRT`,
  `jbaconsult/GRT`) contain only a `README` — *"Copyright … all rights reserved.
  Commercial use without written permission is strictly prohibited."* No solver code.
- **The manual gives theory, not the proprietary model.** It documents the closed-bomb
  vivacity relation (which we already implement) and Noble–Abel, but states the form
  function is bespoke: *"it is not sufficient to use the differential equations from the
  literature 1:1 … new equations had to be compiled."* The $a_0,z_1,z_2$ parameters are
  described only **qualitatively** (progressive → primary-degressive → secondary-degressive
  transitions) — **no $\varphi(z)$ equation**. The energy budget (Sebert carrying-factor
  effective mass, friction/gas losses) is *"represented by models"* with *"empirically
  determined coefficients/constants"* whose **values are not published**.
- The author is deceased and the component DB is encrypted (H2).

Fitting those unknowns ourselves is exactly the path the original work tried and closed at a
**~16 % RMS floor** (parametric calibration of the form function / loss terms). The
conclusion is therefore **acted as closed**: a faithful GRT rebuild is blocked by a
*sourcing* problem (the form-function equations and energy-sharing constants are unpublished
and unrecoverable), not a coding one — and the experiment above shows the legacy ODE, even
ideally fed, is **worse than the empirical estimator**. The legacy solver is retained only
as a pedagogical pressure-curve illustrator; the estimator remains the primary tool.

**Could we instead *recalibrate* a 0-D ODE on all our data and beat the empirical model?**
Tested directly (`scripts/grt_recalib.js`, `scripts/grt_formfit.js`) on the **full 1700
RS joint (v0, Pmax) set** — well-calibrated powders with full form-function parameters:

1. *Baseline* (legacy ODE, per-powder $a_0,z_1,z_2$): **v −20.6 %, P −19.8 %** bias — a
   large systematic deficit, $\mathrm{corr}(v_\mathrm{err},P_\mathrm{err})=0.55$.
2. *Global energy/vivacity scaling*: removing the deficit on velocity (energy ×1.30 or
   $B_a$ ×1.5 → v bias ≈0) **explodes peak pressure (+25 % to +64 %)**; centring pressure
   (energy ×1.15) leaves **v at −11 %**. The two cannot be satisfied together.
3. *Free global form function* $\varphi(z)=(1+pz)(1-z)^q$ + energy scale, grid-searched for
   minimum combined RMS: best is $q=0.3$, energy ×1.15 → **v 11.6 %, P 23.9 %** (combined
   ≈18.8 %). **No** $(p,q,\text{energy})$ puts both v and P under ~15 %; pressure RMS floors
   at ~24 %.

So even with all the data, the full GRT parameters, and a freely-tunable global form
function, a single-energy-budget ODE floors at ~19 % combined (~24 % on pressure) — **worse
than the empirical η_b/η_p model** (v 5–10 %, P 16–21 %). The cause is structural: one
energy budget drives v and P through a **single** $P(x)$ curve, so they cannot be matched
independently; the lever that would (the correct per-powder grain-geometry $\varphi(z)$) is
GRT's unpublished piece, and a single global form cannot stand in for 14 different grain
geometries. The empirical model's two **independent** efficiencies are precisely the
degree of freedom the ODE lacks — i.e. the decoupled estimator *is* the best-achievable
form of the model once v and P are allowed to separate. (As a by-product, recalibrating the
legacy ODE to $q\approx0.3$, energy ×1.15 would re-centre it from −20 %/−20 % to ≈−7 %/−3 %
bias; not applied, since centring a 24 %-scatter pressure makes the *exploration* tool look
more trustworthy than it is, against the safety stance.)

### Independent cross-check (QuickLOAD)

As an out-of-sample, cross-tool check, the estimator was compared with a
**QuickLOAD** report for **6.5 Creedmoor / Vihtavuori N160 / 143 gr ELD-X**
(24.4″ barrel). N160 is a Vihtavuori powder added by its constants only, with **no
VV calibration** (coefficients fitted on Reload Swiss). Across the charge ladder the
muzzle-velocity agreement is **within ~3.5 %**, and at the nominal charge (42.3 gr)
QuickLOAD gives 784 m/s / 3102 bar versus 759 m/s / 3036 bar here — **−3.2 % / −2.1 %**.
A second QuickLOAD report for the same load confirms velocity (778.8 m/s, **−3.0 %**)
but lists 3342 bar — i.e. **QuickLOAD's own two runs disagree by ~8 % on pressure**.
The estimator sits just below both, consistent with treating pressure as indicative.
Velocity agreement (~3 %) supports the cross-brand generalization claim (§4) against
an independent reference.

A larger cross-check against the **Western Powders guide** (1248 Accurate/Ramshot
max loads, cartridge + bore verified) gives **velocity RMS 8.7 %** — confirming
cross-brand generalization of the velocity model. The original RS-only η_p gave a
**−19 % pressure bias** on this set; the multi-brand η_p (§5.3) centred it.

### Independent pressure cross-check (Vihtavuori, at the CIP ceiling)

A third, larger pressure cross-check uses the **Vihtavuori guide**, whose *max* loads are
explicitly set **at the C.I.P./SAAMI limit** — so each max load is a clean
$(v_0,\;P_\max\!=\!\text{CIP})$ pair. Feeding VV's measured $v_0$ + geometry into the
production η_p model and comparing the predicted $P_\max$ to the cartridge CIP
(`scripts/vv_pressure_crosscheck.js`, **3245 max loads** with a CIP value):

| Class | Bias vs CIP (before → after §5.3 recal) | RMS |
|---|---|---|
| rifle | **−17.1 % → −14.0 %** | 18.8 → 16.2 % |
| handgun | +3.0 % → +7.6 % | 35.1 → 33.2 % |
| all | −13.4 % → −10.0 % | 22.7 → 20.5 % |

Before recalibration the **rifle −17 %** independently reproduced the under-estimation seen on
Western (−19 %) and QuickLOAD — a *third* source (European **CIP** vs Western **SAAMI**) confirming
the §6 ceiling. This cross-check is what **motivated folding VV-at-CIP into the η_p fit** (§5.3):
afterwards the rifle bias improves to **−14 %** (RMS 16 %) and handgun tips conservative (+7.6 %).
A residual rifle under-prediction remains — a single global η_p cannot fully reconcile the
CIP/SAAMI/RS measurement regimes (§6, η_p-residual note) — so pressure stays **indicative** and a
max load can still read ~86 % of CIP. This multi-source evidence is the basis for **never**
rendering a "safe" verdict from a cold pressure estimate.

### Independent cross-check on a fifth laboratory (ADI, 2026-08-11)

The **ADI Handloaders' Guide** (Thales Australia, 6th ed. 2013, parsed by `scripts/parse_adi.js`)
enters **nothing** — not the η_p fit, not the anchors, not the E_eff fallback. Its powders carry
their own keys (`ADI AR 2208`), disjoint from Hodgdon's, so it measures the shipped model on
genuinely new data. Reproduce with `node scripts/adi_crosscheck.js` (console only). 2073 usable
charges of 3563; 724 carry PSI pressure (the rest are CUP, not convertible — velocity only).

| | bias | RMS | n |
|---|---|---|---|
| Pressure (given real $v_0$, isolates η_p) | −3.6 % | **12.1 %** | 724 |
| Velocity, cold fallback | +3.5 % | 9.1 % | 2073 |
| Velocity, anchored couples | +0.2 % | **6.1 %** | 25 |

**Reload Swiss is not the outlier.** ADI measures η_p = **0.442**, essentially Reload Swiss's
0.447. Five laboratories now read:

| Reload Swiss | ADI | Hodgdon | Western | Lovex |
|---|---|---|---|---|
| 0.447 | 0.442 | 0.418 | 0.399 | 0.384 |

Two high, one middle, two low — a genuine inter-laboratory dispersion of ±7.6 % about the mean,
not one deviant rig. This *strengthens* the structural-floor argument of §6.0 rather than
explaining it away: no single η_p can be right on all five. Across those five sets the published
coefficients keep |bias| ≤ ~10 % (RS +9.8, VV-CIP −9.9, ADI −3.9, Hodgdon +0.6, Western −0.2),
which is the property they were chosen for.

> **Extraction errors in the Western, ADI and Lyman sets, corrected 2026-10-07.** Western read
> every left column before every right column (1 998 of 4 717 rows filed under the wrong
> cartridge, e.g. .357 Magnum as « 38 Special +P », .223 as « 222 Remington ») and dropped every
> **compressed** max load (trailing « C »: 1 369 rows). ADI skipped 185 indented cartridge headers
> (1 268 of 3 563 rows re-labelled). Lyman dropped compressed loads too (« 57.0+ »: 345 rows),
> and Hodgdon every row published without a starting load (258 rows, 127 of them .38 Special +P).
> Every Western, ADI or Lyman figure in this document that predates the fix was measured on
> those sets. With the **same** η_p coefficients, the corrected sets take Western's Pmax RMS from
> 21.5 % to 13.2 % and the pooled RMS from 20.3 % to 17.4 %; refitting would only reach 17.2 %,
> so the coefficients have **not** been refitted. Anchors rebuilt (LOO velocity RMS 4.2 → 4.0 %).
>
> **Lyman, second pass, 2026-10-08** (cross-check only — no anchor, no coefficient depends on it).
> 1 622 → 3 275 rows (860 of them cast bullets), none lost, no existing row altered. Recovered:
> powders Lyman names by number only (2400, 231, 748, 760: any label without a letter was dropped
> silently); continuation pages whose title the OCR truncated (« 43 WINCHESTER », « 08 Winchester »:
> a page with a table and no « Test Components » block now inherits the previous page's
> cartridge — checked page by page, no counter-example; this alone recovered every jacketed .222
> row); the first page of a section whose banner title was missed (the whole .357 Magnum 4″
> section); tables whose « Powder … Grains » header the OCR split over two lines; cast-bullet
> tables (« 150 gr. (#358477) », « 90 gr. (Linotype) »: now flagged `cast`, kept out of the model
> comparisons); start loads below 500 fps (.38 Special, 473 fps). Barrel lengths: one-digit values
> (« 4" ») and long leader dots were missed, so the .357/.44 revolver rows inherited the 20″
> carbine barrel; 227 rows still have no barrel. The extraction self-test (heavier bullet faster)
> now compares within the same barrel and bullet type: mixing the 4″, 10″ and 20″ sections had
> inflated it (8.1 % now). Cross-check after the pass: rifle n = 3 676, RMS 10.6 % (was 2 480,
> 11.0 %); handgun n = 946, RMS 26.1 % (was 608, 37.0 %, mostly the wrong 20″ barrel); Lyman ↔
> anchors, rifle 255 pairs, E_eff RMS 9.5 % (was 213, 10.1 %). Still lost: OCR-mangled powder
> names (« 1+110 », « Jnique »), max-only rows (no start load), powders whose identity or density
> is not established (see `data/powder_aliases.json`). The values published from Lyman on the
> wiki were re-checked against the page images.
>
> **Powder aliases with a source, 2026-10-08.** ADI states that it exports propellant « rebranded
> by Hodgdon » and pairs BM2 with Benchmark and Bench Mark 8208 with 8208 XBR (FAQ, 2021-02-24);
> Hodgdon's own manual names LEVERevolution « LVR »; IMR 7828 SSC is matched to the « 7828SC » key
> by deduction (documented in `data/powder_aliases.json`, `_sources`). Lil'Gun received a bulk
> density (956 kg/m³, community GRT files, QuickLOAD value) through `CORRECTIONS` in
> `scripts/import_catalog.js`. Rows recovered: Hodgdon +179, ADI +727, none lost. Anchors 1 936 →
> 1 953 (17 new, none changed), LOO velocity RMS 4.1 % before and after. **ADI reprints Hodgdon
> data**: BM2 and Benchmark share the same max charge in all 96 common cartridge × bullet pairs, and
> 1 201 of 4 289 ADI rows copy a Hodgdon row exactly (cartridge, bullet, charge, velocity) — 985 of
> them under ADI powder names before any alias (AR2208 for Varget…). ADI does not feed the anchors,
> but `adi_crosscheck.js` therefore partly re-tests Hodgdon data, and any pooled count across
> guides must drop these copies (the wiki medians now do).
>
> **Bulk densities measured by Lee, 2026-10-17.** Lee Precision publishes, for its powder
> measures, the volume one grain of each powder takes (« Powder VMD's », file of 2024-01-08;
> density = 0.06479891 / VMD). `scripts/lee_vmd.py` maps 190 of its 203 labels to the base. Against
> the 34 powders whose maker publishes the density (Vihtavuori, Shooters World), Lee reads 2.7 % low
> in median (central half −4 to −1 %): a measure packs less. 32 of the 117 other catalogue values
> sit within 0.5 % of Lee, which is probably their source. Three uses: (1) 21 powders without any
> density get Lee's (`DENSITES_LEE`, never replacing a value), among them Winchester 244,
> Superformance (« Suprform » in Hodgdon's tables, alias from the same manual), Titewad, Reloder 12,
> and Hybrid 100V, whose Nosler value (971) was already doubtful (Lee 893); 248 Hodgdon and ADI loads
> enter the data, 21 anchors are added, none changes. (2) Where catalogue and Nosler differ by more
> than 8 %, Lee sides with the catalogue for the Vihtavuori powders (the maker's value) and with
> Nosler, within 2 %, for Accurate LT-30, CFE Pistol, Long Shot and Titegroup: these four take the
> mean of Nosler and Lee (`CORRECTIONS`; CFE Pistol 638 → 856, its fill was shown 34 % too high).
> (3) The ADI / Hodgdon twins: Lee measures AR2208 at 894 and Varget at 886, consistent with one
> product; nothing supports BM2's 980 (Benchmark: Lee 906, Nosler 925), a value the page no longer
> reads. Effects: anchored pressure, bullet held out, 13.1 → 13.2 % on 8 467 loads (148 more);
> cold pressure with an estimated maximum, rifles 17.8 → 17.6 %, handguns 31.4 → 30.8 %; published
> maxima above the red fill threshold 0.4 → 0.3 %.

The anchored-vs-cold gap (6.1 % vs 9.0 %) reproduces on independent data, on a small sample
(25 couples — ADI's powders are mostly unanchored by construction).

### Independent velocity cross-check (Norma)

A fourth source, the **Norma "Reloading Data — Balistix" guide** (Aug 2023, parsed by
`scripts/parse_norma.js`), is velocity-only (ft/s, no pressure, no test-barrel length) and
uses **Norma powders that have no $Q_\mathrm{ex}/B_a$** in our component base — i.e. exactly
the clientele of the $E_\mathrm{eff}$ fallback (§5.3). Feeding its 138 velocity points
(69/88 rows whose cartridge matches a known caliber) through the **cold** $E_\mathrm{eff}$
fallback — *without any Norma-specific calibration* — gives **velocity RMS 4.5 %, bias +1.3 %**.
This independently confirms the fallback generalizes to a fourth brand, and the small
*positive* bias is in the **safe** direction (slightly over-predicts $v_0$, hence $P_\max$).
Norma is therefore folded into the per-cartridge×powder **anchors** (§5.5, velocity-only,
$\eta_p$ left to the global term) — 22 new combos — but the global coefficients are left
untouched, since the cold fallback already covers it within tolerance. Raw table not
redistributed (EULA); only the derived anchors are published.

*Note — why fallback-clientele brands keep the fallback even when a powder file exists.*
GRT `.propellant` files for some fallback-brand powders are available (and are used by the
legacy GRT simulator), but routing them through the **η_b path** with those constants
(η_b fitted on Reload Swiss, $Q_\mathrm{ex}\approx 3900$–$4400$) *degrades* the cold velocity
and biases it **−10 % = the unsafe direction** (under-predicts $v_0$, hence $P_\max$),
because these brands' GRT $Q_\mathrm{ex}$ run low (~3700–3760, often $Qlty<1$):

| Powder (GRT consts) | η_b path | $E_\mathrm{eff}$ fallback | test set |
|---|---|---|---|
| Norma 202 ($Q_\mathrm{ex}3760,B_a0.61$) | 9.9 % / −9.0 % | **5.2 % / −2.6 %** | 14 Norma pts |
| Accurate 2230 ($Q_\mathrm{ex}3710,B_a0.55$) | 11.8 % / −9.7 % | **5.7 % / −2.8 %** | 153 Western loads |

So the estimator deliberately keeps these brands on the $E_\mathrm{eff}$ fallback (no
$Q_\mathrm{ex}/B_a$ in their `powders.json` entries); the GRT files feed only the legacy
simulator. This is the same cross-brand non-transfer of η_b documented for pressure in §5.3.

**Decomposition of the residual pressure under-estimation** (1121 matched Accurate/
Ramshot loads, `scripts/fit_pressure_multibrand.js`). Because $P_\max \propto v_0^2$,
a velocity bias enters pressure roughly doubled, so the pipeline bias splits in two:

| Stage | Bias | RMS |
|---|---|---|
| $v_0$ (fallback $E_\mathrm{eff}$) | −3.2 % → **0.0 %** | 6.6 → 5.9 % |
| $P_\max$ given **measured** $v_0$ (η_p alone) | −7.1 % | 16.9 % |
| $P_\max$ **full pipeline** (predicted $v_0$) | −12.5 % → **−6.6 %** | 22.6 → 21.1 % |

Recentering $E_\mathrm{eff}$ on the fallback's own clientele (§5.3) zeroed the velocity
bias and **halved the pipeline pressure bias** (−12.5 → −6.6 %). The remaining −6.6 % is
now the η_p term (−7.1 %), whose cross-powder scatter is irreducible without per-powder
vivacity ($B_a$ exists for only 16 of 469 powders). Pressure therefore stays
**indicative only**, with no "safe" verdict ever shown — note the fix moves the estimate
*upward* (less under-estimation), i.e. in the safer direction for a CIP check.

**Why the η_p residual is not closed by a brand or feature term (tested).** The split is
structural — RS actual η_p ≈ 0.447 vs Accurate/Ramshot ≈ 0.407 (~10 %) — and survives the
pistol/rifle split (RS rifle 0.456 vs Western rifle 0.405). Leave-one-**brand**-out shows
no fix generalizes: adding $\ln(\text{loading density})$ leaves the in-sample bias and
**blows up** LOBO RMS (20.7 → 37.9 %); a pistol term gives LOBO RMS 122 %; an explicit
brand dummy corrects in-sample but by construction does not transfer to the other brand
(LOBO) and is undefined for the ~450 powders with no joint data; equal-brand weighting
moves Western only −7.1 → −6.1 %. The most likely cause is a **pressure-measurement-method
offset** (RS reports **CIP**; Accurate/Ramshot report **SAAMI** — different protocols give
different numbers for the same round), which no physical model can reconcile. The residual
is therefore treated as irreducible at the global cold-start level; the lever for it is
**anchoring** (§5.5, per-cartridge×powder `np`), not a richer global η_p.

## 7. Data provenance and licensing

- **Component database** (powder $Q_\mathrm{ex}$, $B_a$, $\rho_b$; cartridge
  geometry) derived from **Gordon's Reloading Tool** (Gordon, deceased) and the
  community dataset *zen/grt_databases* (CC0 1.0).
- **Caliber capacities** are derived aggregates (medians) over the calibration set —
  physical constants, publicly known.
- **Manufacturer load tables** (Reload Swiss Guide 2025 for calibration; Accurate/
  Ramshot, Vihtavuori 2026 and Norma 2023 as cross-checks / velocity anchors) are used
  for calibration/validation only and are **not redistributed** (EULA). Only the derived
  coefficients and anchors are published.

## Appendix A. Mayer–Hart closed-form model (explored)

The review [6] highlights the **Mayer–Hart** lumped model (Mayer & Hart, 1945 [7]) — the only
classical model giving *closed-form* expressions for peak pressure and muzzle energy.
We examined whether it can serve as an **independent thermochemical cross-check** for our
efficiencies. The relevant forms (review Eqs. 21–22, in our symbols) are:

$$P_{\max}^{\,\mathrm{MH}} = \frac{P_q}{e}\,\Bigl[1+\tfrac34(\gamma-1)\Bigr]^{-1},
\qquad
E_m^{\,\mathrm{MH}} = \frac{C\lambda}{\gamma-1}\Bigl(1 - e^{-(\gamma-1)r}\,[1-(\gamma-1)\varphi]^{-1}\Bigr),$$

with $\lambda$ the specific force (impetus), and $P_q,\varphi,r$ analytic constants. The
primary source [7] defines them (its Eqs. 8, 28, 29, 30) — with $v_0$ the **free volume**
(case minus solid propellant, MH assuming covolume = charge volume):

$$p_c=\frac{C\lambda}{v_0},\quad p_q=e\,P_\max\bigl[1+\tfrac34(\gamma-1)\bigr],\quad
\varphi=\frac{p_c}{2p_q},\quad r=\ln\frac{v_0+AL}{v_0}.$$

The burn-rate constant $q$ (our $B_a$) is **eliminated** by reading $p_q$ from a *measured*
pressure (Eq. 28), so the link can be tested without it.

**Finding 1 — Eq. 22 *is* our $\eta_b$, in closed form.** Since $\lambda=Q_\mathrm{ex}(\gamma-1)$,
the prefactor $C\lambda/(\gamma-1)=C\,Q_\mathrm{ex}$ is the total chemical energy, so Eq. 22
reads $E_m = C\,Q_\mathrm{ex}\cdot\eta_b^{\mathrm{MH}}$ with
$\eta_b^{\mathrm{MH}}=1-e^{-(\gamma-1)r}[1-(\gamma-1)\varphi]^{-1}$ — i.e. Mayer–Hart gives
the **functional form of the ballistic efficiency we fit empirically** (§3.1). Measured on
the 1700-load RS set, $E_k/(C\,Q_\mathrm{ex})=0.285$ (CV 17 %), matching the fitted
$\eta_b\approx0.29$. So Mayer–Hart is the *theoretical scaffold* that explains why $\eta_b$
is bounded near 0.29 and predicts it should depend on the **expansion ratio** ($r$) and
**loading** ($\varphi$). (Note a tension with §5.4: empirically the expansion ratio does
*not* reduce cross-cartridge $\eta_b$ error — Mayer–Hart's $r$-dependence is a same-gun
charge-ladder effect, largely absorbed into the per-cartridge scatter.)

**Finding 2 — implemented and run** (`scripts/mayer_hart_crosscheck.js`, 1700 RS loads with
$Q_\mathrm{ex}$, $\gamma=1.20$). With the primary-source constants the link is now computable
two ways, each using thermochemistry + geometry + *one* measured value, and **never** our
$\eta_b/\eta_p$:

| Direction | Predict | Bias | RMS |
|---|---|---|---|
| A | $v_0$ from **measured $P_\max$** | **+5.0 %** | **8.7 %** |
| B | $P_\max$ from **measured $v_0$** | −13.5 % | 41.2 % |

Direction A — an independent thermochemical velocity prediction — corroborates the model at
**~9 % RMS** (≈ our $\eta_b$ cold-start), confirming that the $(v_0,P_\max)$ coupling the two
efficiencies jointly encode is the one the 1945 theory derives. Direction B (pressure from
velocity) is **poor (~41 % RMS)**: inverting Eq. 34 for $\varphi$ amplifies noise, so MH is
*not* a usable independent pressure estimator in this regime.

**The validity envelope quantifies the small-calibre gap.** MH's closed form is formally valid
only for $\varphi\le 1/(2\gamma)\approx0.4$ (Eq. 33′). Modern smokeless small-arms loads sit far
outside it — mean $\varphi=0.81$, with **94 % of RS loads violating $\varphi\le0.4$** — because
their loading density dwarfs the 1945 artillery regime the theory was built for. This is
exactly the "small-calibre gap" the review [6] flags, here made numerical: the classical
closed form degrades gracefully on velocity (Direction A still ~9 %) but cannot be trusted on
pressure for our cartridges.

**Verdict.** Mayer–Hart is confirmed as the **theoretical scaffold** of the retained approach
(Finding 1) and gives a *working independent velocity cross-check* (Direction A) — a genuine,
non-circular corroboration. It is **not** an independent pressure estimator here (Direction B,
out of validity envelope) and so does **not** lift the §6.1 pressure ceiling: like every lumped
model it ultimately ties pressure to firing-calibrated constants. Net value delivered:
theoretical grounding + a reproducible velocity check; no change to the production model.

The guard built on Direction A (`scripts/build_anchors.js`, fields `mhr`/`mhflag` per anchor)
needs a per-powder $Q_\mathrm{ex}$, available for only the powders with measured thermochemistry.

## Appendix B. Extending the guard: Qex interpolation (explored, rejected) vs real import

The Mayer–Hart guard (Appendix A) covers only powders with a known specific energy
$Q_\mathrm{ex}$. We explored **interpolating $Q_\mathrm{ex}$ by powder family** to extend it to
the ~450 catalogue powders that carry only a bulk density. **Verdict: too coarse — rejected.**
On 35 GRT powders with measured $Q_\mathrm{ex}$ spanning both families:

- by **base**: single 3834 vs double 4067 kJ/kg — a ~6 % mean gap, *smaller* than the
  within-family scatter (σ ≈ 7 %); by **type** only "flake" stands out (~4350). Family
  explains little.
- the real blocker is **$\gamma$**: the guard uses $\lambda=Q_\mathrm{ex}(\gamma-1)$, and the
  measured $\gamma$ ranges **1.14–1.27**, so $(\gamma-1)$ varies ~2×. Guessing both
  $Q_\mathrm{ex}$ (±7 %) and $\gamma$ for a catalogue powder gives a $\lambda$ error of
  20–30 % → ~10–15 % velocity noise, which **swamps** the guard's 12-pt (2σ) threshold.

So interpolated thermochemistry cannot feed the guard reliably. Instead we **import the real
$Q_\mathrm{ex}$** from the GRT `.propellant` files (`scripts/import_grt_qex.js`, CC0 source),
which carry measured $Q_\mathrm{ex}$, $\gamma$ and covolume. This added 8 powders
(Accurate Magpro, Alliant Reloder 15 / Red Dot, Hodgdon Clays / Superformance,
Ramshot Enforcer, Winchester StaBall Match / HD) and extended the guard from 171 to **179
anchors** — notably onto **SAAMI-brand** (Accurate/Ramshot) anchors, where it is most useful.
**Import is Qex-only by design** (not $B_a$), so the production velocity path is unchanged
(η_b needs both); the sole effect is wider guard coverage with *real*, not guessed, constants.

## See also

- [`CALIBRATION.md`](CALIBRATION.md) — detailed extraction & calibration pipeline.
- [`DATA_FORMAT.md`](DATA_FORMAT.md) — data file schemas.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — adding powders, cartridges, data.

## References

1. Reload Swiss — *Reloading Guide 2025* (joint $v_0$ + $P_\max$ load data).
2. J. Corner, *Theory of the Interior Ballistics of Guns*, John Wiley & Sons, New York;
   Chapman & Hall, London, 1950 (viii + 442 pp.). Contains the lumped-parameter theory
   and the Mayer–Hart-type closed-form solution.
3. D. E. Carlucci & S. S. Jacobson, *Ballistics: Theory and Design of Guns and Ammunition*, CRC Press, Boca Raton, 2008. Lagrange gradient: eqs. 3.54 (breech/base) and 3.59 (space-mean/base), p. 71.
4. P. R. Alger, « The Le Duc Velocity Formula », *Proceedings of the U.S. Naval Institute* 37 (2), whole no. 138, 1911, p. 535–540. [Scan](https://www.tireur.org/articles/Alger1911_Le_Duc_velocity_formula.pdf). Formula attributed to Captain Le Duc (spelt *Leduc* in the French source), from J. Challéat, « Théorie des affûts à déformation, à lien élastique et bêche de crosse », *Revue d'artillerie* 65, Dec. 1904, p. 184–185 ([Gallica](https://gallica.bnf.fr/ark:/12148/bpt6k64398706/f190.item)): $V_0 = a\,u_0/(b+u_0)$, $b = \beta\,(s/p)^{3/8}(1-\tfrac34\Delta)$, taken « sous la forme qui leur a été donnée dans les cours de l'École d'application de Fontainebleau ». Leduc built them from measured velocity–travel curves (p. 194, note).
5. zen/grt_databases (CC0 1.0) — community GRT component data.
6. F. Ongaro, C. Robbe, A. Papy, B. Stirbu, A. Chabotier — *Modelling of internal
   ballistics of gun systems: A review*, Defence Technology 41 (2024) 35–58,
   doi:10.1016/j.dt.2024.05.004 (open access). Classifies lumped-parameter vs CFD
   models; documents Baer–Frankle, IBHVG2, STANAG 4367, Mayer–Hart; notes the
   small-calibre gap.
7. J. E. Mayer & B. I. Hart, *Simplified Equations of Interior Ballistics*, Journal of
   the Franklin Institute, vol. 240, no. 5, Nov. 1945, pp. 401–411. Primary source for
   the closed-form $P_\max$ / muzzle-energy expressions and the constants $P_q,\varphi,r$.
8. G. W. Patterson, « The Le Duc Ballistic Formulæ », *Proceedings of the U.S. Naval Institute* 38 (3), whole no. 143, 1912, p. 885–892. [Scan](https://www.tireur.org/articles/Patterson1912_Le_Duc_ballistic_formulae.pdf). Constants refitted on cut-off 5-inch guns; chamber pressure taken as 12 % above the effective pressure on the shell.
9. H. D. Yoon, S. H. Choi, S. K. Lee, « An Experimental Study for the Projectile Velocity versus Travel Distance in the Gun Barrel », *한국군사학논집* 66 (2), 2010, p. 55–69, [doi:10.31066/kjmas.2010.66.2.003](https://doi.org/10.31066/kjmas.2010.66.2.003). Le Duc anchored on muzzle velocity and case-mouth $P_\max$ on a 5.56 × 45 test barrel, one M193 shot, compared with measured pressure.
