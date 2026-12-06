# AI, machine learning, and learning paradigms

Artificial intelligence is the broad goal of making systems perform intelligent tasks. Machine learning (ML) is a set of methods that learn patterns from data or experience. Some AI uses no learning at all: a hand-written rule system can still be AI.

## Approaches to AI

The field's emphasis has shifted over time, but approaches have overlapped rather than simply replacing one another. This timeline is a qualitative guide to influential research directions, not a measure of how much AI research used each method.

```mermaid
timeline
    title Influential approaches to AI over time
    1940s–1950s : Foundations in computation, logic, and early neural models
    1950s–1960s : Symbolic AI, search, and theorem proving
    1970s–1980s : Expert systems and knowledge engineering
               : Statistical learning and neural networks continue alongside
    1990s–2000s : Statistical machine learning grows with data and computing
               : Probabilistic methods, support vector machines, and ensembles
    2010s       : Deep learning advances in vision, speech, and games
               : Reinforcement learning combines with neural networks and search
    2017–2022   : Transformers and large-scale self-supervised pretraining
    2023–today  : Generative, multimodal, and tool-using systems
               : Modern applications combine learned models, retrieval, tools, and rules
```

### Symbolic and rule-based systems

Rules, logic, search, and explicit knowledge representations make decisions traceable and useful in well-defined domains. They can be difficult to maintain when knowledge is incomplete, uncertain, or changes frequently.

**Related ideas:** logic, planning, search algorithms, knowledge graphs, expert systems.

### Statistical machine learning

Models infer patterns from examples and use them to predict or group new cases. A model is useful when it generalizes to data it has not seen, rather than memorizing its training set.

## Learning paradigms

### Supervised learning

Learn a mapping from examples with known answers. Classification predicts categories; regression predicts numerical values.

**Example:** learn to classify a plant image from labeled images.

### Unsupervised learning

Find structure in data without a target label. Clustering, density estimation, and dimensionality reduction are common tasks.

**Example:** group documents by similarity before manually assigning topics.

### Self-supervised learning

Create a training task from the data itself, such as predicting masked words or missing parts of an image. This allows models to learn from large unlabeled collections.

### Semi-supervised learning

Combine a small labeled dataset with a larger unlabeled one.

### Reinforcement learning

An agent observes a state, takes an action, and receives feedback or reward. It learns a policy for making sequences of decisions. The reward design matters: optimizing a poorly specified reward can produce unwanted behavior.

### Transfer learning

Start with a model trained on one dataset or task, then adapt it to another. Fine-tuning is one common form of transfer learning.

## The basic machine-learning workflow

1. Define the real task and what counts as success.
2. Collect, inspect, and prepare representative data.
3. Split data into training, validation, and test sets without leakage.
4. Train a baseline model.
5. Compare using appropriate metrics and error analysis.
6. Improve the data, model, or task definition.
7. Deploy with monitoring and a plan for failure.

The workflow is iterative. Data and problem definition often matter as much as choosing an algorithm.

```mermaid
flowchart LR
    A[Define task] --> B[Collect and inspect data]
    B --> C[Split data]
    C --> D[Train baseline]
    D --> E[Evaluate and inspect errors]
    E --> F{Good enough?}
    F -- No --> G[Improve data or model]
    G --> D
    F -- Yes --> H[Deploy with monitoring]
    H --> I[Observe outcomes]
    I --> E
```

## Prerequisites and concept connections

**Prerequisites:** Basic algebra, descriptive statistics, and introductory Python are enough to start. Probability, linear algebra, and optimization explain more of the theory.

**Related concepts:** generalization, overfitting, underfitting, features, labels, loss functions, optimization, data leakage, train/test splits, evaluation metrics, deep learning.

## Learn more

- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — free lessons, visualizations, and exercises.
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) — practical explanations and examples of classical ML methods.
- [An Introduction to Statistical Learning](https://www.statlearning.com/) — accessible textbook with free downloads and labs.
- [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) — Sutton and Barto's standard introduction; assumes more mathematical maturity.
- [Kaggle Learn](https://www.kaggle.com/learn) — short practical exercises for Python, data, and introductory ML.
