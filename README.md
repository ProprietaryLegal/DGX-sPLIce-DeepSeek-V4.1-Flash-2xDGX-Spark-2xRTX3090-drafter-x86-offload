# DGX sPLIce: DeepSeek-V4.1-Flash on 2x DGX Spark + 2x RTX 3090 drafter, x86 offload

![DGX sPLIce, a build for an October model, superseded by the DGX Megaspeed Honeypot](docs/img/banner.png)

> **Retired November 5, 2026.** For DeepSeek-V4.1-Flash-1214 on two DGX Sparks, see [DGX Megaspeed Honeypot](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2) ([weights](https://huggingface.co/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2)).

[![proprietarylegal.ai](https://img.shields.io/badge/proprietarylegal.ai-website-0B3D91)](https://proprietarylegal.ai) [![PLI Labs](https://img.shields.io/badge/PLI%20Labs-research-1F6FEB)](https://proprietarylegal.ai/labs.html) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-card-FFD21E)](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-2xDGX-Spark-x86-offload) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE) [![Hardware: 2x DGX Spark + x86](https://img.shields.io/badge/hardware-2x%20DGX%20Spark%20%2B%20x86%20offload-76B900)](#requirements) [![Raw data: runs/](https://img.shields.io/badge/raw%20data-runs%2F-555555)](runs/)

Built by **Nick Mermiges, Esq.**, founder of [PLI Labs](https://proprietarylegal.ai/labs.html) · [proprietarylegal.ai](https://proprietarylegal.ai)

DGX sPLIce ran DeepSeek-V4.1-Flash-1017 (EXL3, 2.75 bpw) with vLLM across two NVIDIA DGX Sparks.
An x86 machine held the Engram tables in RAM, served their rows over RDMA and ran the DSpark drafter on two RTX 3090s.
That freed space on the Sparks for a KV cache of 1,934,490 tokens. The persistent cache could reload a long prompt after a restart.
This release includes its measurements and launcher only.

**Before installing.** The stock startup checks need a promotion record and a compiled library absent from this archive. The transfer scripts and sampled drafter also need files outside the release. See [what to bring](docs/install.md#what-the-archive-requires) before using the commands.

PLI Labs retired DGX sPLIce on November 5, 2026. This archive includes the serving code, the sparkDash port and its raw result file.
The persistent cache implementation, the other benchmark ports and their raw runs were never published here.
The llama-benchy and tool-eval-bench runs used the public tools. Their tables are in the [original record](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload/blob/f1cb5bf1d4552c63edad348399f5e334f9c93cb0/README.md#tool-eval-bench-301).
See [CONTRIBUTING.md](CONTRIBUTING.md) to report a result or contribute a change.

**Hugging Face:** [card](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-2xDGX-Spark-x86-offload) ·
[served weights](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-LegalWeighted-DGX-Spark) ·
[collection](https://huggingface.co/collections/ProprietaryLegal/deepseek-v41-flash-on-two-dgx-sparks)
· **Research archive:** [dsv41-offload](https://github.com/ProprietaryLegal/dsv41-offload) (October 27 snapshot)

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

## Quality

The [October test results](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload/blob/f1cb5bf1d4552c63edad348399f5e334f9c93cb0/README.md#quality) include the methods and the limits of each test.
For the individual runs and the available result files, see [measurements](docs/measurements.md).

In tool-eval-bench 3.0.1 we ran Hard Mode at max and high effort. TEB's safety
gate flags scenario TC-92 (tenant isolation with same-named resources) in both runs, and TC-98 (multi-hop prompt
injection) at high; PILCOTHINK's post carries the same TC-92 warning.

## Known issues

**Forced tool calls can return HTTP 500 on vLLM's DeepSeek V4.1 tool path.** Seen on vLLM 0.31.1.dev0 (the v5 image)
with `--tool-call-parser deepseek_v41` and the default structured-outputs backend. Status: fixed in our production on
2026-10-31 with `--structured-outputs-config.backend xgrammar`. After the restart, forced (`required`) and named tool
calls and strict tools in `auto` mode work, a `pattern` + `maxLength` schema gets the expected HTTP 400, greedy output is
identical to before (6 prompts, 3 runs each), and a 15-minute health watch passed. The launch file in this repository
(`offload/launch/dsv41_tp2_offload.sh`) now sets the flag too, in the `vllm serve` arguments after `--tool-call-parser`,
exactly as the deployment did.

- **Symptom.** A request with `tool_choice: "required"` or a named function
  (`{"type": "function", "function": {"name": ...}}`) fails with HTTP 500 before any token is generated, and the engine
  keeps serving. `strict: true` tools in `auto` mode fail the same way. The serve log shows `KeyError: 'triggers'` in
  `serialize_guidance_grammar` (`vllm/v1/structured_output/backend_guidance.py`). Ordinary `auto` tool calls with
  non-strict tools are not affected.
- **Cause.** The V1 engine creates one structured-outputs backend per start, from the first structured-output request
  it sees, and keeps it until shutdown. Under the default `auto` backend, a JSON schema that xgrammar refuses and
  guidance accepts (a string `pattern` with `minLength`/`maxLength`, or an integer `multipleOf`) pins guidance. The V4.1
  tool path builds xgrammar's `deepseek_v4_1` structural tag in the newer `format` shape, and guidance's serializer
  reads only the older `structures` / `triggers` shape. If an xgrammar-valid structured request comes first instead,
  forced tool calls work until the next restart, so the failure depends on request order.
- **Workaround.** Start vLLM with `--structured-outputs-config.backend xgrammar` (or
  `--structured-outputs-config '{"backend":"xgrammar"}'`). Forced and strict tool calls then compile and keep the
  model's own DSML call format. Trade-off: JSON schemas xgrammar cannot compile, such as a `pattern` combined with
  `minLength`/`maxLength` or a `multipleOf`, get a clean HTTP 400 instead of being served by guidance.
- **Also worth knowing.** If xgrammar happened to be pinned first under `auto`, a `pattern` + `maxLength` schema compiles
  on xgrammar with its length bound dropped (a log warning, not an error). `VLLM_ENFORCE_STRICT_TOOL_CALLING=0` also
  avoids the 500, but forced calls are then generated as JSON instead of DSML, and `strict` is ignored.

Two of Elevatormusic's twelve `v41_suite` tool checks are exactly these forced-choice cases; they are the 10/12 in the October results,
measured before the fix. The same two requests have passed in production since; the suite itself was not re-run.

## Reproduce

```bash
# Set SERVER_URL to the server root (including scheme and port, without /v1), MODEL_ID to its served ID and TOKENIZER to the tokenizer path or Hub ID.
# MiaAI's sparkDash protocol (decode 1-4 streams, prefill 4K-256K), plus our deep-context and short-behind-long tests
python3 -I tools/sparkbench.py --url "${SERVER_URL:?Set SERVER_URL to the head node URL}" --out runs/my-sparks.json --reps 3 \
    --suites prose-t0,code-t0,structured-t0,prose-t07-think,prose-t1-think,prefill \
    --deep 32768:1,32768:4,131072:1 --interference 2
# our own cells (T=1, thinking on, 512 tokens, synthetic records) and a MiaAI-conditions profile
python3 -I tools/bench.py plan --profile all
python3 -I tools/bench.py run --profile all --url "${SERVER_URL:?Set SERVER_URL to the head node URL}" --exact-size \
    --label my-sparks --note "clock 2300, commit ..." --out runs/my-sparks-bench.json
# llama-benchy 0.4.0 (PyPI), the three tables in the October results; --tokenizer is the model's tokenizer (a local copy or HF id)
pip install llama-benchy==0.4.0
llama-benchy --base-url "${SERVER_URL:?Set SERVER_URL to the head node URL}/v1" --model "${MODEL_ID:?Set MODEL_ID}" --tokenizer "${TOKENIZER:?Set TOKENIZER}" --runs 3 \
    --pp 2048 --tg 32 --depth 0 4096 8192 16384 32768 65536 131072 --latency-mode generation --no-cache
llama-benchy --base-url "$SERVER_URL/v1" --model "$MODEL_ID" --tokenizer "$TOKENIZER" --runs 3 --pp 2048 --tg 128 --depth 0 4096 8192 --concurrency 1 2 4 --latency-mode generation --no-cache
llama-benchy --base-url "$SERVER_URL/v1" --model "$MODEL_ID" --tokenizer "$TOKENIZER" --runs 3 --pp 2048 --tg 128 1024 --depth 0 1024 4096
# tool-eval-bench 3.0.1.dev7 (SeraphimSerapis/tool-eval-bench, main at 887b537), Hard Mode; then the same with "high"
python3 -m tool_eval_bench run --base-url "${SERVER_URL:?Set SERVER_URL to the head node URL}" --model "${MODEL_ID:?Set MODEL_ID}" --backend vllm --hardmode \
    --seed 42 --temperature 0 --parallel 4 --timeout 1800 --json-file teb-max.json --backend-kwargs \
    '{"chat_template_kwargs":{"enable_thinking":true,"thinking":true,"thinking_mode":"enabled","reasoning_effort":"max"},"reasoning_effort":"max"}'
```

Our two tools, `sparkbench.py` and `bench.py`, use only the Python standard library and talk to any OpenAI-compatible
server. Lock the GPU clock first
(`sudo nvidia-smi -lgc 0,2300` on both Sparks) and record it with the result; `tools/node_watch.py` logs clocks,
temperatures and free memory during a run. Our llama-benchy and tool-eval-bench runs went through a local proxy that
gave every request a fresh `cache_salt` and a unique first line; without one, turn the server's prefix cache off to
measure on the same basis. GitHub requires sign-in to [submit a performance report](https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload/issues/new?template=performance_report.yml). The [form](.github/ISSUE_TEMPLATE/performance_report.yml) is public.

## Server limits and memory

What the shipped configuration admits, and the memory it leaves free. The values are set in [serve.sh](serve.sh) and
[dsv41.env](dsv41.env); the pool size is the engine's own log line.

| Limit | Value | Set by |
|-|-|-|
| longest request (`MAX_LEN`) | 327,680 tokens | `PROD_MAX_LEN` in `dsv41.env` |
| concurrent streams (`MAX_SEQS`) | 4 | `serve.sh` |
| prefill chunk (`MAX_BATCH`) | 8,192 tokens per step | `serve.sh` |
| GPU memory utilization (`UTIL`) | 0.86; only gates the startup check, because the KV pool is set in bytes | `serve.sh` |
| KV pool | 6 GiB per rank (`PROD_KV_BYTES=6442450944`), 46,603 blocks | `dsv41.env` |
| admissible KV tokens | **1,934,490**: four requests at the full 327,680 tokens fit (1,310,720) | engine log, `a0006fc` and `ebc29ed8` |
| speculative decoding | DSpark on the x86 drafter, sampled drafting, fixed window of 5 tokens | `serve.sh`, `dsv41.env` (`PROD_PP4`) |
| lowest free memory seen | 6.3 GB `MemAvailable` on each Spark, during the 2026-10-30 prefix-tier test window | [measurements](docs/measurements.md#persistent-prefix-tier-2026-10-30-and-2026-10-31-production-ebc29ed8) |
| free memory, 150K + three 32K prompts at once | at least 5.6 GiB on each Spark (`a0006fc`, 2026-10-28) | [capacity](docs/measurements.md#capacity-engine-log) |

Without the x86 drafter the KV pool has to go back to 3.75 GiB per rank (989,460 tokens): the local drafter has not been
tested with more, and `serve.sh` refuses the combination.

## Where the prefill time goes

A kernel census of a cold 31,633-token prompt (four prefill chunks of up to 8,192 tokens) on 2026-10-31: production
`ebc29ed8` restarted with vLLM's torch profiler configured and nothing else changed, 2,300 MHz cap, 3 profiled requests
and 3 unprofiled controls. The profiler records events and launches no kernel; profiled requests' first output matched
their controls'. Control time to first token 12.32 s, profiled 12.33 s: the profiler added 0.08 %.

| Kernel group | ms, mean of the two ranks | Share of the time to first token |
|-|-|-|
| MoE experts | 5,852 | 47.5 % |
| norms and elementwise | 2,094 | 17.0 % |
| attention (prefill) | 1,614 | 13.1 % |
| dense GEMM | 1,604 | 13.0 % |
| all-reduce | 790 | 6.4 % |
| all-reduce wait | 142 | 1.1 % |
| EXL3 GEMM | 93 | 0.8 % |
| every other line (host, device and drafter waits, sampler, rest) | | 0.6 % or less each |

Reading the routed experts dominates prefill, as it dominates decode. Waiting on the x86 drafter costs prefill about
3 ms. A 150K census was attempted in the same window, but its traces did not cover every prefill chunk, so it is not
published.
Per-chunk timelines: [docs/measurements.md](docs/measurements.md#where-the-prefill-time-goes-2026-10-31-census-cold-32k).

## Architecture

```
                       +---------------------- x86 offload host ----------------------+
                       |  Engram server: layer 1 + 14 tables in RAM (~189 GiB)        |
                       |  DSpark drafter: 3 layers + Markov head, EXL3, TP2 on an     |
                       |  NVLinked RTX 3090 pair (sampled drafting, window 5)         |
                       +------------+------------------------------+------------------+
                                    | 40 Gb/s RoCE v2              | 40 Gb/s RoCE v2
                                    | (Engram rows, draft rounds)  |
   clients --HTTP :8000-->  +-------+---------+   200 Gb/s   +-----+-----------+
   (OpenAI API)             | DGX Spark  rank0| <==CX-7==>   | DGX Spark rank1 |
                            | vLLM API, TP2   |   NCCL TP    | TP2             |
                            | target 40 layers, KV 6 GiB, persistent prefix tier |
                            +-----------------+              +-----------------+
```

| Piece | Where | What it does | Code |
|-|-|-|-|
| target model | both Sparks, TP2 | verifies drafts, samples, generates | [serve.sh](serve.sh), [dsv41.env](dsv41.env), `offload/upstream_all/` |
| Engram tables | x86 RAM, RDMA | Engram rows for prompt and decode; local NVMe reader kept as exact fallback | `offload/engram/`, `offload/transport/` |
| DSpark drafter | x86 RTX 3090 pair | 5 drafted tokens per round, sent back over RDMA | `offload/dspark/worker/`, `offload/pp4_prod/` |
| async round proxy | CPU process on rank 0 | runs the remote round off the engine thread; watchdog and bounded respawn | `offload/dspark/spark/`, `offload/promote/async-tp2/` |
| KV page packing | both Sparks | packs KV pages at the 327,680 limit | `offload/kvpack/`, `offload/promote/k1/` |
| persistent prefix tier | Spark NVMe | requests opt in by namespace, untagged requests are never stored | launcher only in `offload/prefixstore/production/` ([why](docs/publication.md#prefix-tier-code)) |

If the x86 host is down, Engram reads fall back to the Sparks' local disk and drafting fails closed to target-only
rounds: the API keeps serving, slower. [docs/architecture.md](docs/architecture.md) explains each piece, the failure
paths and the measured effect of each.

## Requirements

| Item | Tested configuration |
|-|-|
| serving nodes | 2 x NVIDIA DGX Spark (GB10, 121 GiB unified memory), direct ConnectX-7 200 Gb/s link |
| offload host | x86 AMD EPYC 7302P (16 cores). The Engram tables take about 190 GiB |
| host links | ConnectX-5 Ex, one 40 Gb/s DAC per Spark, MTU 9000, RoCE v2 |
| drafter GPUs | 2 x RTX 3090 24 GB with an NVLink bridge (one card also works), 325 W cap |
| image | `ghcr.io/henryous/deepseek-v41-1017-dgx-spark:v5` (vLLM 0.31.1.dev0+g6e517b15, linux/arm64, `sha256:8fc2c99a3562...8309e4`), unmodified; our overlays are mounted at start |
| launcher | [sudoingX/dgx-spark-deepseek-v41](https://github.com/sudoingX/dgx-spark-deepseek-v41) at `cc59c36` ([our fork](https://github.com/ProprietaryLegal/dgx-spark-deepseek-v41)) |
| weights | [HeNryous 2.75 bpw](https://huggingface.co/HeNryous/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-DGX-Spark) rev `86f85253`, or the [legal-weighted allocation](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-LegalWeighted-DGX-Spark) of it that we served (same size and format), plus DeepSeek's two Engram shards |
| tools | Python 3.10+ (stdlib only for `tools/`), Docker with the NVIDIA runtime, key-based ssh between the nodes |

The earlier two-Spark setup without an x86 host used a separate configuration. See [the earlier local setup](docs/install.md#a-plain-two-spark-serve) for the 3.75 GiB per rank limit.

## Full build

What the published numbers ran on, with links to the available files:

| Piece | What we run | Where |
|-|-|-|
| launch scripts and configuration | `start.sh` -> `serve.sh` (both Sparks), `stop.sh`, `status.sh`, `logs.sh`, all set by `dsv41.env` | [start.sh](start.sh), [serve.sh](serve.sh), [dsv41.env](dsv41.env) |
| x86 host services | Engram server and TP2 drafter worker, systemd user units | [dsv41-engram.prod.service](offload/engram/server/dsv41-engram.prod.service), [dsv41-dspark-worker-tp2.prod.service](offload/dspark/worker/dsv41-dspark-worker-tp2.prod.service) |
| base image | `ghcr.io/henryous/deepseek-v41-1017-dgx-spark:v5`, `sha256:8fc2c99a3562e99d81d2a05b8345d12726def0a027410d14d0eb0763de8309e4` (linux/arm64), unmodified | [docs/install.md](docs/install.md#2-the-image-both-sparks) |
| overlays (content-addressed stages, every file sha256-pinned) | upstream patch set `e7e8e3f2dd57`, sampled drafting (PP4) `22897accecef`, KV page packing `559c5867ba42`, remote Engram reader, remote drafter client and async proxy | [offload/upstream_all/MANIFEST.json](offload/upstream_all/MANIFEST.json), [offload/pp4_prod/MANIFEST.json](offload/pp4_prod/MANIFEST.json), [offload/kvpack/MANIFEST.json](offload/kvpack/MANIFEST.json), [offload/engram/spark/stage_overlay.sh](offload/engram/spark/stage_overlay.sh), [offload/dspark/spark/stage_overlay.sh](offload/dspark/spark/stage_overlay.sh) |
| launcher | sudoingX's recipe at `cc59c36` plus [recipe-servedir.patch](recipe-servedir.patch) | [sudoingX/dgx-spark-deepseek-v41](https://github.com/sudoingX/dgx-spark-deepseek-v41) |
| served weights | the legal-weighted allocation of HeNryous's 2.75 bpw build (same size and format); `download.sh` fetches HeNryous's baseline at `86f85253` | [ProprietaryLegal ...-LegalWeighted-DGX-Spark](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-LegalWeighted-DGX-Spark), [HeNryous 2.75 bpw](https://huggingface.co/HeNryous/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-DGX-Spark), [download.sh](download.sh) |
| Engram tables | DeepSeek's two Engram shards at `1bae0e10` | [deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017), [download.sh](download.sh) |
| drafter weights | the checkpoint's own DSpark layers, extracted byte for byte (4,755 tensors) for the x86 host. See [transfer requirements](docs/install.md#what-the-archive-requires) | [offload/dspark/TRANSFER.md](offload/dspark/TRANSFER.md), [offload/dspark/TENSORS.md](offload/dspark/TENSORS.md) |
| step by step | cabling, image, launcher, weights, x86 services, `dsv41.env`, first start, checks | [docs/install.md](docs/install.md) |

The persistent prefix tier's code is not published ([why](docs/publication.md#prefix-tier-code)); without it
the launcher prints `MATTER OFF (config-missing)` and skips that tier.

## Quick start

These are the steps used for the deployment. [Check the prerequisites](docs/install.md#what-the-archive-requires) first. The [guide](docs/install.md) covers cabling, the image, the launcher, the weights, the x86 services and the startup checks.

1. Pull the image on both Sparks and check its digest; clone the launcher at `cc59c36` on the head.
2. On both Sparks, use `download.sh` for the HeNryous baseline and the two Engram shards. The served legal-weighted pack is a separate download.
3. Copy the drafter layers and the two Engram shards from the same checkpoint to the x86 host
   ([offload/dspark/TRANSFER.md](offload/dspark/TRANSFER.md)); build and start the Engram server and the drafter worker.
4. Edit [dsv41.env](dsv41.env) for your node names, fabric interface, model path and link addresses.
5. With the required files in place, run `./start.sh`, then `./status.sh` on the head Spark. Measure with the commands under [Reproduce](#reproduce).

`tools/bench.py` and `tools/sparkbench.py` use synthetic or lab prompts, a fresh salt per request, and
store token counts and timings, never generated text.

## Repository layout

| Path | What it is |
|-|-|
| `start.sh`, `stop.sh`, `status.sh`, `serve.sh`, `dsv41.env` | the production launcher and its configuration |
| `tools/` | `sparkbench.py` (sparkDash protocol), `bench.py` (our cells and a MiaAI-conditions profile), `node_watch.py`, `fake_server.py` and tests |
| `offload/` | deployment components: Engram, transport, drafter, async proxy, KV packing, upstream patches; the prefix tier's launcher glue |
| `bench.py`, `quality.py`, `functest.py`, `verify_hashes.py` | older single-stream bench, output and function checks, baseline hash checks. The [benchmark inputs](https://github.com/ProprietaryLegal/dsv41-offload#what-is-not-here-data-boundary) are separate. |
| `docs/` | [install](docs/install.md), [measurements](docs/measurements.md), [comparison](docs/comparison.md), [architecture](docs/architecture.md), [operations](docs/operations.md), [publication](docs/publication.md), [Legora BAR](docs/legora-bar.md) |
| `runs/` | the sparkDash JSON file and its run conditions |
| `legora-bar/` | the Legora BAR public-case harness, grading pack, verdicts, output and transcript ([docs/legora-bar.md](docs/legora-bar.md)) |
| `.publication/SOURCE.json` | what this tree was exported from and what was removed or rewritten for publication |

## Tests

```bash
python3 -I -m unittest discover -s tools/tests -v                                    # bench.py and sparkbench.py, CPU only, ~10 s
PYTHONPATH=offload/dspark/spark python3 -B -m pytest -q offload/dspark/spark/tests     # async proxy and remote drafter client
```

Some component suites need the serving image’s Python packages. The [publication notes](docs/publication.md) cover the shipped overlay files. The [install guide](docs/install.md#what-the-archive-requires) lists the external files that the startup checks require.

## Related repositories

This archive records the retired DGX sPLIce deployment. The component repositories below preserve earlier tests and implementations.

| Repository | What it holds |
|-|-|
| [dsv41-offload](https://github.com/ProprietaryLegal/dsv41-offload) | the research archive: October 27 snapshot and experiment branches |
| [dsv41-remote-engram-rdma](https://github.com/ProprietaryLegal/dsv41-remote-engram-rdma), [ofl-rdma-transport](https://github.com/ProprietaryLegal/ofl-rdma-transport) | the Engram server and its RDMA transport |
| [dsv41-remote-dspark-drafter-3090](https://github.com/ProprietaryLegal/dsv41-remote-dspark-drafter-3090), [dsv41-dspark-drafter-tp2-nvlink](https://github.com/ProprietaryLegal/dsv41-dspark-drafter-tp2-nvlink) | the one-card and two-card drafter workers |
| [dsv41-async-hostflag-handoff](https://github.com/ProprietaryLegal/dsv41-async-hostflag-handoff) | the async round proxy |
| [dsv41-sampled-drafting](https://github.com/ProprietaryLegal/dsv41-sampled-drafting) | the sampled drafter installed on October 29 |
| [dsv41-spark-offload-findings](https://github.com/ProprietaryLegal/dsv41-spark-offload-findings), [progress report](https://github.com/ProprietaryLegal/deepseek-v41-flash-2x-dgx-spark-progress) | October results, failures and limits |
| [dsv41-kv-page-packing-1m](https://github.com/ProprietaryLegal/dsv41-kv-page-packing-1m) | KV page packing |
| [dsv41-native-1017-drafter-sm86](https://github.com/ProprietaryLegal/dsv41-native-1017-drafter-sm86), [dsv41-exact-acceptance-ceiling](https://github.com/ProprietaryLegal/dsv41-exact-acceptance-ceiling) | research only, not serving |
| [dsv41-longctx-bench-tools](https://github.com/ProprietaryLegal/dsv41-longctx-bench-tools), [dsv41-window-harness](https://github.com/ProprietaryLegal/dsv41-window-harness) | earlier measurement tools |
| [deepseek-v41-1017-dgx-spark](https://github.com/ProprietaryLegal/deepseek-v41-1017-dgx-spark), [dgx-spark-deepseek-v41](https://github.com/ProprietaryLegal/dgx-spark-deepseek-v41) | our forks of the HeNryous image and the sudoingX launcher |
| [Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017) | a separate build of the same model on 8x V100-SXM2-32GB (PP2 x TP4); its numbers are on its own page |

## Credits and licence

DGX sPLIce stands on other people's work: DeepSeek's model, DSpark drafter and Engram; HeNryous's 2.75 bpw weights,
serving image and patch series; the vLLM project; turboderp's exllamav3; sudoingX's launcher, EXL3 MoE plugin, KLD tool
and panel; TensorFold and bertholomus's fork of it; MiaAI-Lab's sparkDash protocol; and the kernel donors listed in
[CREDITS.md](CREDITS.md). If you build on this repository, please credit those projects as well.

Original code is Apache-2.0 ([LICENSE](LICENSE)). Third-party code keeps its own licence; see [NOTICE](NOTICE) and
[LICENSES/](LICENSES/). No model weights are distributed here.

## Work with PLI Labs

[PLI Labs](https://proprietarylegal.ai/labs.html) is the open research arm of Proprietary Legal Intelligence. PLI builds
AI around an organization's own work product: retrieval over its documents, staged workflows, validation of every output
and attorney review before anything goes out. We ran this stack on our own hardware. If you want
private, on-prem LLM serving of your own, from choosing the hardware to the measured stack and the workflows on top, we
consult on exactly that: [proprietarylegal.ai](https://proprietarylegal.ai).
