# Environment check (2026-12-11)

Verified on an Alibaba Cloud ECS instance:

| Item | Value |
|---|---|
| Host | Alibaba Cloud Linux 4, KVM full VM |
| CPU / RAM | 8 vCPU / 14 GiB |
| Disk | 40 GB (34 GB free at setup) |
| Docker | 24.0.9 |
| Bubblewrap | 0.12.0 (`bwrap --dev-bind / / true` OK) |
| Python | 3.12.16 (via `uv`) |
| `iclayout-bench` | 0.9.1 |
| EDA image | `docker.io/lizhangmai/iclayout-bench-tools:v0.9.1` (ID `ff296f1373b8`, label `org.iclayout.eda=open`) |
| Dataset | 639 files, 27 MB (`data.parquet` + `tasks/`) |
| Evaluator doctor | `Host prerequisites OK` |

## Network workarounds used in this environment

- **Docker Hub blocked**: pulled the EDA image through `dockerproxy.net` and
  tagged it as `docker.io/lizhangmai/iclayout-bench-tools:v0.9.1`.
- **Hugging Face blocked**: `HF_ENDPOINT=https://hf-mirror.com` worked; the
  dataset was also uploaded from the local download to avoid flaky transfers.
- **GitHub git pack fetch failed** (`Empty reply from server` for FreePDK45):
  downloaded the pinned commit tarball from
  `https://codeload.github.com/rjordans/freepdk45-open-pdks/tar.gz/<commit>`
  and extracted it into the framework cache:
  `~/.cache/iclayout-bench/pdks/git/7ee50718d2af1bb8/784b1a...`.

## Claude Code harness notes

- Claude Code **2.1.277** was used; the framework rejects root for
  `--permission-mode bypassPermissions`, so the participant runs as the
  non-root user `agent`.
- On this host, Claude Code 2.1.277/2.1.341 failed to start the MCP server
  inside the framework's Bubblewrap environment (`posix_spawn 'stdio'`).
  The local framework was patched to launch the CLI without Bubblewrap while
  keeping the MCP relay and the independently evaluated Docker toolchain.
  This is a local compatibility deviation, not upstream behavior.