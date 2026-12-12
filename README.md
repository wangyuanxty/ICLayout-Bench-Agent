# ICLayout-Bench-Agent

Agent workspace for **ICLayout-Bench**: benchmarking LLM agents on custom
circuit layout design, from transistor-level netlists to GDSII layouts,
evaluated with DRC/LVS, parasitic extraction and post-layout simulation.

## Resources

| Resource | Link |
|---|---|
| Paper (arXiv:2611.12982) | https://arxiv.org/abs/2611.12982 |
| Benchmark repository | https://github.com/lizhangmai/ICLayout-Bench |
| Dataset (Hugging Face) | https://huggingface.co/datasets/lizhangmai/ICLayout-Bench |
| Project page | https://lizhangmai.github.io/ICLayout-Bench |

## Repository layout

```text
.
├── README.md
├── .gitignore
├── .claude/                # local Claude Code project settings
├── data/                   # downloaded dataset (not tracked)
├── references/             # paper PDF (not tracked)
├── ICLayout-Bench/         # upstream benchmark clone (not tracked)
├── test/                   # environment checks and evaluator smoke tests
└── experiments/            # model runs and scored artifacts
```

The dataset, the paper PDF and the upstream benchmark checkout are
third-party materials with their own licenses. They are intentionally **not
tracked** in this repository; fetch them with the commands below.

## Results

| Run | Tasks | Harness / model / effort | Score | Outcome |
|---|---|---|---|---|
| [20261211-nand2-claude-deepseek-flash-medium](experiments/20261211-nand2-claude-deepseek-flash-medium/) | `NAND2_X1` | Claude Code / `deepseek-flash` / medium | **86.92** | pass |
| [20261211-bare-agent-sweep6-claude-deepseek-flash-medium](experiments/20261211-bare-agent-sweep6-claude-deepseek-flash-medium/) | 6 public tasks | Claude Code / `deepseek-flash` / medium | mean **41.84** (5 scored) | 4 pass, 1 fail, 1 error |

See [experiments/](experiments/) for scored artifacts and [test/](test/) for
environment and evaluator smoke-test evidence.

## Fetch third-party materials

```bash
# Upstream benchmark framework (MIT)
git clone https://github.com/lizhangmai/ICLayout-Bench.git

# Public dataset (92 tasks)
hf download lizhangmai/ICLayout-Bench --repo-type dataset --local-dir data

# Paper
mkdir -p references
curl -L -o references/ICLayout-Bench-2611.12982.pdf \
  https://arxiv.org/pdf/2611.12982
```

## Environment

Local evaluation requires **Linux x86-64**, **Docker**, **Bubblewrap**, and
**Python 3.12+**. The framework's open EDA image is
`docker.io/lizhangmai/iclayout-bench-tools`.

### Verified remote setup (Alibaba Cloud Linux 4, KVM VM)

```bash
dnf install -y git bubblewrap docker
systemctl enable --now docker

# Python 3.12 (distro ships 3.11 only)
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv python install 3.12

git clone https://github.com/lizhangmai/ICLayout-Bench.git
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python iclayout-bench

docker pull docker.io/lizhangmai/iclayout-bench-tools:latest
.venv/bin/python -m benchmarking.eda doctor
```

If Docker Hub is unreachable, configure a registry mirror in
`/etc/docker/daemon.json` and restart Docker:

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me"
  ]
}
```

For Hugging Face access from mainland China, set
`HF_ENDPOINT=https://hf-mirror.com`.

> Container-based GPU rental platforms (AutoDL/SeetaCloud and similar) cannot
> run this framework: they block user namespaces and Docker-in-Docker, while
> the framework requires Bubblewrap isolation and Docker-hosted EDA backends.

## Quick start

```bash
# Inspect a task without a model
.venv/bin/python -m benchmarking.evaluation task \
  data/tasks/freepdk45/nangate45-pdk/cases/NAND2_X1/case.toml

# Minimum experiment (requires an authenticated harness CLI, e.g. Codex)
.venv/bin/python -m benchmarking.run \
  --config experiment.toml --case NAND2_X1 --dry-run
```

See the upstream `docs/running.md` for experiment configuration and
`docs/tools.md` for EDA backends.

## Citation

```bibtex
@misc{li2026iclayoutbench,
  title  = {ICLayout-Bench: Benchmarking LLM Agents for Custom Circuit Layout Design},
  author = {Li, Zhangmai and Ma, Tianrui and Weng, Zheng and Zou, Mo and Du, Zidong
            and Hao, Yifan and Zhao, Yongwei and Li, Wei and Li, Jing and Guo, Qi
            and Chen, Yunji},
  year   = {2026},
  eprint = {2611.12982},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AR},
  url    = {https://arxiv.org/abs/2611.12982}
}
```