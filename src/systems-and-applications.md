# AI systems and applications

An AI product is more than its model. It includes the data and interfaces around the model, software that calls it, safeguards, monitoring, and people responsible for its outputs.

## From model to system

1. **Data:** examples for training, evaluation, or retrieval.
2. **Model:** a learned or rule-based component that transforms inputs.
3. **Inference:** running the model to produce a prediction or generation.
4. **Application logic:** prompts, retrieval, tools, routing, and user experience.
5. **Evaluation and monitoring:** checks before release and observation after deployment.
6. **Governance:** access control, privacy, accountability, and response to incidents.

```mermaid
flowchart TB
    U[People and real-world context] --> A[AI application]
    A --> O[Application logic]
    O --> M[Model inference]
    O --> R[Retrieval and tools]
    M --> O
    R --> O
    O --> U
    D[(Data)] --> M
    D --> R
    E[Evaluation and monitoring] -. checks .-> A
    G[Governance and safeguards] -. constrains .-> A
    E -. checks .-> M
    G -. constrains .-> D
```

This connects to **MLOps**, the practices for developing, deploying, monitoring, and maintaining ML systems, and to **human-computer interaction**, which studies how people use and understand those systems.

## Application areas

- **Healthcare:** imaging support, documentation, research, and workflow assistance. Clinical use requires validation, privacy protections, and qualified oversight.
- **Education:** tutoring, translation, feedback, and accessibility. Learning outcomes and academic integrity need attention.
- **Science:** protein structure, materials discovery, simulation, and literature search.
- **Business:** forecasting, recommendations, support, fraud detection, and document processing.
- **Creative work:** drafting, editing, image and audio generation, and ideation. Consent, licensing, provenance, and attribution matter.
- **Software engineering:** code explanation, generation, testing, migration, and search. Generated code still needs review and testing.
- **Robotics:** perception, planning, and control in physical environments, where safety and uncertainty are especially important.

## Agents and automation

An AI agent is typically a system that observes context, selects actions, and uses tools to pursue a goal. Some systems can perform multi-step tasks, but capabilities vary. Tool access should follow least privilege, actions should be logged, and consequential steps should have appropriate human confirmation.

## Prerequisites and concept connections

**Prerequisites:** Basic familiarity with the application domain is more important than advanced model theory. For implementation, learn APIs, data handling, software testing, and deployment. For robotics, add control systems and embedded computing.

**Related concepts:** product design, APIs, databases, retrieval, MLOps, human factors, automation, robotics, access control, monitoring.

## Learn more

- [Google's Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) — practical advice for production ML.
- [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems) — why deployed ML systems need attention beyond the model.
- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) — practical system-design reference.
- [Google's People + AI Guidebook](https://pair.withgoogle.com/guidebook/) — designing human-centered AI products.
- [ROS 2 Documentation](https://docs.ros.org/) — starting point for robotics software; robotics also requires hardware and control knowledge.
