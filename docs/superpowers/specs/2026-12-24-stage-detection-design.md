# Stage Detection, Stage Lines and the VAB — Design

Status: proposal, 2026-12-24. Nothing is implemented. "(User decision)" marks what the original request set. Everything else is a proposal, and *(My call)* marks the choices most likely to go another way. The seven open questions near the end need answers before phase 2; phase 1 needs none of them.

## Intent

RP-1 uses a launch complex's (LC's) mass limit as a stand-in for a rocket family: an LC takes rockets between 75% and 100% of its limit. That fails whenever a family shares stages. The Saturn IB and Saturn V have the S-IVB and the CSM in common but can't share a complex. RO's 20 Atlas V variants use the same few stages, yet they carry between 305 and 518 t of propellant, too wide a spread for one LC. The team has named the cause: "[The mass basis is a proxy for stage detection](https://github.com/KSP-RO/RP-1/pull/2763#issuecomment-4379270995)" (DRVeyl).

This design makes stages real. Dedicated lines build stages, a general payload facility prepares what flies on top, and the launch complex becomes a VAB that stacks both, using ground equipment made for that rocket (user decision). Reuse of stages and payloads is part of the design from the start (user decision).

## Overview

```
Editor: detection splits the rocket
  ├─ stages, strap-ons ──> stage line ───────> stock ─┐
  ├─ payload items ──────> payload facility ─> stock ─┼─> VAB bay + GSE set ─> pad ─> launch
  └─ everything else ─────────────────────────────────┘                               │
            stock <── refurbishment <── recovered stage or capsule <──────────────────┘
```

| | Today | Proposed |
|---|---|---|
| **Built as** | Whole rocket in one LC | Stages on lines, payload in its facility, stacking in the VAB |
| **Rocket must fit** | 75–100% of the mass limit, plus size, crew rating and propellants | A GSE set that serves its stages, plus the same limits without the minimum |
| **In parallel** | One build per LC, paused by rollouts | Every line, payload position and bay |
| **Experience belongs to** | An LC, shared with LCs of similar stats | A stage design, a GSE set, or the payload facility |
| **Saturn IB and V** | Share nothing | Share the S-IVB and CSM: 80% of an IB's work, 41% of a V's |
| **Adding the IB to a Saturn V complex** | Separate LC, √252k | GSE set for its first stage, √79k |
| **Atlas V, 20 variants** | More than one LC | One GSE set, three lines, four stage designs |
| **Recovered stage** | Only if it is the vessel being flown | Back to its line for refurbishment, then to stock |

### Terms

- **EC, BP:** effective cost and build points, as today. An engineer at 100% efficiency does 216 BP a day.
- **Piece:** a stage, a strap-on or a payload item.
- **Design:** what makes two stages interchangeable.
- **Item:** a finished stage or payload in stock, with a serial number.
- **Experience:** efficiency gained above the tech level's starting value. LCs hold it in `LCEfficiency` pools today.
- **Complex:** a launch complex with its VAB, pads and GSE sets.
- **Bay:** room for one rocket being stacked.

"VAB" already means KSP's editor building in the code (`ProjectType.VAB`, `EditorFacility.VAB`). In the UI, "launch complex" should stay the name of the whole thing. *(My call.)*

## Goals

- Rocket families are defined by their stages, not by mass.
- Work on a shared stage counts for every rocket that uses it.
- A rocket takes the same total work (BP) as today. The design changes where that work happens.
- The player can build ahead: stages and payloads go to stock.
- Reused stages and capsules return to the same stock.

## Non-goals

- Planes, the hangar and airlaunch.
- Tooling. It stays as it is and keeps charging for new tank sizes.
- Tracking anything smaller than a stage, such as single engines or tanks.
- Simulating transport beyond a flat shipping delay.

## Anti-goals

- Detection must never block a launch. Whatever it can't place is built in the VAB.
- No building gets better at everything. The team has ruled out "[a forever-improving VAB that builds all rockets](https://github.com/KSP-RO/RP-1/pull/2763#issuecomment-4379270995)".
- Small rockets must not get more complicated.
- Ordering, cancelling, scrapping, editing or re-marking pieces must never create funds, BP or experience.
- Converting an old save must never make an LC slower than it was.

## Behaviour

### 1. Stage detection

The rules work on connections and propellant, not on the staging order or the editor's part tree. The tree depends on which part is the root, so following it gives different answers for the same rocket.

