<div align="center">

<img src="../assets/images/latentlink-banner.png" alt="LatentLink — advanced LLM-based systems, DARPA-aligned research" width="100%">

<img alt="LatentLink research lab" src="https://img.shields.io/badge/RESEARCH%20LAB-LatentLink-0052D9?style=for-the-badge&labelColor=003EB3">
<img alt="DARPA-aligned research" src="https://img.shields.io/badge/FOCUS-DARPA--ALIGNED%20RESEARCH-008CFF?style=for-the-badge&labelColor=0052D9">
<img alt="Source-grounded open research" src="https://img.shields.io/badge/APPROACH-SOURCE--GROUNDED%20%C2%B7%20OPEN-00A8FF?style=for-the-badge&labelColor=003EB3">

</div>

---

## About LatentLink

LatentLink is an independent research lab focused on **advanced LLM-based systems and agent collectives**. Our research is **aligned with DARPA's DICE program** — *Decentralized Artificial Intelligence through Controlled Emergence* — which asks how heterogeneous AI agents can form scalable, adaptive, and resilient collectives that execute long-horizon missions while remaining under control.

**DARPA-aligned does not mean defense-only.** A central interest of the lab is to identify and synthesize **civilian use cases and applications** that can emerge from defense-oriented DARPA programs and their requirements, alongside their military applications. We study the underlying technical requirements, constraints, failure models, and safeguards, then explore how those capabilities translate into broader civilian contexts while preserving safety, accountability, and clear human intent.

We turn primary program material into clear, traceable engineering understanding: reconstructing requirements and context, mapping capability layers, identifying open problems, and shaping them into small, independently testable areas of work.

*LatentLink is independent and is not affiliated with or endorsed by DARPA.*

## Research focus

| Area | What we work on |
|---|---|
| **Decentralized coordination & self-organization** | Peer-to-peer distributed planning, task/role allocation, robust information fusion, coordination under failure and compromise, and adaptation in dynamic environments. |
| **Local inference control & alignment** | Role coherence, mission alignment, uncertainty and context diagnostics, open-weight vs. closed-model control, and the balance between constraint and cognitive agility. |
| **Evaluation & Digital Society** | Open-ended multi-agent simulation, scenario and perturbation design, mission-level metrics, baselines, and reproducible/open evaluation. |
| **Problem discovery & engineering foundations** | Source-grounded requirement extraction, capability-stack mapping, evidence traceability, package scoping, and engineering-spec foundations. |
| **Civilian synthesis & dual-use translation** | Identifying and synthesizing civilian applications from defense-oriented DARPA program requirements alongside military use, with attention to safety, governance, and responsible translation. |

## How we work

- **Source-grounded:** distinguish primary evidence from engineering synthesis; cite requirements and claims.
- **Traceable:** requirements map across DICE evidence, capability layers, metrics, and tests.
- **Modular:** prefer small, independently testable packages and clear interfaces over monolithic designs.
- **Open & reproducible:** share evaluation thinking, methods, and artifacts that let others reproduce and extend the work.
- **Controlled emergence:** keep autonomy bounded by mission alignment, role coherence, and explicit human mission intent.
- **Dual-use perspective:** DARPA-aligned research is not limited to military use; we actively look for responsible civilian applications and the requirements needed to support them.

## Repositories

### [latentlink-dice](https://github.com/LatentLink/latentlink-dice)

**DICE research workspace, source-grounded program synthesis, and capability stack map.**

A research workspace for understanding and operationalising the DARPA DICE vision. It reconstructs the Proposers' Day briefing from the slides, transcript, and Q&amp;A, extracts engineering-relevant requirements and open questions, and maps them into the layered **DICE Collective Tech Stack** with coverage traceability, missing-layer analysis, and reusable research skills.

### [linkport](https://github.com/LatentLink/linkport)

**Vendor-agnostic Local Adaptor Contract and conformance harness for heterogeneous agent collectives.**

Defines the boundary between one agent or endpoint and a collective, with Go reference adapters/mocks, service descriptors, domain profile packs, and an independent conformance harness.

### [quay](https://github.com/LatentLink/quay)

**DICE-aligned local inference runtime and engine seam for Linkport adaptors.**

Quay is the onboard runtime and engine substrate behind Linkport's southbound provider ports: model/session lifecycle, resource-aware scheduling, heterogeneous open/closed engine adapters, control and containment hooks, and bounded telemetry.

*More repositories will be added to this directory as research packages and tools mature.*

## Community &amp; contribution

We welcome constructive collaboration and research discussion. Before contributing, please review:

- [Contributing guide](https://github.com/LatentLink/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/LatentLink/.github/blob/main/CODE_OF_CONDUCT.md)
- [Support](https://github.com/LatentLink/.github/blob/main/SUPPORT.md)
- [Security policy](https://github.com/LatentLink/.github/blob/main/SECURITY.md)
- [Governance](https://github.com/LatentLink/.github/blob/main/GOVERNANCE.md)

---

<div align="center">
<sub>LatentLink · research and development for advanced LLM-based systems · DARPA-aligned research</sub>
</div>
