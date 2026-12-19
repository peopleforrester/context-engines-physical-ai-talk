---
created: 2026-12-19
topic: talks
status: fresh
---

<!-- ABOUTME: Prior art, December 2026 results, industry positions and hardware feasibility for a context engine on a robot (the Hexi talk). -->
<!-- ABOUTME: Research behind this repository's talk; every source read 2026-12-19 and labeled. -->

# Physical AI context engine: research sweep

Read date for every source below: 2026-12-19 unless noted. Labels: peer-reviewed (venue stated), preprint (arXiv, no venue stated on the page read), vendor, official docs, community report, press.

## Verdict

The parts of the design each have strong prior art. 3D scene graphs fed to an LLM planner (SayPlan, ConceptGraphs, HOV-SG, EmbodiedRAG), temporal and superseding memory (LT-Mem, GraphGit, ReMEmbR), ontologies for robots (the ROBONTICS line, the 2507.11770 knowledge base work), a graph database queried with Cypher as an LLM tool (Ray et al. 2510.16643, on Neo4j), and "context engineering" for embodied agents (Thea, 2608.11246) all exist. Neo4j's own developer advocates and an independent engineer showed robot memory on Neo4j in August, November and December 2026.

What I did not find in the searches listed under "What is new": one system that (a) decides per question which of four store types answers it (graph, vector, occupancy map, time series), (b) does so before every action as an explicit briefing step, and (c) keeps an offline working copy on the robot's edge board that is pulled from a central graph and pushed back only after a check. Those three together are the defensible claim. Each alone is not new.

Hardware: feasible on the Orin NX 16GB. Relate ships a linux aarch64 wheel (released 2026-12-15). Neo4j publishes arm64 Docker images and lists ARM as supported. A 4B VLM at INT4 decodes at about 26 to 31 tokens per second on Orin NX 16GB per NVIDIA's own TensorRT-Edge-LLM dashboard. Memory is the constraint: 16GB is shared by SLAM, perception, the VLM and any database.

The December 2026 paper most worth knowing for the talk is GraphGit (2612.13192, 8 Dec 2026): a versioned scene graph whose full change history beat a snapshot of the current graph, 64.7% against 33.0% closed-loop success. It is direct evidence for "memory with time" over "current state only".

## Prior art

### 3D scene graphs plus LLM planning

**SayPlan** (Rana et al., CoRL 2023 oral, peer-reviewed; arXiv 2307.06135). Grounds an LLM (GPT-4) planner in a hierarchical 3D scene graph: the LLM searches a collapsed graph for a task-relevant subgraph, a classical path planner handles navigation, and a scene graph simulator feeds back errors for iterative replanning. Environments up to 3 floors, 36 rooms, 140 assets and objects. Results (Table 3 of the PDF): simple tasks 93.3% correct and 100% executable; long-horizon tasks 73.3% correct and 86.6% executable, against 0.0% (LLM+P) and 13.3% (LLM-as-planner) executability on long-horizon. Semantic search success with GPT-4: 86.7% simple, 73.3% complex. Reports reducing the scene representation "by up to 82.1%" for LLM parsing (office graph: 6,731 tokens full). Routing across stores: no. Temporal memory: no. Ontology: no (a hierarchical graph with node attributes).

**ConceptGraphs** (Gu et al., arXiv 2309.16650; preprint per the arXiv page, which states no venue). Builds an open-vocabulary 3D scene graph from 2D foundation model outputs fused across views, with objects as nodes and spatial relations as edges, used for language-specified planning. Human evaluation: node labels accurate "about 70% of the time", edges "90% on average". Routing: no. Temporal: no. Ontology: no.

**Hydra** (Hughes, Chang, Carlone; RSS 2022, peer-reviewed; arXiv 2201.13360). Real-time construction and optimization of layered 3D scene graphs (mesh, objects, places, rooms) with hierarchical loop closure. Claims accuracy "comparable with batch offline methods" while running online; the abstract gives no runtime figure. Routing: no. Temporal: no (it maintains a consistent current graph). Ontology: a fixed layer hierarchy, not an ontology.

