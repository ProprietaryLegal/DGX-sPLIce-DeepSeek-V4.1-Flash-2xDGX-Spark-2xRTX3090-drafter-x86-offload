# Installing the retired DGX sPLIce build

PLI Labs retired DGX sPLIce on November 5, 2026. For DeepSeek-V4.1-Flash-1214 on two Sparks, see [DGX Megaspeed Honeypot](https://github.com/ProprietaryLegal/DGX-MegaSpeed-Honeypot-DeepSeek-V4.1-Flash-1214-EXL3-2xDGX-Spark-TP2).

## What the archive requires

These steps record the setup for DeepSeek-V4.1-Flash-1017. A fresh clone alone cannot start the measured configuration. Check these inputs before downloading the weights.

- **K1 startup record.** With the shipped `PROD_K1=1`, [start_checked.sh](../offload/promote/k1/start_checked.sh) calls [manage.py](../offload/promote/k1/manage.py) before starting either rank. It requires `logs/k1-promotion/files.json`, `S18.receipt.json`, `S18.report.md` and the saved copies of `start.sh` and `dsv41.env` in that directory. The archive omits them. The record must cover the exact current files, including any local changes. A clean checkout fails on the missing `files.json`.
- **Top-k library.** [stage.sh](../offload/upstream_all/stage.sh) requires `~/dsv41-upstream-all/pinned/dsv41_topk.so` on the head Spark. The [source and build instructions](https://github.com/ProprietaryLegal/dsv41-offload/blob/lane/upfix/offload/upfix/topk/jit_build.py) are in the research archive. The compiled library is separate. Its SHA-256 must match the [manifest](../offload/upstream_all/MANIFEST.json).
- **Sampled drafter.** The October 29 PP4 worker used a separate checkout at `76e2e21`, a reviewed Python 3.13 runtime, torch 2.12.1+cu130, extensions and a tune cache. [worker.py](../offload/pp4_prod/worker.py) describes the pins, staging and systemd override. The archive contains the Spark overlay but lacks that worker checkout, the reviewed binaries and the cache. The earlier Python 3.12 worker below cannot reproduce that run.
- **Checkpoint transfer.** [inventory_source.py](../offload/dspark/inventory_source.py) expects `CANDIDATE_MANIFEST.json` in `/srv/dsv41/legal-v2a`. The public legal-weighted pack has `RELEASE_MANIFEST.json` instead. The [copier](../offload/dspark/copy_to_x86host.py) also needs a running, idle server for its metrics checks. These steps describe a transfer from an existing deployment.

Machine names are roles. `sparkhead` is rank 0 and runs the API. `sparkworker` is rank 1. `x86host` runs the Engram server and drafter worker. Replace the example addresses in [dsv41.env](../dsv41.env) and the scripts with your own. Use the card IDs from `nvidia-smi -L` on your x86 host. For the earlier experiments see [the October runbook](../offload/RUNBOOK-offload.md).

Allow a day for the original build. Most of it was downloads (about 400 GB per Spark) and the x86 host's two copies.

## 0. What you need

| Item | Tested configuration |
|-|-|
| serving nodes | 2 x NVIDIA DGX Spark (GB10, 121 GiB unified memory), DGX OS, Docker with the NVIDIA runtime |
| Spark-to-Spark link | one QSFP cable between the ConnectX-7 ports, 200 Gb/s |
| offload host | x86_64 with about 220 GiB of RAM to spare for the Engram tables (the server's budget is 215 GiB); ours is an AMD EPYC 7302P, 16 cores, 503 GiB |
| host links | a ConnectX-5 Ex (or any RoCE v2 NIC) with one 40 Gb/s DAC to each Spark |
| drafter GPUs | 2 x RTX 3090 24 GB with an NVLink bridge (one card also works, slower); driver with CUDA 12.6 or newer |
| software on the x86 host | CUDA toolkit 12.6, `libibverbs` and its headers, `uv` (or any Python 3.12 venv tool), systemd user units |

The earlier [plain two-Spark setup](#a-plain-two-spark-serve) used different settings.

## 1. Cabling and addresses

| Link | Interface (ours) | Addresses in `dsv41.env` | Used for |
|-|-|-|-|
| sparkhead <-> sparkworker | `enp1s0f1np1`, RoCE `rocep1s0f1` and `roceP2p1s0f1` (both PCIe functions of the port) | `10.202.26.2` / `10.202.26.1`, second function `10.202.27.x` | NCCL and the plugin's RDMA ring |
| x86host <-> sparkhead | port f0 of each Spark, 40 Gb/s DAC, MTU 9000 | `10.202.28.1` (x86host) / `10.202.28.2` | Engram rows, draft rounds |
| x86host <-> sparkworker | as above | `10.202.29.1` / `10.202.29.2` | Engram rows |

Check that every link comes up with RoCE v2 (`ibv_devinfo`, and `ofl_probe` from step 5) before going further. sparkhead needs key-based ssh to
sparkworker and to x86host, under the aliases you will put in `dsv41.env` (`HEAD`, `WORKER`).

## 2. The image (both Sparks)

Production runs HeNryous's image unmodified. Pull it on both Sparks and check that the digest is the one we run:

```bash
docker pull ghcr.io/henryous/deepseek-v41-1017-dgx-spark:v5
docker image inspect --format '{{json .RepoDigests}} {{.Architecture}}' ghcr.io/henryous/deepseek-v41-1017-dgx-spark:v5
# ["ghcr.io/henryous/deepseek-v41-1017-dgx-spark@sha256:8fc2c99a3562e99d81d2a05b8345d12726def0a027410d14d0eb0763de8309e4"] arm64
```

If the tag has moved, pull by digest and tag it, because the scripts name the tag:

```bash
docker pull ghcr.io/henryous/deepseek-v41-1017-dgx-spark@sha256:8fc2c99a3562e99d81d2a05b8345d12726def0a027410d14d0eb0763de8309e4
docker tag ghcr.io/henryous/deepseek-v41-1017-dgx-spark@sha256:8fc2c99a3562e99d81d2a05b8345d12726def0a027410d14d0eb0763de8309e4 \
    ghcr.io/henryous/deepseek-v41-1017-dgx-spark:v5
```

There is no second image. Our changes are overlays: `start.sh` copies each one from this checkout into a
content-addressed folder on both nodes, checks every staged file against its pinned sha256, and the launcher
bind-mounts them read-only into the container. The overlays are `offload/upstream_all/` (the upstream patch set),
`offload/pp4_prod/` (sampled drafting), `offload/kvpack/` (KV page packing), `offload/engram/spark/` (remote Engram
reader) and `offload/dspark/spark/` (remote drafter client and async proxy). The staging scripts also check that the
image's own files are the ones each overlay was made from, so a different image is refused rather than half-patched.

## 3. Launcher and weights (Spark side)

On the head Spark, clone the archive and the launcher. The archive’s `serve.sh` uses its own [offload launcher](../offload/launch/dsv41_tp2_offload.sh) with the remote worker enabled. It reads the Markov token list from the pinned recipe checkout. The patch below sets the launch file location for the original launcher.

```bash
git clone https://github.com/ProprietaryLegal/DGX-sPLIce-DeepSeek-V4.1-Flash-2xDGX-Spark-2xRTX3090-drafter-x86-offload ~/dsv41-deploy
git clone https://github.com/sudoingX/dgx-spark-deepseek-v41 ~/dgx-spark-deepseek-v41
git -C ~/dgx-spark-deepseek-v41 checkout cc59c36
git -C ~/dgx-spark-deepseek-v41 apply ~/dsv41-deploy/recipe-servedir.patch
```

Put the same archive checkout on the worker. On **both** Sparks, run [download.sh](../download.sh) from the checkout. It downloads HeNryous's 2.75 bpw baseline at `86f85253` and DeepSeek's two Engram shards (`model-00047` and `model-00048` of `deepseek-ai/DeepSeek-V4.1-Flash-1017` at `1bae0e10`). It checks both shard sizes and expects the `hf` CLI in `~/.venvs/hfcli` or on your path. Point `/srv/dsv41/model` at the baseline. The worker needs its own copy on local NVMe; a network mount is too slow to load from.

```bash
bash download.sh                                     # about 400 GB; prints DONE with the file count and size
sudo mkdir -p /srv/dsv41 && sudo ln -sfn ~/models/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-DGX-Spark /srv/dsv41/model
python3 verify_hashes.py /srv/dsv41/model            # optional: every file's sha256 against the HF tree at the pinned revisions
```

The [legal-weighted allocation](https://huggingface.co/ProprietaryLegal/DeepSeek-V4.1-Flash-1017-EXL3-2.75bpw-LegalWeighted-DGX-Spark) was the one served. Download it separately on both Sparks and add the same two Engram files. The default `MODEL_DIR` is `/srv/dsv41/legal-v2a`. The startup check looks for `config.json` and `model-00048-of-00048.safetensors` on each node. Use `verify_hashes.py` only for the baseline. Its pins cover the original HeNryous files. The transfer tools use both fixed paths and the original candidate manifest described above.

## 4. Drafter layers and Engram tables onto the x86 host

The x86 host took these files from the same checkpoint.

- **Drafter**: the checkpoint's DSpark layers (3 layers plus the Markov head), 4,755 tensors repacked into eight
  safetensors files with their original names, shapes and dtypes (5,774,545,892 bytes), plus the config, the EXL3 plan,
  the tokenizer and the live `markov_top_tokens.json` from the Sparks' cache. No conversion is applied.
- **Engram**: DeepSeek's two Engram shards, whole, with the original index.

The [transfer procedure](../offload/dspark/TRANSFER.md) describes the original checkout.
`inventory_source.py` reads shard headers and metadata. `build_inventory.py` writes the tensor inventory. `copy_to_x86host.py` checks each range and creates `dspark/DSPARK_COPY_DONE` and `engram/ENGRAM_COPY_DONE` under `/opt/dsv41/x86host-data/`. For the Markov list, the archived launcher copies `data/dspark/markov_top_tokens.json` from the recipe to each Spark’s cache.

## 5. x86 host: the Engram server

```bash
mkdir -p "$HOME/dsv41-offload/prod/bin" "$HOME/dsv41-offload/prod/src"
cp manifest.json "$HOME/dsv41-offload/prod/src/"
make -C offload/engram/server OUT=$HOME/dsv41-offload/prod/bin          # engram_server and engram_check
make -C offload/transport OUT=$HOME/dsv41-offload/prod/bin              # libofl.so, ofl_pingpong, ofl_probe
```

Install [offload/engram/server/dsv41-engram.prod.service](../offload/engram/server/dsv41-engram.prod.service) as a
systemd user unit named `dsv41-engram.service`. Edit `--listen` to your two link addresses and start it. `--budget-gib 215` caps its RAM. Loading
the two tables takes about 70 s, with a sha256 check of each; the unit's stats file
(`~/dsv41-offload/prod/run/engram_server.stats.json`) then shows it ready, both tables verified and both listeners. [offload/engram/INTEGRATION.md](../offload/engram/INTEGRATION.md) has the checks.

## 6. x86 host: the drafter worker

The [worker environment](../offload/dspark/worker/ENV.md) describes the original one-card setup. The [TP2 staging script](../offload/dspark/worker/run/prod_tp2.sh) used that Python 3.12 environment for the earlier two-card worker. The later PP4 override used the separate runtime described [above](#what-the-archive-requires).

1. For the original worker, use CPython 3.12, torch `2.10.0+cu126` and exllamav3 1.6.0 at `151539c7` built for `sm_86`. Build `exllamav3_ext_facc` from the same commit and `offload/dspark/worker/exl3/exllamav3_facc.patch`. The environment guide uses `requirements.lock`. The two-card experiment also recorded `requirements.e.lock`.
2. On the x86 host, pin the transport in the production directory. The default pin directory belongs to the earlier worker.

   ```bash
   OFL_PIN_DST="$HOME/dsv41-offload/prod/dspark-worker/lib" \
     bash offload/dspark/worker/run/pin_ofl.sh "$HOME/dsv41-offload/prod/bin/libofl.so" offload/transport/ofl.py
   ```

3. From the controller, run `prod_tp2.sh stage <commit>` against the worker source checkout. On the x86 host, use the seven-character directory name printed by staging for `build-p2p` and `check`. Run `install-unit` there before `check`. The check requires the library hash prefix `9f11b6e8`. Point `current` at the verified directory.
4. Edit the unit's `CUDA_VISIBLE_DEVICES` to your two cards' UUIDs (`nvidia-smi -L`) and `--ofl` to x86host's head-link address. For the measured run, the PP4 override supplied the worker path, runtime, locks and sampled settings. Configure its addresses too. Then use `systemctl --user daemon-reload` and `systemctl --user enable --now dsv41-dspark-worker-tp2-prod`. The one-card unit was `dsv41-dspark-worker.prod.service`.
5. Production caps both cards at 325 W (`sudo nvidia-smi -i <ids> -pl 325`); they draw far less in normal use.

The worker checks what it loads against the copy receipt. Run `python3 offload/dspark/worker/identity.py /opt/dsv41/x86host-data/dspark`. Both values must match `VLLM_DSPARK_REMOTE_IDENTITY` and `VLLM_DSPARK_REMOTE_MARKOV_IDENTITY` in `dsv41.env`.

## 7. Spark side: transport builds and `dsv41.env`

The remote drafter client loads two small aarch64 libraries. Build them on sparkhead; `start.sh` stages them to both
nodes with the rest of the drafter overlay:

```bash
mkdir -p $HOME/dsv41-offload-prod/pinned
cd ~/dsv41-deploy/offload/transport && make OUT=$HOME/dsv41-offload-prod/pinned $HOME/dsv41-offload-prod/pinned/libofl.so
cc -O2 -Wall -shared -fPIC -o $HOME/dsv41-offload-prod/pinned/libdsv41_hostflag.so \
    ~/dsv41-deploy/offload/dspark/spark/remote_dspark/hostflag.c -lpthread
sha256sum $HOME/dsv41-offload-prod/pinned/*.so
```

[offload/dspark/spark/stage_overlay.sh](../offload/dspark/spark/stage_overlay.sh) pins the sha256 of our builds
(`OFL_SO_SHA`, `HOSTFLAG_SO_SHA`). A build with a different compiler gives different bytes; the script then refuses to
stage, and you put your own build's sha256 in those two lines.

Return to the checkout root. Then edit [dsv41.env](../dsv41.env):

| Variable | Set it to |
|-|-|
| `HEAD`, `WORKER` | your ssh aliases for the two Sparks |
| `FAB_IF`, `FAB_HCA` | the Spark-to-Spark netdev and its RoCE device (also in `serve.sh`, `NCCL_IB_HCA`, `EXL3_RDMA_DEVICES`) |
| `MODEL_DIR` | `/srv/dsv41/model`, or the legal-weighted allocation's directory |
| `OFFLOAD_DOCKER_ENV` | x86host's two link addresses in `VLLM_ENGRAM_REMOTE` |
| `OFFLOAD_DSPARK_ENV` | x86host's head-link address and port in `VLLM_DSPARK_REMOTE`, sparkhead's in `VLLM_DSPARK_REMOTE_BIND` |
| `GPU_CLOCK_CAP` | `start.sh` sets 2,150 MHz by default; every 2026-10-31 number used 2,300 (`GPU_CLOCK_CAP=2300`) |

The measured configuration used `PROD_KV_BYTES` (6 GiB per rank), `PROD_MAX_LEN` (327,680), `PROD_K1`, `PROD_UPSTREAM_ALL` and `PROD_PP4`. The saved K1 record must match the resulting settings and script bytes.

## 8. First start and checks

With the [required files](#what-the-archive-requires) in place, the Engram server ready and the drafter worker running, on sparkhead:

```bash
cd ~/dsv41-deploy
./start.sh       # checks model and image on both nodes, sets the clock cap, stages and verifies every overlay,
                 # prebuilds the JIT kernels, starts both ranks, runs the KV-packing check, sends four warm-up waves
./status.sh      # both nodes, free memory, temperature and clock, API health, key /metrics
```

The first start builds the JIT kernels and takes longer; later starts take several minutes. Then check, as
[docs/operations.md](operations.md#checks-after-a-start) lists: the engine log reports `GPU KV cache size: 1,934,490 tokens`,
the `engram_remote` lines show lookups and 0 fallbacks, `/metrics` shows speculative rounds and accepted tokens rising,
and the three `verify` scripts match the running containers to the staged bytes. Without the prefix tier's
configuration, `serve.sh` prints `MATTER OFF (config-missing)` once; that is expected in this commit.

## 9. Measure

```bash
sudo nvidia-smi -lgc 0,2300          # on both Sparks, if start.sh did not
python3 -I tools/sparkbench.py --url "${SERVER_URL:?Set the server root without /v1}" --out runs/my-sparks.json --reps 3 \
    --suites prose-t0,code-t0,structured-t0,prose-t07-think,prose-t1-think,prefill \
    --deep 32768:1,32768:4,131072:1 --interference 2
```

Compare with [runs/2026-10-31-sparkdash-protocol-ebc29ed8.json](../runs/2026-10-31-sparkdash-protocol-ebc29ed8.json)
and send yours as a performance report issue.

## A plain two-Spark serve

The original local configuration used a 3.75 GiB pool per rank (989,460 tokens) and ran the drafter on the Sparks. `serve.sh` refuses a larger pool without the remote drafter and refuses a half-enabled drafter block. The shipped settings also select K1, the upstream mounts and PP4. Removing only the offload variables leaves those checks and the promotion record in place. For the earlier configuration see the [October runbook](../offload/RUNBOOK-offload.md). The measured effects of each offload are in
[docs/measurements.md](measurements.md#configuration-history-2026-10-22-and-2026-10-23).
