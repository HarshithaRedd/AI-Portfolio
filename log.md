#15-day log 
Pre-training produces a lossy compressed model after GPUs train for days on internet text: a weights file holding the learned patterns, plus a small program file to run it. Together they run on a system by themselves, no internet needed.

Fine-tuning into an assistant keeps training the same model, but on a small, carefully chosen, high-quality dataset quality over quantity so it answers like an assistant instead of just completing text.

A model can state false things confidently because the compression is lossy it kept patterns, not verified facts and it has no built-in validation check. Confidence means plausible, not correct.
