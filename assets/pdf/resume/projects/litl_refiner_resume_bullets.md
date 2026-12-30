The updated resume is much stronger, and it now has room for a project. This one would also back up PyTorch, Computer Vision and SGE in your skills section, which nothing else on the page does yet. ★ marks my top picks.

**Model design**
- ★ Designed the transformer core and spatial memory of a 4.3M-parameter recurrent PyTorch model that iteratively refines road masks from satellite imagery
- ★ Improved validation segmentation quality from 55.6 to 61.7 and Boundary IoU from 10.1 to 17.7 over a frozen DINOv2 baseline
- Combined global attention (2D RoPE) with a full-resolution U-Net to recover road edges that 16-pixel patches miss
- Conditioned the U-Net on the model's current prediction (SPADE), so each pass re-examines the image; freezing that feedback cost 1.6–2.2 points
- Matched the single-pass control's size to within 7% while scoring 2.4 points higher; the control got worse with every extra pass

**Debugging and evaluation**
- ★ Discovered that models trained with a topology loss (clDice) were exploiting the metric with one-pixel holes; 642 altered pixels raised one image's score by 8 points
- Traced 120k–190k artificial holes per validation run to the loss function, versus 41 in the baseline, and removed it from training
- Reported the metric flaw to course staff with a reproducible example
- Built diagnostics for per-pass quality, prediction flips, patch seams and robustness to corrupted inputs

**Experimentation**
- ★ Ran 90+ training runs on a shared GPU cluster (SGE), using ablations, controls and repeat seeds to separate real gains from noise
- Isolated the image CNN's contribution by retraining without it: about 1 point of quality and 2.2 of Boundary IoU
- Developed random-strength mask corruption that made refinement gains consistent across seeds (+0.52 / +0.51, versus +0.42 / +0.13)
- Documented negative results, including confidence-based commits and an auxiliary image loss

**Engineering**
- ★ Refactored the team's training code into a config-driven pipeline with cross-validation, out-of-fold predictions to prevent leakage, and packaged inference
- Added EMA weights, per-module learning rates and run-level experiment tracking
- Helped build a suite of 200+ automated tests covering losses, metrics and model components
- Automated chained cluster jobs for training, evaluation and export

**Team and communication**
- Collaborated in a team of 3 with a shared codebase and cluster workspace
- Co-authored a 4-page paper and presented the final model
- Reached 2nd on the class leaderboard with an earlier model *(add "at time of submission" unless you know the final rank)*

**Check before using**
- **Pipeline credit:** Git shows Teck wrote the early `train.py`, including checkpoint resume, mixed precision and gradient clipping. "Refactored" or "extended" is safer than "built," which I used in yesterday's draft.
- **SPADE and U-Net credit:** the paper credits Sam with the image CNN. Use "co-designed" if the SPADE version was shared work.
- **90+ runs:** I counted 93 run folders with training histories under your login. Some may be short or failed runs.

For the resume, I'd combine the ★ items into three or four bullets: design plus results, metric exploit, experiments, and pipeline.