1. **Ignore** launch clamps and pad equipment.
2. **Cut** at every staged separator, at the node it releases (`ExplosiveNode`). A radial decoupler releases the part it sits on, and a fairing side releases from its base. A part with two or more decoupler modules, such as Apollo's SLA or a satellite dispenser, releases everything except what is on its bottom node. A separator with nothing on its release node cuts nothing.
3. **Group** what is still connected into pieces. For each, note the propellant mass at full tanks, its propellant-weighted position, and whether it has an engine and a command or avionics part.
4. **Find strap-on candidates.** A piece is one if it sits more than 0.3 m to the side of a neighbour that carries propellant and is closer to the rocket's axis. Its core is the neighbour with the most propellant.
5. **Find stages.** A stage has an engine and at least 5% as much propellant as everything above it, or at least 2% of its core's if it is strapped on. A piece with no engine and no avionics is a tank stage if it holds at least 1% of the rocket's propellant (Shuttle external tank, drop tanks). Anything under 15 kg of propellant is ignored.
6. **Separate launcher and payload.** Walk up the stack. The launcher ends at the first stage with under 1% of the rocket's propellant, or at an escape tower (an all-solid stage at the very top, sitting on something that isn't a stage). Small motors that carry nothing are skipped if a bigger stage sits above them. Strap-ons follow their core, except pieces with their own avionics and under 5% of the core's propellant: those are payload, like a side-mounted orbiter.
7. **Assign the rest.** Groups on top of the last launcher stage, and side-mounted groups with avionics, are payload. Interstages, skirts and ullage motors join the stage below.
8. **Split the payload.** Adapters, dispensers and fairings count as loose parts. Each group hanging from them that has a command or avionics part is one payload item, so Apollo gives a CSM and an LM.

Separators should be recognised through `ModuleDecouplerBase` plus a configurable list of module names, because some mods use their own (`ProceduralFairingDecoupler`, `BDAnimatedDec`).

Detection runs inside `RecalculateEditorBuildTime`, which already checks for changes to the ship about once a second. The result is stored on the `VesselProject` as lists of `craftID`s, so nothing has to be detected again later.

**Corrections.** The player can merge pieces, split them at a separator, or move the boundary between launcher and payload. A correction is saved with the stage design and applies wherever that stage appears.

### 2. Stage designs

