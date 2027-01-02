# splash-trellis

A fork of [**Splash**](https://github.com/incoai/splash) adding extra low-bit trellis quantization support for running large MoE models locally on Apple silicon.

For everything about Splash itself — installation, CLI/API usage, supported upstream models, and architecture docs — see the upstream repository: **[incoai/splash](https://github.com/incoai/splash)**.

## What this fork adds

Each feature lives on its own branch (with an open upstream PR) so it stays cleanly separated from upstream `main`:

- **EXL3 quantization support** — branch [`exl3-support`](https://github.com/stefano-cannata/splash-trellis/tree/exl3-support) · [incoai/splash#1711](https://github.com/incoai/splash/pull/1711)
  - Loads ExLlamaV3 (`.safetensors`) quantized checkpoints (`MUL1`/`MCG` trellis codebooks, block-128/256 Hadamard rotations, and EXL3 embeddings) with SSD expert streaming and DFlash2 speculative decoding.
  - Tested end-to-end on `turboderp/NemoChonk-Nano-95B-A7B-Preview-exl3` (`sc_2.60bpw`) on an M3 Max (36 GB).
  - *Preliminary scope:* dense EXL3 projections and ungated ClampedSquare EXL3 MoE (e.g. NemoChonk / Mistral 5 Nano), optimized for Apple9 (`simdgroup_matrix`).

- **AgentionAI Gyro GGUF trellis support** — branch [`gyro-trellis-support`](https://github.com/stefano-cannata/splash-trellis/tree/gyro-trellis-support) · [incoai/splash#1668](https://github.com/incoai/splash/pull/1668)
  - Adds support for AgentionAI Gyro trellis GGUF formats (`TQ2_T`, `TQK6`, `TQK7`) with MoE streaming and block-128 Hadamard rotations (e.g. `agentionai/NemoChonk-Nano-95B-A7B-Preview-Gyro-GGUF`).

- **Q6_K DFlash2 mask embedding fix** — branch [`fix-q6k-mask-embedding`](https://github.com/stefano-cannata/splash-trellis/tree/fix-q6k-mask-embedding) · [incoai/splash#1666](https://github.com/incoai/splash/pull/1666)
  - Recovers underflowed `Q6_K` mask token embeddings in DFlash2 draft models.

## Building a branch

Clone the branch you want and build from source (see [upstream build docs](https://github.com/incoai/splash/blob/main/docs/README.md)):

```bash
git clone -b exl3-support https://github.com/stefano-cannata/splash-trellis.git
cd splash-trellis
make -j8 build/splash
```

## License

Same as upstream Splash ([Apache-2.0](LICENSE)); see [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) for third-party attributions.
