---
title: "Scan activity | AwesomeCUA"
url: https://awesomecua.com/updates/
updated: 2026-12-02
type: page
lang: en
---

# Scan activity

Public sources are scheduled for scanning every eight hours. New paper identities are checked against arXiv; editorial annotations and approvals remain separate.

- **Configured scan schedule**: At 00:07, 08:07 and 16:07 UTC
- **Website publication checks**: at :25 and :55 past each hour UTC; a check rebuilds only when the source catalog has a new commit

GitHub scheduling can be delayed. The completion times below record what actually ran, rather than assuming that a scheduled job executed. A scan that finds nothing new publishes no receipt; a new receipt appears at least every 8 hours.

## Current published catalog

- **Reviewed papers and surveys**: 1,718
- **Other reviewed resources**: 3,629
- **Records awaiting review**: 1,314
- **Discovered candidates**: 200

These counts include editorial work completed after the scan below. [Browse reviewed research](https://awesomecua.com/papers/) or [inspect full coverage](https://awesomecua.com/coverage/).

## Latest completed scan

- **Status**: partial
- **Started**: 2026-12-02T16:21:01Z
- **Finished**: 2026-12-02T16:26:38Z
- **Discovery documents fetched**: 103 / 103
- **New paper metadata**: 14
- **New candidate identifiers**: 8
- **Reviewed papers at scan completion**: 1718
- **Pending metadata changes**: 21

[Inspect the workflow run and logs](https://github.com/reacher-z/Awesome-CUA/actions/runs/46924675027)

### Recorded gaps

- github_candidates: Stage exceeded 220 seconds; last verified records retained.

## New to the bibliography

These are newly discovered bibliographic records. Relevance and findings still require editorial review.

- [A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents](https://awesomecua.com/resources/arxiv-2611-39550/) · metadata verified
- [High-Fidelity $CZ$ gate via Measurement-Based Quantum Computation Using Spin-1 $XXZ$ Chains](https://awesomecua.com/resources/arxiv-2611-40425/) · metadata verified
- [PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks](https://awesomecua.com/resources/arxiv-2611-41383/) · metadata verified
- [From Suspicious Signals to Crashes: Guiding Bug-Driven GUI Testing via Code-Inspired Tracing](https://awesomecua.com/resources/arxiv-2611-41393/) · metadata verified
- [AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks](https://awesomecua.com/resources/arxiv-2611-41434/) · metadata verified
- [Beyond Static GUI Agent: Evolving LLM-based GUI Testing via Dynamic Memory](https://awesomecua.com/resources/arxiv-2611-41444/) · metadata verified
- [ShiftBench: A Robustness Benchmark for Industrial Visual Anomaly Detection under Distribution Shift](https://awesomecua.com/resources/arxiv-2612-00491/) · metadata verified
- [HybridSpec-CUA: Accelerating Long-Horizon Computer-Use Agents with Hybrid Interfaces via Irreversibility-Aware Speculation](https://awesomecua.com/resources/arxiv-2612-00870/) · metadata verified
- [Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget](https://awesomecua.com/resources/arxiv-2612-00985/) · metadata verified
- [HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?](https://awesomecua.com/resources/arxiv-2612-01122/) · metadata verified
- [PéPITE: Position-Preserving Image Token Exclusion for Efficient GUI Grounding](https://awesomecua.com/resources/arxiv-2612-01720/) · metadata verified
- [WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents](https://awesomecua.com/resources/arxiv-2612-02298/) · metadata verified
- [Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors](https://awesomecua.com/resources/arxiv-2612-02439/) · metadata verified
- [Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](https://awesomecua.com/resources/arxiv-2612-02456/) · metadata verified

[Download the full scan receipt](https://awesomecua.com/downloads/scan-status.json)

## What the scans do

Scans find new sources and verify bibliographic fields. Editors decide relevance, record dataset permissions, and write summaries. Reviewed snapshots stay as they are, and observed metadata changes go to the review queue.

[Discovery workflow](https://github.com/reacher-z/Awesome-CUA/actions/workflows/scan.yml) · [Publication workflow](https://github.com/AwesomeCUA/awesomecua.github.io/actions/workflows/publish.yml) · [Coverage ledger](https://awesomecua.com/coverage/)

[Search notification receipts](https://github.com/AwesomeCUA/awesomecua.github.io/blob/main/.indexnow/submissions.json) record which changed pages were submitted after publication and the response received. Submission is separate from search indexing.

## Latest paper-discovery pass

2026-12-02T16:22:10Z · 32 / 32 query windows succeeded · 1,518 distinct identifiers · 2 new candidates.

Newly found identifiers go through primary metadata verification and relevance review.

| Area / query | Unique hits | New candidates | Window limit | State |
| --- | --- | --- | --- | --- |
| General computer use<br>computer use agents | 80 | 0 | 80 | success |
| Grounding evaluation<br>GUI grounding benchmark | 80 | 0 | 80 | success |
| Mobile learning<br>mobile GUI agent reinforcement learning | 80 | 0 | 80 | success |
| Web data and evaluation<br>web agent dataset benchmark | 80 | 0 | 80 | success |
| Safety and security<br>computer use agent safety | 80 | 0 | 80 | success |
| Memory and planning<br>GUI agent memory planning | 80 | 0 | 80 | success |
| Desktop platforms<br>desktop computer use agent Windows macOS Linux | 80 | 0 | 80 | success |
| Android<br>Android smartphone GUI agent automation | 80 | 0 | 80 | success |
| iOS<br>iOS iPhone GUI agent benchmark | 80 | 1 | 80 | success |
| HarmonyOS<br>HarmonyOS mobile GUI agent | 80 | 0 | 80 | success |
| Screen understanding<br>GUI screen understanding interface element detection | 80 | 0 | 80 | success |
| Visual grounding<br>screenshot visual grounding click localization agent | 80 | 0 | 80 | success |
| Browser interaction<br>visual web navigation browser agent | 80 | 0 | 80 | success |
| Cross application work<br>cross application multi app GUI agents | 80 | 0 | 80 | success |
| Long horizon tasks<br>long horizon computer use agent workflow planning | 80 | 1 | 80 | success |
| Agent memory<br>GUI agent episodic memory self reflection | 80 | 0 | 80 | success |
| Reinforcement learning<br>computer use agent online reinforcement learning rewards | 80 | 0 | 80 | success |
| Demonstrations<br>GUI agent imitation learning human demonstration trajectories | 80 | 0 | 80 | success |
| Synthetic training data<br>synthetic GUI agent training data generation | 80 | 0 | 80 | success |
| Task verification<br>computer use benchmark task evaluation state verification | 80 | 0 | 80 | success |
| Professional software<br>professional software GUI agent CAD Blender 3D | 80 | 0 | 80 | success |
| Office workflows<br>spreadsheets presentations documents computer use agents | 80 | 0 | 80 | success |
| Assistive interfaces<br>accessibility assistive multimodal GUI agents | 80 | 0 | 80 | success |
| Robustness<br>GUI agent robustness dynamic interfaces distribution shift | 80 | 0 | 80 | success |
| Adversarial security<br>browser GUI agent prompt injection adversarial security | 80 | 0 | 80 | success |
| Human collaboration<br>GUI agent human collaboration clarification intervention | 80 | 0 | 80 | success |
| Efficiency<br>GUI agent efficiency latency visual token compression | 80 | 0 | 80 | success |
| Open models<br>open source GUI model computer use checkpoint | 80 | 0 | 80 | success |
| Workflow automation<br>visual workflow automation robotic process automation agents | 80 | 0 | 80 | success |
| Multilingual interfaces<br>multilingual GUI agent interface grounding | 80 | 0 | 80 | success |
| Testing and exploration<br>GUI agent software testing interface exploration | 80 | 0 | 80 | success |
| Chinese language discovery<br>图形界面 智能体 手机 电脑操作 | 10 | 0 | 80 | success |

Per-query new counts depend on query order and count first discovery in this pass. [Query registry](https://awesomecua.com/downloads/paper-discovery-queries.json) · [Results and source receipts](https://awesomecua.com/downloads/paper-discovery-status.json)

## Conference proceedings sweep

65 keyword-selected titles were inspected across 4 official proceedings snapshots. Title candidates and possible renamed papers await identity and scope review.

[Inspect the selected titles, review boundaries, and primary receipts](https://awesomecua.com/downloads/conference-discovery.json).