Two stages are the **same design** if their tanks match in type, diameter and length (tooling's 4% tolerance, `IsSameSize`), their engines match in config and number, and everything else differs by at most 10% of the stage's EC. *(My call; phase 1 collects data to set the 10%.)* Items of the same design are interchangeable. Any difference is built and paid for during stacking.

Going by tanks and engines, the 20 Atlas V variants come down to four designs: the core, the strap-on, and a Centaur with one or two engines.

**Similarity** is the EC of the matching parts divided by the EC of the more expensive stage. That one number sets the price of changing a line over, the price of extending a GSE set, and how much experience carries over to another design.

### 3. How the work is split

- `rocketBP = GetVesselBuildPoints(rocket EC)`, exactly as today.
- `pieceBP = 100 × pieceEC^1.1`, with the EC from `GetEffectiveCost` on the piece's own parts. A crewed capsule therefore carries its own crew-rating multiplier. The crew rating of the stages below it lands in stacking, so stages need no crewed version.
- `stackingBP = rocketBP − Σ pieceBP`, but at least 5% of `rocketBP`.
- **Rockets under 4,200 EC are not split.** They are built as today and need no GSE set.
- Stages under 1,000 EC, such as small solid strap-ons, count as bought-in parts and are fitted during stacking. Payload items have no minimum. *(My call.)*
- If an item from stock differs slightly from the stage in the rocket, the rocket is credited with the smaller of the two `pieceBP` values.

The 4,200 comes from RP-1's own formula: it is where the discount for cheap vessels ends. `pieceBP` leaves that discount out on purpose. Applied per piece, it would make cheap stages look almost free, and stacking would take 59% of a Thor-Delta's work instead of 18%.

### 4. Stage lines

- A line has a maximum diameter and length, its own engineers and upkeep, and is **set up for one design**.
- It builds one stage per position. Extra positions cost 50% of the building each.
- Changing the setup costs `25% of the new stage's EC × (1 − similarity)` and takes the construction time that price gives.
- Lines are optional. A stage without a line is built in the VAB. *(My call; question 1.)*
- Lines belong to one space center, because engineers do. Items can be shipped to another in 14 days. *(My call; question 6.)*
- A line can be decommissioned and recommissioned with the `decom_lcs` mechanics.

### 5. Orders and stock

- The Integrate button stays one click. For each piece the default source is stock, then a line set up for that design, then the VAB. The player can change any of them.
- Pieces are paid for when ordered, and the rocket's price drops by the same amount. Scrapping an item refunds it the way scrapping a rocket does today. Its work is lost.
- The player can give a line a stock target ("keep 2"). It stops ordering when funds run out. *(My call.)*
- An item is a record, not a craft file. The rocket always comes from the editor; assigning an item means "these parts are already built". Only items that have flown keep their part nodes, because those hold the engine wear.
- Editing a rocket keeps the items whose design still matches. The others go back to stock.

### 6. Payload facility

- It takes any payload within its size, crew-rating and propellant limits. It needs no setup.
- It has positions like a line, so several payloads can be worked on at once.
- It has one pool of experience, which grows half as fast as a line's because the work varies. *(My call.)*

### 7. The VAB: bays, pads and GSE sets

- **Bays.** One rocket is stacked per bay. A finished rocket moves to storage, as today, and frees its bay. The complex's staff limit is today's cap times the number of bays, and bays are staffed in queue order.
- **Rollouts** still pause stacking in that complex. Lines and the payload facility keep working.
- **GSE sets.** A set belongs to one first-stage design and lists the stages it can serve. A complex can hold several, and each serves all its pads. The first is included in the price of the complex.
- **Price of a new or extended set:** the pad price for the rocket's mass, times the mass share of the stages the complex doesn't serve yet, times `(1 − similarity)` to the closest one it does. The number of strap-ons doesn't matter, and payloads are free.
- A set is a permanent capability. It isn't tied up while a rocket waits, so finished rockets can still be stored.
- A rocket in which detection finds no stage needs no set and uses the complex's general pool, so a misread rocket can still launch.
- **Limits.** Maximum mass, size, crew rating and propellants stay. Minimum mass goes once GSE sets exist *(my call; question 4)*. Rollout prices already follow the complex's maximum mass, so flying small rockets from a huge complex stays expensive.

### 8. Crews and speed

- **Crew cap per job:** 1.5 times what the hangar branch of `MaxEngineersFor` gives for that job's mass, BP and crew rating. A rocket built entirely in the VAB keeps today's LC cap. In between, the cap moves with the share of the rocket's piece work done in the VAB.
- **Stacking doesn't wait for everything.** It runs from the bottom up. Each stage, and finally the payload, unlocks an equal share of the work, so a late payload only holds up the last step.
- **Efficiency:**

| Work | Efficiency |
|---|---|
| Stage on a line | The design's pool; grows with staffed time, like an LC's today |
| Stacking | The GSE set's pool; grows the same way |
| Payload in its facility | The facility's pool; grows half as fast |
| Stage or payload built in the VAB | Fixed at the tech level's starting value (`LCEfficiency.MinEfficiency`) |
| Rocket under 4,200 EC | The complex's general pool, as an LC today |

- The fixed value is what makes lines worth building. LCs gain experience from staffed time and can store finished rockets, so without it a one-family player would have little reason to build a line. *(My call; question 2.)*
- **A similar design inherits experience** by the rule LCs use today, `PostClosenessStartingEfficiency(similarity)`.
- **Experience fades** while no active line is set up for a design, on the `decom_lcs` curve: 42% of the gain is lost after 12 months and 49% after 18 (NASA TM-78131). *(My call.)*
- Rushing and idle pay work as for LCs. Lines use `RateManufacturing`, which exists but which no leader names today. Leaders with `RateIntegration` or `RateIntegrationVAB` need it added, or they lose value.

### 9. Prices and upkeep

| | Price |
|---|---|
| Line building | `max(1000, (length² + 2 × diameter²) × 20) × 0.5` |
| Payload facility | The same, doubled if crew-rated, plus propellant handling as for LCs |
| Line setup | 25% of the stage's EC × (1 − similarity) |
| VAB building | Today's formula at 20 instead of 25 per m² |
| Extra bay or position | 50% of the building, like extra pads today |
| GSE set | See section 7 |
| Upkeep | `ComputeDailyMaintenanceCost` on the build price, as for LCs |

The lower building rate keeps the total close to today's. With all lines, setups and the payload facility, but without propellant tanks, a Saturn V needs √885k instead of √893k and an Atlas-Centaur √48k instead of √42k.

### 10. Reuse

- **Recovering the vessel being flown** works as today. Its pieces are matched by `craftID`, and each goes back to its line or the payload facility.
- **Dropped stages** can't be recovered in RP-1 today; `RecoverActiveVesselToStorage` only handles the active vessel. A rule decides when the stage leaves physics range. It needs parachutes that slow it enough, or avionics, an engine with a restart left and spare propellant. It then has to pass a success roll that improves with every recovery of that design. *(My call; question 5.)*
- **Refurbishment** happens in one extra bay per line or payload facility, alongside new builds. The crew is a quarter of what `MaxEngineersFor` gives for a new one. The work is a share of `pieceBP`:

| | Target in PR #2825 | Share of new-build work that meets it |
|---|---|---|
| Shuttle orbiter, early | 180 days | 16% |
| Shuttle orbiter, mature | 90 days | 8% |
| Falcon 9 booster, first reuse | 90 days | 33% |
| Falcon 9 booster, mature | 30 days | 11% |

- PR #2825 keeps these targets only for comparison, because meeting them would make reuse cost more than building new. That follows from using the whole LC's crew. With a quarter crew they stay well below a new build, and they agree with the PR's own sources: about 7% per flight for the orbiter, and "substantially less than half" for the first Falcon 9 reuse. *(Question 7.)*
- **Experience per design** covers the step from early to mature: `share(n) = mature + (first − mature) × 0.5^(n/3)`, where `n` counts the design's refurbishments. The Shuttle supports halving every three: processing fell from 187 days before STS-2 to 60 before STS-7. This overlaps with the PR's tech rates, so the two have to be tuned together. The PR's splashdown, crew-rating and engine-wear factors stay.
- **Flight limit.** Each design starts at 3 flights per unit. A unit that reaches the limit needs an inspection at the price of a first refurbishment, which raises the limit by 3 for the whole design. *(My call.)*
- **Idle lines.** Good reuse starves the booster line: SpaceX flew 165 Falcon 9s in 2025 with eight new boosters. The player can decommission the line, but after a loss it restarts with faded experience.

## What it does to the pace

Days at 100% efficiency with full crews, one position per line:

| Rocket | Today | All pieces in stock | Stages in stock, new payload | From scratch |
|---|---|---|---|---|
| Thor-Delta, small satellite | 25 | 10 | 41 | 41 |
| R-7 with Vostok | 28 | 19 | 52 | 110 |
| Atlas-Centaur, probe | 47 | 13 | 54 | 55 |
| Saturn IB, CSM | 123 | 30 | 135 | 135 |
| Saturn V, CSM and LM | 73 | 35 | 133 | 133 |

- **Building ahead is what makes this fast.** A payload nobody has built yet makes a rocket take 1.1 to 1.9 times as long as today, because it has its own, smaller crew cap.
- **From scratch is slower**, most of all for the R-7, whose four strap-ons are built one after another. Extra positions shorten that.
- **The launch rate stays the same for the same staff.** The work per rocket is unchanged, so a program with the same engineers, spread to match the work, launches as often as today.
- **Ignoring lines costs time.** Building everything in the VAB takes 1.6 to 1.9 times as long as in a fully experienced LC today, even once the GSE set is fully experienced. Converted LCs are spared, because they keep the efficiency they had.

How the Saturn V's work splits: S-IC 14%, S-II 15%, S-IVB with instrument unit 6%, CSM 35%, LM 7%, stacking 23%. Across the five rockets, stacking is 13–34%.

## UI

- **Editor overlay:** one colour per piece, with its type, design, EC and source. Buttons to merge, split, move the payload boundary, and set up a line for this stage.
- **Order panel:** the source of each piece, what is missing, and the expected finish date. Defaults are filled in.
- **Space center:** new lists for lines, payload facility and stock. The LC section gains bays and GSE sets.
- If the rocket needs a new GSE set, the editor says so and shows the price before the player orders.
- Layout details are the builder's call. Match the existing IMGUI style.

## Old saves

- Each pad LC becomes a complex with one bay and the same pads, limits, engineers and queue.
- Its efficiency carries over to its first GSE set and its general pool. It is also kept as the fixed efficiency for stages the complex builds itself, if that is above the tech's starting value.
- The first GSE set serves the stages of all stored and queued rockets. If there are none, it takes on the first rocket within the old 75–100% window for free.
- Rockets in storage or in progress keep their BP and progress. They exist only as config nodes, so read the release nodes from the part prefabs.
- LCs under construction and the 1957 start scenarios (60 t and 280 t LCs) get the same treatment.
- This needs its own `SpaceCenterManagement.VERSION`. Main and PR #2825 both use 10 for different upgrades, so a save already on main's 10 would skip the PR's. Renumber the PR first.

## Code

| New | Holds | Lives in |
|---|---|---|
| `RocketPiece` | Type, design, EC, BP, the `craftID`s of its parts, source | `VesselProject` |
| `StageDesign` | Parts with sizes and configs, corrections, experience, refurbishments, flight limit | `SpaceCenterManagement` |
| `StageItem` | Serial number, design, flights, wear, status, location | `LCSpaceCenter` |
| `StageLine`, `PayloadFacility` | Limits, positions, engineers, queue, setup | `LCSpaceCenter` |
| `GSESet` | First-stage design, stages served, experience | `LaunchComplex` |

| Existing code | Change |
|---|---|
| `LCSpaceCenter.UnassignedEngineers` | Subtract line and payload staff |
| `SpaceCenterManagement` | `ProgressBuildTime`, engineer salaries, budget projection, save upgrade |
| `LCEfficiency` | Pools keyed by design or GSE set as well as by `LCData` |
| `KCTUtilities` | `AddVesselToBuildList`, `ScrapVessel`, `GetNextThingToFinish`, recovery |
| `LCData.GetCostStats`, `Formula` | Building rate, setup and GSE prices, piece and stacking BP |
| `MaintenanceHandler`, `MaintenanceGUI` | Upkeep of lines, payload facility and GSE sets |
| `LCConstructionProject`, `PadConstructionProject` | Construction of lines, bays, setups and sets |
| `CareerLog`, start scenarios, leader configs | New events, free first sets, `RateManufacturing` |

Keep the detection, split and price math free of KSP types, as PR #2825 does in `FormulaCore.cs`, so it can be tested without the game.

## Order of work

1. **Detection overlay, no gameplay effect.** It shows and corrects pieces in the editor and logs them with their EC, the player's corrections, and the similarity to the last saved version of the craft.
   *Done when* 200 player-built rockets from at least 10 careers are in, 95% needed no correction to their stages, and 90% none to the payload boundary. *(My call.)* If it misses that, retune on the collected rockets before going on.
2. **Lines, payload facility and stock.** Stacking stays in today's LCs, with their minimum mass and efficiency unchanged, so this phase only adds options.
   *Done when* the tests below pass and a career that ignores lines plays exactly as before.
3. **The VAB.** Bays, GSE sets, fixed efficiency for stages built in the VAB, no minimum mass, save upgrade.
   *Done when* old saves from several eras convert with no lost rocket, engineer or efficiency.
4. **Reuse**, on top of PR #2825. Its part matching then works within one stage, which avoids most wrong pairs, such as [a first-stage tank matched to an RCS tank](https://github.com/KSP-RO/RP-1/pull/2818#issuecomment-4910385488).
   The hard part is copying engine wear from an item's part nodes onto the matching parts of a new ship.

## Tests

- **Work adds up:** pieces plus stacking equal today's BP for any rocket above the 5% floor, and stacking is never negative.
- **Nothing outside the VAB:** BP, price and crew cap equal today's.
- **Detection is stable:** any root part and part order gives the same pieces.
- **Detection regression set:** RO's 145 launcher subassemblies, 92 complete vehicles and the 12 synthetic layouts described below.
- **No free lunch:** no loop of ordering, cancelling, scrapping, editing or re-marking gains funds, BP or experience.
- **Saves:** saving and loading changes nothing, and a save without the new data loads with no lines.

## Evidence and its limits

Nothing has run in KSP. Detection was tested with an offline Python prototype on craft files, the numbers with RP-1's formulas and config prices.

| Check | Result |
|---|---|
| Stages and strap-ons on 145 RO launchers | 145 right. Cutting at separators alone, where the 2021 `StageDetection` branch stops, leaves 878 pieces; these rules turn them into 442 stages, counting identical strap-ons once |
| Launcher/payload boundary on 92 complete vehicles | 89 right. Wrong: Apollo service module on the Saturn IB, Blok D on the N1, Parom on Zenit |
| Different root part or part order | No change in 756 trials |
| 12 synthetic layouts (Shuttle, Falcon Heavy, drop tanks, glider and others) | 10 as intended. A crewed orbiter on the side of a winged booster counts as a strap-on. A direct-ascent lander over 1% of the propellant counts as a launcher stage |
| Work split on 183,000 random rockets above 4,200 EC | Never negative |

- **Player-built rockets are the open question.** The rules were tuned on the files they were tested on, and those mostly use ready-made one-piece stages. Phase 1 exists to answer this.
- **Every known miss is about the payload boundary or a side-mounted piece.** The editor's corrections cover all of them.
- **Prices are for typical builds:** real engine and capsule prices, and procedural tanks sized to the real propellant volumes. A different tank type moves a stage's EC by 5–13%. The satellite (1,500 EC) and the probe (4,000 EC) are assumptions.
- **Stacking is faster than history.** Apollo 11 took 88 days from first stacking to rollout; the model gives 35 at full efficiency.
- **GSE prices match one real figure:** NASA put the Saturn IB pedestal at a third of a new launcher, and the formula gives 32% of a separate complex.
- The RP-1 Discord wasn't available, so anything agreed there is missing.

## Open questions

1. **Are lines optional or required?** Optional until phase 1 shows how often detection misreads player rockets. A wrong guess would otherwise block a launch. [WarlordFTW also suggested](https://github.com/KSP-RO/RP-1/issues/2595#issuecomment-4468005322) optional per-stage buildings.
2. **How slow should building stages in the VAB be?** Start with the fixed starting efficiency (1.6–1.9 times today's experienced LC). Letting it climb halfway would make that 1.2–1.3 times.
3. **Are crew caps of 1.5 times the hangar formula right?** From scratch they give 1.1 to 3.9 times today's build time. At 2 times it would be 0.8 to 3 times, but stacking gets even faster than history.
4. **Does minimum mass go completely?** Yes, once GSE sets exist. Keeping both would still split strap-on variants across complexes.
5. **How do dropped boosters come back?** By the automatic rule above. Player-flown recovery is far less code but rules out most boosters, because the player is flying the upper stage at that moment.
6. **Do lines belong to a space center or to the whole program?** To a space center, with a shipping delay.
7. **Should refurbishment aim for calendar targets or cost shares?** Calendar targets with the quarter crew, since they also match the PR's cost sources.

## Left to the builder

- Whether lines, the payload facility and complexes share a base class.
- How in-house and stacking work are combined into one build rate.
- Whether `LCEfficiency` is extended or gets a sibling for designs and sets.
- The exact recovery check for dropped stages: landing speed, propellant reserve and success chance.
- Exact UI layout and wording.

All numbers above belong in `SpaceCenterSettings.cfg` so they can be tuned without recompiling.

## Sources

- Earlier discussion: [NathanKell, 2018](https://github.com/KSP-RO/RP-1/issues/856#issuecomment-384527755), on needing to know what the booster core is; [connorjak](https://github.com/KSP-RO/RP-1/pull/2763#issuecomment-4367269180), on modular rockets and the mass window
- Experience lost in production breaks: [NASA TM-78131, 1977](https://ntrs.nasa.gov/citations/19770027100)
- Saturn IB pedestal: [NASA SP-4208, chapter 13](https://www.nasa.gov/wp-content/uploads/static/history/SP-4208/ch13.htm)
- Apollo 11 dates: [AS-506 flight evaluation report](https://ibiblio.org/apollo/Documents/lvfea-AS506-Apollo11.pdf)
- Shuttle processing times: [NASA NTRS 19850008617](https://ntrs.nasa.gov/citations/19850008617)
- Falcon 9 in 2025: [launches](https://www.space.com/space-exploration/private-spaceflight/spacex-shatters-its-rocket-launch-record-yet-again-167-orbital-flights-in-2025), [boosters](https://en.wikipedia.org/wiki/List_of_Falcon_9_first-stage_boosters)
- Reuse targets and cost sources: [PR #2825](https://github.com/KSP-RO/RP-1/pull/2825), `DesignTargets.cs` and `RefurbishmentLevels.cfg`