**HOV-SG** (Werby, Huang, Büchner, Burgard; arXiv 2403.17846; DOI 10.15607/RSS.2024.XX.077 indicates RSS 2024). Hierarchical open-vocabulary scene graph (floor, room, object) with a cross-floor Voronoi graph. 75% smaller representation than dense open-vocabulary maps. Real-world: 100% floor retrieval, 55.6% room retrieval, 70.7% object retrieval; Spot reached queried objects across two floors with 56.1% success. Routing: no. Temporal: no. Ontology: no.

**EmbodiedRAG** (Booker et al., arXiv 2410.23968, preprint). Retrieves task-relevant subgraphs from a 3D scene graph for an LLM planner, adapting as the environment changes. Token counts cut "by an order of magnitude" and planning time per step by "up to 70%" on AI2-THOR; deployed on a quadruped with an arm "at the edge". Routing: graph only. Temporal: subgraph updates, no superseding history. Ontology: no.

**Structured Interfaces for Automated Reasoning with 3D Scene Graphs** (Ray, Arkin, Biggie, Fan, Carlone, Roy; arXiv 2510.16643, preprint). Closest prior art to "graph database as the robot's memory interface". Stores a Hydra scene graph in **Neo4j** and gives the LLM Cypher as a tool. A kilometer-scale graph (314 objects, 15,944 places, 124 regions) serializes to "roughly seventeen million tokens". With the local Qwen3-32B, Cypher retrieval matched a GPT-4.1 full-context baseline on the small graph Q&A (74% vs 75%) and beat it on the large graph Q&A (67% vs 33%) and the PDDL task (55% vs 41%). Code: github.com/GoldenZephyr/heracles. Routing: one store. Temporal: no. Ontology: no.

**Generating Actionable Robot Knowledge Bases by Combining 3D Scene Graphs with Robot Ontologies** (Nguyen, Pomarlan, Jongebloed, Leusmann, Vu, Beetz; IROS 2025 per arXiv comment; arXiv 2507.11770). Converts MJCF, URDF and SDF scenes to USD, annotates them, links them to robot ontologies, and builds a knowledge graph that answers competency questions. The abstract names no specific ontology and reports no quantitative results. Prior art for "ontology plus scene graph".

**Thea, "Towards the Harness of Embodied Agents"** (Wang et al., arXiv 2608.11246, 3 Aug 2026, preprint). Carries the coding-agent harness idea to robots: an agentic loop calls robot capabilities as tools, with "Scene Graph as Context" and "Evaluation as Exit Codes". The HTML text says: "Context engineering in Thea therefore assigns each model-visible input both a representational role and a lifetime", splitting inputs into resident, refreshed and accumulated context. Evaluator accuracy 93.3%. The "0.33 open loop versus 0.91 under the harness" figure for a five-step task is derived from a reliability formula, not measured. Closest prior art to the "context engine" framing. Routing across stores: not described. Edge sync: not described.

**Do Embodied VLMs Actually Use Their Scene-Graph Memory?** (Garg, Pandey, Khandelwal, Rawal, Sheth; arXiv 2611.02056, 1 Nov 2026, preprint). A graph-swap test shows a fine-tuned VLM uses scene-graph memory delivered as text (+30 points on route questions) but largely ignores the same memory delivered through a graph encoder; per-node tokens recover 8.3 points. Supports briefing the planner in text rather than through a graph encoder.

### Robot long-term and spatio-temporal memory

