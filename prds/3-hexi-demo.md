# PRD 3: The Hexi demo, built and dry-run by 2027-03-09

> **Status:** draft
> **Owner:** Michael
> **Created:** 2026-12-19
> **Issue:** #3
> **Approved-by:** pending
> **Plan checksum:** pending

## Context

The talk is proposed for AI Council 2027 in San Francisco, 2027-03-23 to 24. The organizer sends
notifications in early January 2027. The talk was submitted on 2026-12-19 as "Context Engines for Physical AI: What Changes When the
Agent Has Legs". It promises a live errand: a volunteer moves a cup through a
miniature mythical city with a maze, and Hexi, a Hiwonder ROSpider, fetches it with and without a context
engine. It also promises a full repository and a checklist. The robot was ordered on 2026-12-19, in the Ultimate Kit
with Jetson Orin NX Super 16GB. Nothing is built.

From 2026-12-19 to the dry run is 80 days, and part of that is the robot in transit. The plan therefore
starts with everything that can be built without the robot.

Prior work and hardware feasibility are in `docs/research/physical-ai-context-sweep.md`. Vendor facts below
were read on 2026-12-18 and 2026-12-19 and are labeled in the hardware table.

## Problem

A robot with a capable planner still fails errands when it has no record of where a place is, where it last
saw an object, or which door is shut. The talk claims that a context engine fixes this within the limits of
a 16 GB board. Today that claim has no evidence of ours behind it: no engine, no errand, no measurement.

The demo also has to survive a stage. The robot is new to us, its vendor software has open crash reports,
and its battery lasts about an hour on the vendor's own figure.

## Goals

- Hexi fetches the cup on the stage course, live, with the engine on and the network off.
- The same errand runs without the engine, on the same robot, model, map and course, so the engine is the
  only difference.
- Each layer is also measured by itself: graph, ontology, routed stores and working copy. The proposal says
  each one makes a difference, so each one is tested.
- Every comparison number comes from runs on the robot's own board, and losses are published beside wins.
- A full dry run, setup to teardown, is done by 2027-03-09.
- The repository holds the code, ontology, schema, routing rules and checklist before 2027-03-23.

## Non-Goals

- Training or fine-tuning a model, or writing a new gait, SLAM or grasping method.
- A research claim. Ten runs on one robot is a demonstration.
- More than one robot. The central graph allows a second one later.
- Voice as the only way to give the errand. A typed request always works.
- Simulation as evidence. Buyers report the vendor's robot model is too heavy to simulate as shipped.

## Proposed Approach

```mermaid
flowchart LR
    V[Volunteer moves the cup] --> P[Perception: camera, LiDAR]
    P --> C{Check}
    C -->|passes| W[(Working copy on Hexi: graph and vectors)]
    P --> M[(Occupancy map)]
    P --> T[(Sensor time series)]
    R[Errand] --> E[Router and briefing]
    W --> E
    M --> E
    T --> E
    E --> L[Local planner model]
    L --> A[Walk, look, grasp]
    A --> P
    W <-->|pull before, push after| G[(Central Neo4j graph)]
```

### The errand

1. Hexi walks the course once and records what it sees, with time and confidence.
2. The volunteer moves the cup to any of the marked places and may shut a door. Hexi does not watch.
3. Hexi is asked for the cup. It goes to the last sighting, finds it stale, records that, and picks the next
   place to look from the graph and the ontology, around the shut door.
4. It picks up the cup and brings it back.

Step 2 matters because the engine cannot know where the cup went. What it can do is search in a sensible
order, remember what it has ruled out, and route around what it has learned. The run without the engine gets
the same robot, planner, skills and occupancy map, and only the current camera view and the current
conversation as memory. Withholding the map would make the comparison unfair.

### Layers

The proposal promises a before and after for each addition, so the engine switches on one layer at a time:

| Configuration | What it adds | Expected to show up as |
|---|---|---|
| Off | Nothing: camera view, conversation and map | Repeated searching, walking up to shut doors |
| Graph | Sightings with time and confidence, places and connections | Goes to the last sighting first, routes around a shut door |
| Ontology | What kinds of things belong where, what can be gripped or opened | Better order of places after a stale sighting |
| Routed stores | Vectors and time series beside the graph and map | Finds the right cup among look-alikes, plans around battery and reach |
| Working copy | Local copy instead of asking the central graph | Same result with the network off, shorter briefing time |

Every briefing also carries Hexi's own state: battery, position, gripper contents and arm
reach.

### Stores

