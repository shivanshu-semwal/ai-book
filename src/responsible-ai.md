# Evaluation, safety, and responsible AI

An AI system should be judged by its real task and effects, not by impressive demonstrations alone. Evaluation asks whether it works; responsible AI also asks for whom, under what conditions, and at what cost.

## Evaluate the task, not the hype

Start with a clear task, representative data, and a baseline. Select metrics that reflect the costs of errors. A high average score may hide poor performance for a particular group, language, or situation.

Useful practices include:

- separate training, validation, and test data
- prevent data leakage
- compare to a simple baseline
- examine false positives, false negatives, and examples of failure
- test performance across relevant groups and settings
- evaluate robustness, privacy, and security
- monitor drift and incidents after launch
- keep a rollback or shutdown plan

For generative systems, evaluate factuality, instruction following, harmful outputs, citation quality, refusal behavior, and robustness to adversarial inputs. Human review is useful, but should use a defined rubric and acknowledge reviewer limits.

## Common risks

- **Hallucination:** plausible but false generated content.
- **Bias and unequal performance:** training data and deployment choices can produce unfair outcomes.
- **Privacy:** sensitive data can be collected, inferred, exposed, or retained improperly.
- **Security:** systems may be manipulated, misused, or granted unsafe tool access.
- **Overreliance:** users may defer to an automated result without checking it.
- **Intellectual property and provenance:** training and generated content raise questions of permission, attribution, and origin.
- **Labor and access:** automation can shift work and benefits unevenly.
- **Environmental costs:** training and inference use energy, hardware, and sometimes substantial water.

## Risk management

Risk depends on context: an error in a toy recommendation demo is different from an error in a medical or legal decision. A responsible process identifies affected people, likely harms, mitigations, and who is accountable. Controls may include data minimization, access limits, human review, documentation, audits, incident response, and the ability to appeal or correct decisions.

No checklist guarantees safety. Frameworks help structure work, but organizations must verify that controls actually reduce risk in their use case.

## Prerequisites and concept connections

**Prerequisites:** Understand the system's purpose, users, inputs, and outputs. Basic statistics help with measurement; software security and privacy concepts help with implementation.

**Related concepts:** experimental design, fairness, robustness, calibration, privacy engineering, threat modeling, human factors, governance, documentation, post-deployment monitoring.

## Learn more

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — voluntary framework for managing AI risks.
- [NIST Generative AI Profile](https://www.nist.gov/itl/ai-risk-management-framework/generative-artificial-intelligence) — GenAI-specific risk guidance.
- [OECD AI Principles](https://oecd.ai/en/ai-principles) — internationally recognized principles for trustworthy AI.
- [UNESCO Recommendation on the Ethics of Artificial Intelligence](https://www.unesco.org/en/artificial-intelligence/recommendation-ethics) — global policy framework.
- [Holistic Evaluation of Language Models (HELM)](https://crfm.stanford.edu/helm/latest/) — evaluation framework and benchmark resources.
- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) — proposal for documenting dataset motivation, composition, and use.
