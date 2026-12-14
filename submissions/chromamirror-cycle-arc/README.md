# ChromaMirror-Hub + CycleARC

Pure-scratch (`29.4M` parameters, no pretrained LLM weights, no hand-crafted DSL) multi-pair Hub-and-Spoke looped autoregressive transformer for ARC-AGI-1 and ARC-AGI-2.

## Core Contributions

1. **`4D HeadSplit-MirrorRoPE` (0 extra params):** Dedicates `H - 2` heads to full-resolution 2D translation RoPE, 1 head to **Mirror Anti-RoPE** ($Q=(r,c),\;K=(H-1-r, W-1-c)$, `0.00e+00` phase error on arbitrary-size reflections/$180^\circ$ rotations), and 1 head to **Scale-Normalized Fractional RoPE** (`+7.5%` strict superset on `arc1_diag40`).
2. **Cross-Pair Flash-Native `FlashColor-QK` (exact `head_dim=64`):** Packs 10-dim exact color one-hot + `dom_bg` + `is_fg` channels directly onto $Q$ and $K$ inside native FlashAttention-2 across both intra-pair self-attention and Hub-to-Spoke cross-attention (`+15.0%` over `hub_baseline` in compute-matched 30-min H100 ablations).
3. **`CycleARC` Zero-Parameter Forward–Inverse Verifier:** Reuses reserved token `HUB_TASK_REG = 15` as a direction flag to fine-tune the exact same weights on both forward and inverse grid reconstruction, then reranks top-28 equivariant AR / DFS / multi-pixel posterior repair candidates via 8-view forward + inverse `CycleScore` (`+1.50%` net [7-to-1 wins] over forward-only `SymLogLik` on full 400 ARC-AGI-1).

## Strict Zero-Leakage Protocol

Every training source (ARC-1 train, ARC-2 train, Re-ARC, ConceptARC, BARC, and procedural ARC-2 synthetic tasks) is strictly deduplicated via SHA-256 pair hashes and $D_4$-invariant test-input grid hashes against all 400 ARC-AGI-1 and 120 ARC-AGI-2 public evaluation tasks (removing 376 raw ARC-2 train overlaps with ARC-1 eval).

## Public Evaluation Results (All 400 ARC-AGI-1 + All 120 ARC-AGI-2)

- **ARC-AGI-1 (400 unseen tasks):** `71.50%` official pair `pass@2` (`71.25%` strict task `pass@2`, 285/400; `61.00%` `pass@1`; `78.25%` candidate-pool oracle).
- **ARC-AGI-2 (120 unseen tasks):** `11.81%` official pair `pass@2` (`10.83%` strict task `pass@2`, 13/120; `15.83%` candidate-pool oracle).

Full code, ablation tables, and Modal H100 reproduction instructions: [github.com/harishsg993010/chromamirror-arc](https://github.com/harishsg993010/chromamirror-arc)
