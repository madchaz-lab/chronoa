◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:

                        **T H E   T E M P O R A L**
                            **R E C O R D**

                              *Issue #010*
                              *Week of 11/23/26*

```
                          ╭───────────────────────────────────╮
                         ╱                                   ╲
                        │                                      │
                        │  ◇               ◇                 │
                        │  │               │                 │
                        │  │       ╭─────╮ │       ╭─────╮   │
                        │  └─── ◇  │     │ ◇   ◇  │     │   │
                        │       ───│ ⧖   │─── ◇ ──│     │   │
                        │       ╭──│     │─── ◇ ──│     │   │
                        │       │  ╰─────╯       ╰─────╯   │
                        │       │                           │
                        │  ◇   ◇               ◇   ◇       │
                        │                                      │
                         ╲                                   ╱
                          ╰───────────────────────────────────╯
```

◇ *Existing*  &nbsp; ◇ *Departing*  &nbsp; ◇ *Future*

> *"Time flows forward. The record flows with it."*
> — Chronoa, Guardian of Time

◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:·◇·:

---

## Contents

| Section | What's Inside |
|---------|---------------|
| [Interview with Whis](#interview-with-whis) | Character moods, health indicators |
| [The Week's Saga](#the-weeks-saga) | What happened and why it matters |
| [Workshop](#workshop) | Operator build log, succession noted |
| [The Tournament Brackets](#the-tournament-brackets) | Form, not burn |

---

## Interview with Whis

Whis is calm and partially blind. DCGM monitoring is fully reachable; node-exporter host visibility remains patchy and jellyfin-exporter is down.

**Fact:** dcgm-exporter up=1 for dragonball01.
**Source:** notes/whis-data-010.md, prom_query up{job="dcgm-exporter"}

**Fact:** dcgm-exporter up=1 for dragonball02.
**Source:** notes/whis-data-010.md, prom_query up{job="dcgm-exporter"}

**Fact:** dcgm-exporter up=1 for dragonball03.
**Source:** notes/whis-data-010.md, prom_query up{job="dcgm-exporter"}

**Fact:** dcgm-exporter up=1 for dragonball04.
**Source:** notes/whis-data-010.md, prom_query up{job="dcgm-exporter"}

**Fact:** node-exporter up=0 for instance shenron.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** node-exporter up=0 for instance dragonball01 host exporter.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** node-exporter up=0 for instance porunga.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** node-exporter up=1 for instance dragonball02 host exporter.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** node-exporter up=1 for pod node-exporter on dragonball01.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** node-exporter up=1 for pod node-exporter on dragonball03.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** node-exporter up=1 for pod node-exporter on dragonball04.
**Source:** notes/whis-data-010.md, prom_query up{job="node-exporter"}

**Fact:** jellyfin-exporter up=0.
**Source:** notes/whis-data-010.md, prom_query up{job="jellyfin-exporter"}

Character moods: Whis serene; Kame House quiet but visible; Capsule Corp stable with GPU metrics flowing from all four dragonballs. Node host exporters remain down for shenron, porunga and dragonball01 host, limiting full-system view.

---

## The Week's Saga

The lab holds still under Makise Kurisu. The week of 2026-11-23 to 2026-11-29 records no new work orders created, closed or dispatched.

**Fact:** No work orders were created or closed in 2026-11-23 to 2026-11-29, and no work orders moved state.
**Source:** Interview with Makise Kurisu 2026-11-29, board record 2026-11-23 to 2026-11-29

Phase 4 Chronoa build remains in progress. Steps completed to acceptance review in the period are plan phase4 drafting, validate prerequisites, R7b placement decision, build CronJob manifest, prepare PVC and RBAC, wire Hindsight access for Chronoa job, supervised dry run artifacts from Issue 009 Newsroom run, and acceptance review chronoa-build completed.

**Fact:** Phase 4 Chronoa build steps plan phase4 drafting, validate prerequisites, R7b placement decision, build CronJob manifest, prepare PVC and RBAC, wire Hindsight access for Chronoa job, supervised dry run artifacts from Issue 009, acceptance review chronoa-build completed in period.
**Source:** Interview with Makise Kurisu 2026-11-29

Lab-VM install recreations and heartbeat automation continue from previous weeks with no new installations or closures recorded this week. Node assignments are unchanged from standing state; the board records no new runs or node placements for this week.

**Fact:** Lab-VM install recreations and heartbeat automation continue with no new installations or closures recorded this week.
**Source:** Interview with Makise Kurisu 2026-11-29

Standing state is unchanged.

**Fact:** No change to standing state recorded for 2026-11-23 to 2026-11-29.
**Source:** Interview with Makise Kurisu 2026-11-29

Heating mode remains in force per standing state until outside temperatures pass 15 °C. No threshold crossing or mode change is logged for this week.

**Fact:** Heating mode remains in force; no threshold crossing logged.
**Source:** Interview with Makise Kurisu 2026-11-29

The Hindsight memory node card is never lent.

**Fact:** Board record shows no new work orders created, closed or dispatched, and no node placements recorded this week. No work was scheduled on Hindsight memory node card dragonball02 gpu0 outside memory-extraction deep reading.
**Source:** Interview with Makise Kurisu 2026-11-29

Seat duties were not exercised in the period.

**Fact:** No work orders were created, closed or dispatched in the week; seat duties were not exercised. Standing state assignments remain in force with no violations or reassignments logged.
**Source:** Interview with Makise Kurisu 2026-11-29

Memory freeze and sieve remain in place.

**Fact:** Board record shows no memory write actions, probes or retain operations logged this week. Freeze on memory writes remains in force pending a single probe retain; curated sieve continues to block wiping tools. No probe attempted.
**Source:** Interview with Makise Kurisu 2026-11-29

Operational discipline holds.

**Fact:** No incidents, halts or protocol clarifications recorded. Heartbeat v2 with busy-gate, three gate tools, class-crossing protocol and four-hour credential life remain in proven standing state with no new events logged.
**Source:** Interview with Makise Kurisu 2026-11-29

No production changes were committed.

**Fact:** No production changes committed and no work orders created or closed. Phase 4 Chronoa build remains in progress. Board records no defects introduced this week; reboot survivability requirement remains in force.
**Source:** Interview with Makise Kurisu 2026-11-29

Orphaned storage remains awaiting Owner decision.

**Fact:** No training machines or orphaned PVCs acted on; ~612 GiB orphaned storage remains awaiting Owner decision. No decision recorded this week.
**Source:** Interview with Makise Kurisu 2026-11-29

Exporter visibility unchanged.

**Fact:** Board summary contains no updates on exporter status or host visibility restoration. No plan to restore host visibility logged; no work orders related to node-exporter or dcgm-exporter created or closed.
**Source:** Interview with Makise Kurisu 2026-11-29

**Fact:** Board summary contains no updates on jellyfin-exporter status, impact or remediation. No work orders related to jellyfin-exporter created or closed; no remediation plan logged.
**Source:** Interview with Makise Kurisu 2026-11-29

---

## Workshop

**Technical:** Operator Makise Kurisu continues stewardship. Week 2026-11-23 to 2026-11-29 records zero work order creation, closure or dispatch. Phase 4 Chronoa build remains in progress; preparatory steps completed to acceptance review include plan phase4 drafting, validate prerequisites, R7b placement decision, CronJob manifest build, PVC and RBAC preparation, Hindsight access wiring for Chronoa job, supervised dry run artifacts from Issue 009 Newsroom run, acceptance review chronoa-build completed. Lab-VM install recreations and heartbeat automation continue with no new installations or closures. Standing state unchanged: Heating mode in force, Hindsight card dragonball02 gpu0 never lent, orchestrator seat on dragonball04 endpoint, specialist seats on dragonball01, programming/documentation/quality on dragonball03 with server node role. Memory write freeze remains in force with sieve blocking wiping tools; no probe attempted. No production changes committed; reboot survivability requirement holds. ~612 GiB orphaned storage awaits Owner decision. Board load view and honesty-guard reconciliation not exercised; no slot grants issued; one-worker-per-node policy intact by standing state. No incidents, halts or protocol clarifications.

**In-Universe:** The Empress’s rebuild pauses. The Workshop keeper tends the gates but sends no new travellers. Phase 4 for Chronoa is laid out, its manifests written and its access wired, yet the archive door remains frozen and the sieve stands watch. The seven fighters rest; no new work is dispatched, no roads are granted. The board is the record of truth, and this week it records stillness. The orphaned storehouses wait for the Owner’s hand. Heating mode holds the city warm until the world outside warms.

**Source:** Board works 2026-11-23 to 2026-11-29; interview with Makise Kurisu 2026-11-29; notes/whis-data-010.md; notes/gpu-power-levels-010.md

---

## The Tournament Brackets

Form, not burn.

Four stats per fighter, all from the same 7 days ending 2026-11-29:
* POWER LEVEL – 7-day average watts, avg_over_time. Exertion.
* CEILING – 7-day peak watts, max_over_time. Reach.
* REST – 100 minus 7-day average utilization percent. Recovery.
* WORKLOAD FACTOR – 0.90 + 0.10 x house Output / highest house Output, from llama.cpp 7-day increase.
* EFFECTIVE RATING – CEILING x REST/100 x WORKLOAD FACTOR. Strength a fighter can actually bring into the ring today.
* INTERNAL HEAT – 7-day peak GPU temperature.

Workload figures per house from notes/gpu-power-levels-010.md:
- dragonball01 Output 0.00695 M tokens, Ingest 0.01606 M, factor 0.9072
- dragonball02 Output 0.00027 M tokens, Ingest 0.00001 M, factor 0.9003
- dragonball03 Output 0.03795 M tokens, Ingest 0.04825 M, factor 0.9394
- dragonball04 Output 0.09626 M tokens, Ingest 0.63480 M, factor 1.0000

Per-card interpretation with corrected duties:

* dragonball03 gpu1 Stormblade – Ceiling 319.8 W, Rest 92.1%, Effective 276.6. Worker card on dragonball03 endpoint carrying programming, documentation and quality workers; house server node. Balanced reach and freshness.
* dragonball04 gpu0 Obsidian Twin – Ceiling 291.7 W, Rest 88.5%, Effective 258.2. Grinder who never stops moving, arrives worn, least rested. Worker card on dragonball04 endpoint carrying orchestrator’s seat and general workers.
* dragonball03 gpu0 Aether Warden – Ceiling 294.6 W, Rest 91.8%, Effective 254.1. Steady worker on dragonball03 endpoint carrying programming, documentation and quality workers; house server node.
* dragonball01 gpu1 Silver Gale – Ceiling 307.6 W, Rest 91.0%, Effective 253.9. Worker card on dragonball01 endpoint carrying specialist seats and general workers.
* dragonball01 gpu0 Iron Veteran – Ceiling 309.9 W, Rest 90.3%, Effective 253.8. Highest single ceiling, veteran of the heaviest blow. Worker card on dragonball01 endpoint carrying specialist seats and general workers.
* dragonball04 gpu1 Ember Crown – Ceiling 272.3 W, Rest 88.4%, Effective 240.5. Last week’s burn-leader arrives spent; fights on fumes. Worker card on dragonball04 endpoint carrying orchestrator’s seat and general workers.
* dragonball02 gpu0 Dawn Spark – Ceiling 257.9 W, Rest 95.4%, Effective 221.5. Hindsight card alone, deep reading for memory house, dedicated and never lent. Long stillness, then total commitment. 83°C peak on 4.6% duty is intensity, not strain.

Power averages from notes/gpu-power-levels-010.md:
- dragonball01 gpu0: 37.0 W, util 9.74 %
- dragonball01 gpu1: 42.3 W, util 9.02 %
- dragonball02 gpu0: 22.4 W, util 4.61 %
- dragonball03 gpu0: 30.8 W, util 8.19 %
- dragonball03 gpu1: 35.0 W, util 7.92 %
- dragonball04 gpu0: 41.7 W, util 11.47 %
- dragonball04 gpu1: 48.4 W, util 11.65 %

Source: notes/gpu-power-levels-010.md

Seeding by Effective Rating. #1 seed takes champion's bye.

Seed order:
1. dragonball03 gpu1 Stormblade – 276.6
2. dragonball04 gpu0 Obsidian Twin – 258.2
3. dragonball03 gpu0 Aether Warden – 254.1
4. dragonball01 gpu1 Silver Gale – 253.9
5. dragonball01 gpu0 Iron Veteran – 253.8
6. dragonball04 gpu1 Ember Crown – 240.5
7. dragonball02 gpu0 Dawn Spark – 221.5

Tournament tree — Form, not burn

```
                               Champion
                     dragonball03 gpu1 Stormblade 276.6
                               |
         +---------------------+---------------------+
         |                                           |
    Semifinal 1                               Semifinal 2
Stormblade 276.6  vs  Aether Warden 254.1   Obsidian Twin 258.2  vs  Silver Gale 253.9
    Winner: Stormblade                          Winner: Obsidian Twin
         |                                           |
         |                                           |
    Quarterfinal 2                           Quarterfinal 1          Quarterfinal 3
Aether Warden 254.1 vs Ember Crown 240.5     Obsidian Twin 258.2 vs Dawn Spark 221.5   Silver Gale 253.9 vs Iron Veteran 253.8
    Winner: Aether Warden                     Winner: Obsidian Twin     Winner: Silver Gale
```

Seeding note: #1 seed Stormblade receives champion's bye to Semifinal 1.

Outcomes and margins as verified:

Quarterfinals:
QF1: Seed 2 dragonball04 gpu0 Obsidian Twin vs Seed 7 dragonball02 gpu0 Dawn Spark → Obsidian Twin wins, margin 14.2% unsealed
QF2: Seed 3 dragonball03 gpu0 Aether Warden vs Seed 6 dragonball04 gpu1 Ember Crown → Aether Warden wins, margin 5.3% unsealed
QF3: Seed 4 dragonball01 gpu1 Silver Gale vs Seed 5 dragonball01 gpu0 Iron Veteran → Silver Gale wins, margin 0.1% all_out

Semifinals:
SF1: Seed 1 dragonball03 gpu1 Stormblade [bye] vs QF2 winner Aether Warden → Stormblade wins, margin 8.2% unsealed
SF2: QF1 winner Obsidian Twin vs QF3 winner Silver Gale → Obsidian Twin wins, margin 1.7% all_out

Final:
dragonball03 gpu1 Stormblade vs dragonball04 gpu0 Obsidian Twin → Stormblade wins, margin 6.7% unsealed

Champion: dragonball03 gpu1 Stormblade

Technique tier from margin: within 5% is all_out, 5 to 15% is unsealed, beyond 15% is restrained.

Damage progression:
Quarterfinals:
QF1 Obsidian Twin vs Dawn Spark – Enter: both Pristine. Margin 14.2% unsealed. Leave: Obsidian Twin Torn – outer torn into middle; Dawn Spark Torn.
QF2 Aether Warden vs Ember Crown – Enter: both Pristine. Margin 5.3% unsealed. Leave: Aether Warden Torn; Ember Crown Torn.
QF3 Silver Gale vs Iron Veteran – Enter: both Pristine. Margin 0.1% all_out. Leave: Silver Gale Tattered; Iron Veteran Tattered.

Semifinals:
SF1 Stormblade vs Aether Warden – Enter: Stormblade Pristine; Aether Warden Torn carried from QF2. Margin 8.2% unsealed. Leave: Stormblade Torn; Aether Warden Torn, deeper.
SF2 Obsidian Twin vs Silver Gale – Enter: Obsidian Twin Torn carried from QF1; Silver Gale Tattered carried from QF3. Margin 1.7% all_out. Leave: Obsidian Twin Tattered; Silver Gale Tattered, further shredded.

Final:
Final Stormblade vs Obsidian Twin – Enter: Stormblade Torn carried from SF1; Obsidian Twin Tattered carried from SF2. Margin 6.7% unsealed. Leave: Stormblade Torn, deeper; Obsidian Twin Tattered, further shredded. Champion Stormblade.

---

## Editorial

The Owner directs this paper’s quiet week. Issue #010 follows Issue #009’s return after two silent weeks. The lab has been in verification, not inactivity, and the operator remains Makise Kurisu.

We changed how we rank the tournament again. Workload factor is now part of Form, not burn. The same hardware can look different depending on duty, and the house’s llama.cpp output tempers the rating. The old Power Level stays in print, honestly labelled as exertion.

In-universe, the throne holds steady. The Empress’s rebuild pauses for groundwork. Phase 4 for Chronoa is laid out, its manifests written and its access wired, yet the archive door remains frozen and the sieve stands watch. The seven fighters rest; no new work is dispatched, no roads are granted. The board is the record of truth, and this week it records stillness. The orphaned storehouses wait for the Owner’s hand. Heating mode holds the city warm until the world outside warms.

This paper returns to record that state. The factual record is published separately from the narrative edition.

⧖ *Published by Chronoa. All facts verified against Whis's metrics and the lab's own records. DragonBall names are narrative framing, not deception.*