| Question | Store | Proposed choice |
|---|---|---|
| Where is it, what connects, what was seen when | Graph | Relate on the robot, Neo4j centrally |
| What does it look like | Vectors | Relate's vector index |
| Can I fit, how far is it | Occupancy map | The ROS 2 map the navigation stack already uses |
| What did the sensors and battery read | Time series | SQLite file on the robot |

### Pull, check, push

Two documented behaviors of Relate shape the schema:

- `relate pull` writes only into an empty database, so each session starts with a new file.
- `relate push` never deletes, skips any label without a unique key, and merges repeated relationships of
  one type between the same two nodes. A sighting is therefore its own node with its own key, and a change
  is a new sighting, never an edit or a delete.

### Hardware facts

| Fact | Source | Consequence |
|---|---|---|
| Ordered: Ultimate Kit with Jetson Orin NX Super 16GB | Order confirmation, 2026-12-19 | Includes the arm, LiDAR, depth camera and six-microphone array |
| Free shipping over $499; most orders arrive within 6 working days after dispatch; terms FOB Shenzhen | Vendor shipping page, 2026-12-18 | The order says tax is not included, so expect a charge at delivery. Time to dispatch is not stated |
| Battery about 60 minutes; 2 to 3 hours to recharge; legs run on battery only | Vendor page, wiki and forum, 2026-12-18 | No spare pack is on the order; buy at least two and a second charger |
| Online mode sends audio to OpenAI and camera frames to OpenRouter; the vision examples read have no offline path | Vendor repository, 2026-12-18 | We run our own local vision model, and vendor cloud features stay off |
| Default hotspot password and desktop login are published | Vendor wiki, 2026-12-18 | Changed on the first day |
| Gait and arm motion ship as compiled files; two crash fixes are open and unanswered | Vendor repository, 2026-12-18 | We drive them and cannot repair them. Apply the two fixes locally |
| The kit's own grasping object is a 30 mm block | Vendor manual, 2026-12-19 | Use a tiny cup, about 30 mm across, confirmed against the gripper in M3 |
| A walking body blurs LiDAR readings | Vendor article, 2026-12-18 | Stop and settle before mapping or grasping |
| Relate 1.7.0 has a Linux aarch64 wheel | PyPI, 2026-12-19 | Not tested on a Jetson |
| Neo4j publishes arm64 images | Docker Hub, 2026-12-19 | Not tested on a Jetson, and not needed there |
| Qwen3-VL-4B at INT4 decodes 30.8 tokens per second on Orin NX 16GB | NVIDIA benchmark page, 2026-12-19 | Briefings and plans have to be short |

### Key decisions

- The planner runs on the robot. The proposal says Hexi keeps working when the network drops, so the stage
  run cannot need a cloud model.
- The central graph runs on a separate machine. The board's 16 GB is shared by navigation, perception, the
  model and the stores.
- The course is authored as data. One file defines places, doors and marked cup positions, and the graph,
  the printed course and the scoring all read it.
- Every configuration runs from one program that switches layers on or off.
- The central graph runs in Neo4j on a laptop, Megumi, on our own private network.
- The cup is a tiny one, chosen to fit the gripper.

## Milestones

Dates are targets. M1 and M2 run side by side; everything from M3 on needs the robot.

- **M1: Robot and spares, by 2026-12-23.** Step 0: read the hardware table above. The robot is ordered.
  Still owed: at least two spare batteries and a second charger, and the vendor's answers on JetPack version,
  swapping the battery by hand, gripper opening and lifting limit, and ship date. Exit: spares ordered,
  answers recorded in `decisions.md`.
- **M2: Engine core, by 2027-01-16.** Step 0: read the research sweep and the pull, check, push section.
  Build the ontology, schema, routing rules, briefing, check and course file. Exit: on an arm64 Linux
  machine, a pull from a real Neo4j, offline sightings, an interrupted push and a second push leave the
  central graph correct; a briefing for a shut door names the other route.
- **M3: Robot running, by 2027-01-23.** Step 0: read the vendor manual and the M1 answers. M1 gates this
  milestone. Passwords changed, cloud features off, crash fixes applied, robot walks and maps a room. Exit:
  measured and recorded: gripper opening, widest stance, LiDAR height, real battery life, JetPack version.
- **M4: Course built, by 2027-02-06.** Step 0: read the M3 measurements; they set corridor width, wall
  height and cup size. M3 gates this milestone. Built in the workshop from Q4. Exit: Hexi maps the course and walks every route in it; the
  course packs into travel cases.
