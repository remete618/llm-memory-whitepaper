# Memory in the Age of AI

**How LLMs Remember, Forget, and Leak, and What Changes When the Agent Has a Body**

A practitioner reference on agent memory: context windows, memory systems and their benchmarks, coding agents, security and erasure, and memory on robots and robot sites.

**Author:** Radu Cioplea ([radu@cioplea.com](mailto:radu@cioplea.com))
**Version:** 4.0 | December 2026
**Pages:** 57 | **References:** 157

[![DOI](https://img.shields.io/badge/DOI-10.17605%2FOSF.IO%2F9WXG3-blue)](https://doi.org/10.17605/OSF.IO/9WXG3)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Paper](https://img.shields.io/badge/Paper-PDF-red.svg)](LLM_Memory_Whitepaper_Radu_Cioplea_2026.pdf)

## Abstract

Bigger context windows did not solve AI memory. Whether an agent should read its whole history or query a memory layer depends on history length, the model's strength at that length, budget and how often the agent runs. This paper reviews the published evidence for engineers who build agents and robot software. It covers effective context length, external memory systems and who ran their benchmarks, coding agents over months of work, memory poisoning and extraction, and erasure under GDPR. A chapter on robots proposes a three-tier memory architecture for a site and rules for constraints a robot must never forget. The paper runs no benchmark of its own. It grades its key claims HIGH, MEDIUM or LOW.

## Main points

1. **Budget for the usable window, not the advertised one.** In RULER, about half of 17 models claiming 32K tokens or more held up at 32K.
2. **Run your own evaluation before you buy.** Most memory benchmarks are run by vendors, and scores for one system change with who ran the test.
3. **Put coding-agent rules in files, and enforce the important ones in hooks or CI.**
4. **Treat every memory write as untrusted input** and every read as a possible leak.
5. **Build deletion before scale.** One user statement can end up as a fact, a summary, an embedding and several log entries.
6. **Keep robot safety out of learned memory.** Protective functions belong in safety-rated layers.
7. **On a robot site, gate shared memory by direction of change.** New restrictions apply at once; loosening one needs a human.

## Contents

| Section | Topic |
|---|---|
| 1 to 2 | Scope, method, and where memory can live |
| 3 | Context windows and effective length |
| 4 | Eleven ways memory fails |
| 5 | Memory systems, benchmarks and cost |
| 6 | Coding agents over months |
| 7 | Safety-graded memory |
| 8 | Poisoning, extraction and erasure |
| 9 | Robots, sites and fleets |
| 10 | Five labeled forecasts |
| 11 to 12 | Playbook and closing |
| Appendices | Benchmark guide, claims audit, limitations, architecture template, reader questions |

## Disclosure

The author built [widemem](https://github.com/remete618/widemem-ai), an open-source memory library discussed in Section 7.

## Further reading

| Read after | Article |
|---|---|
| Section 3 | [Why Context Windows Aren't Memory (And Why It Matters)](https://widemem.ai/blog/context-windows) |
| Section 6 | [Why AI Coding Agents Forget Your Project Conventions](https://widemem.ai/blog/ai-coding-agent-memory) |
| Section 7 | [Your AI Forgot Someone's Medication. Now What?](https://widemem.ai/blog/ymyl) |
| Section 7 | [The Contradiction Problem in AI Memory](https://widemem.ai/blog/contradictions) |
| Section 8 | [Memory for AI That Operates Under Audit](https://widemem.ai/blog/audit-grade-memory) |

## Citation

```bibtex
@techreport{cioplea2026memory,
  title   = {Memory in the Age of AI: How LLMs Remember, Forget, and Leak, and What Changes When the Agent Has a Body},
  author  = {Cioplea, Radu},
  year    = {2026},
  month   = {December},
  version = {4.0},
  pages   = {57},
  doi     = {10.17605/OSF.IO/9WXG3},
  url     = {https://doi.org/10.17605/OSF.IO/9WXG3}
}
```

## Versions

| Version | Date | Notes |
|---|---|---|
| 4.0 | December 2026 | Current edition. Updated model, pricing and product facts, research through December 2026, and a new chapter on robots and robot sites. Replaces 3.0. |
| 3.0 | March 2026 | Previous edition |

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
