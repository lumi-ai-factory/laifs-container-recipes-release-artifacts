# Release notes for lumi-multitorch-u24r72f21m50t213-20261203_155213

**Release links:**
- [Release README](https://github.com/lumi-ai-factory/laifs-container-recipes-release-artifacts/blob/main/lumi-multitorch-u24r72f21m50t213-20261203_155213/lumi-multitorch-u24r72f21m50t213-20261203_155213.md)
- [GitHub release](https://github.com/lumi-ai-factory/laifs-container-recipes/releases/tag/lumi-multitorch-u24r72f21m50t213-20261203_155213)
- [Recipe changes](https://github.com/lumi-ai-factory/laifs-container-recipes/compare/lumi-multitorch-u24r72f21m50t211-20261028_090706...lumi-multitorch-u24r72f21m50t213-20261203_155213)
- [Known issues](https://github.com/lumi-ai-factory/laifs-container-recipes/issues?q=label%3Alumi-multitorch-u24r72f21m50t213-20261203_155213)

## Major updates

### PyTorch 2.13.0

- Upgraded **PyTorch from 2.11.0 to [2.13.0](https://pytorch.org/blog/pytorch-2-13-release-blog/)**, with Triton 3.7.1, and the packages built on it accordingly, including **[vLLM v0.30.0](https://github.com/vllm-project/vllm/releases/tag/v0.30.0)** and Transformers 5.26.0.

### LLM Compressor removed

- **LLM Compressor and its dependencies are removed** from the full
  image: LLM Compressor needs a newer `compressed-tensors` than the version vLLM
  pins.

## Other changes

- Ubuntu base image is **[ubuntu:noble-20261120.1](https://hub.docker.com/layers/library/ubuntu/noble-20261120.1/)**
- **New packages:**
  - ROCm profilers `rocprofiler-compute` and `rocprofiler-systems`
  - TorchCodec
  - vLLM's audio dependencies `av`, `soundfile` and `soxr` in the full image
  - Hugging Face `kernels` in the full image
  - Ray in the plus image
- Transformer Engine in the plus image is updated to **[v2.19 ROCm](https://github.com/ROCm/TransformerEngine/releases/tag/v2.19_rocm)**
- **MPI and communication updates:**
  - MPICH 5.0.1 → 5.0.2
  - aws-ofi-nccl 1.21.1 → 1.23.0
  - hwloc 2.14.0 → 2.15.0
  - OSU Micro-Benchmarks 7.5.2 → 7.5.3, now with the RCCL benchmarks
- **Telemetry is disabled:** `VLLM_NO_USAGE_STATS=1`,
  `HF_HUB_DISABLE_TELEMETRY=1` and `DO_NOT_TRACK=1` are set, so vLLM and
  Hugging Face Hub don't send usage statistics. Unset them to opt in.
- Images have OCI metadata labels.
- **Experimental:** each release has an
  [SBOM in CycloneDX format](https://github.com/lumi-ai-factory/laifs-container-recipes-release-artifacts/blob/main/lumi-multitorch-u24r72f21m50t213-20261203_155213/lumi-multitorch-full-u24r72f21m50t213-20261203_155213.cdx.json)
  and a
  [vulnerability scan report](https://github.com/lumi-ai-factory/laifs-container-recipes-release-artifacts/blob/main/lumi-multitorch-u24r72f21m50t213-20261203_155213/lumi-multitorch-u24r72f21m50t213-20261203_155213-scan.md)
  of the full image.

## Package changes

Comprehensive list of package changes comparing the following releases:

- Old: `lumi-multitorch-full-u24r72f21m50t211-20261028_090706.json`
- New: `lumi-multitorch-full-u24r72f21m50t213-20261203_155213.json`

<details>
<summary>Apt package changes: 9 added (<code>+</code>), 1 downgraded (<code>↓</code>), 95 upgraded (<code>↑</code>)</summary>

| Package | Old | | New |
|---|---|---|---|
| **Added** | | | |
| `liblzma-dev` | | `+` | `5.6.1+really5.4.5-1ubuntu0.4` |
| `libtcmalloc-minimal4t64` | | `+` | `2.15-3build1` |
| `python3-argcomplete` | | `+` | `3.1.4-1ubuntu0.1` |
| `python3-toml` | | `+` | `0.10.2-1` |
| `python3-xmltodict` | | `+` | `0.13.0-1ubuntu0.24.04.1` |
| `python3-yaml` | | `+` | `6.0.1-2build2` |
| `rocprofiler-compute` | | `+` | `3.4.0.70204-93~24.04` |
| `rocprofiler-systems` | | `+` | `1.3.0.70204-93~24.04` |
| `yq` | | `+` | `3.1.0-3` |
| **Downgraded** | | | |
| `rccl-tests` | `2.27.7.70204-93~24.04-485afdf` | `↓` | `2.27.7-7.2.4-485afdf` |
| **Upgraded** | | | |
| `apt` | `2.8.3` | `↑` | `2.8.4ubuntu0.1` |
| `apt-transport-https` | `2.8.3` | `↑` | `2.8.4ubuntu0.1` |
| `aws-ofi-nccl` | `1.21.1` | `↑` | `1.23.0` |
| `binutils` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `binutils-common` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `binutils-x86-64-linux-gnu` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `bsdextrautils` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `bsdutils` | `1:2.39.3-9ubuntu6.6` | `↑` | `1:2.39.3-9ubuntu6.7` |
| `ca-certificates` | `20260816ubuntu0.24.04.1` | `↑` | `20261130ubuntu0.24.04.1` |
| `git` | `1:2.43.0-1ubuntu7.4` | `↑` | `1:2.43.0-1ubuntu7.5` |
| `git-man` | `1:2.43.0-1ubuntu7.4` | `↑` | `1:2.43.0-1ubuntu7.5` |
| `icu-devtools` | `74.2-1ubuntu3.1` | `↑` | `74.2-1ubuntu3.2` |
| `jq` | `1.7.1-3ubuntu0.24.04.2` | `↑` | `1.7.1-3ubuntu0.24.04.3` |
| `libapt-pkg6.0t64` | `2.8.3` | `↑` | `2.8.4ubuntu0.1` |
| `libasound2-data` | `1.2.11-1ubuntu0.3` | `↑` | `1.2.11-1ubuntu0.6` |
| `libasound2t64` | `1.2.11-1ubuntu0.3` | `↑` | `1.2.11-1ubuntu0.6` |
| `libbinutils` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `libblkid1` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `libboost1.83-dev` | `1.83.0-2.1ubuntu3.2` | `↑` | `1.83.0-2.1ubuntu3.3` |
| `libc-bin` | `2.39-0ubuntu8.9` | `↑` | `2.39-0ubuntu8.12` |
| `libc-dev-bin` | `2.39-0ubuntu8.9` | `↑` | `2.39-0ubuntu8.12` |
| `libc6` | `2.39-0ubuntu8.9` | `↑` | `2.39-0ubuntu8.12` |
| `libc6-dbg` | `2.39-0ubuntu8.9` | `↑` | `2.39-0ubuntu8.12` |
| `libc6-dev` | `2.39-0ubuntu8.9` | `↑` | `2.39-0ubuntu8.12` |
| `libctf-nobfd0` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `libctf0` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `libdw1t64` | `0.190-1.1ubuntu0.1` | `↑` | `0.190-1.1ubuntu0.2` |
| `libelf-dev` | `0.190-1.1ubuntu0.1` | `↑` | `0.190-1.1ubuntu0.2` |
| `libelf1t64` | `0.190-1.1ubuntu0.1` | `↑` | `0.190-1.1ubuntu0.2` |
| `libevent-core-2.1-7t64` | `2.1.12-stable-9ubuntu2.2` | `↑` | `2.1.12-stable-9ubuntu2.3` |
| `libexpat1` | `2.6.1-2ubuntu0.6` | `↑` | `2.6.1-2ubuntu0.8` |
| `libexpat1-dev` | `2.6.1-2ubuntu0.6` | `↑` | `2.6.1-2ubuntu0.8` |
| `libgbm1` | `25.2.8-0ubuntu0.24.04.4` | `↑` | `25.2.8-0ubuntu0.24.04.5` |
| `libgl1-mesa-dri` | `25.2.8-0ubuntu0.24.04.4` | `↑` | `25.2.8-0ubuntu0.24.04.5` |
| `libglx-mesa0` | `25.2.8-0ubuntu0.24.04.4` | `↑` | `25.2.8-0ubuntu0.24.04.5` |
| `libgprofng0` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `libgssapi-krb5-2` | `1.20.1-6ubuntu2.10` | `↑` | `1.20.1-6ubuntu2.12` |
| `libhwloc-dev` | `2.14.0` | `↑` | `2.15.0` |
| `libhwloc-plugins` | `2.14.0` | `↑` | `2.15.0` |
| `libhwloc15` | `2.14.0` | `↑` | `2.15.0` |
| `libicu-dev` | `74.2-1ubuntu3.1` | `↑` | `74.2-1ubuntu3.2` |
| `libicu74` | `74.2-1ubuntu3.1` | `↑` | `74.2-1ubuntu3.2` |
| `libjq1` | `1.7.1-3ubuntu0.24.04.2` | `↑` | `1.7.1-3ubuntu0.24.04.3` |
| `libk5crypto3` | `1.20.1-6ubuntu2.10` | `↑` | `1.20.1-6ubuntu2.12` |
| `libkrb5-3` | `1.20.1-6ubuntu2.10` | `↑` | `1.20.1-6ubuntu2.12` |
| `libkrb5support0` | `1.20.1-6ubuntu2.10` | `↑` | `1.20.1-6ubuntu2.12` |
| `libmount1` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `libnghttp2-14` | `1.59.0-1ubuntu0.4` | `↑` | `1.59.0-1ubuntu0.5` |
| `libpcre2-16-0` | `10.42-4ubuntu2.1` | `↑` | `10.42-4ubuntu2.2` |
| `libpcre2-32-0` | `10.42-4ubuntu2.1` | `↑` | `10.42-4ubuntu2.2` |
| `libpcre2-8-0` | `10.42-4ubuntu2.1` | `↑` | `10.42-4ubuntu2.2` |
| `libpcre2-dev` | `10.42-4ubuntu2.1` | `↑` | `10.42-4ubuntu2.2` |
| `libpcre2-posix3` | `10.42-4ubuntu2.1` | `↑` | `10.42-4ubuntu2.2` |
| `libperl5.38t64` | `5.38.2-3.2ubuntu0.6` | `↑` | `5.38.2-3.2ubuntu0.7` |
| `libpython3.12-dev` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `libpython3.12-minimal` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `libpython3.12-stdlib` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `libpython3.12t64` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `libsasl2-2` | `2.1.28+dfsg1-5ubuntu3.1` | `↑` | `2.1.28+dfsg1-5ubuntu3.2` |
| `libsasl2-modules-db` | `2.1.28+dfsg1-5ubuntu3.1` | `↑` | `2.1.28+dfsg1-5ubuntu3.2` |
| `libsframe1` | `2.42-4ubuntu2.10` | `↑` | `2.42-4ubuntu2.11` |
| `libslang2` | `2.3.3-3build2` | `↑` | `2.3.3-3ubuntu0.1` |
| `libsmartcols1` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `libsndfile1` | `1.2.2-1ubuntu5.24.04.1` | `↑` | `1.2.2-1ubuntu5.24.04.2` |
| `libspeex1` | `1.2.1-2ubuntu2.24.04.1` | `↑` | `1.2.1-2ubuntu2.24.04.2` |
| `libsqlite3-0` | `3.45.1-1ubuntu2.8` | `↑` | `3.45.1-1ubuntu2.12` |
| `libsqlite3-dev` | `3.45.1-1ubuntu2.8` | `↑` | `3.45.1-1ubuntu2.12` |
| `libssh-4` | `0.10.6-2ubuntu0.5` | `↑` | `0.10.6-2ubuntu0.6` |
| `libssh-gcrypt-4` | `0.10.6-2ubuntu0.5` | `↑` | `0.10.6-2ubuntu0.6` |
| `libssl3t64` | `3.0.13-0ubuntu3.16` | `↑` | `3.0.13-0ubuntu3.18` |
| `libsystemd0` | `255.4-1ubuntu8.18` | `↑` | `255.4-1ubuntu8.19` |
| `libtiff6` | `4.5.1+git230720-4ubuntu2.5` | `↑` | `4.5.1+git230720-4ubuntu2.7` |
| `libudev1` | `255.4-1ubuntu8.18` | `↑` | `255.4-1ubuntu8.19` |
| `libuuid1` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `libxi6` | `2:1.8.1-1build1` | `↑` | `2:1.8.1-1ubuntu0.1` |
| `libxrender1` | `1:0.9.10-1.1build1` | `↑` | `1:0.9.10-1.1ubuntu0.1` |
| `linux-libc-dev` | `6.8.0-147.147` | `↑` | `6.8.0-151.151` |
| `locales` | `2.39-0ubuntu8.9` | `↑` | `2.39-0ubuntu8.12` |
| `mesa-common-dev` | `25.2.8-0ubuntu0.24.04.4` | `↑` | `25.2.8-0ubuntu0.24.04.5` |
| `mesa-libgallium` | `25.2.8-0ubuntu0.24.04.4` | `↑` | `25.2.8-0ubuntu0.24.04.5` |
| `mount` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `mpich` | `5.0.1` | `↑` | `5.0.2` |
| `openssl` | `3.0.13-0ubuntu3.16` | `↑` | `3.0.13-0ubuntu3.18` |
| `osu-micro-benchmarks` | `7.5.2` | `↑` | `7.5.3` |
| `perl` | `5.38.2-3.2ubuntu0.6` | `↑` | `5.38.2-3.2ubuntu0.7` |
| `perl-base` | `5.38.2-3.2ubuntu0.6` | `↑` | `5.38.2-3.2ubuntu0.7` |
| `perl-modules-5.38` | `5.38.2-3.2ubuntu0.6` | `↑` | `5.38.2-3.2ubuntu0.7` |
| `python3.12` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `python3.12-dev` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `python3.12-minimal` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `python3.12-venv` | `3.12.3-1ubuntu0.17` | `↑` | `3.12.3-1ubuntu0.18` |
| `sqlite3` | `3.45.1-1ubuntu2.8` | `↑` | `3.45.1-1ubuntu2.12` |
| `tzdata` | `2026e-0ubuntu0.24.04.1` | `↑` | `2026f-0ubuntu0.24.04.1` |
| `util-linux` | `2.39.3-9ubuntu6.6` | `↑` | `2.39.3-9ubuntu6.7` |
| `xpmem` | `0.1-3bcab55` | `↑` | `0.2-3bcab55` |

</details>

<details>
<summary>Pip package changes: 8 added (<code>+</code>), 17 removed (<code>-</code>), 1 downgraded (<code>↓</code>), 132 upgraded (<code>↑</code>)</summary>

| Package | Old | | New |
|---|---|---|---|
| **Added** | | | |
| `av` | | `+` | `19.0.2` |
| `kernels` | | `+` | `0.19.1` |
| `lazy-importer` | | `+` | `0.1.0` |
| `mooncake-transfer-engine-rocm` | | `+` | `0.3.14` |
| `omegaconf` | | `+` | `2.4.0` |
| `soundfile` | | `+` | `0.14.0` |
| `soxr` | | `+` | `1.2.0` |
| `torchcodec` | | `+` | `0.17.0+cpu` |
| **Removed** | | | |
| `auto-round` | `0.13.0` | `-` | |
| `donfig` | `0.8.1.post1` | `-` | |
| `intel-cmplr-lib-ur` | `2026.2.0` | `-` | |
| `intel-openmp` | `2026.2.0` | `-` | |
| `llmcompressor` | `0.12.0+lumi.aif.6d2a090` | `-` | |
| `loro` | `1.17.1` | `-` | |
| `mkl-include` | `2026.2.0` | `-` | |
| `mkl-static` | `2026.2.0` | `-` | |
| `numcodecs` | `0.17.1` | `-` | |
| `pynvml` | `13.0.1` | `-` | |
| `tbb` | `2023.2.0` | `-` | |
| `tbb-devel` | `2023.2.0` | `-` | |
| `tcmlib` | `1.6.0` | `-` | |
| `umf` | `1.2.0` | `-` | |
| `wrapt` | `2.5.1` | `-` | |
| `wretag` | `0.1.0` | `-` | |
| `zarr` | `3.4.2` | `-` | |
| **Downgraded** | | | |
| `compressed-tensors` | `0.17.1` | `↓` | `0.17.0` |
| **Upgraded** | | | |
| `Markdown` | `3.11.2` | `↑` | `3.11.4` |
| `PyYAML` | `6.0.3` | `↑` | `6.0.4` |
| `SQLAlchemy` | `2.1.6` | `↑` | `2.1.9` |
| `Send2Trash` | `2.1.0` | `↑` | `2.2.0` |
| `accelerate` | `1.13.0` | `↑` | `1.16.0` |
| `annotated-doc` | `0.0.5` | `↑` | `0.0.7` |
| `anthropic` | `2.3.0` | `↑` | `2.17.0` |
| `anyio` | `4.15.1` | `↑` | `4.16.0` |
| `apex` | `1.11.0+lumi.aif.gfx90a.c0f56f7` | `↑` | `1.13.0+lumi.aif.gfx90a.86db3b2` |
| `argon2-cffi-bindings` | `26.1.0` | `↑` | `26.2.0` |
| `azure-identity` | `1.27.0` | `↑` | `1.27.1` |
| `azure-storage-blob` | `12.31.0` | `↑` | `12.31.1` |
| `babel` | `2.18.0` | `↑` | `2.19.0` |
| `boto3` | `1.43.121` | `↑` | `1.44.18` |
| `botocore` | `1.43.121` | `↑` | `1.44.18` |
| `cachetools` | `7.2.6` | `↑` | `7.3.6` |
| `causal_conv1d` | `1.6.2.post1+lumi.aif.gfx90a.4f6ae4e` | `↑` | `1.7.0+lumi.aif.gfx90a.cd81f04` |
| `cbor2` | `6.1.5` | `↑` | `6.3.0` |
| `certifi` | `2026.10.23` | `↑` | `2026.11.20` |
| `charset-normalizer` | `3.5.2` | `↑` | `3.5.3` |
| `click` | `8.5.0` | `↑` | `8.5.1` |
| `cloudpickle` | `3.1.2` | `↑` | `3.1.3` |
| `cmake` | `4.4.4` | `↑` | `4.5.1` |
| `cwevals` | `0.0.1b1` | `↑` | `0.0.1b3` |
| `databricks-sdk` | `0.157.0` | `↑` | `0.172.0` |
| `datasets` | `5.0.0` | `↑` | `5.2.0` |
| `deepspeed` | `0.19.6+lumi.aif.dsops` | `↑` | `0.20.2+lumi.aif.gfx90a.dsops` |
| `dnspython` | `2.9.0` | `↑` | `2.9.2` |
| `docutils` | `0.23` | `↑` | `0.23.1` |
| `email-validator` | `2.3.0` | `↑` | `2.4.0` |
| `fastapi-cli` | `0.0.32` | `↑` | `0.0.34` |
| `fastapi-cloud-cli` | `0.26.0` | `↑` | `0.28.1` |
| `fastjsonschema` | `2.22.2` | `↑` | `2.22.3` |
| `filelock` | `4.2.4` | `↑` | `4.3.2` |
| `fonttools` | `4.68.0` | `↑` | `4.69.1` |
| `fsspec` | `2026.4.0` | `↑` | `2026.9.0` |
| `google-api-core` | `2.43.1` | `↑` | `2.45.0` |
| `google-auth` | `2.62.0` | `↑` | `2.63.3` |
| `google-cloud-storage` | `3.17.1` | `↑` | `3.17.3` |
| `google-crc32c` | `1.9.0` | `↑` | `1.9.1` |
| `graphql-core` | `3.2.13` | `↑` | `3.2.14` |
| `hf-xet` | `1.7.0` | `↑` | `1.8.0` |
| `httpcore2` | `2.16.0` | `↑` | `2.17.1` |
| `httpx` | `0.28.1` | `↑` | `0.29.0` |
| `httpx2` | `2.16.0` | `↑` | `2.17.1` |
| `huey` | `3.5.3` | `↑` | `3.5.4` |
| `huggingface_hub` | `1.33.0` | `↑` | `2.5.0` |
| `humanize` | `4.16.0` | `↑` | `4.17.0` |
| `importlib_metadata` | `9.1.0` | `↑` | `10.2.0` |
| `ipython` | `9.17.1` | `↑` | `9.19.1` |
| `ipython_pygments_lexers` | `1.1.1` | `↑` | `1.2.0` |
| `jiter` | `0.18.0` | `↑` | `0.19.0` |
| `jsonpointer` | `3.6` | `↑` | `3.12` |
| `jupyter_builder` | `1.2.4` | `↑` | `1.3.1` |
| `jupyterlab` | `4.6.4` | `↑` | `4.6.7` |
| `loguru` | `0.7.3` | `↑` | `0.8.0` |
| `marimo` | `0.25.2` | `↑` | `0.26.1` |
| `markdown-it-py` | `4.2.0` | `↑` | `4.3.0` |
| `mistral_common` | `1.13.0` | `↑` | `1.13.1` |
| `ml_dtypes` | `0.6.0` | `↑` | `0.7.0` |
| `mlflow` | `3.17.2` | `↑` | `3.18.0` |
| `mlflow-skinny` | `3.17.2` | `↑` | `3.18.0` |
| `mlflow-tracing` | `3.17.2` | `↑` | `3.18.0` |
| `msgspec` | `0.22.0` | `↑` | `0.23.0` |
| `narwhals` | `2.28.0` | `↑` | `2.30.0` |
| `notebook` | `7.6.3` | `↑` | `7.6.5` |
| `nvidia-ml-py` | `13.610.43` | `↑` | `13.615.71` |
| `onnxslim` | `0.1.98` | `↑` | `0.1.99` |
| `openai` | `3.40.0` | `↑` | `3.63.0` |
| `opencv-python-headless` | `5.0.0.93` | `↑` | `5.1.0.95` |
| `opentelemetry-api` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-exporter-http-transport` | `0.66b1` | `↑` | `0.66b3` |
| `opentelemetry-exporter-otlp` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-exporter-otlp-common` | `0.66b1` | `↑` | `0.66b3` |
| `opentelemetry-exporter-otlp-proto-common` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-exporter-otlp-proto-grpc` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-exporter-otlp-proto-http` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-proto` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-sdk` | `1.45.1` | `↑` | `1.45.3` |
| `opentelemetry-semantic-conventions` | `0.66b1` | `↑` | `0.66b3` |
| `packaging` | `26.3` | `↑` | `26.4` |
| `pandas` | `3.1.0` | `↑` | `3.1.2` |
| `peft` | `0.21.2` | `↑` | `0.22.0` |
| `pillow` | `12.2.0` | `↑` | `13.0.0` |
| `pip` | `26.2.2` | `↑` | `26.3` |
| `platformdirs` | `4.13.7` | `↑` | `4.14.9` |
| `plotly` | `7.1.0` | `↑` | `7.2.0` |
| `polars` | `2.1.0` | `↑` | `2.2.0` |
| `polars-runtime-32` | `2.1.0` | `↑` | `2.2.0` |
| `prettytable` | `3.18.0` | `↑` | `3.19.0` |
| `pyarrow` | `25.0.1` | `↑` | `26.0.1` |
| `pybase64` | `1.5.1` | `↑` | `1.5.2` |
| `pydantic` | `2.14.1` | `↑` | `2.14.4` |
| `pydantic-settings` | `2.16.2` | `↑` | `2.16.4` |
| `pydantic_core` | `2.50.1` | `↑` | `2.50.5` |
| `pytest-asyncio` | `1.4.1` | `↑` | `1.5.0` |
| `python-multipart` | `0.0.32` | `↑` | `0.0.34` |
| `pytz` | `2026.5` | `↑` | `2026.6` |
| `pyzmq` | `27.2.0` | `↑` | `27.3.0` |
| `redis` | `8.1.0` | `↑` | `8.2.0` |
| `regex` | `2026.9.29` | `↑` | `2026.12.2` |
| `sentence-transformers` | `6.2.0` | `↑` | `6.3.0` |
| `sentencepiece` | `0.2.2` | `↑` | `0.2.3` |
| `sentry-sdk` | `2.73.0` | `↑` | `3.0.2` |
| `soupsieve` | `3.0.4` | `↑` | `4.1.4` |
| `sqlparse` | `0.6.0` | `↑` | `0.6.1` |
| `sse-starlette` | `3.6.0` | `↑` | `3.7.1` |
| `tensorboard` | `2.21.0` | `↑` | `2.22.0` |
| `tensorstore` | `0.1.86` | `↑` | `0.1.87` |
| `threadpoolctl` | `3.7.0` | `↑` | `3.8.0` |
| `timm` | `1.0.30` | `↑` | `1.0.31` |
| `tokenizers` | `0.22.2` | `↑` | `0.23.3` |
| `tomlkit` | `0.15.2` | `↑` | `0.15.3` |
| `torch` | `2.11.0+rocm7.2.lumi.aif.20261028104748` | `↑` | `2.13.0+rocm7.2.lumi.aif.20261203164655` |
| `torchvision` | `0.26.0+rocm7.2` | `↑` | `0.28.0+rocm7.2` |
| `tornado` | `6.6` | `↑` | `6.6.2` |
| `tqdm` | `4.68.2` | `↑` | `4.70.1` |
| `transformers` | `5.10.1` | `↑` | `5.26.0` |
| `triton` | `3.6.0` | `↑` | `3.7.1` |
| `triton-rocm` | `3.6.0` | `↑` | `3.7.1` |
| `trl` | `1.16.0` | `↑` | `1.19.0` |
| `typer` | `0.27.3` | `↑` | `0.29.3` |
| `typing-inspection` | `0.4.4` | `↑` | `0.4.5` |
| `ultralytics-opencv-headless` | `8.4.191` | `↑` | `8.4.226` |
| `ultralytics-platform` | `0.1.100` | `↑` | `0.1.132` |
| `ultralytics-thop` | `2.2.3` | `↑` | `2.2.5` |
| `uvicorn` | `0.54.0` | `↑` | `0.55.0` |
| `vllm` | `0.26.0+lumi.aif.gfx90a.568afb3` | `↑` | `0.30.0+lumi.aif.gfx90a.ced6857` |
| `wandb` | `0.31.0` | `↑` | `0.31.3` |
| `wcwidth` | `0.9.4` | `↑` | `0.9.6` |
| `websockets` | `17.3` | `↑` | `17.4` |
| `xxhash` | `4.0.2` | `↑` | `4.1.0` |

</details>


