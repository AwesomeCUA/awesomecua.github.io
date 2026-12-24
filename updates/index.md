---
title: "Scan activity | AwesomeCUA"
url: https://awesomecua.com/updates/
updated: 2026-12-24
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
- **Other reviewed resources**: 3,630
- **Records awaiting review**: 1,479
- **Discovered candidates**: 255

These counts include editorial work completed after the scan below. [Browse reviewed research](https://awesomecua.com/papers/) or [inspect full coverage](https://awesomecua.com/coverage/).

## Latest completed scan

- **Status**: partial
- **Started**: 2026-12-24T08:16:28Z
- **Finished**: 2026-12-24T08:23:02Z
- **Discovery documents fetched**: 102 / 103
- **New paper metadata**: 9
- **New candidate identifiers**: 9
- **Reviewed papers at scan completion**: 1718
- **Pending metadata changes**: 34

[Inspect the workflow run and logs](https://github.com/reacher-z/Awesome-CUA/actions/runs/51543665635)

### Recorded gaps

- github_candidates: Stage exceeded 178.172 seconds; last verified records retained.
- Discovery sources failed: arxiv-abstract-phrases

## New to the bibliography

These are newly discovered bibliographic records. Relevance and findings still require editorial review.

- [MUSE: Agentic 3D Scene Authoring via Memory-Grounded Incremental Requirement Satisfaction](https://awesomecua.com/resources/arxiv-2606-14168/) · metadata verified
- [FINALE: Reconstructing Local Supervision with Terminal-Anchored Replay for End-to-End Web Agents](https://awesomecua.com/resources/arxiv-2612-36579/) · metadata verified
- [Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents](https://awesomecua.com/resources/arxiv-2612-38033/) · metadata verified
- [JevBot: Embodied Decision Models as Efficient Robot-Use Agents](https://awesomecua.com/resources/arxiv-2612-38446/) · metadata verified
- [Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](https://awesomecua.com/resources/arxiv-2612-38570/) · metadata verified
- [LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence](https://awesomecua.com/resources/arxiv-2612-38897/) · metadata verified
- [Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://awesomecua.com/resources/arxiv-2612-39625/) · metadata verified
- [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](https://awesomecua.com/resources/arxiv-2612-39754/) · metadata verified
- [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://awesomecua.com/resources/arxiv-2612-39766/) · metadata verified

[Download the full scan receipt](https://awesomecua.com/downloads/scan-status.json)

## What the scans do

Scans find new sources and verify bibliographic fields. Editors decide relevance, record dataset permissions, and write summaries. Reviewed snapshots stay as they are, and observed metadata changes go to the review queue.

[Discovery workflow](https://github.com/reacher-z/Awesome-CUA/actions/workflows/scan.yml) · [Publication workflow](https://github.com/AwesomeCUA/awesomecua.github.io/actions/workflows/publish.yml) · [Coverage ledger](https://awesomecua.com/coverage/)

[Search notification receipts](https://github.com/AwesomeCUA/awesomecua.github.io/blob/main/.indexnow/submissions.json) record which changed pages were submitted after publication and the response received. Submission is separate from search indexing.

## Latest paper-discovery pass

2026-12-24T08:19:16Z · 32 / 32 query windows succeeded · 1,536 distinct identifiers · 4 new candidates.

Newly found identifiers go through primary metadata verification and relevance review.

| Area / query | Unique hits | New candidates | Window limit | State |
| --- | --- | --- | --- | --- |
| General computer use<br>computer use agents | 80 | 0 | 80 | success |
| Grounding evaluation<br>GUI grounding benchmark | 80 | 0 | 80 | success |
| Mobile learning<br>mobile GUI agent reinforcement learning | 80 | 0 | 80 | success |
| Web data and evaluation<br>web agent dataset benchmark | 80 | 1 | 80 | success |
| Safety and security<br>computer use agent safety | 80 | 1 | 80 | success |
| Memory and planning<br>GUI agent memory planning | 80 | 0 | 80 | success |
| Desktop platforms<br>desktop computer use agent Windows macOS Linux | 80 | 0 | 80 | success |
| Android<br>Android smartphone GUI agent automation | 80 | 0 | 80 | success |
| iOS<br>iOS iPhone GUI agent benchmark | 80 | 0 | 80 | success |
| HarmonyOS<br>HarmonyOS mobile GUI agent | 80 | 0 | 80 | success |
| Screen understanding<br>GUI screen understanding interface element detection | 80 | 0 | 80 | success |
| Visual grounding<br>screenshot visual grounding click localization agent | 80 | 0 | 80 | success |
| Browser interaction<br>visual web navigation browser agent | 80 | 0 | 80 | success |
| Cross application work<br>cross application multi app GUI agents | 80 | 0 | 80 | success |
| Long horizon tasks<br>long horizon computer use agent workflow planning | 80 | 0 | 80 | success |
| Agent memory<br>GUI agent episodic memory self reflection | 80 | 1 | 80 | success |
| Reinforcement learning<br>computer use agent online reinforcement learning rewards | 80 | 0 | 80 | success |
| Demonstrations<br>GUI agent imitation learning human demonstration trajectories | 80 | 0 | 80 | success |
| Synthetic training data<br>synthetic GUI agent training data generation | 80 | 0 | 80 | success |
| Task verification<br>computer use benchmark task evaluation state verification | 80 | 0 | 80 | success |
| Professional software<br>professional software GUI agent CAD Blender 3D | 80 | 1 | 80 | success |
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
