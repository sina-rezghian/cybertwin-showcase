# CyberTwin

**Network digital-twin research for authorized environments**

Research and development · Ongoing

CyberTwin explores how observed network assets, services and connections can be represented as a logical model to support reproducible infrastructure and security research. The long-term goal is to use this model as the basis for isolated lab environments and controlled validation.

> This is a public project overview. The underlying application is private. All research and discovery are intended for owned or explicitly authorized networks.

## Current implementation

The scanner agent foundation has been implemented. Its focus is on collecting authorized network discovery evidence and representing assets, services and observed relationships in a logical graph. The design distinguishes direct observations from hypotheses so that uncertainty is visible rather than treated as fact.

```mermaid
flowchart LR
    A["Authorized environment"] --> B["Scanner agent"]
    B --> C["Discovery evidence"]
    C --> D["Logical network graph"]
    D --> E["Observed relationships"]
    D --> F["Hypotheses / unknowns"]
```

## Development roadmap

| Stage | Status | Purpose |
| --- | --- | --- |
| Network discovery | **Implemented foundation** | Collect and structure authorized discovery evidence |
| Digital-twin generation | Planned | Reconstruct an appropriate logical model |
| Lab orchestration | Planned | Prepare isolated environments for research |
| Validation and reporting | Planned | Evaluate the reconstructed model and document findings |

The completed scanner foundation is the current milestone. The remaining stages are planned research work, not completed features.

## Technical direction

- Python and network discovery tooling
- Nmap and network evidence modeling
- Graph-based representation of network relationships
- Local LLM exploration for interpreting structured evidence

## Research principles

- Discover only owned or explicitly authorized assets.
- Preserve the distinction between observed facts and inferred relationships.
- Keep any future lab validation isolated from production networks.
- Document progress, known limitations and planned milestones clearly.

This repository contains an overview only and does not provide operational scanning code or real-world network data.

[Portfolio](https://sina-rezghian.github.io/#projects) · [LinkedIn](https://www.linkedin.com/in/sina-rezghian-7637b1191/)
