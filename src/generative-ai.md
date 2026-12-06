# Generative AI and language models

Generative AI creates new content resembling patterns learned during training: text, code, images, audio, video, or structured outputs. A model can produce a plausible answer without knowing whether that answer is true.

## Large language models

Many large language models (LLMs) are trained to predict the next token in a sequence. A token may be a word, part of a word, or another unit. Pretraining teaches broad statistical patterns; additional training and product design shape how the model responds to instructions.

Language-model output is sampled or selected from possible continuations. This supports flexible generation, but also means that a response can be fluent, inconsistent, or fabricated.

## Transformers and attention

Transformers use attention to compute relationships among tokens or other representations. This mechanism helps models use context and can be trained efficiently in parallel. It does not by itself guarantee reasoning, factuality, or understanding.

## Other generative approaches

- **Diffusion models** learn to generate data by reversing a gradual corruption process; they are widely used for image generation.
- **Generative adversarial networks (GANs)** train a generator and discriminator in competition.
- **Variational autoencoders (VAEs)** learn probabilistic latent representations and generate from them.

## Building an application around a model

- **Prompting** provides instructions and context at inference time.
- **Fine-tuning** adapts model parameters using additional examples.
- **Embeddings** map items into vectors useful for similarity search.
- **Retrieval-augmented generation (RAG)** retrieves external material and supplies it to a model as context. Retrieval can improve grounding, but does not guarantee that the model uses sources correctly.
- **Tool use** lets an application call calculators, databases, or APIs. Tools introduce permissions and security concerns.
- **Multimodal models** process or produce more than one type of data, such as text and images.

## Prerequisites and concept connections

**Prerequisites:** Introductory ML, probability, and basic programming are helpful. Linear algebra helps with embeddings; deep-learning basics help explain training. You can still experiment with a hosted model before learning these subjects.

**Related concepts:** transformers, tokenization, attention, embeddings, pretraining, fine-tuning, diffusion, information retrieval, RAG, prompt injection, model evaluation.

## Learn more

- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — visual introduction to attention and Transformers.
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — original Transformer paper; assumes familiarity with neural networks.
- [Hugging Face Course](https://huggingface.co/learn) — free, practical lessons on Transformers and model tooling.
- [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — GPT-3 paper and evaluation discussion.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — foundational RAG paper.
- [Diffusion Models: A Practical Guide](https://huggingface.co/learn/diffusion-course) — practical course on diffusion models.
