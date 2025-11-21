# JanusDNA Codebase Onboarding Guide

## 1. Repository Overview
- **Purpose**: JanusDNA extends the Caduceus/HyenaDNA lineage to provide a bi-directional hybrid DNA foundation model with available pretraining checkpoints and benchmark recipes.【F:README.md†L5-L86】
- **High-level workflow**: experiments are configured through Hydra, instantiated into PyTorch Lightning modules, and executed via `train.py`/`evaluation.py`, which wrap dataset, model, and task registries while handling logging, distributed strategy, and optimizer hooks.【F:configs/config.yaml†L1-L78】【F:train.py†L1-L140】【F:evaluation.py†L1-L74】

## 2. Key Directories
- `src/models`: neural network building blocks and model registries. Hybrid Janus attention/MoE logic lives in the `janusdna` package (`janusdna/modeling_janusdna.py`). Baseline architectures and shared NN utilities are under `src/models/nn`.【F:janusdna/modeling_janusdna.py†L1-L110】【F:src/models/nn/utils.py†L1-L120】
- `src/dataloaders`: dataset registry, default collate utilities, and genomics-specific dataset implementations (Human reference genome, Genomic Benchmarks, Nucleotide Transformer, DNALongBench). The `SequenceDataset` base class wires datasets into Lightning-style loaders.【F:src/dataloaders/base.py†L1-L129】【F:src/dataloaders/datasets/hg38_dataset.py†L1-L155】
- `src/tasks`: encapsulates loss functions, metrics, encoder/decoder glue code, and TorchMetrics wrappers used during training/validation loops.【F:src/tasks/tasks.py†L1-L88】
- `configs`: Hydra configuration hierarchy (experiment presets, model/pipeline definitions, optimizer/trainer settings). The top-level `config.yaml` composes experiment defaults and logging options.【F:configs/config.yaml†L1-L78】
- `scripts`: launchers for pretraining and downstream benchmarks, mirroring the procedures described in the README for hg38 pretraining, GenomicBenchmarks, Nucleotide Transformer, and DNALongBench tasks.【F:README.md†L43-L154】

## 3. Execution Entry Points
- **Training**: `train.py` defines a `SequenceLightningModule` that instantiates datasets, encoders/decoders, and models from config objects, applies optimizer grouping hooks, and orchestrates WandB logging with retry logic.【F:train.py†L32-L153】
- **Evaluation**: `evaluation.py` mirrors the training flow but focuses on running validation/test loops and aggregating AUROC metrics across watch folders and eQTL outputs.【F:evaluation.py†L1-L96】【F:README.md†L154-L198】

## 4. Core Components to Understand First
1. **Model configuration & architecture**: review `janusdna/configuration_janusdna.py` and `modeling_janusdna.py` to understand router logits, MoE blocks, and hybrid attention pathways inherited from Mixtral/Mamba components.【F:janusdna/modeling_janusdna.py†L1-L110】
2. **Data interface**: familiarize yourself with `SequenceDataset` and dataset subclasses (e.g., `hg38_dataset.py`, `genomic_bench_dataset.py`) to see how fasta/bed intervals and benchmark datasets are loaded and tokenized.【F:src/dataloaders/base.py†L44-L128】【F:src/dataloaders/datasets/hg38_dataset.py†L1-L120】
3. **Task abstraction**: `src/tasks/tasks.py` shows how losses, metrics, and encoders/decoders are composed; understanding this is essential when adding new downstream objectives.【F:src/tasks/tasks.py†L1-L120】
4. **Hydra configs**: start from experiment files under `configs/experiment/` to see how pipelines assemble loader/dataset/task/encoder/decoder blocks. This determines what `train.py` instantiates via Hydra.【F:configs/config.yaml†L1-L78】

## 5. Recommended First Steps for New Contributors
1. **Run an existing experiment**: follow the README instructions to launch a small benchmark (e.g., GenomicBenchmarks script) to ensure your environment and configs are wired correctly.【F:README.md†L104-L146】
2. **Trace one config end-to-end**: pick a YAML in `configs/experiment/`, resolve it (`python train.py experiment=...`) with `hydra.job.chdir=false` to inspect the full resolved config, and map each section to the code paths in `src/dataloaders`, `src/models`, and `src/tasks`.
3. **Instrument logging**: inspect `src/utils/train.py` and WandB settings in `configs/config.yaml` to understand how metrics/checkpoints are persisted, especially when running on SLURM clusters via the scripts folder.【F:configs/config.yaml†L54-L78】【F:train.py†L63-L120】
4. **Add a toy dataset**: create a minimal `SequenceDataset` subclass in a scratch branch to practice registering datasets and hooking them into the task pipeline via config overrides. This exercise exposes the registries, collate mixins, and Hydra overrides you’ll use in real contributions.【F:src/dataloaders/base.py†L58-L128】【F:src/tasks/tasks.py†L1-L88】

## 6. Further Learning Resources
- Review the upstream Caduceus and HyenaDNA repositories acknowledged in the README for architectural context and pretraining strategies.【F:README.md†L199-L205】
- Study the benchmark scripts and evaluation utilities in `scripts/benchmark` and `evals/` for examples of automated AUROC aggregation and logging conventions.【F:README.md†L154-L198】
- Keep an eye on the README “Update” section for the latest checkpoint availability and architectural adjustments (e.g., appended MLP layers).【F:README.md†L9-L41】
