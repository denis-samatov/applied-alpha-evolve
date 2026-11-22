# Applied AlphaEvolve 🧬

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

*Next-Gen LLMs track project, AIRI Summer School 2025*

A historical comparison of three LLM-driven evolutionary systems — OpenAlpha_Evolve,
OpenEvolve and the closed-source MetaEvolve — on circle packing, with Google's AlphaEvolve
as a reported reference. Only the vendored OpenEvolve implementation is executable here;
matched-budget scientific superiority is not independently established by this repository.

<p align="center">
  <a href="report.pdf"><img alt="Study report" src="https://img.shields.io/badge/Study%20report-0F766E?style=for-the-badge" height="32"></a>
  <a href="slides.pdf"><img alt="Talk slides" src="https://img.shields.io/badge/Talk%20slides-1D4ED8?style=for-the-badge" height="32"></a>
  <a href="docs/experiment_acceptance.md"><img alt="Reproduction checklist" src="https://img.shields.io/badge/Reproduction%20checklist-6D28D9?style=for-the-badge" height="32"></a>
</p>

<details>
<summary>Inspect the comparison or reproduce the software path</summary>

For the historical comparison, start with the report’s circle-packing setup and check which framework produced each result. For a fresh run, use the vendored [OpenEvolve example](open_evolve/README.md) and report the model, budget, and seed. The [acceptance checklist](docs/experiment_acceptance.md) describes what a comparable rerun needs.

</details>

## About the project

Recent advances in automated solution search — exemplified by Google's
[AlphaEvolve framework](https://arxiv.org/pdf/2506.13131) — highlight the effectiveness
of combining large language models with evolutionary search to solve hard optimization
problems. AlphaEvolve sets a new standard in this space by pairing model-based candidate
generation with rigorous evaluation. In this study, we run a comparative analysis of
three evolutionary systems — OpenAlpha_Evolve, OpenEvolve, and the closed-source
MetaEvolve — on a circle-packing optimization task, using AlphaEvolve as the reference
benchmark. The analysis covers both framework architecture and the effect of different
LLMs. We also add logging and visualization tooling to better understand the
evolutionary process and how different models behave. The included report states that
MetaEvolve, using Qwen models, achieved the best solution quality among the open
frameworks studied (sum of radii = 2.6238), below the AlphaEvolve reference (2.635).
This work lays a foundation for further research into LLM-driven evolutionary
algorithms for optimization.

## Execution boundary

Evaluation is **disabled by default** before importing evaluator plugins or running candidates.
This repository does not provide an OS sandbox. Unreviewed or LLM-generated code must run in an
externally provisioned no-network/no-secret sandbox with memory/disk/CPU limits and read-only
source inputs. Timeouts, threads, subprocesses and Docker's mere presence do not prove isolation.
Only for individually reviewed trusted local code, or from inside that qualified sandbox, set:

```bash
export OPENEVOLVE_ALLOW_UNSANDBOXED_EXECUTION=1
```

This acknowledges host-user execution rights; it does not create isolation. Keep it unset during
ordinary inspection/configuration work. Tests acknowledge only repository-authored scratch
fixtures; explicit negative tests remove the flag and verify no marker/plugin code runs.
Historical comparative report values were not rerun with this policy or a matched-budget study.

## 📁 Frameworks studied

#### [`MetaEvolve`](meta_evolve/) (closed-source repository)

> Description and benchmark results included; code has been modified and is still
> being improved.

- Multi-Island MAP-Elites algorithm implementation
- DAG-based program execution system
- Asynchronous architecture with Redis persistence
- Quality-diversity optimization support

#### [`OpenEvolve`](open_evolve/) ([upstream repository](https://github.com/codelion/openevolve))

> Description, benchmark results, and code with our modifications included.

- Implementation of AlphaEvolve concepts from Google DeepMind
- Automated code generation and optimization
- Web interface for monitoring the evolutionary process
- Multi-provider LLM support

#### [`OpenAlpha_Evolve`](open_alpha_evolve/) ([upstream repository](https://github.com/shyamsaktawat/OpenAlpha_Evolve))

> Description and benchmark results included; not selected for further development due
> to its limitations.

- Analysis of an open implementation of AlphaEvolve concepts
- Study of its agentic architecture and modular design
- Performance and scalability evaluation
- Comparative study of different approaches to evolutionary programming

## 🎯 Objectives

1. Study the architecture and internal logic of existing AlphaEvolve implementations
   (frameworks).
2. Test the system with different LLMs — from large proprietary models to smaller
   open ones — and evaluate its robustness and adaptability. Answer the question of
   whether this approach is viable for open-source solutions.
3. Identify possible improvements:
   - **Conceptual**: better mutation strategies, task-adapted metrics.
   - **Visual**: clearer visualization of the evolutionary process.
   - **Technical**: richer logging, solution-trajectory tracking.

## 🛠️ Tech stack

### Core technologies
- **Python 3.9+** — primary language (minimum declared by the vendored OpenEvolve package)
- **AsyncIO** — asynchronous programming
- **Redis** — high-performance state storage
- **Docker** — containerization; hostile-code isolation is not supplied or qualified here

### Frameworks and libraries
- **Pydantic** — data validation and typing
- **Loguru** — structured logging
- **NumPy** — numerical computation
- **FastAPI** — web interfaces and APIs

### LLM integrations
- **Proprietary LLMs via API** — OpenAI, Mistral, Gemini
- **Local LLMs via vLLM** — Qwen, Llama, DeepSeek

## 🚀 Running it (OpenEvolve example)

System requirements
- Python 3.9+
- Docker (optional)
- vLLM (for running models locally)

LLM API access for the configuration below
- An OpenRouter-compatible API key. The configured models and provider may incur charges.

```bash
# Clone the repository
git clone https://github.com/denis-samatov/applied-alpha-evolve.git
cd applied-alpha-evolve

# Set up OpenEvolve
cd open_evolve
pip install -e .

# Configure a credential for the OpenRouter endpoint in config_phase_1.yaml.
# Do not commit the key or paste it into a YAML file.
export OPENAI_API_KEY='<provider-api-key>'

# Run phase 1 from the open_evolve directory.
python openevolve-run.py examples/circle_packing/initial_program.py \
  examples/circle_packing/evaluator.py \
  --config examples/circle_packing/config_phase_1.yaml \
  --iterations 100
```

This command is the actual CLI path in the repository. It requires a live LLM provider; the study results in the report were not regenerated as part of the repository audit. See the [circle-packing notes](open_evolve/examples/circle_packing/README.md) for the two-phase experiment and its checkpoint dependency.

## Licensing

This repository mixes licenses:

- The root [`LICENSE`](LICENSE) (MIT) covers this project's own analysis, `report.pdf`,
  `slides.pdf`, and the `meta_evolve/` and `open_alpha_evolve/` directories (descriptions
  and benchmark results — neither vendors code from its upstream).
- [`open_evolve/`](open_evolve/) is vendored from [codelion/openevolve](https://github.com/codelion/openevolve)
  with our modifications, and is licensed under **Apache-2.0** — see
  [`open_evolve/LICENSE`](open_evolve/LICENSE). The root MIT license does not apply to this
  directory.

See [`NOTICE`](NOTICE) for the full breakdown.


[Correctness, trusted-local execution and new-study acceptance](docs/experiment_acceptance.md).
