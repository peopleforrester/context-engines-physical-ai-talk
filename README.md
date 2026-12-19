<!-- ABOUTME: Front page for the talk repository: what the talk shows, what the robot is, what will be published here. -->
<!-- ABOUTME: Written for conference reviewers first; the status line says what exists today. -->

# context-engines-physical-ai-talk

**Context Engines for Physical AI: What Changes When the Agent Has Legs** (working title)

Proposed by Michael Forrester for AI Council 2027, Physical AI, San Francisco, March 23 to 24, 2027.

**Status, December 19, 2026:** the research is done and published here. The robot has not been bought yet,
and the engine and the demo are not built. The code and measurements will be added as they are finished.

## The talk

A robot can fail a simple errand because it has no record of where the kitchen is, where it last saw
the cup, or that the hallway door is shut. A context engine supplies those facts. Before each action it works out which facts the robot needs, asks the store that holds them, and hands
the planner a short briefing.

On stage, a volunteer moves a cup through a miniature mythical city with a maze in it, and the robot has
to fetch it. It runs the same errand with the engine and without it. The talk reports where the engine
wins, where it fails, and what it costs on the robot's own computer.

## Meet Hexi

Hexi is the name for a [Hiwonder ROSpider](https://www.hiwonder.com/products/rospider), a six-legged
walking robot:

| Part | What it is |
|---|---|
| Computer | NVIDIA Jetson Orin NX, 16 GB of memory shared by everything that runs on the robot |
| Software | ROS 2 Humble on Ubuntu 22.04 |
| Sensors | LiDAR, a depth camera and a six-microphone array |
| Arm | Six degrees of freedom, gripper included |

The specifications are the manufacturer's, read December 19, 2026.

## The context engine on a robot

- **Ontology.** The kinds of places, objects, actions and requests Hexi knows about, and the relations between them.
- **Graph.** Where things are and what connects to what. Each sighting carries its time and Hexi's
  confidence in it. A newer sighting replaces an older one as the current answer, and the history stays.
- **Routed stores.** Each question goes to the store built for it: the graph for places and connections,
  an occupancy map for geometry, vectors for what things look like, and time series for sensor logs.
- **Working copy.** Hexi carries its own copy of the part of the graph it needs, pulled from a central
  graph. It keeps working when the network drops, and what it learned goes back after a check.

## Repository contents

| Material | Status |
|---|---|
| [Research: prior work, industry positions and hardware feasibility](docs/research/physical-ai-context-sweep.md) | Published |
| Engine code for the robot | Planned |
| Ontology | Planned |
| Scene-graph schema | Planned |
| Routing rules: which question goes to which store | Planned |
| The fetch demo, with and without the engine, and its measurements | Planned |
| Setup checklist for your own robot | Planned |

## Related repositories

This repository holds the demo, the code and the published research. Three private planning repositories
hold the rest:

| Repository | What it owns |
|---|---|
| `talks-knowledge` | The abstract, the sources behind its claims, and the register of talks |
| `conference-management` | Event facts: dates, deadlines and submission status |
| `conference-knowledge` | Venue and logistics notes |
