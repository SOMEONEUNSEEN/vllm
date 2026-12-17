# vLLM model recipes

This directory holds the deployment recipes for models served by vLLM, one
YAML per model at `models/<hf_org>/<hf_repo>.yaml`. The path mirrors the
Hugging Face ID, so `models/Qwen/Qwen3.8-27B.yaml` renders at
[recipes.vllm.ai/Qwen/Qwen3.8-27B](https://recipes.vllm.ai/Qwen/Qwen3.8-27B).

The site, the command builder, and the JSON API are built by
[vllm-project/recipes](https://github.com/vllm-project/recipes). That
repository owns the schema and the shared vocabulary (hardware profiles,
serving strategies, KV-offload deployments) and pins this directory to a
commit. Omni (image, video, audio) recipes live in vllm-project/vllm-omni, and
Ascend NPU content lives in vllm-project/vllm-ascend as overlays that merge into
these recipes when the site is built. Don't add Ascend hardware here: open those
changes against `recipes/overlays/` in vllm-ascend.

## Editing a recipe

Start a new recipe from
[`templates/recipe.yaml`](https://github.com/vllm-project/recipes/blob/main/templates/recipe.yaml).
Fields are defined in
[SCHEMA.md](https://github.com/vllm-project/recipes/blob/main/SCHEMA.md) and
checked against [`recipe.schema.json`](https://recipes.vllm.ai/recipe.schema.json)
on every build; an unknown or misspelled key is an error. For completion and
inline errors in YAML-aware editors, start the file with
`# yaml-language-server: $schema=https://recipes.vllm.ai/recipe.schema.json`.

Don't set `--gpu-memory-utilization` for CUDA or ROCm hardware, even when a
model card recommends a value. There, vLLM sizes the KV cache from the memory
measured after warmup and defaults the setting to 1.0, so a lower value only
shrinks the KV cache. Set it only to leave room for something vLLM doesn't
measure, such as another process sharing the GPU or the CPU on a unified-memory
device like DGX Spark; see
[GPU Memory Utilization](https://docs.vllm.ai/en/latest/configuration/optimization/#gpu-memory-utilization).
Values for other hardware (TPU, XPU, CPU) still size the KV cache there.

Follow the recipes repository's
[add-recipe skill](https://github.com/vllm-project/recipes/blob/main/.agents/skills/add-recipe/SKILL.md)
for the schema and the validation steps. To validate a change exactly as this
repository's `Recipes` PR check does, run from a checkout of
`vllm-project/recipes`:

```bash
node scripts/validate-source.mjs --source vllm --dir ~/vllm/recipes
```

To preview the site with your changes, add a gitignored `sources.local.yaml`
to that checkout with `overrides: { vllm: ~/vllm/recipes }` and run `pnpm dev`.
This works once vllm-project/recipes reads this directory as its `vllm`
source (vllm-project/recipes#1095).

A pull request that changes this directory gets the `recipe` label and a
comment linking its own preview deployment, rebuilt a few minutes after each
push.

## Maintaining v0.34.0 recipes on the fork

In `SOMEONEUNSEEN/vllm`, start from `codex/recipes/v0.34.0` and target that
branch with changes confined to `recipes/`. Keep runtime changes on their usual
branches. A fix that also applies to `main` needs a separate change there.
The fork's read-only check validates the candidate directory with the
renderer and overlays pinned to the current v0.34.0 recipe revision.
Merging a change does not publish a revision or modify earlier links.

For a local check, use the Recipes controller checkout pinned by
[`recipes-maintenance.yml`](../.github/workflows/recipes-maintenance.yml).
Run the following from that checkout with dependencies installed in both
the controller and a clean renderer checkout at the commit recorded in
the selected `manifest.json`. Adjust the two local paths for your machine.

```bash
controller="$PWD"
revision=$(node -p "require('./versions/catalog.json').channels['v0.34.0'].current")
cd ~/recipes-renderer
node "$controller/scripts/validate-source.mjs" --source vllm \
    --dir ~/vllm/recipes --release-dir "$controller/versions/$revision"
```
