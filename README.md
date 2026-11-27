EdTech Instructor Effectiveness Modeling
An end-to-end, leakage-free scikit-learn pipeline modeling instructor effectiveness tiers (Low, Medium, High) across 2,400 synthetic EdTech course batches and 150 instructors (2024–2025).

Key Highlights:

Independent Target: Predicts an external peer-observation tier (external_eval_tier) rather than a circular formula of input metrics.

Confounding Controls: Applies enrollment-weighted aggregation (batch_size) and training-only course_difficulty residual adjustments.

Zero-Leakage Validation: Evaluates with instructor-level Stratified 5-fold CV, 95% bootstrap confidence intervals, and a strict temporal + unseen-instructor split (2024 train -> 2025 unseen test: 0.622 accuracy, 0.593 macro F1 vs. 0.333 baseline).

Ethical Guardrails: Designed as a coaching and diagnostic aid, not for standalone automated HR decisions.
