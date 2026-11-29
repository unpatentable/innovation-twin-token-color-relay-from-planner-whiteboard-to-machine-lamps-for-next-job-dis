# Twin-Token Color Relay from Planner Whiteboard to Machine Lamps for Next-Job Dispatch

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Production Scheduling](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=production-scheduling)

---

### Why We Invented This Technology
On the shop floors of small and mid-sized factories, machine operators, setup technicians and supervisors (my rough estimate: tens of millions of people across several hundred thousand small plants worldwide, not billions) regularly finish a job and then cannot tell what to run next, because the printed schedule or whiteboard went stale the moment a rush order, a late material delivery or a machine breakdown changed the plan. Each time, they walk to find a supervisor, wait, or guess; a wrong guess means a wasted changeover, and the right answer still costs several minutes of idle machine and person. These are unverified estimates (no search was run), but if nothing changes, each affected worker likely keeps losing something like 5-15 minutes a shift, and small plants keep paying in late orders and scrap from running the wrong job, because the live-scheduling systems that fix this are priced and built for large enterprises.

### The Innovation
## Abstract
Small factories lose changeover time because machine-side schedules go stale. This concept removes the machine-side schedule altogether. Each job receives a factory-paired "twin token": a magnet for the planner's existing whiteboard and a clip for the job's tote, sharing one color-and-stripe signature. A fixed camera reads magnet order in each machine column and relays only the next token's signature to a lamp at that machine. The operator matches lamp to clip by pre-attentive visual search, with no reading, scanning or data entry. A reader hook holding the running job's clip returns completion and wrong-job signals. Link loss is shown on the lamp, so stale information cannot pass as current.

## Background & Prior Work
Shop-floor dispatch today uses printed dispatch lists, magnetic or T-card boards, MES terminals, e-paper labels, Andon stack lights and pick-to-light. Paper and boards go stale. Digital options need job master data, ERP integration, floor networking and operators who read alphanumeric job numbers and then search for the material.