- **M5: Fetch without the engine, by 2027-02-13.** Step 0: read the M4 map and the M3 gripper measurement.
  M4 gates this milestone. Exit: Hexi finds, grasps and returns the cup on its own, 8 of 10 from a known
  position. If grasping is not reliable by then, Q3's answer applies.
- **M6: Fetch with the engine, by 2027-02-27.** Step 0: read the M2 engine and the M5 results. M2 and M5
  gate this milestone. Exit: the full errand completes with the network off, and push afterwards updates the
  central graph.
- **M7: Measurement, by 2027-03-06.** Step 0: read the Layers and End-to-End Verification sections. M6 gates
  this milestone. Exit: ten runs with everything on, ten with everything off and five for each of the three
  steps between, 35 in all, in shuffled order on cup placements drawn before the first run; results written
  up, losses included. At about an hour per charge this needs the spare batteries.
- **M8: Dry run, by 2027-03-09.** Step 0: read the M7 write-up and the organizer's stage details. Exit: the
  whole stage segment in front of at least one person who has not seen it, who moves the cup.
- **M9: Repository complete, by 2027-03-19.** Step 0: read the README's table of materials. Exit: every row
  reads Published, and the checklist has been followed once from a clean checkout.

### Measurements

Recorded on the robot's board for every run: success, time to fetch, places searched, distance walked,
briefing time, briefing size in tokens, planner time, peak memory, power draw and battery used. Proposed
limit: the engine's own part of a briefing, without the model, stays under one second for 95% of actions.
Dollar cost is reported as zero for local runs and measured separately if a cloud planner is ever compared.

### Schedule risks

- **Transit.** If the robot arrives after 2027-01-23, M3 to M6 each move by the same number of days. Two
  weeks late leaves no room before the dry run. China's Spring Festival break, 2027-02-05 to 02-13 per
  China Briefing, stops replacements from the vendor, so order spares now.
- **Grasping.** It depends most on the vendor's closed code. M5 comes before M6 to expose it early.
- **Memory.** No published figure exists for navigation, vision, planner and stores together on this board.
  M3 measures it before the planner model is fixed.

## End-to-End Verification

- \[Check]: On the built course with the robot's network off, a person who has not seen the demo moves the
  cup to a marked place and shuts a door. Hexi returns the cup. The network comes back, the working copy is
  pushed, and a person reads in the central Neo4j graph the old sighting, the failed look and the new
  sighting with their times. The run is then repeated with the engine off, and both runs' figures are read
  from the logs written on the robot's board.

## Open Questions

- **Q1:** Order the robot now, or wait for the early January notification?
  - \[Answer]: Ordered 2026-12-19.
- **Q2:** Where does the central graph run on stage?
  - \[Answer]: Neo4j on a laptop, Megumi, on our own small private network.
- **Q3:** If grasping is not reliable on 2027-02-13, may the errand end with Hexi standing at the cup and
  pointing at it? The cup will be a tiny one, which makes a reliable grasp more likely. Recommended: yes,
  stated openly on stage.
  - \[Answer]: _pending_
- **Q4:** Where will the course be built and tested, and how much floor is available there?
  - \[Answer]: Michael's garage, about 1,200 square feet. The stage is the tighter limit; the organizer's
    stage size and session length are not known yet, so the course is built in sections.

## Decision Log

Append-only.

### 2026-12-19: Initial PRD created

- **Context:** The proposal promises a live demo on a robot not yet bought.
- **Options considered:** Build the engine after the robot arrives, or before.
- **Chose:** Before, against a real Neo4j on arm64 Linux.
- **Reason:** Transit time is outside our control and the engine core does not need legs.

### 2026-12-20: Robot, cup, central graph and workshop settled; layers measured one at a time

- **Context:** Michael's answers, and a reading of the submitted text against this plan.
- **Options considered:** Measure the engine only on and off, or each layer as well.
- **Chose:** Each layer as well, at fewer runs.
- **Reason:** The submitted text promises a before and after for each addition.

## Links

- Issue: https://github.com/peopleforrester/context-engines-physical-ai-talk/issues/3
- Research: `docs/research/physical-ai-context-sweep.md`
- Product page: https://www.hiwonder.com/products/rospider?variant=42503140966487
- Shipping terms: https://www.hiwonder.com/pages/shipping
- Vendor code: https://github.com/Hiwonder/ROSpider
- Vendor manual: https://wiki.hiwonder.com/projects/ROSpider/en/jetson-orin-nano-version/
- Spring Festival dates: https://www.china-briefing.com/news/china-public-holiday-schedule-2027-official-calendar-working-days/
- Relate: https://github.com/relatedb/relate
