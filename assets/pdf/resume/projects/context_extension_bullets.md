# Resume bullets: Parameter-Efficient LLM Context Extension

Here is the bullet pool. ⭐ marks the ones I'd choose first for MLE roles. The updated resume reads much better, and with the space at the bottom you could fit a title plus about 3 short bullets.

## Headline results
- ⭐ Extended OLMo-2-1B's context 4× (4k to 16k tokens) in a team of 3 by training 16.9K positional parameters, recovering about 85% of LoRA's retrieval gain over YaRN with 0.3% of its trained parameters
- Raised 16k retrieval accuracy (RULER) from 24% with tuned YaRN to 57% without changing any pretrained weights
- Preserved the base model's 4k retrieval accuracy (75% vs. 73%), where tuned YaRN dropped to 46%
- Compared methods training from 17K to 1.48B parameters on the same data; full fine-tuning did not beat LoRA
- Extended context in about 20 minutes of training per run on a single L40S GPU

## PyTorch and modeling
- ⭐ Implemented per-head learnable rotary embeddings and attention temperatures in PyTorch inside Hugging Face's OLMo-2 attention code
- Adapted DaRoPE, a content-dependent position method, to a frozen LLM, iterating from 0% to 42% retrieval accuracy at 16k by redesigning its initialization
- Kept positional parameters in fp32 inside a bf16 model, with gradient checkpointing to train on 16k-token sequences
- Built checkpointing that saves only the trained positional parameters (kilobytes instead of gigabytes), with strict validation on load

## Pipeline and engineering
- ⭐ Built a one-command GPU cluster pipeline that chains training sweeps, validation-based model selection, and held-out testing
- Parallelized evaluation by task and context length across cluster jobs, covering 12,000 test prompts per model
- Built the PG-19 data pipeline: tokenization, chunking, caching, and separate train/validation/test splits
- Wrote tests verifying that the modified model matches stock OLMo-2 at initialization and that cached generation matches a full forward pass
- Generated the paper's results tables by script from raw run outputs, with a check for mismatches

## Debugging and evaluation
- ⭐ Diagnosed a silent mixed-precision bug where bf16 weights rounded away small optimizer updates; fixed it with fp32 master weights and reran the affected experiments
- ⭐ Found that perplexity did not predict retrieval (one model beat YaRN on perplexity but scored 1% vs. 24% on retrieval), so the team selected models on retrieval instead
- Added in-training validation that tracks retrieval alongside loss, exposing failures the loss curve hid
- Built error analysis by answer depth and error type, showing that 92% of AdaRoPE's wrong-needle answers on one task came from the first tenth of the context
- Ran ablations showing that per-head frequencies alone recover about three quarters of AdaRoPE's gain, versus one fifth for temperature

## Teamwork
- Co-authored an ACL-format paper with 2 teammates, covering 6 methods against an untouched baseline, with 3 seeds per trained method
- With teammates, traced a retrieval failure to 6 of 16 layers; resetting their frequencies raised passkey accuracy from 2% to 92% without retraining

## Wording to be careful with
- **Layer reset:** keep "with teammates". Nandini wrote the reset analysis; you ran the held-out tests.
- **LoRA:** your Skills line lists it, but Nandini is credited with the implementation. "Compared against LoRA" is accurate, and you should be ready to explain how it works.
- **Paper:** call it a "course paper" or "ACL-format paper", never "published". Your other two papers are under review and accepted, so a reader could assume the same here.
- **RULER numbers:** they average 8 needle-in-a-haystack tasks, not the full benchmark.

## My pick
Your CASP entry already shows controlled experiments, so this one should add PyTorch, LLM training and debugging:

> **Parameter-Efficient LLM Context Extension** | PyTorch, Hugging Face — *Nov – Dec 2026*
> - Extended OLMo-2-1B from 4k to 16k context in a team of 3 by training 16.9K positional parameters, recovering about 85% of LoRA's retrieval gain over YaRN with 0.3% of its trained parameters
> - Implemented per-head learnable rotary embeddings in PyTorch and a one-command GPU pipeline for sweeps, selection, and testing
> - Diagnosed a silent bf16 bug that rounded away optimizer updates in full fine-tuning; fixed it with fp32 master weights

I checked the numbers against the paper and results tables, and authorship against git history.
