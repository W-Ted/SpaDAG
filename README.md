<h1 align="center"><img src="assets/logo.png" height="44" align="top" alt="SpaDAG logo"> SpaDAG: Planning and Learning with <br>Checkable Task Graphs for Spatial Reasoning</h1>

<p align="center">
    <a href="https://w-ted.github.io/">Yuxin Wang</a><sup>1</sup>,
    <a href="https://mizhenxing.github.io/">Zhenxing Mi</a><sup>1</sup>,
    <a href="https://openreview.net/profile?id=~Tianyuan_Qu2">Tianyuan Qu</a><sup>2</sup>,
    <a href="https://www.danxurgb.net/">Dan Xu</a><sup>1✉️</sup>
    <br>
    <sup>1</sup>HKUST, <sup>2</sup>CUHK
</p>

<p align="center">
    <a href="https://arxiv.org/abs/2612.09018" target="_blank"><img src="https://img.shields.io/badge/arXiv-2612.09018-b31b1b.svg" alt="arXiv"></a>
    <a href="https://w-ted.github.io/publications/SpaDAG/" target="_blank"><img src="https://img.shields.io/badge/Project-Page-2166AC" alt="Project page"></a>
</p>

<p align="center">
    <img src="assets/teaser.png" width="100%" alt="Prevailing spatial agents run one long tool chain; SpaDAG runs a DAG of checked nodes and outperforms prior agents with the same backbone.">
</p>

## Overview

**SpaDAG** is a structured planner–executor agent for spatial reasoning. It translates each question into a **checkable task graph**, executes it node by node, **checks and revises** faulty nodes, and improves its planner by **learning from execution-verified plans**. With the same backbone and tools, SpaDAG achieves an average score of **72.3** across five benchmarks, compared with 65.2 for SpatialClaw.

## Updates

- Code is coming soon.

## Method

**SpaDAG** plans and executes a task graph whose nodes declare output contracts, checks node outputs and tool use, and revises faulty nodes. With the executor and judge frozen, execution-verified plans are used to fine-tune the planner.

<p align="center">
    <img src="assets/pipeline.png" width="100%" alt="SpaDAG plans and executes a task graph, checks and revises nodes, and learns the planner.">
</p>

## Results

Among VLMs and tool-augmented agents that use Qwen3.6-27B, SpaDAG achieves the best average score on five benchmarks.

<p align="center">
    <img src="assets/main_results.png" width="100%" alt="Results on five spatial reasoning benchmarks.">
</p>

Node-level checking and planner learning each improve accuracy with or without the other, and combining them performs best on every benchmark.

<p align="center">
    <img src="assets/ablation_components.png" width="100%" alt="Contribution of node-level checking and planner learning on each of the five benchmarks.">
</p>

## Qualitative Examples

See the [project page](https://w-ted.github.io/publications/SpaDAG/#examples) for all four examples with interactive 3D reconstructions and execution traces.

<p align="center">
    <img src="assets/qualitative_checking.png" width="100%" alt="On a video and a multi-image question, CoT and SpatialClaw answer wrongly, while SpaDAG's judge sends a faulty node back and its redo recovers the right answer.">
</p>

<p align="center">
    <img src="assets/qualitative_planner.png" width="100%" alt="On two questions, the base planner leaves key steps vague and fails, while the learned planner spells them out and answers correctly.">
</p>

## Citation

```bibtex
@article{wang2026spadag,
  title   = {SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning},
  author  = {Wang, Yuxin and Mi, Zhenxing and Qu, Tianyuan and Xu, Dan},
  journal = {arXiv preprint arXiv:2612.09018},
  year    = {2026}
}
```
