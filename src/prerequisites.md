# Prerequisites and the concept map

AI draws on several disciplines. You can start with simple examples before learning the mathematics in depth. This map helps you decide what to study next; arrows mean "often useful before," not "must master completely."

## Concept map

```mermaid
flowchart LR
    P[Programming] --> D[Data handling]
    A[Algebra and functions] --> M[Machine learning]
    S[Probability and statistics] --> M
    D --> M
    L[Linear algebra] --> N[Deep learning]
    M --> N
    O[Algorithms and optimization] --> M
    N --> G[Generative AI]
    N --> V[Computer vision and speech]
    E[Ethics, privacy, and security] -. applies throughout .-> M
    Q[Evaluation and experimental design] -. applies throughout .-> M
```

## Foundations

| Foundation | Why it helps | A good next step |
|---|---|---|
| Programming | Lets you inspect data, implement ideas, and reproduce results. Python is widely used in AI. | [Python tutorial](https://docs.python.org/3/tutorial/) or [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/) |
| Algebra and functions | Helps express relationships, features, and model predictions. | [Khan Academy algebra](https://www.khanacademy.org/math/algebra) |
| Linear algebra | Vectors and matrices represent data, parameters, and neural-network operations. | [MIT OpenCourseWare: Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) |
| Probability and statistics | Helps reason about uncertainty, samples, distributions, and model performance. | [OpenIntro Statistics](https://www.openintro.org/book/os/) |
| Calculus | Derivatives explain gradients and how many models are optimized. | [Khan Academy: Differential Calculus](https://www.khanacademy.org/math/differential-calculus) |
| Algorithms and data structures | Supports efficient search, data processing, and implementation. | [OpenDSA](https://opendsa-server.cs.vt.edu/) |
| Data literacy | Helps spot missing values, leakage, sampling problems, and misleading conclusions. | [Google's ML Crash Course: Datasets, generalization, and overfitting](https://developers.google.com/machine-learning/crash-course/overfitting) |
| Ethics, privacy, and security | Helps identify harms and safeguards before, during, and after deployment. | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) |

## Topic prerequisites at a glance

| Topic | Helpful before you begin | Related ideas |
|---|---|---|
| AI history | None | Logic, computation, cognitive science, hardware |
| Rule-based AI | Logic and basic programming | Search, knowledge representation, expert systems |
| Machine learning | Algebra, basic statistics, Python | Generalization, optimization, evaluation |
| Deep learning | Vectors and matrices; basic machine learning | Neural networks, gradients, representation learning |
| Generative AI | Machine learning and probability; Python for experiments | Transformers, embeddings, language modeling, diffusion |
| AI applications | Familiarity with the domain and data | Human-computer interaction, workflows, product design |
| AI evaluation and governance | Basic understanding of the system being evaluated | Risk, fairness, privacy, security, monitoring |

## A practical order

1. Learn enough Python to read and modify a small program.
2. Practice with tables, plots, and descriptive statistics.
3. Learn the ideas of training data, test data, prediction, and error.
4. Study basic machine learning before neural networks.
5. Add linear algebra and calculus as you need to understand model internals.
6. Study evaluation, privacy, fairness, and security alongside technical work.

## Selected learning resources

- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — free practical modules with exercises.
- [Mathematics for Machine Learning](https://mml-book.github.io/) — a free textbook connecting linear algebra, calculus, probability, and optimization to ML.
- [Kaggle Learn](https://www.kaggle.com/learn) — short, hands-on courses in Python, data, and machine learning.
- [Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/) — a deeper statistical treatment; best after probability and linear algebra.
