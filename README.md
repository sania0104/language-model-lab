# Language Model Lab

Implementations by Sania Hassan Khan, developed in LUMS CS5302 coursework: low-rank adaptation, decoder Transformers, character-level GPT, byte-pair encoding, and NumPy Skip-gram with negative sampling.

## Recorded experiments

| Experiment | Saved original result |
|---|---|
| GPT-Neo-125M LoRA | 589,824 trainable adapter parameters versus 125,198,592 base parameters (99.53% reduction) |
| Character GPT | 10.79M parameters; validation loss 1.56396 at step 2,500 |

These are recorded coursework outputs, not newly reproduced benchmarks. Parameter reduction is not an accuracy or speed claim.

## Explore

- `notebooks/lora.ipynb`: low-rank layers, merged/unmerged equivalence, attention projection adapters.
- `notebooks/nanogpt.ipynb`: character tokenization, masked self-attention, residual blocks, generation.
- `notebooks/transformer.ipynb`: decoder Transformer experiment.
- `notebooks/bpe.ipynb`: merge training and tokenization.
- `notebooks/word2vec.ipynb`: NumPy SGNS and embedding analysis.

## Run

Create a Python environment, install `requirements.txt`, and launch `jupyter lab`. These are research notebooks: review each notebook's dataset and path cells before running. Replace original local/Colab paths with your own dataset paths. Model weights and corpora are not bundled; Hugging Face and embedding downloads require internet and sufficient memory. GPU execution is recommended for training. The original training runs have not been repeated for this portfolio export.

## Provenance

Individual student implementations within course-provided scaffolding. The NanoGPT notebook explicitly credits Andrej Karpathy's nanoGPT (https://github.com/karpathy/nanoGPT). This export removes assignment prose, embedded teaching images, execution outputs, and machine metadata. It does not claim that all scaffolding or the underlying architectures are original research. No new license is applied to third-party/course material.