**ReMEmbR** (Anwar et al., NVIDIA and USC; arXiv 2409.13682; ICRA 2025 per secondary reports, not confirmed on the arXiv page). Captions video segments with a VLM (VILA), stores them with timestamps and robot coordinates in a vector database (MilvusDB, per NVIDIA's blog), and runs an LLM agent with up to 3 retrieval steps to answer spatial, temporal and descriptive questions. NaVQA benchmark, Table I, with GPT-4o: descriptive accuracy 0.62 / 0.58 / 0.65 (short / medium / long videos); positional error 5.1 m / 27.5 m / 46.25 m. Temporal error column reads 0.3 / 1.8 / 3.6 (header says seconds, scoring threshold is 2 minutes; units ambiguous in the extracted text, so check the PDF before quoting). Llama3.1-8B: descriptive 0.31 / 0.33 / 0.21. About 25 s per question on a 21.5-minute video. Real robot: memory building on Jetson Orin 32GB, GPT-4o as the LLM. Answers "where and when did you see X" directly. Routing: vector only. Superseding: no; a USC write-up notes answers reflect the first place an object was seen, not the nearest (secondary, not opened).

**Embodied-RAG** (Xie et al., CMU; arXiv 2409.18313 v5, preprint). Hierarchical "semantic forest" of language descriptions for navigation and explanation queries; handles "over 250 explanation and navigation queries" in kilometer-scale environments. No temporal superseding.

**KARMA** (Wang et al.; arXiv 2409.14908, preprint). Long-term memory as a 3D scene graph plus short-term memory of object position and state changes with a replacement policy. Success up 1.3x (Composite) and 2.3x (Complex) on AI2-THOR, efficiency up 3.4x and 62.7x. Closest to "superseded observations", in simulation.

**LT-Mem** (Lee, Ju, Kim; IROS 2026; arXiv 2608.19059). Multi-session SLAM plus a Tri-Memory (Live, Delta, Meta) that keeps current state and event history, with a volatility-aware policy choosing overwrite, hold or multi-hypothesis. Introduces LT-VQA. Reports token use "up to an order of magnitude" lower than baselines. Closest prior art to "memory with time, superseded observations, confidence".

**EmbodiedLGR** (Riva et al., Politecnico di Milano; arXiv 2604.18271 v2, 4 Sep 2026, preprint). Semantic graph (NetworkX) plus vector database (Milvus), with the agent using separate tools for semantic, positional and time-based retrieval; deployed on a Jetson AGX Orin 64GB with the VLM running locally. The text says that as queries grow detailed "almost 20%" rely on the graph entity representation. Closest prior art to per-question routing, across two stores.

**Nav-RUA** (Lei Zhang; arXiv 2612.20497, 13 Dec 2026, technical report). See December 2026.

**Workspace Models** (Dashora et al., MIT CSAIL and CMU; arXiv 2609.20820; CoRL 2026 per MIT News, 1 Dec 2026). Large VLMs supervise offline what a small model should remember; about 92% success on cube pick-and-store, about 25 points over a keyframe-lookup agent (MIT News figures).

**Physical Intelligence MEM** (arXiv 2603.03596; blog 3 Mar 2026, vendor). Short-term memory as video through an efficient encoder, long-term memory as natural-language notes; "tasks up to fifteen minutes in length".

## December 2026

Searched explicitly: arXiv 2612 plus scene graph, embodied memory, VLA memory, knowledge graph or ontology, context engineering, edge or Jetson, spatio-temporal; "December 2026" plus robot memory or physical AI; NVIDIA, DeepMind, Physical Intelligence for December posts. Found:

| Date | Item | Label | Relevance and figures |
|---|---|---|---|
| 1 Dec 2026 | MIT News, "A new form of memory helps robots learn complex skills" (Workspace Models, arXiv 2609.20820) | press (university) | Learned "what to remember"; about 92% success, about 25 points over keyframe lookup |
| 1 Dec 2026 (v2; v1 27 Nov) | VimRobo, arXiv 2611.37268 | preprint | Online, in-context reconstruction of scene relations with spatial and temporal anchors; RoboMemBench; no figures on abstract page |
| 3 Dec 2026 | S²Mem, arXiv 2612.06133 | preprint | VLA memory: 96.3% on RoboTwin-MeM (+21.1 pp over EventVLA), 85.3% RMBench, 80.9% real-world (+41.4 pp) |
| 7 Dec 2026 | Neo4j video, "What if Physical AI Agents Could Remember & Act?" (Zaid Zaim, Øredev) | vendor | PuppyPi robot dog with neo4j-agent-memory; graph of people, objects, places; chapter list mentions an ontology and three memory layers |
| 8 Dec 2026 | GraphGit, arXiv 2612.13192 | preprint | Versioned scene graph, typed commits tied to the agent that caused each change. RoboMME 7-task mean 66.5% vs π0.5 23%; full history 64.7% vs snapshot 33.0%; Piper X BinFill 17/20 vs 8/20 |
| 8 Dec 2026 (v2 10 Dec) | Dussard, Sarthou, neurosymbolic affordance reasoning, arXiv 2612.13060 | peer-reviewed workshop (ROBONTICS 2026, Best Paper Award per arXiv comment) | LLM-built knowledge graph of robot embodiment, OWL rules infer single and multi-agent affordances, LLM explains justification traces |
| 9 Dec 2026 | RoboMemo, arXiv 2612.14388 | preprint | VLA memory written only on task-relevant change; RoboMME 16 tasks 60.13% vs 56.83%; real robot 42.5% vs 35.0% |
| 13 Dec 2026 | Nav-RUA, arXiv 2612.20497 | preprint (technical report) | One VLM routes intents to four navigation skills over an MCP server and a persistent SQLite "scene atlas" with an occupancy layer and an RGB-D keyframe layer. R2R-CE 63.0% SR; MP3D ObjectNav 58.0% SR; retained atlas queried in all 89 episodes with a prior map. Closest December work to the design: one database, not per-question routing across stores |
| 17 Dec 2026 | NVIDIA TensorRT-Edge-LLM benchmark page last updated | official docs | Orin NX figures in Hardware feasibility |
| 15 Dec 2026 | relate-db 1.7.0 on PyPI | official (package index) | aarch64 wheel |

Not found for December 2026: an NVIDIA, Google DeepMind, Physical Intelligence, Figure or Skild post on robot memory or context. Also seen in a search snippet and not opened: "From Prompt Engineering to Context Engineering" (arXiv 2612.12444), a general guide.

## Industry

**NVIDIA** (vendor). ReMEmbR blog (23 Sep 2024, Anwar, Welsh, Chang): memory for deployments "on the order of hours to days", MilvusDB vector store with timestamps and coordinates, LLM backend "NVIDIA NIM microservices, local on-device LLMs, or other LLM APIs", demo on Nova Carter with Isaac ROS. Jetson Thor blog (15 Jul 2026): Jetson T3000 at 865 FP4 TFLOPS, 32GB LPDDR5X, 273 GB/s; T2000 at 400 FP4 TFLOPS, 16GB; modules scheduled for Q1 2027; "Jetson agent skills" that cut memory use, including a customer moving from a 16GB to an 8GB Orin NX. The post says nothing about context or robot memory as a data structure. GR00T N1.6 and Cosmos Reason 2 appear in NVIDIA newsroom search snippets that I did not open.

**Google DeepMind** (vendor, official docs). Gemini Robotics 1.5 blog (25 Sep 2025): ER 1.5 "can natively call tools like Google Search ... or use any third-party user-defined functions" and plans multi-step missions; no mention of memory. AI Studio robotics docs: Gemini Robotics ER 2 Preview and ER 2 Streaming Preview (latest update July 2026), 131,072 input and 65,536 output tokens, "video progress" for progress classification, context caching on ER 2 Preview; ER 1.6 deprecated 31 Aug 2026. No memory system described; memory is the context window.

**Physical Intelligence** (vendor). MEM (3 Mar 2026): video short-term memory plus language long-term memory, "tasks up to fifteen minutes in length"; the blog says keeping a full history in context "over minutes or hours is infeasible".

**Figure** (vendor). "Scaling Helix" (7 Jun 2025): "Helix's policy now maintains a short-term visual memory of its environment"; about 0.5 s cut per package and barcode orientation success near 95%. Memory inside the policy, not an external store.

**Skild AI** (press quoting vendor). The Robot Report, 31 Aug 2026 (read via browser): S1 "uses in-context learning"; CEO Deepak Pathak: "You just add a video of a human doing something in the prompt, also called the context of the model". No external memory described.

**Neo4j and graph vendors** (vendor). Neo4j @ WAD2026 talk by Jordi Spranger (27 Aug 2026): a robot builds "a versioned scene graph" so an agent can answer "what changed since last time?". WeAreDevelopers India (25 Nov 2026, Zaim and Shukla, Neo4j): "Most robots behave like goldfish", GPT vision models plus Neo4j context graphs for episodic and semantic memory. Øredev video (7 Dec 2026, Zaim): PuppyPi with neo4j-agent-memory, a Neo4j Labs project (labs status: not officially supported). SiliconANGLE (13 Oct 2026; Neo4j sponsored the series, no editorial control): Spranger's company Spranic builds a "spatial memory layer"; "Robots deserve the right context at the right time across domains." None describes per-question routing across store types or edge sync.

## Hardware feasibility

**Platform** (official docs). Hiwonder's ROSpider manual: "operating on Ubuntu 22.04 and equipped with the ROS2 Humble robotic system"; controller can be "NVIDIA Jetson Nano, Jetson Orin Nano, Jetson Orin NX, or Raspberry Pi 5"; Aurora930 Pro depth camera in the Advanced and Ultimate kits. A RobotShop listing says "Equipped with TOF LiDAR". I did not confirm a single SKU that pairs Orin NX 16GB with the Aurora930 Pro; hiwonder.com returned 429 and an empty page.

**Neo4j on ARM64.** Official docs (operations manual, current 2026.11): supported on "x86_64 and ARM architectures on physical, virtual, or containerized platforms"; Ubuntu Server 22.04 listed; JDK 21 or 25 for 2025.10+, Java 17 or 21 for 5.26 LTS; minimum memory 8GB for on-premises servers, 2GB for development. Docker Hub: the official `neo4j` image tags (including `5.26.35-community-ubi10`, `5-ubi10`) list arm64 v8. Embedded Java runs on the JVM, so it inherits the same ARM support; I found no Jetson-specific test report, so it is supported by the docs, not measured on an Orin. Practical reading: Neo4j belongs on the central server; on the robot it competes with the VLM for the 16GB.

**Relate** (official). github.com/relatedb/relate: Apache-2.0, Rust, embedded Cypher, `pip install relate-db`, in-process via PyO3, storage in memory or a single `.rl` file. PyPI JSON: version 1.7.0 uploaded 2026-12-15 with `relate_db-1.7.0-cp39-abi3-manylinux2014_aarch64.manylinux_2_17_aarch64.whl`. Ubuntu 22.04 ships glibc 2.35 and Python 3.10, which that wheel tag covers (inference from the tag; not installed on a Jetson). The README's Java example references 1.7.1, one ahead of PyPI. Relate is a good fit for the on-robot working copy.

**Small LLM/VLM on Orin NX 16GB** (official docs). NVIDIA TensorRT-Edge-LLM benchmark dashboard (v0.8.0 rows, batch 1, MTBench for LLMs and COCO for VLMs; the page notes v0.8.0 had a uniform performance regression fixed in v0.9.0, so these are conservative):

| Model | Kind | Precision | Decode tok/s |
|---|---|---|---|
| Qwen3-VL-4B-Instruct | VLM | INT4 AWQ / FP16 | 30.8 |
| Qwen3-VL-4B-Instruct, EAGLE | VLM | INT4 AWQ | 56.2 |
| Qwen3.5-4B | VLM | INT4 AWQ / FP16 | 25.9 |
| Qwen3-VL-8B-Instruct | VLM | INT4 AWQ / FP16 | 18.8 |
| Qwen2.5-VL-7B-Instruct, EAGLE | VLM | INT4 AWQ | 34.7 |
| Qwen3-4B-Instruct-2507 | LLM | INT4 AWQ | 30.4 |
| Qwen3-8B | LLM | INT4 AWQ | 18.6 |
| Qwen3-1.7B | LLM | INT4 AWQ | 58.8 |

Community report (David Noel Ng, blog, 9 Jun 2026, updated 25 Nov 2026; Seeed J4012 Orin NX 16GB, MAXN SUPER 40 W, llama.cpp): Gemma 4 26B A4B Q3_K_M 13.82 tok/s decode and 374.95 prefill at about 2.3K prompt; Qwen 3.6 35B A3B IQ2_M 20.80 tok/s. A 4B VLM at INT4 is the usable choice for a per-action briefing loop. ReMEmbR's own result that Llama3.1-8B scored far below GPT-4o on spatial and temporal arithmetic is a caution for running the planner fully on-device.

**ROS 2 to graph database.** heracles (github.com/GoldenZephyr/heracles): loads a Hydra scene graph into Neo4j via spark_dsg, with a `heracles_ros` package and a `ros2 launch` entry. It was the only maintained ROS 2 to Neo4j path in my results. Older Neo4j world models (Riedel; Brunner) are project pages, not packages. A PostGIS to ROS 2 bridge was presented at ROSCon 2023. I searched the web for a ROS 2 Neo4j bridge; I did not query index.ros.org directly.

## What is new

Searches run for each claim (web search, arXiv results opened where listed): "robot memory LLM agent routes queries between scene graph, vector database, and occupancy map"; "arxiv 2612 edge robot on-device LLM planner Jetson memory graph offline"; "context engineering robot embodied agent arXiv 2026"; "ROS 2 Neo4j bridge"; Neo4j robotics 2026; plus the December sweeps above.

1. **Per-question routing across four store types.** Closest: EmbodiedLGR routes between a graph and a vector store with separate semantic, positional and time tools; Nav-RUA keeps occupancy and keyframes in one SQLite database; Ray et al. route to Neo4j only; ReMEmbR to a vector store only. Not found: a router that sends geometry questions to the occupancy map, relation questions to the graph, appearance to vectors and sensor history to SQL or time series, with the choice made explicitly per question.
2. **Briefing before every action as the unit of design.** Thea assigns roles and lifetimes to context; SayPlan and EmbodiedRAG retrieve subgraphs per plan. Michael's design differs in making "what does this task need and which store holds it" an explicit step before each action. Thea is the item to cite and contrast; the claim is a difference in emphasis.
3. **Edge working copy with pull, check, push and offline operation.** Not found in any paper or vendor post read. ReMEmbR builds memory on the Jetson but uses GPT-4o; EmbodiedLGR runs everything on a 64GB AGX Orin; CURATOR (2606.25115, snippet only) and Execution-State Capsules (2606.20537, snippet only) touch on-device memory or state but not sync with a central graph. This is the strongest novelty claim, and the one the Neo4j-plus-Relate pairing makes concrete.
4. **Ontology of places, objects, affordances and requests linked to the scene graph and to time.** Ontologies (2507.11770, 2612.13060), temporal memory (LT-Mem, GraphGit) and scene graphs exist separately. Modeling requests as first-class nodes beside affordances did not appear in what I read.
5. **The with-and-without demo across rooms.** Comparable ablations exist (GraphGit history vs snapshot; 2611.02056 graph swap). A live fetch-and-carry A/B on a hobby hexapod is a demonstration; it makes no research claim.

Unverified or partial: LT-Mem's exact accuracy figures (only the order-of-magnitude token claim was read); ConceptGraphs' venue; ReMEmbR's ICRA 2025 venue and its temporal-error units; GR00T N1.6 and Cosmos Reason 2 details; the Orin NX plus Aurora930 Pro SKU.

## Sources

All read 2026-12-19.

- SayPlan, peer-reviewed (CoRL 2023): https://arxiv.org/abs/2307.06135 and PDF https://arxiv.org/pdf/2307.06135
- ConceptGraphs, preprint: https://arxiv.org/abs/2309.16650
- Hydra, peer-reviewed (RSS 2022): https://arxiv.org/abs/2201.13360
- HOV-SG, peer-reviewed (RSS 2024 by DOI): https://arxiv.org/abs/2403.17846
- EmbodiedRAG, preprint: https://arxiv.org/abs/2410.23968
- Structured Interfaces for Automated Reasoning with 3D Scene Graphs, preprint: https://arxiv.org/abs/2510.16643
- heracles, community code: https://github.com/GoldenZephyr/heracles
- Actionable Robot Knowledge Bases, peer-reviewed (IROS 2025 per arXiv): https://arxiv.org/abs/2507.11770
- Thea, preprint: https://arxiv.org/abs/2608.11246 and https://arxiv.org/html/2608.11246
- Do Embodied VLMs Actually Use Their Scene-Graph Memory?, preprint: https://arxiv.org/abs/2611.02056
- ReMEmbR, preprint: https://arxiv.org/abs/2409.13682 and PDF https://arxiv.org/pdf/2409.13682
- ReMEmbR NVIDIA blog, vendor: https://developer.nvidia.com/blog/using-generative-ai-to-enable-robots-to-reason-and-act-with-remembr
- Embodied-RAG, preprint: https://arxiv.org/abs/2409.18313
- KARMA, preprint: https://arxiv.org/abs/2409.14908
- LT-Mem, peer-reviewed (IROS 2026): https://arxiv.org/abs/2608.19059
- EmbodiedLGR, preprint: https://arxiv.org/abs/2604.18271
- Nav-RUA, preprint: https://arxiv.org/abs/2612.20497
- GraphGit, preprint: https://arxiv.org/abs/2612.13192
- RoboMemo, preprint: https://arxiv.org/abs/2612.14388
- S²Mem, preprint: https://arxiv.org/abs/2612.06133
- Neurosymbolic affordance reasoning, peer-reviewed workshop (ROBONTICS 2026): https://arxiv.org/abs/2612.13060
- VimRobo, preprint: https://arxiv.org/abs/2611.37268
- Workspace Models, MIT News (press, university): https://news.mit.edu/2026/new-form-memory-helps-robots-learn-complex-skills-1201
- MEM, preprint: https://arxiv.org/abs/2603.03596 ; Physical Intelligence blog, vendor (read via browser): https://www.pi.website/research/memory
- Gemini Robotics 1.5, vendor: https://deepmind.google/blog/gemini-robotics-15-brings-ai-agents-into-the-physical-world/
- Gemini Robotics ER docs, official docs: https://aistudio.google.com/docs/robotics-overview
- NVIDIA Jetson Thor T3000/T2000, vendor: https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai/
- Figure, Scaling Helix, vendor: https://www.figure.ai/news/scaling-helix-logistics
- Skild S1, press (read via browser): https://www.therobotreport.com/skild-ai-unveils-s1-flagship-robot-foundation-model/
- Neo4j @ WAD2026, vendor: https://neo4j.com/videos/scene-memory-for-robots-mapping-what-they-see-reasoning-about-what-changed-neo4j-wad2026/
- Neo4j PuppyPi video, vendor: https://neo4j.com/videos/what-if-physical-ai-agents-could-remember-act/
- WeAreDevelopers session, community: https://www.wearedevelopers.com/videos/100697-building-world-aware-physical-ai-with-agent-memory-and-context-graphs
- SiliconANGLE on Spranic, press (Neo4j-sponsored series): https://siliconangle.com/2026/10/13/spranic-builds-spatial-memory-for-physical-ai-neo4jdatatoknowledge/
- Neo4j system requirements, official docs: https://neo4j.com/docs/operations-manual/current/installation/requirements/
- Neo4j Docker tags, official: https://hub.docker.com/v2/repositories/library/neo4j/tags?page_size=10
- Relate, official repo: https://github.com/relatedb/relate ; PyPI: https://pypi.org/pypi/relate-db/json
- TensorRT-Edge-LLM benchmarks, official docs: https://nvidia.github.io/TensorRT-Edge-LLM/0.9.0/user_guide/performance/performance-benchmarks.html and https://nvidia.github.io/TensorRT-Edge-LLM/latest/user_guide/performance/performance-benchmarks.html
- Orin NX llama.cpp benchmarks, community report: https://dnhkng.github.io/posts/jetson-orin-nx-vram-tuning/
- ROSpider manual, official docs: https://wiki.hiwonder.com/projects/ROSpider/en/jetson-nano-version/docs/1_ROSpider_User_Manual.html
- ROSpider RobotShop listing, vendor (retailer): https://www.robotshop.com/products/hiwonder-rospider-ros2-hexapod-robot-with-jetson-raspberry-pi-multimodal-large-ai-models-chatgpt-3d-vision-slam-mapping-navigation-starter-kit-without-controller