The closest prior art found is listed below.
- **US5304066A** assigns one color per function so operators choose jobs by sight, with no lamp or relay ([link](https://patents.google.com/patent/US5304066A/en)).
- **US7315252B2** uses lamp colors only as work status ([link](https://patents.google.com/patent/US7315252B2/en)).
- **US11429321** machine-reads a color code on work instructions to update job status ([link](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11429321)).
- **Senseboard** (Jacob et al., CHI 2002) tracks RFID pucks on a scheduling grid but stops at the board.
- **A 2009 forum thread** proposes a webcam for viewing a scheduling board remotely, with no automated reading ([link](https://elsmar.com/elsmarqualityforum/threads/visual-management-production-scheduling-board.20836/)).

None of these relays a per-job perceptual signature from a planner's physical board to a machine lamp that matches a twinned tag on the material.

## Competitive Landscape & Strategic Edge
MES and machine-monitoring vendors, e-paper label suppliers and pick-to-light makers all assume the job must first exist as digital data. Board suppliers such as Magnatag sell the physical medium with no bridge to the floor, and digital-kanban vendors advise replacing the whiteboard with a screen ([Synctile](https://www.synctile.com/resources/lean-manufacturing-digital-tools)). The blind spot is that dispatch needs only two facts, which object is next and where it is. A color can carry both without job numbers, databases or literacy. The planner's whiteboard is usually the freshest schedule in a small plant, so relaying it beats replacing it. The edge is zero data entry, zero integration, hardware costing a few dollars per machine, and an unchanged planner habit.

## Core Concept
**Principle (inversion).** No schedule is posted at the machine. The only schedule is the planner's board, and the only thing transmitted is a perceptual signature, never a job identity. The system knows nothing about part numbers, quantities or due dates. It moves a signature from the board to the machine, and moves "running", "released" and "mismatch" events back.

**Twin tokens.** Tokens are made in pairs.
- **Board magnet:** a 40 mm disc carrying a 25 mm ArUco 4×4 fiducial inside a colored annulus.
- **Tote clip:** a spring clip with a 60×90 mm flag in the same color, containing an NFC inlay (ISO 14443A, NTAG213 class).
- **Signature:** S = (h, k), with hue h from eight categorical colors (red, orange, yellow, green, cyan, blue, magenta, white) and stripe count k ∈ {1, 2, 3}. This gives 24 signatures per set, plus a printed numeral 1–24 as a redundant channel.
- **Pairing:** a table shipped with each set maps fiducial ID ↔ NFC UID ↔ S.
- **Use:** at job release the planner takes one pair, clips the flag to the job's lead tote or traveler, and places the magnet in the first machine's column.

Signatures need only be unique within a column, while the NFC UID is globally unique.

**Board reader.** A 1080p USB camera is fixed 1.5–2.5 m from the board and runs on a single-board computer with OpenCV ArUco detection. Machine columns are defined by fiducial header magnets, so any existing magnetic board works without reprinting. The algorithm, at 2 frames/s, is as follows.
1. Detect markers and rectify by homography from four corner anchors.
2. Assign each token to the nearest header in x, within half a column pitch.
3. Sort each column by y; the top token is first.
4. Accept a new board state only if it is identical over six consecutive frames (3 s) and frame differencing shows no occluding object in the board region. Otherwise hold the last state.
5. For each machine m, compute NEXT_m as the first token in column m whose ID differs from NOW_m (the token on that machine's hook), and publish its (h, k) on change.

Images are processed in memory, masked to the board region and never stored.

**Lamp node.** Each machine gets one node on its inbound queue rack at 1.8–2.2 m height.
- A pre-certified ESP32-class radio module.
- A 16-pixel addressable RGB ring behind a diffuser, divided into three arcs. Hue shows h and the number of lit arcs shows k. A center pixel shows the NOW hue.
- A "NOW hook" with a 13.56 MHz reader, shaped so a hung clip sits within 10 mm of the antenna.
- A 5 V supply.
- Transport by Wi-Fi/MQTT on the plant LAN, or ESP-NOW/LoRa where there is no Wi-Fi. Payload is ≤8 bytes with a 30 s heartbeat.

**Rules.**
- **R1 Start:** the operator hangs the clip of the job being loaded on the hook. This sets NOW_m, and the lamp advances to the following token.
- **R2 Finish:** removing the clip, which then travels on with the tote, emits "released". An LED strip along the top of the board, one segment per column, blinks that hue. This prompts the planner to move the magnet to its next column or off the board, without walking the floor.
- **R3 Wrong job:** if the hung UID ≠ NEXT_m, the lamp alternates the hung and called hues at 2 Hz and the board strip flashes. The mismatch clears when the operator swaps clips or the planner reorders. The board is the sole authority.
- **R4 Change salience:** if NEXT_m changes during a run, the ring sweeps for 10 s before going steady.
- **R5 Starvation:** an empty column shows a slow white pulse at both the lamp and the board.
- **R6 Fail-visible:** after 90 s without a heartbeat or valid board state, the lamp shows a dim breathing pattern meaning "unknown". The system can be absent but never silently stale.
- **R7 Duplicate guard:** two same-hue tokens in one column trigger a strip warning. A per-machine color-vision-deficiency mode also flags red/green pairs.

**Cognitive design.** Three findings from attention and memory research shape the device.
- **Pop-out search.** Search for a unique color is parallel and roughly independent of the number of distractors (Treisman & Gelade, 1980). Hue is therefore the primary channel, and stripes only disambiguate.
- **If-then pre-cueing.** The lamp sits in peripheral view throughout the current run, so the operator forms an if-then plan ("when this ends, take the orange tote") in advance. Such implementation intentions make later action near-automatic (Gollwitzer, 1999).
- **No working-memory load.** No alphanumeric string is held in memory, and no literacy or shared language is required.

**Optional embodiments.**
- A second "on-deck hook" confirms pre-staging and shows the planner the cost of late changes.
- A color-sensor hook and color-only magnet classification remove NFC and fiducials for minimum cost.
- ERP-driven operation prints signatures on travelers and feeds the lamps from a dispatch file.
- A stepper-driven wheel of actual clip-material swatches replaces the LEDs where emitted-light color matching proves unreliable.

## Physics & Logical Feasibility
- **Optics.** A 1.2 m board across 1920 px gives 1.6 px/mm. A 25 mm marker spans about 40 px, or about 6.7 px per module for a 4×4 marker with border. This is within normal ArUco operating conditions (estimate; larger boards need 4K or two cameras).
- **Latency.** A 3 s debounce plus sub-second LAN transport gives a board-to-lamp delay of about 4 s (estimate), negligible against job durations.
- **Power.** Sixteen pixels capped at 30% drive draw roughly 0.3 A at 5 V. With the MCU, the node needs about 2 W (estimate).
- **NFC.** Passive NTAG-class tags read reliably at ≤10 mm with low-cost readers.

The assumptions are a stable camera mount, reasonably constant board lighting, a line of sight from operator to lamp, and a planner who keeps the board as the single authority. The system relays decisions and makes none, so its logic cannot conflict with any scheduling policy.

## Implementation Readiness & Key Constraints
Every component is a commodity: webcams, single-board computers, ESP32 modules, addressable LEDs, NFC inlays and injection-molded clips.

- **Months 0–4:** open hardware and firmware reference design, plus hue-set validation under 300–1000 lux LED and fluorescent lighting.
- **Months 4–10:** pilots in 5–10 shops of 10–40 machines, measuring changeover lookup time and wrong-job starts.
- **Months 10–18:** kit manufacturing, EMC and radio compliance via pre-certified modules, multilingual pictorial instructions.

Estimated development cost is $1–3 million, far below the ceiling.

The constraints are oil and dirt on clips (use wipeable flags), token loss (sets are cheap and re-pairable), jobs split across totes (sibling clips sharing one signature), and coexistence with machine indicator color conventions in IEC 60204-1 (see Risks).

## Utility & Purpose
The operator's question "what next, and where is it?" is answered before it arises. The answer sits in peripheral view during the run and is confirmed by a color match at the queue. The 1–3 minute walk-ask-guess episode should shrink to a few seconds of visual search (estimate, unverified). Wrong-job changeovers are flagged when the clip is hung, before setup effort is spent. Planners gain live running, released and starved status at their own board, which removes floor walks. Beneficiaries are job shops, stamping, molding, machining, garment, printing and fabrication plants with paper travelers and whiteboard planning, and particularly workforces with mixed languages or limited literacy.

## Potential Applications & Impact
Beyond machine dispatch, the same relay suits maintenance work queues, hospital sterile-processing and laboratory batch queues, commercial kitchens, repair depots and construction prefabrication yards. In each of these a supervisor orders physical tokens and workers need the next object.

In research, the hook events yield start and finish timestamps per token at no extra cost. This gives small plants their first queue-time and utilization data without an MES, and gives scheduling researchers real small-shop traces.

Longer term, the relay is an enabling layer. Once tokens carry reliable event streams, any scheduling engine can suggest orderings to the planner while the tangible board stays the human-authoritative interface. This offers small firms an incremental digitization path that needs no one-step software migration.

## Market/Adoption Feasibility (If Applicable)
All figures here are estimates. Bill of materials is $10–15 per lamp node at volume, $80–120 for the camera hub, and under $1 per token pair. A 20-machine shop equips for well under $1,000, typically without touching ERP or IT policy. Adoption barriers are planner discipline and trust. Both are eased because the planner's workflow is unchanged and the system visibly reports its own failures. Local makers can produce kits from the open design. Enabling factors are ubiquitous ESP32-class modules, mature open-source fiducial libraries, and the prevalence of magnetic planning boards. Scaling limits appear at large plants with shared queue areas, where 24 signatures per column may be insufficient.

## Risk & Counterarguments
- **Color confusion** under poor lighting or color-vision deficiency. Mitigations are stripe count, numerals, CVD mode and the swatch-wheel option.
- **Indicator color meanings.** IEC 60204-1 and IEC 60073 assign safety meanings to machine indicator colors. The lamp must be physically distinct, labelled, mounted on the queue rack and never used for safety signalling. Regulated sites may omit red.
- **Clip discipline.** Operators may not hang clips, which degrades NOW sensing. The lamp then still shows the top token.
- **Board bottleneck.** A neglected board propagates bad decisions faster.
- **Obviousness challenge.** Critics may call the concept pick-to-light plus kanban. The identity-free twin-token relay and loopback hook are the distinguishing combination.
- **Camera privacy.** Addressed by board-only masking and no image storage.

## Open Questions & Future Research Directions
- How many hues remain categorically distinct across real plant lighting and aged pigments?
- Does peripheral pre-cueing measurably shorten changeovers, and by how much per sector?
- What is the best freeze or late-change policy once on-deck staging is sensed?
- Can a camera over the queue rack verify material presence so the lamp never calls an absent tote?
- Can projected or LED hints on the board suggest reorderings from an optional optimizer without eroding planner authority?
- Would purely passive variants work, such as a large central board visible from the machines?
- Controlled field trials should quantify the time savings, which are currently unverified estimates.

## Novelty Threshold Justification
**Medium Novelty.** The concept is a cross-domain synthesis of tangible interfaces, pre-attentive visual cognition and shop dispatch. The closest art is US5304066A (color per function, chosen by sight), Senseboard (tracked scheduling pucks confined to the board), US11429321 (camera-read color codes for job status) and multi-color pick-to-light. Relative to these, four elements are new.
1. A perceptual signature is the entire dispatch payload, and job identity is never digitized.
2. Magnet and clip tokens are physically twinned.
3. A clip hook loops running, released and mismatch states back to the board.
4. Staleness is displayed (fail-visible).

Three searches found no disclosure of this combination. They were not exhaustive, so undiscovered art may exist.

## References & Prior Art Checks
From recall:
- Treisman & Gelade (1980), "A feature-integration theory of attention," Cognitive Psychology 12.
- Gollwitzer (1999), "Implementation intentions," American Psychologist 54.
- Garrido-Jurado et al. (2014), ArUco markers, Pattern Recognition 47.
- Jacob et al. (2002), Senseboard, CHI.
- IEC 60204-1 and IEC 60073.

Found by search:
- [US5304066A](https://patents.google.com/patent/US5304066A/en)
- [US7315252B2](https://patents.google.com/patent/US7315252B2/en)
- [US11429321](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11429321)
- [JP3994687B2](https://patents.google.com/patent/JP3994687B2/en)

**Prior art searched:**
1. "camera reads physical kanban whiteboard magnets fiducial markers computer vision production scheduling board shop floor machine indicator". Used: [Elsmar thread](https://elsmar.com/elsmarqualityforum/threads/visual-management-production-scheduling-board.20836/), [Magnatag guide](https://www.magnatag.com/blog/post/lean-visual-management-boards-manufacturing), [Synctile](https://www.synctile.com/resources/lean-manufacturing-digital-tools), [Excellerant](https://excellerant-mfg.com/feeds/blog/visual-production-scheduling-board). No automated board reading found.
2. "patent indicator light at machine displays color matching color-coded job tag on work-in-process container to identify next job operator". Used: the four patents listed above. No lamp-to-tag matching found.
3. "tangible user interface production planning board tokens camera tracked paired physical tag on job tote next job signal lamp workstation". Used: [TUI spatiality survey](https://arxiv.org/pdf/2507.13167) (Senseboard), [Edge & Blackwell](https://www.researchgate.net/publication/251820377_A_Tangible_User_Interface_for_Peripheral_Task_Management), [ArUcoTUI](https://dl.acm.org/doi/10.1145/3731459.3779317), [MDPI review](https://www.mdpi.com/1424-8220/21/13/4258). No shop-floor relay found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/twin-token-color-relay-from-planner-whiteboard-to-machine-lamps-for-next-job-dispatch)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-twin-token-color-relay-from-planner-whiteboard-to-machine-lamps-for-next-job-dispatch)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-twin-token-color-relay-from-planner-whiteboard-to-machine-lamps-for-next-job-dispatch)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Twin-Token-Color-Relay-from-Planner-Whiteboard-to-Machine-Lamps-for-Next-Job-Dispatch.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Twin-Token-Color-Relay-from-Planner-Whiteboard-to-Machine-Lamps-for-Ne.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Twin-Token-Color-Relay-from-Planner-Whiteboard-to-Machine-Lamps-for-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ixd-E-wkKvGKMWfHUiJJRnswCIWFNyXSdbzccY_np-0)
- [View Implementation Guide on Arweave](https://arweave.net/3oaSEWAvGGyiHcRqpx1iTzmTlEVuv-pr03XefXP6jHc)

**Suggested Citation:**
> Unpatentable.org (2026). *Twin-Token Color Relay from Planner Whiteboard to Machine Lamps for Next-Job Dispatch.* Defensive Publication Series.
> https://unpatentable.org/innovation/twin-token-color-relay-from-planner-whiteboard-to-machine-lamps-for-next-job-dispatch

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Production Scheduling",
  "published": "2026-11-29",
  "arweave_main_tx": "ixd-E-wkKvGKMWfHUiJJRnswCIWFNyXSdbzccY_np-0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "3oaSEWAvGGyiHcRqpx1iTzmTlEVuv-pr03XefXP6jHc",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
