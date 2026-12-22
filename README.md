# PLAN_BlocksWorld_LLM_CodeAsPolicies

**Phase 2 item `CodeAsPolicies` - S-verification FAILED on a text blocks world - challengers welcome**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| CodeAsPolicies | M07 planning.task_skill_planning | none here (public pretrained LLM, prompting) | inference only | fail(parse_rate 0.78 < 0.8) | no passing run |

## Method

The LLM writes a short Python program against two primitives (`clear(x)`, `move(x, y)`); the program is executed in a restricted namespace on the simulated world. Task success within 2 x optimal + 2 steps; reference: a random legal policy with the same budget (0.085); pass needs >= reference + 0.05 and a parse rate >= 0.8.

Paper: Liang et al., Code as Policies (arXiv:2209.07753)

## Results (text blocks world, 40 random tasks (3-5 blocks), seed 777)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| agent7b_code | 777 | fail(parse_rate 0.78 < 0.8) | task_success | 0.000 | - -> - | 0.01 | parse_rate=0.775, peak_vram_gb=5.820 |

Reference - Qwen2.5-3B-Instruct fp16, zero-shot:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| agent_code | 777 | fail(below_min) | task_success | 0.000 | - -> - | 0.02 | parse_rate=1.000, peak_vram_gb=5.880 |

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** They are kept as they are: no tuning was done after the failure. The mean in the Status table uses the passing runs only, so read it together with this table. The verdict, the reason and the full logs (`results/<run>/result.json`, `loss.jsonl`) are published so that the failure can be checked.

| run | seed | S verdict | reason / value |
|---|---|---|---|
| agent7b_code | 777 | fail(parse_rate 0.78 < 0.8) | parse_rate 0.78 < 0.8 |
| agent_code | 777 | fail(below_min) | 0.0 < 0.135 |

**Looking for challengers.** If you can make this method converge or pass on the same data and budget - a fix, a better setting, a bug report in `code/` - please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files. The S rule above is the bar; a run that meets it will be added to this table with credit.

Tried on the RTX 4070 Laptop with Qwen2.5-3B-Instruct (fp16, zero-shot prompt) and Qwen2.5-7B-Instruct (NF4 4-bit, one worked example in the prompt, responses logged); both stay at or below the random legal policy (0.085). In the Taxonomy v1.3 plan the method moves to Phase 4 (larger LLM on 24 GB GPUs). The hierarchical variant with the same LLM passed (PLAN_BlocksWorld_LLM_Hierarchical, 0.275).

S verdict rule (S-infer / S-run): loads, runs on every sample with finite output, and the value is at least the job's minimum (stored in `results/<run>/result.json`); nothing is trained.

## Weights (Release v1.0)

No trained weights: the public pretrained weights named under Method are downloaded at run time and are not redistributed here.

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code
python agentic_blocks.py --method code --name agent7b_code --llm Qwen/Qwen2.5-7B-Instruct --load-4bit
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. The FL36 generator comes from the OD repository cloned above; the other data are named in the Results heading.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
