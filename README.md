### Hi, I'm Junyan Liu (刘俊言) 👋

M.S. student in Computer Science (2028), South China Agricultural University · joint training with UESTC · Shenzhen

I build agents that decide **when to think and when to act** — from search agents trained with multi-turn RL
to hierarchical VLA robots that keep moving while a slow planner is still thinking.

**Focus:** Embodied AI (hierarchical VLA systems) · Agentic RL post-training (GRPO) · Time-series foundation models

---

#### 🤖 Featured

- **[Don't Wait for the Brain](https://liuforge.github.io/dont-wait-for-the-brain/)** ([code](https://github.com/liuforge/dont-wait-for-the-brain)) —
  a training-free runtime scheduler for hierarchical VLA agents (VLM planner + π0.5 policy): requests plans ahead of need,
  chooses how far ahead to plan, and re-grounds cached subgoals on the current image.
  65k+ closed-loop rollouts on RoboMME; success within 65 s rises from 20% to 81% at 20 s planner latency. *(planned submission to IROS)*
- **[6B VLA post-training on one GPU](https://github.com/liuforge/lingbot-robotwin-posttrain)** —
  full-parameter post-training of LingBot-VLA 2.0 on 50 bimanual RoboTwin 2.0 tasks with a single A800, 10k official closed-loop rollouts.
  When loss kept falling but success didn't, I traced it to redundant image decoding (3.4× faster steps), a train/inference
  normalization mismatch, and BF16 updates that were silently rounded away (<0.6% vs ~99.8% in FP32) — then built an
  FP32-master / CPU-offloaded-optimizer runtime that fits on one 80 GB card.
- **Ops search agent RL** (built on the open-source [MR-Search](https://github.com/liuforge/MR-Search) framework) —
  multi-turn RL post-training for an ops-QA search agent: Qwen2.5-7B + LoRA-GRPO on a disaggregated
  training / rollout / retrieval cluster (Ray + VERL + vLLM), outcome-first rewards with hard gates against reward hacking,
  and trace-driven badcase triage.

#### 📄 Papers (first author)

- **PACT**: Per-Variate Anchor Conditioning for High-Dimensional Time Series Forecasting — *Pattern Recognition* · [code](https://github.com/liuforge/PACT)
- **PhysAdapt**: Physics-Consistent Adaptation of Frozen Time-Series Foundation Models for Ultra-Short-Term Probabilistic PV Forecasting — *Renewable Energy* · [code](https://github.com/liuforge/PhysAdapt)
- **Don't Wait for the Brain**: Latency-Aware Plan Prefetching and Re-grounding for Hierarchical VLA Agents — *planned submission to IROS*
- **OmniPlan**: One Generator for Any-Schema Time Series via Latent Prototype Plans — *under review*

#### 📫 Contact

[Homepage](https://liuforge.github.io/) · liujunyan0211@gmail.com · Open to embodied AI / agentic RL internships in Shenzhen (6 months, 5 days/week)
