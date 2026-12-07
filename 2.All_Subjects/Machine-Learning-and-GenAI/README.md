[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Machine Learning and GenAI - Complete Interview Notes.pdf](<Machine Learning and GenAI - Complete Interview Notes.pdf>)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

# Machine Learning and GenAI: Complete Interview Notes

*For ML Engineer, Data Scientist, Applied Scientist, GenAI / LLM Engineer and AI research-intern roles (Atlassian MLE, Flipkart DS, Qualcomm GenAI, NVIDIA, Apple, Microsoft, SAP, IDfy, CloudPhysician, Schneider Electric, TCS Research, Navi). ML interviews test four things: **(1) fundamentals you can derive on paper** (PCA, backprop, sigmoid gradient, attention), **(2) judgement** (which model/metric/loss and why), **(3) GenAI system building** (LLMs, RAG, agents, fine-tuning, evaluation, deployment), and **(4) your own projects in depth**. These notes cover all four, with the questions your seniors were actually asked.*

**How to use:** read a unit, then close the notes and **explain each bold concept aloud in 60 seconds** as if to an interviewer. Derive every formula marked *(derive)* on paper at least once. Do the from-scratch NumPy implementations in Unit 15 without looking. Before every interview, re-read Unit 16 (PYQs + rapid fire) and the checklist.

**How ML interviews are structured (what seniors reported):**

- **ML fundamentals round:** rapid questions on bias–variance, regularization, metrics, PCA, trees/ensembles, optimizers, activations ("show the sigmoid derivative on paper").
- **Deep learning / NLP / GenAI round:** transformers in detail (complexity, √d scaling, multi-head), BERT vs GPT, LLM training stages, RAG, hallucination, prompting, temperature, LoRA.
- **Project deep-dive:** every design choice on your resume: data, normalization, loss, metric, baseline, what failed, what you would change. *"Anything on your resume is fair game."*
- **ML system design** (MLE/GenAI roles): design a recommender / fraud detector / RAG assistant end to end, including deployment and monitoring (Qualcomm GenAI: *"focus on MLOps, especially the deployment side"*).
- **Coding:** usually DSA (use the DSA notes), sometimes ML coding: implement k-means, logistic regression, attention or a metric in NumPy/PyTorch; Pandas/SQL for DS roles.

## Table of Contents

1. Maths for ML: linear algebra, probability, statistics, calculus, information theory
2. ML fundamentals: learning setup, bias–variance, regularization, validation, features, imbalance
3. Classical ML algorithms: regression, classification, trees and ensembles, clustering, dimensionality reduction, recommenders, anomaly detection, time series
4. Evaluation metrics and experimentation (A/B testing)
5. Deep learning fundamentals: backprop, activations, initialization, optimizers, normalization, training recipe
6. CNNs and computer vision: convolutions, architectures, detection, segmentation, ViT, CLIP
7. Sequence models and classical NLP: tokenization, embeddings, RNN/LSTM, seq2seq, n-gram LMs
8. Transformers deep dive: attention, positional encodings, masks, complexity, KV cache, parameter counts, MoE
9. Large Language Models: pretraining, scaling laws, decoding, SFT, RLHF/DPO, PEFT/LoRA, quantization, inference serving
10. Prompt engineering, tool use and agents
11. RAG (Retrieval-Augmented Generation) deep dive
12. Generative models beyond LLMs: VAE, GAN, diffusion, multimodal models
13. MLOps and LLMOps: deployment, serving, monitoring
14. ML system design: framework and worked designs
15. ML coding round: from-scratch implementations (NumPy/PyTorch) and Python tooling
16. Company PYQs with answers, rapid-fire Q&A, project tips and final checklist
17. Appendix: visual guide (diagrams to draw in interviews)
18. Additions: classical AI (search, games, CSP, logic), reinforcement learning, responsible AI, remaining ML concepts, Python ML libraries

## UNIT 1: Maths for ML

*Flipkart, Microsoft and SAP asked PCA/eigenvector maths; IDfy asked "a linear algebra question"; Flipkart asked language-model probability formulations. Seniors: questions follow what is taught in SMAI, NLP, Linear Algebra and Probability.*

### 1.1 Linear algebra

- **Vectors and dot product:** `a·b = Σ aᵢbᵢ = |a||b|cos θ`. Measures **similarity / projection**; the core operation of attention, embeddings and linear layers. **Cosine similarity** = `a·b / (|a||b|)` ignores magnitude. The **cross product** (3-D only) gives a vector orthogonal to both inputs; it is *not* used in ML similarity (Flipkart: "dot vs cross product in attention").
- **Norms:** L1 `Σ|xᵢ|`, L2 `√Σxᵢ²`, L∞ `max|xᵢ|`. L1/L2 norms of weights are the regularizers in Unit 2.
- **Matrix multiplication:** (m×n)(n×p) → m×p, cost O(mnp). A linear layer is `y = Wx + b`. Not commutative; associative (which is why stacked linear layers collapse into one).
- **Rank:** number of linearly independent rows/columns. Low-rank matrices can be factored as `W ≈ BA` (B: d×r, A: r×k, r ≪ d): this is exactly the idea behind **LoRA** and matrix-factorization recommenders.
- **Inverse and solving systems:** `Ax = b`; `(XᵀX)⁻¹Xᵀy` in linear regression. Singular (non-invertible) when columns are linearly dependent (multicollinearity) → use the pseudo-inverse or ridge (`XᵀX + λI` is always invertible for λ > 0).
- **Eigenvalues and eigenvectors:** `Av = λv`: v is a direction that A only stretches (by λ), never rotates. For a **symmetric** matrix (e.g. a covariance matrix) eigenvalues are real and eigenvectors orthogonal: `A = QΛQᵀ`. *Intuition (asked at Microsoft):* for a covariance matrix, eigenvectors are the axes along which data spreads, and eigenvalues are the variance along those axes → PCA.
- **Positive (semi-)definite:** `xᵀAx ≥ 0` for all x; covariance matrices and Hessians of convex functions are PSD.
- **SVD:** any matrix `X = UΣVᵀ` (U, V orthogonal, Σ diagonal with singular values ≥ 0). Used for PCA, low-rank approximation (truncated SVD is the best rank-k approximation in Frobenius norm: Eckart–Young), latent semantic analysis, recommender systems.
- **Trace and determinant:** trace = Σλᵢ, det = Πλᵢ; det = 0 ⇔ singular.
- **Jacobian** (matrix of first partial derivatives of a vector function) and **Hessian** (matrix of second derivatives of a scalar function: curvature).

**Worked example (2×2 eigen):** A = [[2, 1], [1, 2]]. `det(A − λI) = (2−λ)² − 1 = 0` → λ = 3, 1. For λ = 3: (A − 3I)v = 0 → v = (1, 1)/√2; for λ = 1: v = (1, −1)/√2. If A were a covariance matrix, the data spreads 3× more along (1,1) than along (1,−1): PC1 = (1,1)/√2, explaining 3/(3+1) = 75% of the variance.

### 1.2 Probability

- **Rules:** `P(A∪B) = P(A) + P(B) − P(A∩B)`; conditional `P(A|B) = P(A∩B)/P(B)`; independence `P(A∩B) = P(A)P(B)`; **chain rule** `P(x₁…xₙ) = Π P(xᵢ | x₁…xᵢ₋₁)` (the definition of an autoregressive language model).
- **Bayes' theorem:** `P(H|D) = P(D|H)·P(H) / P(D)`: posterior ∝ likelihood × prior. Classic question: a disease with 1% prevalence, a test with 99% sensitivity and 5% false-positive rate. P(disease | +) = 0.99·0.01 / (0.99·0.01 + 0.05·0.99) = 0.0099/0.0594 ≈ **16.7%** (base-rate fallacy).
- **Expectation and variance:** `E[aX + b] = aE[X] + b`; `Var(X) = E[X²] − E[X]²`; `Var(aX) = a²Var(X)`; for independent X, Y: `Var(X+Y) = Var(X) + Var(Y)`. **Covariance** `Cov(X,Y) = E[XY] − E[X]E[Y]`; **correlation** = Cov/(σₓσᵧ) ∈ [−1, 1] (only linear dependence; zero correlation ≠ independence).
- **Distributions to know:**

| Distribution | Use | Mean | Variance |
|---|---|---|---|
| Bernoulli(p) | one binary outcome | p | p(1−p) |
| Binomial(n, p) | # successes in n trials | np | np(1−p) |
| Geometric(p) | trials until first success | 1/p | (1−p)/p² |
| Poisson(λ) | counts of rare events per interval | λ | λ |
| Uniform(a, b) | equal likelihood | (a+b)/2 | (b−a)²/12 |
| Gaussian N(μ, σ²) | sums of many effects (CLT), noise | μ | σ² |
| Exponential(λ) | waiting times (memoryless) | 1/λ | 1/λ² |
| Categorical / Multinomial | softmax outputs, token sampling | | |
| Beta / Dirichlet | priors over probabilities | | |

- **Law of large numbers:** sample mean → true mean. **Central limit theorem:** the mean of n i.i.d. variables (finite variance) is ≈ Gaussian with variance σ²/n → the standard error of a mean is σ/√n; basis of confidence intervals and A/B tests.
- **MLE vs MAP:** **MLE** picks θ maximizing `P(data | θ)`; **MAP** maximizes `P(data | θ)·P(θ)`. Key links: **minimizing MSE = MLE under Gaussian noise; minimizing cross-entropy = MLE for a categorical/Bernoulli model; L2 regularization = MAP with a Gaussian prior; L1 = MAP with a Laplace prior.**
- *(derive)* **MLE of a coin's bias:** with h heads in n tosses, L(p) = pʰ(1−p)ⁿ⁻ʰ; log L = h log p + (n−h) log(1−p); set derivative to 0: h/p − (n−h)/(1−p) = 0 → **p̂ = h/n**.

### 1.3 Statistics

- **Sample vs population;** unbiased sample variance divides by **n − 1** (Bessel's correction).
- **Hypothesis testing:** null H₀ (no effect) vs alternative H₁. **p-value** = probability of seeing data at least this extreme *if H₀ were true* (not the probability H₀ is true). Reject H₀ if p < α (commonly 0.05). **Type I error** = false positive (rate α); **Type II error** = false negative (rate β); **power** = 1 − β (increase with more samples or larger effect).
- **Tests:** z-test/t-test (compare means; paired vs two-sample), **chi-square** (categorical independence / goodness of fit), ANOVA (≥ 3 groups), Mann–Whitney (non-parametric), proportion z-test (conversion rates).
- **Confidence interval (95%):** `x̄ ± 1.96·σ/√n`: a procedure that captures the true parameter in 95% of repeated experiments. **Bootstrap:** resample with replacement to estimate the uncertainty of any metric.
- **Multiple testing:** testing many hypotheses inflates false positives → Bonferroni (α/m) or Benjamini–Hochberg (FDR).
- **Correlation ≠ causation;** confounders, Simpson's paradox (a trend reverses when groups are combined), selection/survivorship bias.

### 1.4 Calculus and optimization

- **Gradient** ∇f points to the steepest increase; gradient descent steps against it. **Chain rule:** `d/dx f(g(x)) = f'(g(x))·g'(x)`: backpropagation is the chain rule applied systematically.
- **Useful derivatives:** `d/dx eˣ = eˣ`; `d/dx log x = 1/x`; *(derive)* **sigmoid** `σ(z) = 1/(1+e⁻ᶻ)`, `σ'(z) = e⁻ᶻ/(1+e⁻ᶻ)² = σ(z)(1 − σ(z))` (max 0.25 at z = 0); **tanh'** = 1 − tanh²; **softmax + cross-entropy** gradient w.r.t. logits = **p − y** (prediction minus one-hot label); `∂(wᵀx)/∂w = x`; `∂(xᵀAx)/∂x = (A + Aᵀ)x`.
- **Convexity:** a convex function has one global minimum (linear/logistic regression, SVM losses are convex; neural networks are not). Second-derivative test / Hessian PSD.
- **Constrained optimization:** Lagrange multipliers (used to derive PCA and SVM duals). **Second-order methods** (Newton, L-BFGS) use curvature: faster convergence but the Hessian is O(d²) memory, impractical for large networks.

### 1.5 Information theory

- **Entropy** `H(p) = −Σ p log p`: average surprise/uncertainty (max for uniform; 0 for a certain outcome). Fair coin = 1 bit.
- **Cross-entropy** `H(p, q) = −Σ p log q`: cost of encoding data from p using model q; the classification and language-model loss.
- **KL divergence** `D_KL(p‖q) = Σ p log(p/q) ≥ 0`, = 0 iff p = q; **not symmetric**. `H(p, q) = H(p) + D_KL(p‖q)` → minimizing cross-entropy = minimizing KL to the data distribution. Appears in VAEs, knowledge distillation, RLHF (KL penalty to the reference model).
- **Mutual information** `I(X;Y) = H(X) − H(X|Y)`: feature selection; information gain in decision trees.
- **Perplexity** = `exp(cross-entropy per token)`: "effective number of choices" per token for a language model. Lower is better.

## UNIT 2: ML Fundamentals

### 2.1 The learning setup

- **Supervised** (labelled: regression, classification), **unsupervised** (clustering, dimensionality reduction, density estimation), **self-supervised** (labels made from the data itself: next-token prediction, masked LM, contrastive learning), **semi-supervised** (few labels + many unlabelled), **reinforcement learning** (agent, state, action, reward, policy; maximize cumulative reward).
- **Parametric** (fixed number of parameters: linear models, neural nets) vs **non-parametric** (grows with data: kNN, kernel methods, trees).
- **Discriminative** (model P(y|x): logistic regression, SVM, most neural classifiers) vs **generative** (model P(x, y) or P(x): Naive Bayes, GMM, VAEs, GANs, diffusion, LLMs).
- **Empirical risk minimization:** choose f minimizing average loss on training data + regularization; we really care about **generalization** to unseen data from the same distribution.
- **Workflow:** problem + metric → data collection/cleaning → split (train/validation/test) → baseline → features/model → evaluate + error analysis → tune → final test → deploy → monitor → retrain.

### 2.2 Bias–variance trade-off

**Expected test error = bias² + variance + irreducible noise.**

| | High bias (underfitting) | High variance (overfitting) |
|---|---|---|
| Symptom | high train error ≈ high validation error | low train error ≪ validation error |
| Cause | model too simple, weak features, too much regularization | model too complex, too little data, noise memorized |
| Fixes | bigger model, more features, less regularization, train longer, boosting | more data, augmentation, regularization, dropout, early stopping, simpler model, bagging/ensembles |

**Learning curves** (error vs training-set size) diagnose which: converging high curves = bias; a persistent gap = variance (more data helps). *Modern note:* very large neural nets show **double descent**: test error can fall again past the interpolation threshold, so "bigger = more overfitting" is not always true.

### 2.3 Regularization

- **L2 / ridge / weight decay:** loss + λΣw². Shrinks all weights smoothly toward 0, never exactly 0; stabilizes correlated features; Gaussian prior.
- **L1 / lasso:** loss + λΣ|w|. Drives many weights **exactly to zero → sparse model → built-in feature selection** (IDfy: "which regularization gives sparse weights / feature selection?" → **L1**). Geometric reason: the L1 ball has corners on the axes, so the loss contour usually touches it at a corner where some coordinates are 0. Laplace prior.
- **Elastic net:** L1 + L2 (sparse but stable with correlated features).
- **Neural-net regularizers:** **dropout** (randomly zero activations with prob p during training, scale by 1/(1−p): an implicit ensemble; off at inference), **early stopping**, **data augmentation**, **label smoothing**, weight decay (AdamW), batch norm (mild), stochastic depth, mixup/cutmix.
- **Trees:** max depth, min samples per leaf, pruning; boosting: learning rate (shrinkage), subsampling, column sampling.

### 2.4 Validation and data splits

- **Train / validation / test:** fit on train, tune hyperparameters on validation, report once on test. **Never tune on the test set.**
- **k-fold cross-validation:** k train/validate rounds; average the metric (more reliable with small data). **Stratified** k-fold keeps class ratios. **Group k-fold** keeps all rows of a user/patient in one fold. **Time series:** forward-chaining (train on the past, validate on the future), never shuffle.
- **Data leakage** (a top interview topic): information unavailable at prediction time sneaks into training. Examples: fitting the scaler/imputer on all data before splitting; features computed using the target (target encoding without out-of-fold); future information in time series; duplicate or near-duplicate rows across splits; patient-level leakage in medical images. Symptom: validation results that are "too good". Fix: build preprocessing inside a pipeline fitted only on training folds.
- **Train/test distribution mismatch** (TCS Research asked): check with **adversarial validation** (train a classifier to distinguish train vs test rows; AUC ≫ 0.5 means they differ); fix by reweighting, collecting representative data, or domain adaptation.
- **Hyperparameter search:** grid, random (better than grid in high dimensions), Bayesian optimization (Optuna), early-stopping schedulers (Hyperband/ASHA).

### 2.5 Feature engineering and preprocessing

- **Scaling:** standardization `(x − μ)/σ` or min–max. Needed for gradient-based, distance-based (kNN, k-means, SVM) and regularized models; **not needed for tree models** (split thresholds are scale-invariant).
- **Categorical encoding:** one-hot (low cardinality), ordinal (ordered categories), target/mean encoding (high cardinality; do out-of-fold to avoid leakage), frequency encoding, hashing trick, **learned embeddings** (deep models).
- **Missing values:** drop, impute (mean/median/mode, kNN, model-based), add a "was missing" indicator (missingness is often informative); tree libraries (XGBoost/LightGBM) handle missing values natively.
- **Outliers:** detect (IQR rule, z-score, isolation forest); clip/winsorize, log-transform skewed features, use robust losses (Huber, MAE).
- **Feature creation:** ratios, interactions, polynomial terms, date parts (hour, weekday), aggregates (user's mean spend over 7 days), text (TF-IDF, embeddings), image (CNN embeddings).
- **Feature selection vs feature extraction** (Schneider asked): **selection** keeps a subset of original features: *filter* (correlation, chi-square, mutual information), *wrapper* (recursive feature elimination, forward/backward selection), *embedded* (L1, tree importance). **Extraction** builds new features from combinations: PCA, LDA, autoencoders, embeddings. Selection keeps interpretability; extraction can capture more information in fewer dimensions.
- **Curse of dimensionality:** volume grows exponentially; points become nearly equidistant, so distance-based methods degrade; need far more data → reduce dimension, regularize.

### 2.6 Imbalanced data

- Accuracy is misleading (99% negatives → 99% accuracy by predicting "negative" always). Use **precision, recall, F1, PR-AUC**, cost-based metrics.
- **Data level:** undersample the majority, oversample the minority, **SMOTE** (synthetic minority points by interpolating neighbours); resample only the training set.
- **Algorithm level:** **class weights** in the loss, **focal loss** (down-weights easy examples), threshold tuning, anomaly-detection framing for extreme imbalance.
- **Evaluation:** stratified splits; report per-class metrics; calibrate probabilities if they drive decisions.

## UNIT 3: Classical ML Algorithms

### 3.1 Linear regression

- Model `ŷ = wᵀx + b`; loss **MSE** = (1/n)Σ(y − ŷ)². *(derive)* Normal equation: ∇ = −2Xᵀ(y − Xw) = 0 → **w = (XᵀX)⁻¹Xᵀy** (O(nd² + d³)); for large d or n use gradient descent: `w ← w − η·(2/n)Xᵀ(Xw − y)`.
- **Assumptions:** linear relationship, independent errors, homoscedasticity (constant variance), normal residuals (for inference), little multicollinearity (check VIF).
- **Ridge** closed form `w = (XᵀX + λI)⁻¹Xᵀy`. **R²** = 1 − SS_res/SS_tot; adjusted R² penalizes extra features.
- Non-linear patterns via polynomial/basis features (still linear in the parameters).

### 3.2 Logistic regression

- `P(y=1|x) = σ(wᵀx + b)`; decision boundary `wᵀx + b = 0` is linear. Loss = **binary cross-entropy** `−[y log p + (1−y) log(1−p)]` (= negative log-likelihood of a Bernoulli model). Convex; gradient **∂L/∂w = (p − y)x** (same form as linear regression).
- **Why not linear regression for classification? Why sigmoid?** (IDfy) Linear outputs are unbounded (not probabilities), a few extreme points tilt the line and move the threshold, and squared error on 0/1 labels with a sigmoid is non-convex and has vanishing gradients when wrong. The sigmoid maps scores to (0, 1); with cross-entropy the loss is convex and the gradient is simply (p − y)x.
- **Log-odds interpretation:** `log(p/(1−p)) = wᵀx + b`: a one-unit increase in xⱼ multiplies the odds by e^{wⱼ}.
- **Multiclass:** softmax regression `pₖ = e^{zₖ}/Σⱼe^{zⱼ}` with categorical cross-entropy, or one-vs-rest.

### 3.3 Naive Bayes, kNN, SVM

- **Naive Bayes:** `P(c|x) ∝ P(c)·Πᵢ P(xᵢ|c)` assuming features are conditionally independent given the class. Variants: multinomial (word counts), Bernoulli, Gaussian. **Laplace smoothing** avoids zero probabilities. Fast, strong baseline for text/spam even when the assumption is false.
- **k-Nearest Neighbours:** predict by majority vote (or average) of the k closest training points. No training ("lazy"), O(nd) per query (use KD-trees/ANN for speed); needs feature scaling; small k → high variance, large k → high bias; struggles in high dimensions.
- **SVM:** finds the **maximum-margin hyperplane**; margin = 2/‖w‖; hard margin: minimize ½‖w‖² s.t. yᵢ(wᵀxᵢ + b) ≥ 1. **Soft margin** adds slack with penalty **C** (large C = less regularization). Equivalent to **hinge loss** `max(0, 1 − y·f(x))` + L2. **Support vectors** are the points on/inside the margin. **Kernel trick:** replace dot products with a kernel K(x, x') (RBF `exp(−γ‖x−x'‖²)`, polynomial) to get non-linear boundaries without computing the high-dimensional mapping. Training O(n²)–O(n³): poor for very large n.

### 3.4 Decision trees

- Greedy recursive splitting choosing the feature/threshold with the best **impurity reduction**.
- **Entropy** `H = −Σ pᵢ log₂ pᵢ`; **Gini** `G = 1 − Σ pᵢ²`. Both 0 for a pure node; max at uniform (2 classes: entropy 1, Gini 0.5). **Information gain** = H(parent) − Σ (nₖ/n)·H(childₖ). Regression trees use variance (MSE) reduction.
- *(worked)* Parent: 10 samples (5 +, 5 −) → H = 1. Split A: left (4+, 1−), right (1+, 4−): each child H = −0.8 log₂0.8 − 0.2 log₂0.2 ≈ 0.722 → IG = 1 − 0.722 = **0.278**. Gini of parent 0.5; each child 1 − (0.64 + 0.04) = 0.32 → Gini decrease 0.18.
- Pros: interpretable, handles mixed types and non-linearity, no scaling needed. Cons: **high variance / overfits** (control depth, min leaf size, pruning), unstable, axis-aligned splits.

### 3.5 Ensembles

- **Bagging** (bootstrap aggregating): train models on bootstrap samples in parallel and **average/vote** → reduces **variance**.
- **Random forest:** bagged trees + **random feature subset at each split** (√d for classification) to decorrelate the trees. Prediction = **majority vote** (classification; or average of class probabilities in scikit-learn) / mean (regression) (TCS Research asked "majority voting?" → yes, conceptually). **Out-of-bag (OOB) error** ≈ free validation (each tree skips ~36.8% of rows). Feature importance (impurity-based, biased toward high-cardinality features; prefer permutation importance/SHAP).
- **Boosting:** models trained **sequentially**, each fixing the previous ones' errors → reduces **bias**. **AdaBoost** re-weights misclassified points. **Gradient boosting:** each new tree fits the **negative gradient of the loss** (for MSE, the residuals); prediction = sum of trees × learning rate.
- **XGBoost / LightGBM / CatBoost:** regularized gradient boosting (L1/L2 on leaf weights, second-order gradients, shrinkage, row/column subsampling, histogram-based splits, native missing-value handling; LightGBM grows leaf-wise; CatBoost handles categoricals with ordered target statistics). **The default winner on tabular data.**
- **Stacking:** a meta-model learns to combine base models' out-of-fold predictions. **Voting/blending:** simple averages.
- **Bagging vs boosting:** parallel vs sequential; variance vs bias reduction; robust to noise vs can overfit noisy labels; RF needs little tuning, boosting needs tuning (learning rate, depth, n_trees, early stopping).

### 3.6 Clustering

- **k-means:** initialize k centroids (**k-means++** spreads them out), assign points to nearest centroid, recompute means, repeat until stable. Minimizes within-cluster sum of squares (inertia); O(nkd) per iteration; converges to a local minimum (run several inits). Assumes spherical, similar-size clusters; scale features first. **Choosing k:** elbow on inertia, **silhouette score** `(b − a)/max(a, b)` (a = mean intra-cluster distance, b = mean distance to nearest other cluster; range −1 to 1), gap statistic, business need.
- **Hierarchical (agglomerative):** repeatedly merge the closest clusters (linkage: single, complete, average, Ward); dendrogram; no k needed upfront; O(n²) memory.
- **DBSCAN:** density-based: core points have ≥ minPts within ε; finds arbitrary shapes and labels **noise/outliers**; no k; struggles with varying densities (HDBSCAN fixes this).
- **Gaussian Mixture Model + EM:** soft assignments; **E-step** computes each point's responsibility for each Gaussian, **M-step** re-estimates means/covariances/weights; k-means is the hard-assignment, equal-spherical-covariance special case.
- **Evaluating clustering (Flipkart: "an unsupervised algorithm of your choice and how to evaluate it"):** internal (silhouette, Davies–Bouldin, Calinski–Harabasz, inertia), external if labels exist (Adjusted Rand Index, NMI, purity), and downstream usefulness/stability across seeds and subsamples.

### 3.7 Dimensionality reduction

**PCA (asked at Flipkart, Microsoft, SAP, Schneider): know it end to end.**

1. **Center** the data (subtract feature means; standardize if units differ).
2. **Covariance matrix** `Σ = (1/(n−1)) XᵀX` (d×d).
3. **Eigen-decompose:** `Σv = λv`. Eigenvectors = **principal directions** (orthogonal); eigenvalues = **variance along each direction**.
4. Sort by eigenvalue, keep top k eigenvectors `W` (d×k).
5. **Project:** `Z = XW` (n×k). Reconstruct with `X̂ = ZWᵀ`.

- **Objective:** PC1 is the unit vector maximizing projected variance `vᵀΣv` s.t. ‖v‖ = 1. *(derive)* Lagrangian `vᵀΣv − λ(vᵀv − 1)` → gradient `2Σv − 2λv = 0` → **Σv = λv**, and the variance achieved is vᵀΣv = λ, so pick the largest λ. Equivalently PCA **minimizes reconstruction error**.
- **Explained variance ratio** of PC i = λᵢ/Σλⱼ; choose k to keep e.g. 95% (scree plot).
- **Via SVD:** X = UΣVᵀ; columns of V are principal directions; λᵢ = σᵢ²/(n−1). Numerically preferred.
- **Limitations:** linear only; sensitive to scaling and outliers; components hard to interpret; ignores labels.
- **Others:** **LDA** (supervised: maximizes between-class / within-class variance; at most C−1 components), **kernel PCA** (non-linear), **t-SNE** (preserves local neighbourhoods for 2-D visualization; not for features; distances between clusters meaningless), **UMAP** (faster, preserves more global structure), **autoencoders** (non-linear learned compression).

### 3.8 Recommender systems (Flipkart, Atlassian favourites)

- **Content-based:** recommend items similar to what the user liked (item features/embeddings). Handles new items; limited serendipity.
- **Collaborative filtering:** user–user or item–item similarity from the interaction matrix; **matrix factorization** `R ≈ UVᵀ` (user and item embeddings; trained with ALS or SGD on observed entries + L2). Implicit feedback (clicks, views) uses weighted losses / negative sampling.
- **Two-tower / deep models:** user tower and item tower produce embeddings; dot product = relevance; serve with ANN search for candidate generation; then a heavier **ranking model** (GBDT or deep network with cross features) and **re-ranking** for diversity, freshness, business rules.
- **Cold start:** content features, popularity, onboarding questions, exploration (bandits).
- **Metrics:** offline **Recall@k, Precision@k, NDCG, MAP, MRR, coverage, diversity**; online CTR, conversion, dwell time, retention via A/B tests.

### 3.9 Anomaly detection and time series

- **Anomaly detection:** statistical (z-score, IQR), **isolation forest** (anomalies are isolated with fewer random splits), one-class SVM, LOF (local density), autoencoder reconstruction error. Evaluate with precision@k/PR-AUC on labelled incidents.
- **Time series:** trend + seasonality + residual decomposition; stationarity (ADF test; differencing); **ARIMA/SARIMA**, exponential smoothing (Holt–Winters), Prophet; ML with lag/rolling-window features + GBDT; deep (LSTM, Temporal CNN, Transformers). **Validate with forward-chaining splits**; metrics MAE, RMSE, MAPE/sMAPE.

## UNIT 4: Evaluation Metrics and Experimentation

### 4.1 Classification

**Confusion matrix:** TP, FP (false alarm, type I), FN (miss, type II), TN.

| Metric | Formula | Use when |
|---|---|---|
| Accuracy | (TP+TN)/all | balanced classes, equal costs |
| Precision | TP/(TP+FP) | false positives costly (spam filter, recommendations) |
| Recall / sensitivity / TPR | TP/(TP+FN) | misses costly (cancer screening, fraud) |
| Specificity / TNR | TN/(TN+FP) | medical tests |
| FPR | FP/(FP+TN) | ROC x-axis |
| F1 | 2PR/(P+R) | single number balancing P and R |
| Fβ | (1+β²)PR/(β²P+R) | β > 1 weights recall more |

- **ROC curve:** TPR vs FPR over all thresholds; **AUC-ROC** = probability a random positive is scored above a random negative (0.5 random, 1.0 perfect); threshold-independent and insensitive to class ratio, which can look optimistic under heavy imbalance → prefer **PR curve / average precision (PR-AUC)**.
- **Threshold choice:** depends on costs; pick from the PR/ROC curve to meet a recall target or minimize expected cost.
- **Multiclass averaging:** **macro** (mean of per-class scores, treats classes equally), **micro** (pool counts, dominated by frequent classes), **weighted**.
- **Probabilistic quality:** log loss, Brier score; **calibration** (reliability diagram; fix with Platt scaling, isotonic regression, temperature scaling).
- *(worked)* 100 patients, 10 sick. Model flags 15; 8 of them sick. TP 8, FP 7, FN 2, TN 83. Precision 8/15 = 0.53, recall 8/10 = 0.8, F1 = 2·0.53·0.8/1.33 ≈ 0.64, accuracy 91/100 = 0.91.

### 4.2 Regression, ranking and generation

- **Regression:** MSE/RMSE (penalize large errors, same units for RMSE), MAE (robust to outliers, median-optimal), Huber (mix), R², MAPE (undefined at 0; asymmetric).
- **Ranking/retrieval:** Precision@k, **Recall@k**, **MRR** (mean of 1/rank of the first relevant item), **MAP**, **NDCG@k** (`DCG = Σ (2^{rel}−1)/log₂(i+1)`, normalized by the ideal ordering; handles graded relevance and position).
- **Text generation:** **perplexity** (LM fit), **BLEU** (n-gram precision + brevity penalty; translation), **ROUGE** (n-gram/LCS recall; summarization), chrF, BERTScore (embedding similarity), exact match / F1 (QA), pass@k (code), **human evaluation and LLM-as-judge** (Unit 10).
- **Detection/segmentation:** IoU, mAP@[.5:.95], Dice (Unit 6).

### 4.3 A/B testing and online evaluation

- **Design:** hypothesis + primary metric (e.g. conversion) + guardrail metrics (latency, revenue, complaints); randomize by user; compute **sample size** from baseline rate, minimum detectable effect, α (0.05) and power (0.8); run full weekly cycles; don't peek and stop early (or use sequential testing).
- **Analysis:** two-proportion z-test or t-test, confidence interval of the lift; check sample-ratio mismatch; segment carefully (multiple testing).
- **Pitfalls:** novelty/primacy effects, network effects/interference (use cluster randomization), seasonality, Simpson's paradox, offline–online metric mismatch.
- **Alternatives:** interleaving (ranking), **multi-armed bandits** (ε-greedy, UCB, Thompson sampling) trade exploration vs exploitation, **shadow** and **canary** deployments (Unit 13).
- **Offline vs online:** offline metrics (AUC, NDCG) are proxies; always confirm with an online experiment on the business metric.

## UNIT 5: Deep Learning Fundamentals

### 5.1 Neurons and MLPs

- **Neuron** (Navi: "what is a neuron?"): computes a weighted sum of inputs plus a bias and passes it through a non-linear activation: `a = φ(wᵀx + b)`. Inspired loosely by biological neurons.
- **MLP / feed-forward network:** layers `h = φ(Wx + b)`. **Universal approximation theorem:** one hidden layer with enough units can approximate any continuous function on a compact set; depth makes it far more parameter-efficient.
- **Why non-linear activations?** (IDfy: "a linear layer with no non-linearity?") Composition of linear maps is linear: `W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂)`. Without non-linearity any deep network collapses to **one linear layer** and can only draw linear boundaries (cannot even learn XOR).

### 5.2 Backpropagation (CloudPhysician: "derive for a given architecture")

Backprop = **chain rule** applied from the loss back to every parameter, reusing intermediate results (reverse-mode autodiff): one forward pass + one backward pass ≈ 3× the cost of a forward pass.

*(derive)* Network: `z₁ = W₁x + b₁`, `h = ReLU(z₁)`, `z₂ = W₂h + b₂`, `p = softmax(z₂)`, `L = −Σ yₖ log pₖ`.

- `∂L/∂z₂ = p − y` (softmax + cross-entropy simplification)
- `∂L/∂W₂ = (p − y)hᵀ`, `∂L/∂b₂ = p − y`
- `∂L/∂h = W₂ᵀ(p − y)`
- `∂L/∂z₁ = W₂ᵀ(p − y) ⊙ 1[z₁ > 0]` (ReLU derivative is a 0/1 mask)
- `∂L/∂W₁ = (∂L/∂z₁)xᵀ`, `∂L/∂b₁ = ∂L/∂z₁`

Scalar sigmoid example: `z = wx + b`, `a = σ(z)`, `ŷ = v·a`, `L = ½(ŷ − y)²` → `∂L/∂v = (ŷ − y)a`, `∂L/∂w = (ŷ − y)·v·σ(z)(1 − σ(z))·x`.

**Computational graph view:** each node stores its local derivative; gradients from multiple paths **add** (that is why residual connections help: the identity path always contributes gradient 1).

### 5.3 Activation functions

| Activation | Formula | Range | Notes |
|---|---|---|---|
| Sigmoid | 1/(1+e⁻ᶻ) | (0, 1) | saturates; max gradient 0.25; not zero-centred; use for binary outputs / gates |
| Tanh | (eᶻ−e⁻ᶻ)/(eᶻ+e⁻ᶻ) | (−1, 1) | zero-centred, still saturates; RNN/LSTM |
| ReLU | max(0, z) | [0, ∞) | cheap, no saturation for z > 0, sparse; "dying ReLU" (stuck at 0) |
| Leaky ReLU / PReLU | max(αz, z) | ℝ | fixes dying ReLU |
| ELU / SELU | smooth negative part | | self-normalizing (SELU) |
| GELU | z·Φ(z) | | smooth; BERT, GPT |
| SiLU / Swish | z·σ(z) | | smooth; SwiGLU in LLaMA FFNs |
| Softmax | e^{zᵢ}/Σe^{zⱼ} | probabilities | output layer for multi-class; subtract max(z) for numerical stability |

### 5.4 Vanishing and exploding gradients

- **Cause:** backprop multiplies many per-layer derivatives/Jacobians. If they are typically < 1 (sigmoid' ≤ 0.25, saturated units) the gradient **shrinks exponentially** toward the early layers (they stop learning); if > 1 it **explodes** (loss → NaN). RNNs suffer the same across time steps.
- **Fixes:** ReLU-family activations; **proper initialization** (Xavier/Glorot for tanh/sigmoid: Var(w) = 2/(n_in + n_out); **He/Kaiming** for ReLU: Var(w) = 2/n_in); **normalization** (BatchNorm/LayerNorm); **residual connections**; **gradient clipping** (by global norm: for exploding gradients, standard in RNN/transformer training); LSTM/GRU gating; careful learning rates/warm-up.
- **Initialization pitfall:** all-zero (or identical) weights make every neuron in a layer compute the same thing forever (**symmetry is never broken**). Biases can start at zero.

### 5.5 Optimizers (IDfy: "what can be used instead of gradient descent, and why do they exist?")

- **Batch GD** (exact gradient, slow per step), **SGD** (one sample, noisy), **mini-batch SGD** (standard; batch 32–4096; noise helps escape sharp minima).
- **Momentum:** `v ← βv + g; w ← w − ηv`: accumulates velocity in consistent directions, damps zig-zag in ravines, rolls through plateaus/saddles. **Nesterov** looks ahead before computing the gradient.
- **Adagrad:** per-parameter rate divided by √(sum of all past g²): good for sparse features, but the rate decays to zero.
- **RMSProp:** uses an exponential moving average of g² instead (rate does not die).
- **Adam:** momentum (1st moment m) + RMSProp (2nd moment v) + bias correction: `m ← β₁m + (1−β₁)g`, `v ← β₂v + (1−β₂)g²`, `m̂ = m/(1−β₁ᵗ)`, `v̂ = v/(1−β₂ᵗ)`, `w ← w − η·m̂/(√v̂ + ε)` (β₁ = 0.9, β₂ = 0.999, ε = 1e−8). **AdamW** applies weight decay directly to weights instead of via the gradient (correct regularization with adaptive methods); default for transformers.
- **Why they came into existence:** plain SGD struggles with **ill-conditioned** surfaces (very different curvature per direction → zig-zag), **saddle points/plateaus**, **noisy gradients**, sparse features and needs careful global learning-rate tuning. Adaptive methods give each parameter its own effective step size.
- **Trade-off to mention:** Adam converges faster with less tuning; well-tuned SGD + momentum often generalizes slightly better in vision. Memory: Adam stores 2 extra tensors per parameter (important for LLM training memory).
- **Learning-rate schedules:** step decay, exponential, **cosine annealing**, **linear warm-up** (critical for transformers/Adam early instability), one-cycle, reduce-on-plateau. **LR finder** sweeps the rate to pick a good one. Learning rate is the single most important hyperparameter.
- **Second-order:** Newton/L-BFGS use curvature; impractical for large nets (Hessian is d×d).

### 5.6 Normalization

- **BatchNorm:** for each feature/channel, normalize by the **mini-batch** mean and variance, then scale and shift with learnable γ, β. Smooths the loss landscape, allows higher learning rates, mild regularization. **Train vs inference differ:** inference uses running averages of mean/variance (a common bug is forgetting `model.eval()`). Weak with small batches and awkward for variable-length sequences.
- **LayerNorm:** normalize across features **within each sample**; independent of batch size; standard in transformers and RNNs. **RMSNorm** (LLaMA) drops mean-centering: cheaper.
- **GroupNorm / InstanceNorm:** per-sample groups of channels (detection/segmentation with small batches) / per-sample per-channel (style transfer).
- **Pre-LN vs Post-LN transformers:** Pre-LN (`x + Attn(LN(x))`) trains more stably at depth and is used by modern LLMs; Post-LN (original paper) needs careful warm-up.

### 5.7 Loss functions

| Task | Loss |
|---|---|
| Regression | MSE (Gaussian noise), MAE (Laplace / robust), Huber, quantile (pinball) loss |
| Binary classification | binary cross-entropy (with logits for stability), hinge (SVM), focal loss (imbalance) |
| Multi-class | categorical cross-entropy (+ label smoothing) |
| Multi-label | sigmoid + BCE per label |
| Segmentation | pixel-wise CE, Dice / IoU loss, focal |
| Metric learning / embeddings | contrastive, **triplet** `max(0, d(a,p) − d(a,n) + margin)` (FaceNet/VGGFace), InfoNCE (CLIP, SimCLR) |
| Distributions | KL divergence (VAE, distillation), ELBO |
| Ranking | pairwise (RankNet / BPR), listwise (ListNet, LambdaRank) |

*Why cross-entropy rather than MSE for classification?* CE is the MLE for categorical outputs, is convex in the logits for linear models, and its gradient `p − y` does not vanish when the prediction is confidently wrong (MSE + sigmoid does).

### 5.8 Training recipe and debugging

1. Start simple: a baseline (logistic regression/GBDT or a small network); **overfit a single batch** first (loss → ~0 proves the pipeline works).
2. Check data: shapes, label alignment, normalization, augmentations visually, class balance, leakage.
3. Choose loss + metric; set a sensible LR (LR finder), AdamW, warm-up + cosine, gradient clipping.
4. Monitor train/val loss curves, gradient norms, learning rate, activation statistics.
5. Regularize only after the model can fit: dropout, weight decay, augmentation, early stopping.
6. Error analysis on validation mistakes (by class/slice), then iterate on data before architecture.

**Symptoms → causes:** loss NaN → LR too high, exploding gradients, log(0), fp16 overflow; loss flat → LR too low/high, dead ReLUs, bug in labels, frozen layers; train good / val bad → overfitting or leakage/mismatch; val better than train → dropout/augmentation active only in training (normal) or leakage.

**Efficiency:** **mixed precision** (fp16/bf16 compute with fp32 master weights; bf16 avoids loss scaling), gradient accumulation (simulate larger batches), gradient checkpointing (recompute activations to save memory), data/model/pipeline/tensor parallelism, ZeRO/FSDP (shard optimizer states, gradients, parameters across GPUs).

## UNIT 6: CNNs and Computer Vision

### 6.1 Convolutions

- A convolution slides a small **learnable kernel** over the input; **weight sharing** + **local connectivity** → far fewer parameters than dense layers and **translation equivariance** (pooling adds some invariance).
- **Output size = ⌊(W − K + 2P)/S⌋ + 1** (input W, kernel K, padding P, stride S). "Same" padding for stride 1: P = (K − 1)/2.
- **Parameters** of a conv layer = `K·K·C_in·C_out + C_out` (bias). Example: 3×3 conv, 64 → 128 channels: 3·3·64·128 + 128 = 73,856.
- **FLOPs** ≈ `H_out·W_out·K²·C_in·C_out` multiply-adds.
- **Receptive field** grows with depth/stride/dilation; two stacked 3×3 convs see 5×5 with fewer parameters (VGG insight).
- **Pooling** (max/average) downsamples; **global average pooling** replaces big FC layers. **1×1 convolutions** mix channels cheaply (bottlenecks). **Depthwise-separable convs** (MobileNet) = depthwise K×K per channel + 1×1 pointwise: ~K² times cheaper. **Dilated (atrous)** convs enlarge receptive field without downsampling (segmentation). **Transposed convs** upsample.

### 6.2 Architectures to know

| Model | Key idea |
|---|---|
| LeNet (1998) | conv + pool + FC for digits |
| AlexNet (2012) | ReLU, dropout, GPUs; ImageNet breakthrough |
| VGG (2014) | deep stacks of 3×3 convs; simple but heavy (~138M params) |
| GoogLeNet / Inception | parallel multi-scale branches, 1×1 bottlenecks |
| **ResNet (2015)** | **residual blocks `y = F(x) + x`**: identity path keeps gradients flowing; 50–152+ layers trainable; F only learns the residual |
| DenseNet | each layer gets all previous feature maps |
| MobileNet / EfficientNet | depthwise-separable convs; compound scaling of depth/width/resolution |
| **ViT (2020)** | split image into 16×16 patches → linear embeddings + position → transformer encoder; needs lots of data or pretraining |
| ConvNeXt, Swin | modernized CNN; hierarchical windowed attention |

**Face recognition (CloudPhysician asked VGGFace):** train a CNN to produce **embeddings** where the same identity is close (**triplet loss**, or margin-based softmax like ArcFace); verify by thresholding cosine distance; identify by nearest neighbour in a gallery.

### 6.3 Detection and segmentation

- **Object detection:** predict boxes + classes. **Two-stage** (R-CNN → Fast → **Faster R-CNN** with a Region Proposal Network; accurate) vs **one-stage** (**YOLO**, SSD, RetinaNet with focal loss; fast, real-time). Anchor-based vs anchor-free (FCOS, CenterNet); transformer detectors (**DETR**: set prediction with Hungarian matching). **Non-maximum suppression** removes duplicate boxes (keep highest score, drop boxes with IoU > threshold).
- **IoU** = area of overlap / area of union. **mAP:** average precision (area under the PR curve) per class at IoU threshold(s), averaged over classes (COCO: mean over IoU 0.5:0.95).
- **Semantic segmentation:** per-pixel class. **FCN**, **U-Net** (encoder–decoder with skip connections; medical imaging), DeepLab (atrous convs, ASPP). **Instance segmentation:** Mask R-CNN. **Panoptic** = both. Promptable: **SAM**. Metrics: **mIoU, Dice** = 2|A∩B|/(|A|+|B|).
- **Image-to-image translation** (e.g. night-to-day): pix2pix (paired, conditional GAN + L1), CycleGAN (unpaired, cycle-consistency loss), diffusion-based editing.

### 6.4 Practical CV

- **Transfer learning:** start from ImageNet/CLIP/DINOv2 weights; freeze the backbone and train the head on small data, then unfreeze and fine-tune with a lower LR.
- **Augmentation:** flips, crops, rotation, colour jitter, blur, cutout, **mixup/cutmix**, RandAugment; must preserve the label (no flipping digits "6"/"9" or left/right-sensitive scenes).
- **Self-supervised vision:** contrastive (SimCLR, MoCo), DINO (self-distillation), MAE (masked autoencoders).
- **CLIP:** image encoder + text encoder trained contrastively on 400M image–text pairs (InfoNCE: matching pairs close, others far) → **zero-shot classification** by comparing an image embedding with embeddings of "a photo of a {class}"; backbone of many multimodal models and text-to-image systems.
- **Real-time video inference (CloudPhysician):** frame sampling/skipping, small or distilled models, batching frames, TensorRT + FP16/INT8, tracking between detections, async pipelines (decode → infer → post-process on separate threads), ROI cropping, profiling the bottleneck (often decoding/pre-processing, not the model).

## UNIT 7: Sequence Models and Classical NLP

### 7.1 Text preprocessing and tokenization

- Classical pipeline: lowercasing, punctuation handling, stop-word removal, **stemming** (crude suffix chopping: "studies" → "studi") vs **lemmatization** (dictionary form: "studies" → "study"), n-grams. **Bag of words** and **TF-IDF** `tf(t,d)·log(N/df(t))` (down-weights common words) + linear models remain strong baselines.
- **Subword tokenization** (all modern LMs): fixed vocabulary, no out-of-vocabulary words, rare words split into pieces.
  - **BPE:** start from characters (or bytes); repeatedly **merge the most frequent adjacent pair** into a new token until the vocabulary size is reached. GPT uses **byte-level BPE** (any string is representable).
  - **WordPiece** (BERT): merges chosen by likelihood gain; continuation pieces marked `##`.
  - **Unigram / SentencePiece** (T5, LLaMA): language-agnostic, works on raw text including spaces (▁).
  - Vocabulary-size trade-off: larger vocab → shorter sequences, bigger embedding/softmax matrices. Tokenizer "fertility" (tokens per word) is much higher for low-resource scripts (e.g. Telugu, Devanagari), raising cost and hurting quality → train language-specific tokenizers.

### 7.2 Word embeddings

- **One-hot** vectors are sparse and carry no similarity. **Distributional hypothesis:** words in similar contexts have similar meanings.
- **word2vec:** **skip-gram** (predict context from the centre word) or **CBOW** (predict centre from context), trained with **negative sampling**; famous analogy `king − man + woman ≈ queen`. **GloVe:** factorizes global co-occurrence statistics. **fastText:** adds character n-grams (handles rare/misspelled words).
- **Static vs contextual:** word2vec gives one vector per word ("bank" river vs money share it); ELMo/BERT/GPT give **contextual** embeddings that depend on the sentence.
- **Sentence embeddings:** mean-pooled BERT is weak; **Sentence-BERT** (siamese fine-tuning with contrastive objectives) and modern embedding models (E5, BGE, GTE, OpenAI/Cohere embeddings) are used for semantic search and RAG.

### 7.3 RNN, LSTM, GRU

- **RNN:** `hₜ = tanh(W_h hₜ₋₁ + W_x xₜ + b)`; shares weights across time; trained by **backprop through time (BPTT)**; vanishing/exploding gradients limit memory to short ranges; inherently sequential (no parallelism over time).
- **LSTM:** a **cell state** cₜ carried with additive updates plus gates: **forget** fₜ = σ(·) (what to erase), **input** iₜ (what to write), candidate c̃ₜ = tanh(·), **output** oₜ. `cₜ = fₜ⊙cₜ₋₁ + iₜ⊙c̃ₜ`, `hₜ = oₜ⊙tanh(cₜ)`. The additive cell path lets gradients flow over long spans.
- **GRU:** update and reset gates; no separate cell state; fewer parameters, often similar accuracy.
- **Bidirectional RNNs** read both directions (tagging, not generation). Applications: language modelling, NER/POS tagging, speech, time series.

### 7.4 Seq2seq and attention

- **Encoder–decoder:** an encoder RNN compresses the source into a **single context vector**; a decoder generates the target token by token (**teacher forcing** during training: feed the ground-truth previous token). Bottleneck: one fixed vector for a long sentence.
- **Bahdanau/Luong attention (2014–15):** at each decoding step compute scores between the decoder state and every encoder state, softmax them into weights, and use the weighted sum as context. This removed the bottleneck and led directly to the Transformer (*"Attention Is All You Need"*, 2017), which drops recurrence entirely.
- **Decoding:** greedy, beam search (keep top-B partial sequences), sampling (Unit 9.3).

### 7.5 N-gram language models (Microsoft, Flipkart asked the probability logic)

- **Language model:** a probability distribution over sequences, factorized by the chain rule `P(w₁…wₙ) = Π P(wᵢ | w₁…wᵢ₋₁)`.
- **Markov assumption** (n-gram): condition only on the previous n−1 words. **Bigram MLE:** `P(wᵢ | wᵢ₋₁) = count(wᵢ₋₁, wᵢ) / count(wᵢ₋₁)`.
- *(worked)* Corpus: "&lt;s&gt; I like tea &lt;/s&gt;", "&lt;s&gt; I like coffee &lt;/s&gt;", "&lt;s&gt; you like tea &lt;/s&gt;". P(I | &lt;s&gt;) = 2/3, P(like | I) = 2/2 = 1, P(tea | like) = 2/3, P(&lt;/s&gt; | tea) = 1 → P("I like tea") = 2/3 · 1 · 2/3 · 1 = **4/9**.
- **Sparsity:** unseen n-grams get probability 0 → **smoothing:** add-one (Laplace) `(c + 1)/(N + V)`, add-k, **backoff/interpolation** (mix trigram, bigram, unigram estimates), **Kneser–Ney** (uses how many contexts a word appears in; best classical method).
- **Evaluation:** **perplexity** `PP = P(w₁…w_N)^(−1/N) = exp(−(1/N)Σ log P(wᵢ|context))`. Lower = better; only comparable with the same tokenizer/vocabulary.
- Neural LMs (RNN → Transformer) replace counts with learned embeddings, so similar contexts share statistical strength and context length is no longer limited to n−1.

### 7.6 Common NLP tasks

Text classification (sentiment, intent, toxicity), **NER** and sequence tagging (BIO scheme, CRF layer), question answering (extractive: predict start/end spans; generative), summarization (extractive vs abstractive), machine translation, natural-language inference, semantic similarity, topic modelling (LDA = Latent Dirichlet Allocation: documents as mixtures of topics), information extraction, stance/argument understanding (e.g. classifying whether a political answer addresses the question).

## UNIT 8: Transformers Deep Dive (Apple, Flipkart, SAP)

### 8.1 Why transformers? (the Apple tactic)

*Selected Apple candidate's structure: (1) why they were needed, (2) a short architecture walk-through, (3) how they changed NLP.*

1. **Need:** n-gram models have tiny context; RNN/LSTMs process tokens **sequentially** (no parallelism across time → slow on GPUs), long-range dependencies still degrade, and seq2seq has a fixed-size bottleneck.
2. **Idea:** **self-attention** lets every token directly attend to every other token **in parallel**; path length between any two positions is O(1).
3. **Impact:** massive parallel pretraining on web-scale text → transfer learning (BERT), then scaling decoder-only models (GPT-3 → ChatGPT) → LLMs, and the same architecture conquered vision (ViT), speech (Whisper), proteins and multimodal models.

### 8.2 Scaled dot-product attention

`Attention(Q, K, V) = softmax(Q Kᵀ / √d_k) V`, with `Q = XW_Q`, `K = XW_K`, `V = XW_V` (X: n×d_model).

- **Q (query):** what this token is looking for; **K (key):** what each token offers to be matched on; **V (value):** the information passed along.
- `QKᵀ` (n×n) = **dot-product similarity** between every query and key; softmax over each row turns scores into weights summing to 1; output row i = weighted average of value vectors.
- **Why divide by √d_k?** If q and k components are independent with variance 1, `q·k` has variance d_k; large dot products push softmax into saturated regions (near one-hot) with tiny gradients. Scaling restores unit variance.
- **Self-attention** (Q, K, V from the same sequence) vs **cross-attention** (Q from the decoder, K/V from the encoder output or from another modality).
- **Masks:** **causal mask** (set scores for future positions to −∞ before softmax) so token i only sees ≤ i: required for autoregressive training; **padding mask** to ignore pad tokens.

### 8.3 Multi-head attention

- Split d_model into h heads of size d_k = d_model/h; each head has its own W_Q, W_K, W_V and attends independently; concatenate and project with W_O: `MHA(X) = Concat(head₁…head_h) W_O`.
- Lets the model capture different relations simultaneously (syntax, coreference, position) at roughly the cost of a single full-width head.
- **MQA (multi-query)** shares one K/V head across all query heads; **GQA (grouped-query, LLaMA-2/3)** shares K/V within groups → much smaller KV cache and faster decoding with little quality loss.

### 8.4 Positional information

Attention is **permutation-invariant**, so order must be injected:

- **Sinusoidal** (original): `PE(pos, 2i) = sin(pos/10000^{2i/d})`, `PE(pos, 2i+1) = cos(…)`; added to embeddings; relative offsets are linear functions.
- **Learned absolute** position embeddings (BERT, GPT-2): limited to the trained maximum length.
- **RoPE (rotary)**: rotate q and k by position-dependent angles so `q·k` depends on the **relative** distance; used by LLaMA, Mistral, Qwen; context can be extended by scaling the rotation frequencies (position interpolation, NTK/YaRN).
- **ALiBi:** add a distance-proportional bias to attention scores; extrapolates to longer sequences.
- *(project link)* An ablation that removes positional encoding shows how much the model relies on order; attention-entropy and attention-distance analyses show whether heads look locally or globally.

### 8.5 The transformer block

```
x = x + MultiHeadAttention(LayerNorm(x))      # Pre-LN; causal mask in decoders
x = x + FeedForward(LayerNorm(x))             # FFN(x) = W₂·GELU(W₁x), hidden size ≈ 4·d_model
```

- Stacked N times; final LayerNorm; output projection to vocabulary logits (often **weight-tied** with the input embedding).
- **Residual connections** keep gradients flowing; **LayerNorm** stabilizes; the **FFN** (applied to each position independently) holds most parameters and much of the "knowledge"; modern LLMs use **SwiGLU** FFNs and **RMSNorm**.
- **Original Transformer:** encoder (bidirectional self-attention) + decoder (causal self-attention + cross-attention to the encoder).

### 8.6 Model families

| Family | Examples | Pretraining objective | Best for |
|---|---|---|---|
| **Encoder-only** | **BERT**, RoBERTa, DeBERTa, ELECTRA | **masked LM** (predict 15% masked tokens using both sides) + next-sentence prediction (BERT only; dropped by RoBERTa) | classification, NER, extractive QA, embeddings, rerankers |
| **Decoder-only** | **GPT**, LLaMA, Mistral, Qwen, Claude, Gemini | **causal next-token prediction** | generation, chat, reasoning, code, everything via prompting |
| **Encoder–decoder** | T5, BART, mT5, Whisper | span corruption / denoising (text-to-text) | translation, summarization, speech-to-text |

- **BERT details** (SAP asked): input = `[CLS] sentence A [SEP] sentence B [SEP]`; token + segment + position embeddings; BERT-base = 12 layers, 768 hidden, 12 heads, ~110M parameters (large: 24/1024/16, ~340M); fine-tune by adding a small head on `[CLS]` (classification) or on each token (NER) or span start/end (QA).
- **BERT vs GPT in one line:** BERT is a bidirectional encoder trained to fill in blanks (understanding); GPT is a left-to-right decoder trained to predict the next token (generation).
- Why decoder-only won for LLMs: one simple objective on all text, natural generation, scales well, and in-context learning emerges.

### 8.7 Complexity and efficiency (Flipkart asked in detail)

- **Self-attention:** time **O(n²·d)**, memory **O(n²)** for the score matrix (per head, per layer). **FFN:** O(n·d²). For short sequences the FFN dominates; for long contexts attention does.
- **RNN comparison:** O(n·d²) total but n *sequential* steps; attention has O(1) sequential steps.
- **Long-context remedies:** **FlashAttention** (exact attention computed in SRAM tiles; avoids materializing the n×n matrix: memory O(n), much faster, the standard today), sparse/sliding-window attention (Longformer, Mistral), linear attention / state-space models (Mamba), ring attention across devices.

### 8.8 KV cache and inference arithmetic

- During autoregressive generation, keys and values of past tokens do not change → **cache them**; each new token computes only its own Q, K, V and attends to the cache: per-token cost O(n·d) instead of recomputing O(n²·d).
- **KV cache size** = 2 (K and V) × layers × kv_heads × head_dim × seq_len × batch × bytes. Example: 32 layers, 32 heads × 128 dims (4096), fp16, 4,096 tokens → 2·32·4096·4096·2 bytes ≈ **2 GB per sequence**; GQA with 8 KV heads cuts it 4×. KV-cache memory, not compute, often limits batch size.
- **Prefill vs decode:** prefill processes the whole prompt in parallel (compute-bound, sets time-to-first-token); decode generates one token at a time (memory-bandwidth-bound, sets tokens/second).

### 8.9 Counting parameters and FLOPs

- Per decoder layer ≈ **12·d²** parameters: attention 4d² (W_Q, W_K, W_V, W_O) + FFN 8d² (d → 4d → d). Total ≈ `12·L·d² + V·d` (embeddings).
- Check: GPT-2 small (L = 12, d = 768, V ≈ 50k): 12·12·768² ≈ 85M + 50k·768 ≈ 38.6M → **≈ 124M** ✔. GPT-3 (L = 96, d = 12,288): 12·96·12,288² ≈ **174B** ≈ 175B ✔.
- **Training compute ≈ 6·N·D FLOPs** (N parameters, D tokens: 2 forward + 4 backward per parameter per token). **Inference ≈ 2·N FLOPs per token.**
- **Memory to train with Adam (mixed precision)** ≈ 16 bytes/parameter (fp16 weights 2 + grads 2 + fp32 master weights 4 + Adam m and v 8) + activations → a 7B model needs ~112 GB before activations (hence ZeRO/FSDP, LoRA). **Inference memory** ≈ 2 bytes/parameter in fp16 (7B → 14 GB), 0.5 byte in 4-bit (~3.5–4 GB) + KV cache.

### 8.10 Mixture of Experts (MoE)

- Replace each FFN with E expert FFNs and a **router** that sends each token to the top-k (usually 1–2) experts. Total parameters grow, but **active parameters per token** stay small (Mixtral 8×7B: ~47B total, ~13B active).
- Challenges: load balancing (auxiliary loss), routing instability, all-to-all communication, memory to hold all experts.

## UNIT 9: Large Language Models

### 9.1 What is an LLM? (SAP: "in layman's terms")

A very large neural network (a decoder-only transformer with billions of parameters) trained on enormous amounts of text to **predict the next token**. Doing that well forces it to learn grammar, facts, reasoning patterns and code, so after further tuning it can follow instructions, answer questions, summarize and write programs: *an extremely capable autocomplete that has been taught to be a helpful assistant.*

**Lifecycle:** pretraining (knowledge + language) → supervised fine-tuning (follow instructions) → preference alignment (helpful, honest, harmless) → (optional) reasoning RL → deployment with prompts, tools and retrieval.

### 9.2 Pretraining

- **Objective:** causal language modelling: minimize cross-entropy of each next token given all previous ones, over trillions of tokens (web crawl, books, code, papers, multilingual data).
- **Data pipeline:** collect → language identification and script filtering → quality filtering (heuristics, classifier, perplexity filters) → **deduplication** (exact hashes like SHA-256; near-duplicate **MinHash-LSH**) → PII and toxicity filtering → decontaminate against benchmarks → tokenize → mix domains (data mixture weights matter a lot).
- **Scaling laws:** loss falls as a smooth power law in parameters N, data D and compute C. **Chinchilla (2022):** for a fixed compute budget, scale N and D together; ≈ **20 tokens per parameter** is compute-optimal. Modern models train far beyond that (LLaMA-3 8B on 15T tokens) because **inference cost** favours smaller, longer-trained models.
- **Training stability:** AdamW, warm-up + cosine decay, gradient clipping, bf16, Pre-LN/RMSNorm, z-loss, careful initialization; distributed training with data/tensor/pipeline parallelism and ZeRO/FSDP.
- **Emergent / in-context learning:** large models learn a task from examples in the prompt **without weight updates**.
- **Continued pretraining:** adapt a base model to a new domain or language (code, medicine, Indic languages) with more next-token training on domain data; may extend the tokenizer.

### 9.3 Decoding and sampling (IDfy: temperature)

The model outputs logits z over the vocabulary; a decoding strategy chooses the next token.

- **Greedy:** argmax every step: deterministic, can be repetitive. **Beam search:** keep the B best partial sequences: good for translation/summarization, bland for open-ended chat.
- **Temperature:** `pᵢ = exp(zᵢ/T) / Σⱼ exp(zⱼ/T)`. **T < 1** sharpens (more deterministic, focused), **T > 1** flattens (more diverse/creative, more errors), **T → 0** = greedy, T = 1 = the model's own distribution.
- **Top-k:** sample only among the k most likely tokens. **Top-p (nucleus):** sample from the smallest set whose cumulative probability ≥ p (adapts to how confident the model is). **Min-p**, repetition/frequency/presence penalties, stop sequences, max tokens.
- **Constrained / structured decoding:** restrict tokens to a grammar or JSON schema so output is always valid.
- **Speculative decoding:** a small draft model proposes several tokens; the large model verifies them in one forward pass; accepted tokens are exactly what the large model would sample → 2–3× faster with identical outputs.

### 9.4 Supervised fine-tuning (SFT) / instruction tuning

- Train the base model on (instruction, response) pairs or multi-turn chats using a **chat template** with role tokens; compute loss **only on the response tokens** (mask the prompt).
- Data quality ≫ quantity (LIMA: ~1k excellent examples go far). Sources: human-written, distilled from stronger models (synthetic), task collections (FLAN).
- Risks: overfitting/memorization with small data (use lower LR, 1–3 epochs, LoRA, validation monitoring), **catastrophic forgetting** of general skills (mix in general data), learning to imitate style without knowledge (fine-tuning teaches *behaviour/format* better than *new facts*).
- *(project link)* Reasoning fine-tunes on synthetic templated data: keep name/entity pools disjoint between train and test to measure generalization, use curriculum (easy → hard), and early-stop on validation accuracy while watching the base LM perplexity for forgetting.

### 9.5 Alignment: RLHF, DPO and reasoning RL

- **RLHF (InstructGPT/ChatGPT):** (1) SFT; (2) collect human **preference comparisons** (response A vs B) and train a **reward model** with a pairwise (Bradley–Terry) loss `−log σ(r(x, y_w) − r(x, y_l))`; (3) optimize the policy with **PPO** to maximize reward **minus a KL penalty** `β·KL(π ‖ π_ref)` that keeps it close to the SFT model (prevents reward hacking and language drift).
- **DPO (Direct Preference Optimization):** skips the reward model and RL; directly trains on preference pairs with a classification-style loss `−log σ(β[log π(y_w|x)/π_ref(y_w|x) − log π(y_l|x)/π_ref(y_l|x)])`. Simpler, stable, popular. Variants: IPO, KTO (unpaired good/bad labels), ORPO.
- **RLAIF / Constitutional AI:** preference labels from an AI judge guided by written principles.
- **Reasoning models (o1/DeepSeek-R1 style):** RL with **verifiable rewards** (math answers checked, code tests pass) trains long chain-of-thought; **GRPO** compares a group of sampled answers to the same prompt and uses their relative rewards as advantages (no value network). **Test-time compute:** thinking longer, sampling many answers + voting (self-consistency) improves accuracy.
- **Reward hacking:** the policy exploits reward-model flaws (verbosity, sycophancy) → KL penalty, better reward models, ensembles, human audits.

### 9.6 Parameter-efficient fine-tuning (PEFT)

- **LoRA:** freeze W (d×k) and learn a low-rank update `ΔW = B·A` (B: d×r, A: r×k, r ≈ 4–64), so `h = Wx + (α/r)·BAx`. B is initialized to 0 so training starts from the base model. Trainable parameters drop from d·k to r(d + k) (e.g. 4096×4096: 16.8M → 65k at r = 8, ~0.4%). Applied to attention (and often FFN) projections. After training, **merge** BA into W → zero inference overhead; or keep many small adapters and swap per task/customer.
- **QLoRA:** load the frozen base in **4-bit (NF4)** with double quantization and paged optimizers, train LoRA adapters in bf16 → fine-tune a 65B model on a single 48 GB GPU.
- Others: adapters (small bottleneck layers), prefix/prompt tuning (learned virtual tokens), IA³, DoRA.
- **When to fine-tune vs RAG vs prompt:** prompt engineering first (cheapest); **RAG for knowledge** that is large, private or changing; **fine-tuning for behaviour** (format, tone, domain style, tool-calling reliability, latency/cost reduction by distilling into a smaller model). Often combined.

### 9.7 Quantization, distillation, pruning

- **Quantization:** store weights (and sometimes activations/KV cache) in fewer bits: fp16/bf16 → **INT8 → INT4**. Memory and bandwidth drop 2–4×, decoding speeds up (decode is bandwidth-bound). **PTQ** (post-training: GPTQ, AWQ, SmoothQuant, GGUF/llama.cpp formats) vs **QAT** (quantization-aware training). Outlier activations make LLM activation quantization hard (handled by mixed precision / smoothing).
- **Knowledge distillation:** a small student learns from a large teacher's soft probabilities (KL between softened distributions at temperature T) or from teacher-generated data; e.g. DistilBERT (40% smaller, ~97% performance).
- **Pruning:** remove weights (unstructured) or heads/channels/layers (structured, gives real speed-ups); usually followed by brief re-training.

### 9.8 Inference and serving

- **Metrics:** time to first token (TTFT), inter-token latency / tokens per second, throughput (requests/s), cost per 1M tokens, GPU memory.
- **Techniques:** KV cache, **continuous (in-flight) batching** (add/remove requests every step instead of waiting for a batch to finish), **PagedAttention** (vLLM: KV cache in fixed-size pages like virtual memory → little fragmentation, prefix sharing), **prefix/prompt caching** (reuse KV for a shared system prompt), FlashAttention, quantization, speculative decoding, tensor parallelism for large models, streaming responses.
- **Serving stacks:** vLLM, TensorRT-LLM, Hugging Face TGI, SGLang, llama.cpp/Ollama (CPU/laptop), Triton Inference Server.
- **Context window:** maximum tokens attended to (prompt + output). Long contexts cost more (quadratic attention, KV memory) and suffer **"lost in the middle"** (facts in the middle of long prompts are used less reliably).

### 9.9 Hallucination (Atlassian asked)

- **What:** fluent output that is false, unsupported by the given sources, or fabricated (fake citations, APIs).
- **Why:** training maximizes likelihood of plausible text, not truth; knowledge gaps and noisy/outdated data; models are rewarded for answering rather than abstaining; exposure bias (errors compound during generation); ambiguous prompts; high-temperature sampling; long contexts.
- **Mitigation:** **RAG** with citations and "answer only from the context, else say you don't know"; tool use (calculator, search, DB); lower temperature for factual tasks; constrained/structured outputs; self-consistency and verification passes (chain-of-verification); fine-tuning on grounded data and abstention examples; guardrails, confidence thresholds, human review for high-stakes outputs; measure with faithfulness evals.

### 9.10 Evaluating LLMs (Schneider asked)

- **Intrinsic:** perplexity / bits-per-byte on held-out text.
- **Benchmarks:** MMLU (knowledge), GSM8K/MATH (maths), HumanEval/MBPP/SWE-bench (code), HellaSwag/ARC (commonsense), TruthfulQA, MT-Bench/Arena Elo (chat preference), long-context needle tests. Watch **contamination** (test data in pretraining).
- **Task/application evals:** build a **golden test set** from real use cases with expected answers or rubrics; metrics: exact match/F1, BLEU/ROUGE/chrF (translation/summary), pass@k (code), **faithfulness/groundedness**, answer relevance, toxicity/safety, refusal rate, latency, cost.
- **LLM-as-judge:** a strong model grades outputs with a rubric (pairwise or pointwise). Biases: position, verbosity, self-preference → randomize order, use rubrics and reference answers, calibrate against human labels.
- **Human evaluation:** pairwise preference, Likert scales with clear guidelines, inter-annotator agreement (Cohen's κ).
- **Regression testing:** run the eval suite on every prompt/model change (like unit tests).

## UNIT 10: Prompt Engineering, Tool Use and Agents

### 10.1 Prompts (SAP: "what are prompts? do prompts change the weights?")

- A **prompt** is everything the model receives as input: system instructions, conversation, retrieved context, examples, tool results.
- **Prompts do NOT change the model's weights.** Weights are frozen at inference; the prompt only changes the input, and the model adapts its output through **in-context learning** (attention conditions on the examples). Only training/fine-tuning changes weights. (Prompt *tuning* learns soft prompt vectors: still not the base weights.)

### 10.2 Prompting techniques

- **Clear instructions + role/system prompt;** specify audience, format, length, constraints; delimit inputs (XML tags/markdown sections); give the model an "out" ("if the answer is not in the context, say so").
- **Zero-shot vs few-shot** (examples of input → output; choose diverse, representative examples; order and format matter).
- **Chain-of-thought (CoT):** ask for step-by-step reasoning before the answer; improves maths/logic on large models. **Self-consistency:** sample several reasoning paths and take the majority answer. **Tree-of-thoughts**, decomposition (least-to-most), plan-then-execute.
- **Structured output:** JSON schema / function signatures; validate with a parser (Pydantic) and retry on failure.
- **Prompt chaining:** split a complex task into steps (extract → analyse → write), each with a focused prompt; easier to debug and evaluate.
- **Prompt management:** templates, versioning, evaluation sets, A/B testing prompts (treat prompts as code).

### 10.3 Tool use / function calling

- Describe tools (name, purpose, JSON parameter schema) to the model; the model emits a structured **tool call**; your code executes it and returns the result as a new message; the model continues. Enables search, calculators, databases (text-to-SQL), code execution, APIs.
- **MCP (Model Context Protocol):** an open standard for exposing tools, resources and prompts from servers to any compatible LLM client, so integrations are written once.
- Good tools: clear names/descriptions, few well-typed parameters, informative errors, idempotent where possible.

### 10.4 Agents

- **Agent** = an LLM in a loop that **plans, calls tools, observes results and iterates** until the goal is met. **ReAct:** interleave *Thought → Action (tool call) → Observation*.
- Components: **planner/reasoner**, **tools**, **memory** (short-term = conversation/context; long-term = vector store or files), **state/orchestration** (graphs or state machines: LangGraph, frameworks like LangChain/LlamaIndex/AutoGen/CrewAI), **stopping criteria**.
- **Patterns:** router (classify then dispatch), prompt chain, orchestrator–workers, evaluator–optimizer (generate → critique → revise), **multi-agent** (specialized roles), human-in-the-loop approval for risky actions.
- **Challenges:** reliability (errors compound over steps), infinite loops, cost/latency, tool misuse, evaluation of multi-step behaviour, **security**.
- *(project link)* A grading/regrade-appeal agent: retrieve the rubric and the student's answer, reason against each rubric point, produce a structured decision with justification, escalate low-confidence cases to a human, and log everything for audit.

### 10.5 Safety and security for LLM apps

- **Prompt injection:** malicious instructions inside user input or retrieved documents/web pages ("ignore previous instructions…") hijack the model. **Defences:** treat retrieved content as data (clear delimiters, instruct the model not to follow embedded instructions), least-privilege tools, require human confirmation for side-effecting actions, output filtering, allow-lists for URLs/actions, separate "planner" and "untrusted-content reader" models, monitoring. No defence is complete; design so a hijacked model cannot do much damage.
- **Jailbreaks** (bypassing safety), **data leakage** (system prompt, PII), **insecure output handling** (never `eval` model output; sanitize before SQL/HTML), denial-of-wallet (rate limits, token budgets).
- **Guardrails:** input/output classifiers (toxicity, PII, topic), schema validation, policy checks, refusal handling, red-teaming.

### 10.6 Cost and latency optimization

Route easy queries to small/cheap models (cascade); cache responses and prompt prefixes; trim context (retrieve fewer, better chunks; summarize history); batch offline jobs; stream outputs; limit max tokens; distil or fine-tune a small model for a high-volume narrow task.

## UNIT 11: RAG (Retrieval-Augmented Generation) Deep Dive

### 11.1 Why RAG

LLMs don't know private or recent data and may hallucinate. RAG **retrieves relevant documents at query time and puts them in the prompt**, so answers are grounded, up to date, citable and access-controlled, **without retraining**. Fine-tuning changes behaviour; RAG supplies knowledge.

### 11.2 Pipeline

```
INDEXING (offline)
documents → parse (PDF/HTML/tables/OCR) → clean → CHUNK (e.g. 300–800 tokens, 10–20% overlap,
respect headings) → add metadata (source, date, ACL) → EMBED → store in VECTOR DB (+ BM25 index)

QUERY (online)
question → (rewrite / expand / decompose) → embed → hybrid search: ANN top-k + BM25
→ merge (reciprocal rank fusion) → RERANK with a cross-encoder → select top-n chunks
→ prompt = instructions + context (with source ids) + question → LLM → answer with citations
→ guardrails / post-processing → log for evaluation
```

### 11.3 Components and choices

- **Chunking:** fixed-size with overlap (simple), recursive by structure (headings → paragraphs → sentences), semantic chunking (split where embedding similarity drops), table-aware parsing. Too small → missing context; too large → diluted embeddings and wasted tokens. **Parent–child / small-to-big:** retrieve with small chunks, feed the larger parent section.
- **Embeddings:** bi-encoder models map text to vectors (e.g. 384–3072 dims); similarity by **cosine** or dot product (equivalent for normalized vectors). Choose by retrieval benchmarks (MTEB) and domain/language fit; fine-tune embeddings on in-domain query–passage pairs for big gains.
- **Vector databases / indexes:** FAISS (library), Pinecone, Weaviate, Milvus, Qdrant, Chroma, **pgvector**, Elasticsearch/OpenSearch kNN.
- **Approximate nearest neighbour (ANN):** exact search is O(n·d) per query. **HNSW** (multi-layer proximity graph: greedy search from coarse to fine layers; fast, high recall, memory-heavy; parameters M, efConstruction, efSearch), **IVF** (cluster vectors with k-means, search only the nearest nprobe clusters), **PQ (product quantization)** (compress vectors into codes; IVF-PQ for billions), LSH. Trade-off: recall vs latency vs memory.
- **Hybrid retrieval:** dense (semantic) + **sparse BM25** (exact keywords, IDs, rare terms, code names); fuse with **reciprocal rank fusion** `Σ 1/(k + rank)`.
- **Reranking:** a **cross-encoder** reads (query, chunk) together and scores relevance much more accurately than a bi-encoder, but is too slow for the whole corpus → rerank the top 50–100 candidates. Or LLM-based reranking.
- **Query transformation:** rewrite with conversation history (standalone question), multi-query expansion, **HyDE** (generate a hypothetical answer and embed it), decomposition for multi-hop questions, metadata filters (date, product, user permissions).
- **Generation:** instructions to answer only from the context, cite source ids, say "I don't know" otherwise; put the most relevant chunks first/last (lost in the middle); context compression.
- **Advanced:** **GraphRAG** (entity/relation graph + community summaries for global questions), agentic RAG (the model decides when/what to retrieve, iterates), self-RAG/corrective RAG (critique retrieved docs, re-retrieve), multimodal RAG (images, tables).

### 11.4 Evaluating RAG

- **Retrieval:** Recall@k / hit rate (is the gold chunk retrieved?), MRR, NDCG, context precision.
- **Generation:** **faithfulness/groundedness** (claims supported by retrieved context), answer relevance, correctness vs reference, citation accuracy; frameworks: **RAGAS**, TruLens, DeepEval; LLM-as-judge with rubrics + human spot checks.
- **System:** latency (retrieval + rerank + generation), cost per query, index freshness, user feedback (thumbs, escalations).
- Build an eval set of real questions with gold answers and gold source passages; evaluate retrieval and generation separately to locate failures.

### 11.5 Failure modes and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Right doc never retrieved | bad chunking, weak embeddings, keyword-heavy query | hybrid search, better/fine-tuned embeddings, query rewriting, metadata |
| Retrieved but answer wrong | too much noise, lost in the middle, conflicting docs | reranking, fewer better chunks, ordering, instructions to resolve conflicts |
| Hallucinated facts | model ignores context or context lacks the answer | stricter grounding prompt, abstention, citation checks, faithfulness eval |
| Stale answers | index not refreshed | incremental indexing pipelines, document versioning, TTLs |
| Data leakage across users | no access control | per-document ACL metadata filters at query time |
| Slow / expensive | big k, big model, long prompts | cache, smaller reranker/model, context compression, ANN tuning |

**RAG vs fine-tuning vs long context:** RAG for large/private/changing knowledge with citations; fine-tuning for style, format, tool-use behaviour or distillation; long-context prompting for small corpora or whole-document reasoning (simpler but costlier per query and less precise).

## UNIT 12: Generative Models beyond LLMs

### 12.1 Autoencoders and VAEs

- **Autoencoder** (Navi asked): encoder compresses the input into a low-dimensional **latent code (bottleneck)**; decoder reconstructs; trained on reconstruction loss. Uses: dimensionality reduction, denoising (denoising AE), anomaly detection (high reconstruction error = anomaly), pretraining.
- **VAE:** the encoder outputs a distribution `q(z|x) = N(μ, σ²)`; sample z with the **reparameterization trick** `z = μ + σ·ε, ε ~ N(0, I)` (so gradients flow through sampling); loss = reconstruction + **KL(q(z|x) ‖ N(0, I))** = negative **ELBO**. The smooth latent space lets you sample new data; outputs tend to be blurry. Latent diffusion uses a VAE to compress images.

### 12.2 GANs

- **Generator** G maps noise to samples; **discriminator** D classifies real vs fake; minimax game `min_G max_D E[log D(x)] + E[log(1 − D(G(z)))]`.
- Sharp samples but hard to train: **mode collapse** (G produces little variety), instability, non-convergence. Fixes: Wasserstein loss + gradient penalty, spectral normalization, progressive growing, StyleGAN architecture.
- **Conditional GANs:** pix2pix (paired image translation with L1 + adversarial loss, U-Net generator, PatchGAN discriminator), CycleGAN (unpaired translation with cycle-consistency).

### 12.3 Diffusion models

- **Forward process:** gradually add Gaussian noise to data over T steps until it is pure noise: `x_t = √ᾱ_t·x₀ + √(1−ᾱ_t)·ε`.
- **Reverse process:** train a network (U-Net or transformer, conditioned on t) to **predict the noise ε** in x_t (simple MSE loss); generation starts from noise and denoises step by step.
- **Faster sampling:** DDIM (fewer deterministic steps), DPM-solvers, distillation/consistency models.
- **Conditioning:** text via cross-attention to a text encoder (CLIP/T5); **classifier-free guidance:** train with and without the condition and extrapolate `ε = ε_uncond + w·(ε_cond − ε_uncond)` (higher w = more prompt-faithful, less diverse).
- **Latent diffusion (Stable Diffusion):** run diffusion in a VAE's compressed latent space → much cheaper. **DiT** replaces the U-Net with a transformer (Sora, SD3). ControlNet adds spatial conditions (edges, pose); LoRA/DreamBooth personalize.
- **Compared to GANs:** stable training, better diversity/coverage, slower sampling.

### 12.4 Multimodal models

- **CLIP** (contrastive image–text embeddings) → zero-shot classification, retrieval, guidance.
- **Vision-language models (LLaVA, GPT-4o, Claude, Gemini):** a vision encoder (ViT) produces patch embeddings → a projector maps them into the LLM's token embedding space → the LLM attends to image tokens and text together; trained with image–caption alignment then visual instruction tuning.
- **Speech:** Whisper (encoder–decoder transformer on log-mel spectrograms) for ASR; TTS models; audio tokens for native speech LLMs.
- **Evaluation:** FID (image quality/diversity via Inception features), CLIP score (text–image alignment), human preference.

## UNIT 13: MLOps and LLMOps (Qualcomm GenAI: "focus on the deployment side")

### 13.1 The ML lifecycle in production

```
data sources → ingestion + VALIDATION (schema, ranges, freshness) → feature pipelines (FEATURE STORE)
→ training pipeline (versioned data + code + config; EXPERIMENT TRACKING) → evaluation gates
→ MODEL REGISTRY (staging → production) → deployment (batch / online / edge)
→ MONITORING (system + data + model + business) → alerts → retraining (scheduled or triggered)
```

- **Versioning:** code (git), data (DVC, lakeFS, Delta Lake snapshots), models (registry), configs, prompts. Reproducibility = same data + code + config + seed + environment (Docker).
- **Experiment tracking:** MLflow, Weights & Biases: parameters, metrics, artifacts, lineage.
- **Feature store** (Feast, Tecton): one definition of features for **training (offline store)** and **serving (online store, low latency)** → avoids **training–serving skew** (features computed differently in production), supports point-in-time correct joins (no leakage).
- **Orchestration:** Airflow, Kubeflow Pipelines, Prefect, Dagster; CI/CD for ML: unit tests for data transforms, data validation tests (Great Expectations), model quality gates, automated deployment.

### 13.2 Deployment patterns

- **Batch inference:** score everything periodically (daily recommendations, churn scores) and store results; simple and cheap; stale between runs.
- **Online (real-time) serving:** REST/gRPC endpoint (FastAPI, TorchServe, TF Serving, **Triton**, KServe/Seldon on Kubernetes, managed SageMaker/Vertex AI); latency budgets (p50/p99), autoscaling, **dynamic batching** on GPUs, caching.
- **Streaming:** consume events (Kafka) and score as they arrive (fraud detection), with real-time feature computation (Flink/Spark Streaming).
- **Edge / on-device:** quantized models with TFLite, Core ML, ONNX Runtime, Qualcomm AI Engine/SNPE/QNN; constraints: memory, power, thermal, latency; benefits: privacy, offline use, no server cost.
- **Model optimization:** export to **ONNX**, compile with **TensorRT**/OpenVINO/TVM, operator fusion, FP16/INT8 quantization, pruning, distillation, smaller input resolution.
- **Safe rollout:** **shadow mode** (new model runs on live traffic, outputs not used), **canary** (small % of traffic), **A/B test**, blue–green deployments, instant **rollback**, feature flags.

### 13.3 Monitoring

- **System:** latency, throughput, error rate, GPU/CPU/memory utilization, cost.
- **Data quality:** missing values, schema changes, out-of-range values, pipeline freshness.
- **Drift:** **data/covariate drift** (P(x) changes: new user segment, new camera), **concept drift** (P(y|x) changes: fraudsters adapt, pandemic changes behaviour), **label/prior drift** (P(y) changes), **prediction drift**. Detect with PSI (population stability index), KS test, KL/JS divergence, embedding-distribution distances, and model performance once delayed labels arrive.
- **Model/business:** accuracy on fresh labels, calibration, per-slice fairness, CTR/conversion, user complaints.
- **Response:** alerts → investigate → retrain on recent data / fix pipeline → validate → redeploy; beware **feedback loops** (the model's own decisions shape future training data, e.g. recommendations).

### 13.4 LLMOps specifics

- Prompt/version management and evaluation suites run on every change; model routing and fallbacks across providers; **observability/tracing** of every LLM and tool call (inputs, outputs, tokens, latency, cost: LangSmith, Langfuse, Phoenix); guardrails; feedback collection; semantic caching; rate limiting and token budgets; PII redaction; offline evaluation datasets built from production traces; fine-tuning pipelines with LoRA adapters; GPU capacity planning (KV cache, batch size, quantization) for self-hosted models.

## UNIT 14: ML System Design

### 14.1 Framework (use in every design round)

1. **Clarify:** business goal, users, scale (QPS, #items, #users), latency budget, constraints (privacy, fairness, on-device), what exists today.
2. **Frame as ML:** input → output, prediction type (classification, ranking, generation), **business metric** vs **ML metric** (offline) vs **online metric**; is ML even needed (rule-based baseline)?
3. **Data:** sources, labels (explicit, implicit, human, weak supervision), volume, quality, imbalance, leakage, privacy, sampling.
4. **Features:** user, item, context, cross features, embeddings; freshness (batch vs real-time).
5. **Model:** simple baseline → stronger model; loss; multi-stage architectures (retrieval → ranking → re-ranking) for scale.
6. **Offline evaluation:** splits (time-based!), metrics, slice analysis, error analysis.
7. **Serving:** batch vs online, latency, caching, ANN indexes, hardware, scaling.
8. **Online evaluation:** A/B test, guardrail metrics, rollout plan.
9. **Monitoring and iteration:** drift, retraining cadence, feedback loops.
10. **Risks:** fairness/bias, privacy, abuse, cold start, cost; trade-offs you made.

### 14.2 Worked design: news-feed / e-commerce recommendations (Flipkart-style)

- **Goal:** increase engagement/purchases; metric: CTR, add-to-cart, GMV, long-term retention; guardrails: diversity, latency < 200 ms.
- **Stage 1: candidate generation (millions → ~1,000):** multiple sources: **two-tower model** (user embedding · item embedding via ANN/HNSW), item-to-item co-purchase, trending/popular, recently viewed.
- **Stage 2: ranking (~1,000 → ~100):** GBDT or deep model (DLRM/DCN/Wide & Deep) predicting P(click), P(purchase) with rich features (user history, item stats, price, context, cross features); multi-task objective combined into a score.
- **Stage 3: re-ranking:** diversity (MMR), freshness, business rules, de-duplication, fairness to sellers, exploration (bandits for new items).
- **Data/labels:** impressions with clicks/purchases (implicit), negative sampling, position-bias correction; time-based train/validation split.
- **Serving:** precomputed item embeddings in ANN index; user embedding computed online from recent events; feature store; caching for popular users.
- **Cold start:** content features, popularity by segment, onboarding.
- **Evaluation:** offline Recall@k/NDCG; online A/B on CTR/GMV; monitor feedback loops and popularity bias.

### 14.3 Worked design: real-time fraud detection

- **Constraints:** heavy imbalance (~0.1% fraud), latency < 100 ms per transaction, adversarial drift, **delayed labels** (chargebacks arrive weeks later).
- **Features:** transaction amount, merchant, device, geo-velocity (distance since last transaction / time), user's rolling aggregates (count/amount in last 1 h/24 h), graph features (shared devices/cards), real-time streaming features.
- **Model:** GBDT (strong, fast, explainable) + rules; anomaly detection for new patterns; graph neural networks for rings.
- **Decisioning:** score → threshold bands: approve / step-up authentication (OTP) / block / manual review; tune thresholds by cost (fraud loss vs false-decline cost).
- **Metrics:** PR-AUC, recall at fixed false-positive rate, dollar-weighted savings.
- **Ops:** streaming pipeline (Kafka + Flink), feature store, frequent retraining, drift monitoring, human-review feedback loop.

### 14.4 Worked design: enterprise RAG assistant (Atlassian / Schneider-style)

- **Goal:** employees ask questions over Confluence/Jira/docs; answers must be correct, cited and **respect permissions**.
- **Ingestion:** connectors + incremental sync (webhooks), parsing, chunking by headings, metadata (space, author, date, **ACL groups**), embeddings + BM25 index.
- **Query path:** conversation-aware query rewrite → hybrid retrieval with **ACL filter** → cross-encoder rerank → LLM answer with citations → guardrails (PII, prompt-injection checks) → streaming UI with sources and feedback buttons.
- **Evaluation:** golden Q&A set per domain; retrieval Recall@k; faithfulness and correctness (LLM-judge + human); latency p95 < 3–5 s; cost per query.
- **Scale and cost:** caching of frequent questions, small model for rewriting/routing, large model only for final answers, prompt caching.
- **Iteration:** log traces, mine failures (no-answer, thumbs-down), add documents/synonyms, fine-tune embeddings or reranker on click/feedback data.

### 14.5 Other designs to rehearse (short)

- **Search ranking:** query understanding (spell correction, intent), retrieval (BM25 + dense), learning-to-rank (LambdaMART) with click data (position-bias correction), NDCG offline, CTR/success rate online.
- **Content moderation:** multimodal classifiers (text, image, video), precision/recall per policy, human review queue for uncertain cases, appeals, adversarial adaptation, multilingual coverage.
- **Ads click-through prediction:** huge sparse features, logistic regression with hashing → deep CTR models, calibration matters (bids use probabilities), freshness (online learning).
- **ETA prediction / demand forecasting:** time-series + GBDT with spatial-temporal features, quantile losses for uncertainty.
- **Customer-support chatbot:** intent routing, RAG over help docs, tool calls (order status), escalation to humans, CSAT and resolution-rate metrics.
- **Video-frame inference (CloudPhysician):** see Unit 6.4 (sampling, batching, TensorRT, tracking).

## UNIT 15: ML Coding Round

*Write these in NumPy from memory; interviewers check vectorization, numerical stability and edge cases.*

### 15.1 Numerically stable softmax and cross-entropy

```python
import numpy as np

def softmax(z):                        # z: (n, k) logits
    z = z - z.max(axis=1, keepdims=True)   # subtract max: avoids overflow in exp
    e = np.exp(z)
    return e / e.sum(axis=1, keepdims=True)

def cross_entropy(logits, y):          # y: (n,) integer labels
    z = logits - logits.max(axis=1, keepdims=True)
    log_probs = z - np.log(np.exp(z).sum(axis=1, keepdims=True))   # log-softmax
    return -log_probs[np.arange(len(y)), y].mean()
```

### 15.2 Linear regression with gradient descent

```python
def linear_regression_gd(X, y, lr=0.01, epochs=1000):
    n, d = X.shape
    w, b = np.zeros(d), 0.0
    for _ in range(epochs):
        y_hat = X @ w + b
        err = y_hat - y
        w -= lr * (2 / n) * (X.T @ err)     # d(MSE)/dw
        b -= lr * (2 / n) * err.sum()
    return w, b
```

### 15.3 Logistic regression

```python
def sigmoid(z):
    return 1 / (1 + np.exp(-np.clip(z, -500, 500)))

def logistic_regression(X, y, lr=0.1, epochs=1000, lam=0.0):
    n, d = X.shape
    w, b = np.zeros(d), 0.0
    for _ in range(epochs):
        p = sigmoid(X @ w + b)
        grad_w = X.T @ (p - y) / n + lam * w   # (p - y) x  + L2 term
        grad_b = (p - y).mean()
        w -= lr * grad_w
        b -= lr * grad_b
    return w, b
```

### 15.4 k-means

```python
def kmeans(X, k, iters=100, seed=0):
    rng = np.random.default_rng(seed)
    centers = X[rng.choice(len(X), k, replace=False)]
    for _ in range(iters):
        # squared distances (n, k) via broadcasting
        d = ((X[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)
        labels = d.argmin(axis=1)
        new = np.array([X[labels == j].mean(axis=0) if np.any(labels == j) else centers[j]
                        for j in range(k)])          # keep old center if a cluster empties
        if np.allclose(new, centers):
            break
        centers = new
    return centers, labels
```

### 15.5 k-NN classifier

```python
def knn_predict(X_train, y_train, X_test, k=5):
    # ||a-b||^2 = ||a||^2 - 2a.b + ||b||^2  (fully vectorized)
    d = (X_test**2).sum(1)[:, None] - 2 * X_test @ X_train.T + (X_train**2).sum(1)[None, :]
    idx = np.argpartition(d, k, axis=1)[:, :k]
    votes = y_train[idx]
    return np.array([np.bincount(v).argmax() for v in votes])
```

### 15.6 PCA

```python
def pca(X, k):
    Xc = X - X.mean(axis=0)
    U, S, Vt = np.linalg.svd(Xc, full_matrices=False)
    components = Vt[:k]                       # (k, d) principal directions
    explained = (S**2) / (S**2).sum()
    return Xc @ components.T, components, explained[:k]
```

### 15.7 Self-attention in PyTorch (frequently asked)

```python
import math, torch, torch.nn as nn, torch.nn.functional as F

class MultiHeadSelfAttention(nn.Module):
    def __init__(self, d_model, n_heads, causal=True):
        super().__init__()
        assert d_model % n_heads == 0
        self.h, self.dk, self.causal = n_heads, d_model // n_heads, causal
        self.qkv = nn.Linear(d_model, 3 * d_model)
        self.out = nn.Linear(d_model, d_model)

    def forward(self, x):                                  # x: (B, T, C)
        B, T, C = x.shape
        q, k, v = self.qkv(x).split(C, dim=2)
        # (B, T, C) -> (B, h, T, dk)
        q, k, v = [t.view(B, T, self.h, self.dk).transpose(1, 2) for t in (q, k, v)]
        scores = q @ k.transpose(-2, -1) / math.sqrt(self.dk)   # (B, h, T, T)
        if self.causal:
            mask = torch.triu(torch.ones(T, T, dtype=torch.bool, device=x.device), 1)
            scores = scores.masked_fill(mask, float("-inf"))
        attn = F.softmax(scores, dim=-1)
        y = attn @ v                                         # (B, h, T, dk)
        y = y.transpose(1, 2).contiguous().view(B, T, C)     # concat heads
        return self.out(y)
```

### 15.8 A minimal PyTorch training loop

```python
model.train()
for epoch in range(epochs):
    for xb, yb in train_loader:
        xb, yb = xb.to(device), yb.to(device)
        optimizer.zero_grad()
        loss = loss_fn(model(xb), yb)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()
        scheduler.step()
    model.eval()
    with torch.no_grad():                 # no graph, less memory
        val_loss = sum(loss_fn(model(x.to(device)), y.to(device)).item() for x, y in val_loader)
```

Common follow-ups: why `zero_grad` (gradients accumulate by default), why `model.eval()` (dropout off, BatchNorm uses running stats), `torch.no_grad()` (no autograd graph), `.detach()`, moving tensors to the device, `DataLoader(num_workers, pin_memory)`.

### 15.9 Metrics from scratch

```python
def precision_recall_f1(y_true, y_pred):
    tp = np.sum((y_pred == 1) & (y_true == 1))
    fp = np.sum((y_pred == 1) & (y_true == 0))
    fn = np.sum((y_pred == 0) & (y_true == 1))
    p = tp / (tp + fp) if tp + fp else 0.0
    r = tp / (tp + fn) if tp + fn else 0.0
    f1 = 2 * p * r / (p + r) if p + r else 0.0
    return p, r, f1

def roc_auc(y_true, scores):
    # AUC = P(score of random positive > score of random negative); ties count 1/2
    order = np.argsort(scores)
    ranks = np.empty(len(scores)); ranks[order] = np.arange(1, len(scores) + 1)
    # (average ranks for ties omitted for brevity)
    n_pos = y_true.sum(); n_neg = len(y_true) - n_pos
    return (ranks[y_true == 1].sum() - n_pos * (n_pos + 1) / 2) / (n_pos * n_neg)
```

### 15.10 Pandas and SQL for DS roles (Schneider asked Pandas/PyTorch)

```python
import pandas as pd
df = pd.read_csv("orders.csv", parse_dates=["ts"])
df.info(); df.describe(); df.isna().mean()                     # quick profiling
df["amount"] = df["amount"].fillna(df["amount"].median())
top = (df.groupby("user_id")["amount"].agg(["count", "sum", "mean"])
         .sort_values("sum", ascending=False).head(10))
df["rolling_7d"] = (df.sort_values("ts").groupby("user_id")
                      .rolling("7D", on="ts")["amount"].sum().reset_index(level=0, drop=True))
merged = df.merge(users, on="user_id", how="left")             # SQL-style join
pivot = df.pivot_table(index="city", columns="month", values="amount", aggfunc="sum")
```

SQL patterns: `GROUP BY` + `HAVING`, window functions (`ROW_NUMBER() OVER (PARTITION BY … ORDER BY …)`, running totals, `LAG` for day-over-day change), top-N per group, retention/cohort queries, conversion funnels (see the DBMS notes).

### 15.11 Python ML ecosystem questions

- **NumPy:** vectorization and **broadcasting** (align trailing dimensions; size-1 dims stretch), views vs copies, `axis` semantics, `float32` vs `float64`.
- **scikit-learn:** `fit`/`transform`/`predict` API; **`Pipeline` + `ColumnTransformer`** to keep preprocessing inside cross-validation (prevents leakage); `GridSearchCV`; `train_test_split(stratify=y)`.
- **PyTorch:** tensors + autograd (dynamic graph); `nn.Module`, `Dataset`/`DataLoader`; device management; `state_dict` save/load; mixed precision with `torch.autocast`; DDP for multi-GPU.
- **Hugging Face:** `AutoTokenizer`, `AutoModelFor…`, `Trainer`, `datasets`, `peft` (LoRA), `accelerate`; pipelines for quick inference.
- **GenAI frameworks:** LangChain/LangGraph, LlamaIndex (RAG), DSPy (programmatic prompts), vector DB clients, OpenAI/Anthropic SDKs with tool calling and structured outputs.

## UNIT 16: Company PYQs, Rapid-Fire Q&A and Final Checklist

### 16.1 Questions your seniors were asked (with where to find the answer)

| Company / role | Question | Answer in |
|---|---|---|
| Atlassian MLE | Explain your ML project: design choices, normalization, metrics, loss; what would you choose for a different problem? | 2.5, 4, 5.7 + 16.3 |
| Atlassian MLE | Confusion matrix, entropy and Gini, softmax, regularization, AUC-ROC, confidence levels, ensembles | 3.4, 3.5, 4.1, 1.3, 2.3 |
| Atlassian MLE | LLMs, RAG, hallucination | 9, 11, 9.9 |
| Flipkart DS | PCA in detail (objective, eigenvalues), LM probability formulation, cross-entropy, an unsupervised algorithm and its evaluation, sigmoid gradient on paper, vanishing gradients, attention in detail incl. complexity, dot vs cross product | 3.7, 7.5, 1.5, 3.6, 1.4, 5.4, 8.2, 8.7, 1.1 |
| IDfy | Alternatives to gradient descent and why they exist; linear layer without non-linearity; temperature sampling; a linear algebra question; activations; regression for classification and why sigmoid; regularization and sparse weights | 5.5, 5.1, 9.3, 1.1, 5.3, 3.2, 2.3 |
| Qualcomm GenAI | Separate AI/ML round on GenAI; focus on MLOps and deployment | 9, 13 |
| CloudPhysician | Backprop derivation; optimizers; vanishing/exploding gradients; normalization, regularization, weight decay; VGGFace/ResNet; CV problem design; real-time video inference | 5.2, 5.5, 5.4, 5.6, 6.2, 6.4 |
| Microsoft | PCA maths, N-gram probabilities, eigenvector/eigenvalue intuition | 3.7, 7.5, 1.1 |
| Apple | Explain the transformer architecture | 8.1–8.5 |
| SAP | LLMs in layman terms; what are prompts; do prompts change weights; PCA, covariance, eigen; BERT architecture | 9.1, 10.1, 3.7, 8.6 |
| Schneider Electric | ML concepts; feature selection vs extraction; scenario-based features; Pandas/PyTorch; LLM evaluation; LangChain; RAG | 2.5, 15.10, 9.10, 10.4, 11 |
| TCS Research | Random forest (majority voting?), train/test distribution, preprocessing trade-offs | 3.5, 2.4, 2.5 |
| Navi | What is a neuron? What is an autoencoder? (also: what is a day-zero attack: an exploit of a vulnerability unknown to the vendor, with no patch yet) | 5.1, 12.1 |

### 16.2 Rapid-fire Q&A (answer each in ≤ 30 seconds)

1. **Bias vs variance?** Bias = error from wrong assumptions (underfit); variance = sensitivity to the training sample (overfit). Total error = bias² + variance + noise.
2. **How do you detect overfitting?** Training metric much better than validation; validation loss rising while training loss falls.
3. **L1 vs L2?** L1 → sparse weights/feature selection (Laplace prior); L2 → small, spread-out weights (Gaussian prior), handles collinearity.
4. **Why scale features?** Faster, stable gradient descent; distance-based and regularized models treat features fairly. Trees don't need it.
5. **Bagging vs boosting?** Parallel + variance reduction vs sequential + bias reduction.
6. **Why does random forest decorrelate trees?** Bootstrap rows + random feature subset per split, so averaging reduces variance more.
7. **Gini vs entropy?** Both impurity measures, similar splits; Gini is cheaper (no log).
8. **Precision vs recall example?** Spam filter → precision; cancer screening → recall.
9. **When is accuracy misleading?** Imbalanced data. Use PR-AUC, F1, recall at fixed precision.
10. **What does AUC = 0.5 mean?** Random ranking. AUC < 0.5 means inverted scores.
11. **Generative vs discriminative?** Model P(x, y) vs P(y|x). Naive Bayes vs logistic regression.
12. **k-means assumptions?** Spherical, similar-size clusters, known k, scaled features.
13. **What do eigenvalues mean in PCA?** Variance captured along each principal direction.
14. **Why is cross-entropy preferred to MSE for classification?** MLE for categorical outputs; gradient p − y doesn't vanish when confidently wrong; convex for linear models.
15. **Sigmoid derivative?** σ(1 − σ), max 0.25.
16. **Why ReLU?** No saturation for positives, cheap, sparse; fixes vanishing gradients better than sigmoid/tanh.
17. **Dying ReLU?** Units stuck outputting 0 with zero gradient; use Leaky ReLU, lower LR, good init.
18. **Batch norm vs layer norm?** Across the batch per feature (CNNs) vs across features per sample (transformers, small batches).
19. **What does dropout do at inference?** Nothing: it's disabled (activations already scaled during training with inverted dropout).
20. **Why residual connections?** Identity gradient path; layers learn residuals; enables very deep networks.
21. **Adam vs SGD?** Adam: adaptive per-parameter steps, fast convergence, little tuning; SGD+momentum: sometimes better generalization; Adam needs 2 extra states per parameter.
22. **Why learning-rate warm-up?** Adam's moment estimates and LayerNorm statistics are unreliable early; large early steps destabilize transformers.
23. **Why √d_k in attention?** Keeps dot-product variance ≈ 1 so softmax doesn't saturate.
24. **Attention complexity?** O(n²d) time, O(n²) memory per layer; FlashAttention avoids storing the n×n matrix.
25. **Why multi-head?** Different heads learn different relations in different subspaces at similar cost.
26. **Why positional encoding?** Attention is permutation-invariant; order must be injected (sinusoidal, learned, RoPE, ALiBi).
27. **BERT vs GPT?** Bidirectional encoder + masked LM (understanding) vs causal decoder + next-token LM (generation).
28. **What is the KV cache?** Stored keys/values of previous tokens so each new token costs O(n) instead of recomputing everything.
29. **What is perplexity?** exp(average negative log-likelihood per token); lower is better.
30. **Temperature?** Divides logits; low = deterministic, high = diverse; 0 = greedy.
31. **Top-p vs top-k?** Fixed-size candidate set vs smallest set covering probability p (adapts to confidence).
32. **Do prompts change weights?** No: weights are frozen; in-context learning conditions on the prompt.
33. **SFT vs RLHF?** Imitate demonstrations vs optimize for human preferences (reward model + PPO with KL penalty) or DPO.
34. **What is DPO?** Preference optimization directly on chosen/rejected pairs without a reward model or RL.
35. **What is LoRA?** Frozen weights + trainable low-rank update BA; ~0.1–1% trainable params; mergeable.
36. **QLoRA?** LoRA on a 4-bit quantized frozen base model.
37. **Quantization trade-off?** 2–4× less memory and faster decoding vs small accuracy loss (more at 4-bit and below).
38. **What causes hallucination and how do you reduce it?** Plausibility objective, knowledge gaps; RAG, citations, abstention, tools, low temperature, verification.
39. **RAG vs fine-tuning?** RAG for knowledge (fresh, private, citable); fine-tuning for behaviour/format/style.
40. **Why chunk overlap?** So facts that cross a boundary remain retrievable in at least one chunk.
41. **Bi-encoder vs cross-encoder?** Separate embeddings (fast, indexable) vs joint scoring of query+doc (accurate, slow → reranking).
42. **HNSW?** Multi-layer navigable small-world graph for fast approximate nearest-neighbour search.
43. **Why hybrid search?** Dense captures meaning; BM25 captures exact terms, IDs and rare words.
44. **How do you evaluate a RAG system?** Retrieval recall@k/MRR + generation faithfulness/relevance/correctness + latency/cost, on a golden set.
45. **What is prompt injection?** Untrusted text containing instructions that hijack the model; mitigate with privilege separation, confirmations, filtering.
46. **What is an agent?** LLM in a loop with tools, memory and planning (ReAct).
47. **Cosine vs Euclidean?** Cosine ignores magnitude; equivalent ranking for normalized vectors.
48. **Data drift vs concept drift?** P(x) changes vs P(y|x) changes.
49. **Training–serving skew?** Features computed differently online vs offline; fix with a feature store/shared code.
50. **Shadow vs canary deployment?** Shadow: new model gets traffic, results unused; canary: a small % of users actually served by it.
51. **How do diffusion models generate?** Start from noise and iteratively denoise with a network trained to predict the added noise.
52. **VAE vs GAN vs diffusion?** Likelihood-based, blurry but smooth latent / adversarial, sharp but unstable / stable, high quality, slower sampling.
53. **Mode collapse?** GAN generator produces limited variety.
54. **Explain the curse of dimensionality.** Data becomes sparse; distances concentrate; need exponentially more data.
55. **What is a p-value?** Probability of data at least this extreme if the null hypothesis is true.
56. **Type I vs Type II error?** False positive vs false negative.
57. **Why stratified splits?** Keep class proportions in every fold.
58. **What is data leakage? Example?** Using information unavailable at prediction time (fitting the scaler on all data, future features).
59. **MLE vs MAP?** Likelihood only vs likelihood × prior (regularization).
60. **How many parameters in a transformer layer?** ≈ 12d² (4d² attention + 8d² FFN).

### 16.3 Talking about your projects (the most important round)

For every project on your resume, prepare a 2-minute story and the deep-dive answers:

1. **Problem and why it matters;** input/output; constraints.
2. **Data:** source, size, cleaning (dedup, filtering, normalization), splits and how you avoided leakage.
3. **Model:** baseline first, then your architecture and **why** (alternatives considered and rejected).
4. **Training:** loss, optimizer, schedule, regularization, compute budget, what broke and how you debugged it.
5. **Evaluation:** metrics and why they fit the problem; ablations; error analysis; comparison to baselines; statistical confidence.
6. **Results** with numbers; limitations; what you would do with 10× data/compute; how you would deploy and monitor it.

**Map your projects to these notes:**

| Project type | Expect questions on |
|---|---|
| Language model from scratch (tokenizer, GPT pretraining, reasoning fine-tune) | BPE/SentencePiece (7.1), causal attention and RoPE/positional ablations (8), perplexity/BPB (7.5), AdamW + warm-up + cosine + AMP (5.5, 5.8), SFT loss masking and curriculum (9.4), decoding (9.3), scaling laws (9.2) |
| Image segmentation / image-to-image translation (e.g. Night2Day) | U-Net, IoU/Dice, losses (6.3, 5.7), pix2pix/CycleGAN vs diffusion (12), augmentation, domain shift |
| LLM agent (e.g. regrade appeals, graders) | tool use, agents, structured outputs, evaluation and LLM-as-judge, guardrails, human-in-the-loop (10, 9.10) |
| NLP classification / political answer understanding | fine-tuning BERT-style encoders vs prompting LLMs, class imbalance, macro-F1, annotation agreement (8.6, 2.6, 4.1) |

*(Detailed per-project prep is in the `1.Projects_Prep` notes.)*

### 16.4 Final revision checklist

- **Maths:** can I derive the sigmoid gradient, the MLE of a coin, PCA's eigenvector objective, the bigram probability of a sentence, and Bayes' rule with base rates?
- **Classical ML:** bias–variance, L1 vs L2 (sparsity), logistic regression and why sigmoid, entropy/Gini/information gain worked example, RF vs boosting, k-means and how to evaluate clustering, PCA end to end.
- **Metrics:** confusion matrix → precision/recall/F1 by hand; ROC vs PR curves; NDCG/MRR; A/B test design.
- **Deep learning:** backprop for a 2-layer net, vanishing/exploding gradients + fixes, activations table, Adam update, BatchNorm vs LayerNorm, initialization, training-debugging checklist.
- **CV:** conv output size and parameter count, ResNet, detection vs segmentation, IoU/mAP, CLIP, real-time inference tricks.
- **Transformers:** attention formula and every symbol, √d_k, masks, multi-head, positional encodings (RoPE), block diagram, complexity, KV cache size, 12d² parameters, 6ND FLOPs.
- **LLMs:** pretraining data pipeline, scaling laws, decoding (temperature/top-p), SFT → RLHF/DPO, LoRA/QLoRA math, quantization, serving (continuous batching, PagedAttention, speculative decoding), hallucination, evaluation.
- **GenAI apps:** prompting techniques, prompts don't change weights, tool calling, agents (ReAct), prompt injection, RAG pipeline + chunking + hybrid + rerank + eval + failure modes.
- **MLOps / system design:** lifecycle, feature store, deployment patterns, drift types, rollouts; the 10-step design framework with one recommender, one fraud and one RAG design rehearsed aloud.
- **Coding:** softmax/CE stable, logistic regression, k-means, kNN, PCA, attention module, training loop: all from memory.


## Appendix: Visual Guide (draw these in interviews)

### V.1 Bias–variance and model complexity

```
 error
   ^
   |\                                   /  validation error
   | \                                /
   |  \___                        __/
   |      \____            ______/      <- sweet spot: lowest validation error
   |           \__________/
   |   train error \_______________________
   |                                        \______
   +----------------------------------------------------> model complexity
     UNDERFITTING (high bias)        OVERFITTING (high variance)
```

### V.2 Confusion matrix

```
                      PREDICTED
                   positive   negative
 ACTUAL positive |    TP    |    FN    |   recall    = TP / (TP + FN)
        negative |    FP    |    TN    |   specificity = TN / (TN + FP)
                    precision = TP / (TP + FP)        accuracy = (TP + TN) / all
```

### V.3 Backpropagation on a computational graph

```
 x ──(W1)──> z1 = W1x+b1 ──ReLU──> h ──(W2)──> z2 = W2h+b2 ──softmax──> p ──CE(y)──> L
 forward ───────────────────────────────────────────────────────────────────────────>
 <─────────────────────────────────────────────────────────────────────── backward
 dL/dz2 = p − y ;  dL/dW2 = (p − y)hᵀ ;  dL/dh = W2ᵀ(p − y) ;  dL/dz1 = dL/dh ⊙ 1[z1>0] ;  dL/dW1 = dL/dz1 · xᵀ
```

### V.4 CNN pipeline

```
 image 224×224×3
   -> [conv 3×3, 64] -> ReLU -> [conv 3×3, 64] -> ReLU -> maxpool 2×2   -> 112×112×64
   -> [conv 3×3,128] ×2 -> pool                                          -> 56×56×128
   -> ... deeper: more channels, smaller spatial size (edges -> textures -> parts -> objects)
   -> global average pool -> FC -> softmax over classes
 ResNet block:   x ──> conv-BN-ReLU-conv-BN ──(+)──> ReLU
                 └────────── identity ─────────┘
```

### V.5 Transformer (decoder-only LLM) architecture

```
 tokens "The cat sat"
     │ tokenizer (BPE) -> ids [464, 3797, 3332]
     v
 [ token embedding + positional info (RoPE applied inside attention) ]
     │
 ┌───┴──────────────────── × N layers ─────────────────────────┐
 │  x ─> RMSNorm ─> Masked Multi-Head Self-Attention ─(+)─> x'   │  residual
 │       └──────────────────────────────────────────────┘       │
 │  x' ─> RMSNorm ─> Feed-Forward (SwiGLU, 4d hidden) ──(+)─> x'' │  residual
 │       └──────────────────────────────────────────────┘       │
 └───┬──────────────────────────────────────────────────────────┘
     v
 final norm -> linear (vocab) -> logits -> softmax/temperature/top-p -> next token "on"

 Inside one attention head:
   Q = XWq   K = XWk   V = XWv
   scores = QKᵀ/√dk  (n×n) + causal mask (−∞ above diagonal)
   weights = softmax(scores)   ->   output = weights · V
```

### V.6 How an LLM assistant is built

```
 Web-scale text (trillions of tokens) ── PRETRAINING (next-token prediction) ──> BASE MODEL
      │ knows language + facts, but just continues text
      v
 Instruction/chat data ── SFT (loss on responses) ──> INSTRUCT MODEL
      v
 Preference pairs (A better than B) ── RLHF (reward model + PPO + KL) or DPO ──> ALIGNED CHAT MODEL
      v
 (optional) verifiable tasks ── RL for reasoning (GRPO) ──> REASONING MODEL
      v
 Deployment: quantize, serve (vLLM: KV cache, continuous batching), + prompts, RAG, tools, guardrails
```

### V.7 LoRA

```
          frozen W (d×k)                        trainable
 x ──────────[   W   ]──────────────(+)──> h = Wx + (α/r)·B(Ax)
   └──[ A (r×k) ]──[ B (d×r) ]──────┘       r ≪ d, k ; B starts at 0 ; merge W' = W + (α/r)BA after training
```

### V.8 Agent loop (ReAct)

```
 user goal ─> LLM: THOUGHT ("I need the order status")
               └─> ACTION: call tool get_order(id=42) ──> your code executes it
                                                          │
               <── OBSERVATION: {"status": "shipped"} <───┘
               LLM: THOUGHT ... (repeat until done or step limit) ─> FINAL ANSWER
 guardrails: max steps, allowed tools, human approval for risky actions, logging/tracing
```

## UNIT 18: Additions — Classical AI, Reinforcement Learning and Remaining ML Concepts

*Added so that every concept from the MCQ-practice notes is covered here too.*

### 18.1 AI / ML basics extras

- **AI vs ML vs DL vs Data Science:** AI = machines doing tasks that need intelligence (includes rule-based systems and search); ML = a subset of AI that learns from data; DL = a subset of ML using deep neural networks; Data Science = extracting insight from data (statistics, ML, visualization, domain knowledge) and overlaps all of them.
- **Tom Mitchell's definition:** a program learns from experience E with respect to task T and performance measure P if its performance on T, measured by P, improves with E.
- **Key terminology:** features/predictors, label/target, **labeled vs unlabeled** data, instance/sample, model, hyperparameter vs parameter, training/inference, **epoch** (one full pass over the data), batch, **iterations per epoch = N / batch_size**, generalization.
- **Supervised sub-types:** regression (continuous target) and classification (discrete category). **Unsupervised sub-types:** clustering, dimensionality reduction, **association rules**, anomaly detection, density estimation.
- **Eager vs lazy learning:** eager learners build a model during training (decision trees, SVM, neural nets: fast prediction); lazy learners just store data and work at query time (kNN: slow prediction).
- **Inductive bias:** the assumptions a learner uses to generalize beyond the training data (linear models assume linearity; kNN assumes nearby points share labels; CNNs assume locality and translation invariance).
- **ML workflow end-to-end:** problem definition → data collection → EDA → cleaning/preprocessing → feature engineering → split → model selection/training → hyperparameter tuning → evaluation → deployment → monitoring and retraining.

### 18.2 Statistics essentials

- **Descriptive statistics:** mean (sensitive to outliers), median (robust), mode; range, IQR (Q3 − Q1), variance, **standard deviation** (spread in original units); **skewness** (right/positive skew: mean > median, long right tail like incomes; left skew: mean < median), kurtosis (tail heaviness). Box plots show median, IQR and outliers (beyond 1.5×IQR).
- **Normal distribution empirical rule:** **≈68%** within 1σ, 95% within 2σ, 99.7% within 3σ. **Z-score** = (x − μ)/σ.
- **Inferential statistics:** draw conclusions about a population from a sample (estimation, confidence intervals, hypothesis tests). The CLT says sample means are ≈ normal **regardless of the population distribution** (for large n).
- **Correlation (Pearson r)** ∈ **[−1, +1]**: strength and direction of a *linear* relationship; Spearman uses ranks (monotonic relationships). Correlation ≠ causation.
- **Probability basics:** **mutually exclusive** events can't happen together (P(A∩B) = 0); **independent** events don't affect each other (P(A∩B) = P(A)P(B)). **Independent ≠ mutually exclusive** (mutually exclusive events with non-zero probabilities are actually dependent).
- **Bayes worked example:** 1% disease prevalence, 99% sensitivity, 5% false positives → P(disease | +) ≈ 0.167 (16.7%) (see 1.2). Calculus is **the mathematical basis of backpropagation** (chain rule).

### 18.3 Preprocessing extras

- **Data types:** numerical (continuous, discrete) vs categorical (**nominal**: no order like colour; **ordinal**: ordered like low/medium/high).
- **Missingness types:** **MCAR** (missing completely at random: safe to drop), **MAR** (missingness depends on other observed variables: impute using them), **MNAR** (depends on the missing value itself, e.g. high earners hide income: needs modelling or a missing-indicator).
- **Imputation:** **mean** (symmetric numeric data; shrinks variance), **median** (skewed data/outliers), **mode** (categorical), constant, **kNN / iterative (MICE) imputation** (use other features), forward/backward fill for time series, plus a **missing-indicator column**.
- **Scalers:** **min-max (normalization)** `(x − min)/(max − min)` → [0, 1] (example: x = 30, min 10, max 60 → 0.4; sensitive to outliers); **standardization** `(x − μ)/σ`; **robust scaler** (median and IQR); **max-abs scaler** (divide by max |x| → [−1, 1], keeps sparsity). Scale-sensitive models: **linear/logistic regression with regularization, kNN, k-means, SVM, PCA, neural nets**; tree-based models are insensitive. **Fit the scaler on training data only** (`fit_transform` on train, `transform` on test).
- **Encoding:** one-hot (nominal; drop one column to avoid the **dummy variable trap** = perfect multicollinearity with an intercept), label/ordinal encoding (ordinal), target encoding, binary/hash encoding.
- **Creating features:** **binning / discretization** (age → groups), polynomial and interaction terms, log transforms for skew, date-time parts, aggregates, domain ratios.
- **Imbalance resampling:** oversample the minority (random, SMOTE) or undersample the majority; only on the training set; time series must be split **chronologically**.
- **Outlier-robust choices:** use the **median, tree-based models, MAE loss**; outlier-sensitive: **mean, linear regression, kNN, k-means, min-max scaling**.

### 18.4 Regression extras

- **Ordinary Least Squares (OLS)** minimizes the sum of squared residuals. **Simple regression formulas:** slope `w₁ = Σ(x − x̄)(y − ȳ) / Σ(x − x̄)²`, intercept `w₀ = ȳ − w₁x̄`. Example: x̄ = 2, ȳ = 4, slope 2 → w₀ = 4 − 2×2 = 0.
- **Gradient descent update:** `w ← w − η · ∂J/∂w`; too large a learning rate → **divergence / oscillation**, too small → slow convergence. Feature scaling makes the loss contours round and GD faster.
- **Assumptions (LINE):** Linearity, Independence of errors, **Normality** of residuals, Equal variance (homoscedasticity; violation = **heteroscedasticity**: funnel-shaped residual plot), plus **no (severe) multicollinearity** (check VIF > 5–10).
- **Residuals & diagnostics:** a good residual-vs-fitted plot shows **random scatter** around 0; curves mean missing non-linearity; funnels mean heteroscedasticity; Q-Q plot checks normality. **Influential points / outliers:** high leverage + large residual (Cook's distance).
- **R² (coefficient of determination)** = 1 − SS_res/SS_tot ∈ (−∞, 1] on test data; **R² never decreases when you add features** (on training data), so use **adjusted R²** = 1 − (1 − R²)(n − 1)/(n − p − 1).
- **Regularization strength λ (alpha in scikit-learn):** larger λ → simpler model (more bias, less variance).
- **Other regression models (one-liners):** polynomial regression; **decision tree / random forest / XGBoost regressors** (piecewise constant; **tree-based models cannot extrapolate** beyond the training target range); **kNN regressor** (average of neighbours' targets); **SVR** (fits a tube of width ε, ignores errors inside it); Poisson regression for counts; quantile regression.
- **Geometry of least squares:** the prediction ŷ = Xw is the orthogonal projection of y onto the column space of X.

### 18.5 Classification extras

- **SVM hyperparameters:** **C** (large C → small margin, fewer violations, risk of overfitting; small C → wider margin, more tolerance, more regularization); RBF **gamma** (large γ → each point's influence is very local → wiggly boundary/overfitting; small γ → smoother).
- **Multi-class strategies:** **One-vs-Rest (OvR):** K binary classifiers, each class vs all others, pick the most confident (logistic regression, linear SVM). **One-vs-One (OvO):** K(K−1)/2 classifiers for every pair, majority vote (SVC uses it; each trained on less data). Native multi-class: softmax, trees, kNN, Naive Bayes.
- **Decision trees overfit easily** → pruning, depth limits, ensembles. Random forests add **random feature subsets** at each split.

### 18.6 Unsupervised extras

- **k-means objective:** minimize **WCSS / inertia** (within-cluster sum of squares); stops when assignments no longer change (converged). **K-Modes** clusters categorical data (modes + Hamming distance); **K-Prototypes** handles mixed numeric + categorical data.
- **Hierarchical clustering:** **agglomerative (bottom-up)** merges closest clusters; **divisive (top-down)** splits recursively. Linkages: single (min distance, chaining), complete (max), average, Ward (minimum variance increase).
- **DBSCAN points:** core (≥ minPts within ε), **border point** (within ε of a core point but not core itself), noise (neither) → **DBSCAN detects noise/outliers, no k needed, finds arbitrary-shaped clusters**; struggles with varying densities.
- **PCA properties & limits:** components are **orthogonal (uncorrelated)**, ordered by explained variance; unsupervised (ignores labels) → LDA maximizes **class separability** instead.
- **Association rule mining (market basket):** rule **A → B** ("bread → butter"). **Support(A→B) = P(A ∪ B)** = fraction of transactions containing both; **confidence = support(A ∪ B) / support(A)**; **lift = confidence / support(B)** (> 1 = positive association). **Apriori principle:** every subset of a frequent itemset must be frequent → prune candidates level by level. **FP-Growth** builds a compressed FP-tree and mines frequent itemsets without candidate generation (faster than Apriori).

### 18.7 Model evaluation extras

- **Validation schemes:** **hold-out** (single train/test split), k-fold, stratified k-fold, **Leave-One-Out (LOOCV)** (k = n: almost unbiased but expensive and high variance), **nested CV** (inner loop tunes hyperparameters, outer loop estimates performance without optimistic bias), **time-series split (walk-forward):** always train on the past and test on the future, never shuffle.
- **F1-score** = **harmonic mean** of precision and recall (punishes imbalance between them more than the arithmetic mean). AUC **0.5 = random guessing**.
- **Which metric to prioritize:** recall when misses are expensive (disease, fraud), precision when the **cost of false alarms** is high (spam, recommendations), F1/PR-AUC when data is **heavily imbalanced**, ROC-AUC for ranking quality, RMSE when large errors matter, MAE for robustness.
- **Learning curves & diagnosis:** plot train and validation scores vs training size: both low and close = high bias (add capacity); big gap = high variance (more data/regularization).

### 18.8 Neural network extras

- **Perceptron:** `y = step(w·x + b)`; learning rule `w ← w + η(y − ŷ)x`; converges only for linearly separable data. **XOR cannot be solved by a single perceptron** (not linearly separable) → needs a hidden layer (**MLP**). A neuron computes `f(w·x + b)`.
- **CNN output size:** **O = (W − F + 2P) / S + 1** (input W, filter F, padding P, stride S). Typical head: conv/pool blocks → **flatten + fully connected + softmax**.
- **RNN:** shares weights across time steps, has memory via the hidden state; vanishing gradients → LSTM/GRU.
- **Other architectures (one-liners):** autoencoders, GANs, transformers, U-Net, graph neural networks (GNNs: message passing on graphs), capsule networks, Siamese networks (similarity learning), Mixture of Experts.
- **Frameworks:** PyTorch (dynamic graphs, research favourite), **TensorFlow / Keras** (Keras = high-level API: `Sequential([...])`, `model.compile(optimizer, loss, metrics)`, `model.fit(X, y, epochs, batch_size, validation_split)`), JAX.

### 18.9 NLP extras

- **Text representation:** one-hot → bag of words → **TF-IDF** (term frequency × inverse document frequency; e.g. "quantum" in 2 of 100 docs → IDF = log(100/2) = log(50) ≈ 3.9 with natural log; rare words weigh more) → word embeddings (word2vec, GloVe, fastText) → contextual embeddings (ELMo, BERT).
- **Pre-training objectives:** BERT pre-training = **Masked Language Modeling** (15% of tokens; 80% replaced by [MASK], 10% random, 10% unchanged) + next-sentence prediction; GPT pre-training = next-token prediction (causal LM).
- **Fine-tuning approaches:** full fine-tuning, feature extraction (frozen encoder + new head), PEFT (LoRA, adapters, prompt tuning), instruction tuning, RLHF/DPO.
- **Generation controls:** temperature (**raise the temperature** for more diverse/creative output, lower for factual), top-k, top-p, max tokens, stop sequences, repetition penalty, beam width. **Hallucination** = fluent but false / made-up output (see 9.9).

### 18.10 Classical AI: agents and search

- **Turing Test** (a machine is intelligent if a human judge can't tell it from a human in conversation) vs the **Chinese Room** argument (Searle: symbol manipulation isn't understanding).
- **Intelligent agents:** perceive the environment through **sensors** and act through **actuators**. **Rational agent:** chooses the action expected to maximize its performance measure given its percepts and knowledge. Task specification **PEAS** = Performance measure, Environment, Actuators, Sensors (self-driving car: safety/speed/comfort; roads/traffic; steering/brake; cameras/LIDAR/GPS).
- **Environment properties:** fully vs **partially** observable, deterministic vs stochastic, episodic vs sequential, static vs dynamic, discrete vs continuous, single vs multi-agent, known vs unknown.
- **Agent types (increasing sophistication):** **simple reflex** (condition–action rules on the current percept), **model-based reflex** (keeps internal state of the world), **goal-based** (plans to reach goals), **utility-based** (maximizes a **utility** function, trades off goals), **learning agents** (critic, learning element, problem generator).
- **Uninformed (blind) search** (b = branching factor, d = depth of the shallowest goal, m = maximum depth):

| Algorithm | Frontier | Complete? | Optimal? | Time | Space |
|---|---|---|---|---|---|
| **BFS** | **Queue (FIFO)** | yes | yes (unit costs) | O(b^d) | O(b^d) |
| **DFS** | **Stack (LIFO)** | no (infinite paths) | no | O(b^m) | **O(b·m)** |
| Depth-Limited | stack, depth ≤ l | no | no | O(b^l) | O(b·l) |
| **Iterative Deepening (IDDFS)** | DFS with l = 0,1,2,… | yes | yes (unit costs) | O(b^d) | **O(b·d)** |
| **Uniform Cost Search (UCS)** | priority queue by path cost g(n) | yes | yes | O(b^(1+C*/ε)) | same |
| Bidirectional | two BFS meeting | yes | yes | O(b^(d/2)) | O(b^(d/2)) |

  **DFS isn't complete or optimal**; IDDFS combines BFS's completeness with DFS's memory. **Dijkstra = UCS** (on an explicit graph). Keep an **explored set** to avoid revisiting states (graph search).
- **Informed (heuristic) search:** **greedy best-first** expands the node with the smallest h(n) (fast, **not optimal**, not complete); **A\*** expands by **f(n) = g(n) + h(n)** and is optimal if h is **admissible** (**never overestimates** the true cost) for tree search, or **consistent (monotone)** (h(n) ≤ c(n, n') + h(n')) for graph search; **consistent ⇒ admissible**. With h = 0, A\* becomes UCS. **Dominance:** if h₂ ≥ h₁ (both admissible), h₂ expands fewer nodes. 8-puzzle heuristics: **misplaced tiles** (h₁) and **Manhattan distance** (h₂, dominates h₁). IDA\*, weighted A\* trade optimality for memory/speed.
- **Local search:** **hill climbing** (move to the best neighbour; problems: local maxima, plateaus, ridges → random restarts, sideways moves), **simulated annealing** (accept worse moves with probability e^(Δ/T), temperature decreasing), local beam search, **genetic algorithm** (population, selection, crossover, mutation, fitness).
- **Adversarial search (games):** **minimax** (MAX picks the maximum, MIN the minimum of children's values; O(b^m)); **alpha–beta pruning** skips branches that can't affect the decision: α = best value for MAX so far (lower bound), β = best for MIN so far (**upper bound**), prune when **α ≥ β**. **Alpha–beta gives the same value as minimax**; with perfect move ordering time drops to **O(b^(m/2))** (can search twice as deep). **Expectiminimax** adds chance nodes (dice games: take expected values). **Monte Carlo Tree Search (MCTS):** selection (UCB1), expansion, simulation (random playout), backpropagation (AlphaGo combined it with neural networks).
- **Constraint Satisfaction Problems (CSP):** variables, domains, constraints (**Sudoku, map colouring, N-Queens, scheduling**). Solved by **backtracking** search + heuristics: **MRV** (minimum remaining values: pick the most constrained variable), **degree heuristic** (tie-break: variable with most constraints on others), **LCV** (least constraining value first); inference: **forward checking** (remove inconsistent values from neighbours' domains), **arc consistency (AC-3)**.
- **Knowledge representation & logic:** **knowledge-based agents** (knowledge base + inference engine). **Propositional logic:** atomic facts with connectives (¬, ∧, ∨, →, ↔); **limited expressiveness** (no objects/relations). **First-Order Logic (FOL):** objects, predicates, functions and **quantifiers ∀ ∃**. Inference rules: **Modus Ponens** (P, P → Q ⊢ Q), Modus Tollens (¬Q, P → Q ⊢ ¬P), resolution, forward chaining (data-driven) and backward chaining (goal-driven, Prolog). Other representations: semantic networks, frames, ontologies, production rules, fuzzy logic.
- **Probabilistic models:** Bayesian networks (DAG of conditional dependencies), **Hidden Markov Models (HMM):** hidden states with transition and emission probabilities; forward algorithm (likelihood), **Viterbi** (most likely state sequence: POS tagging, speech), Baum-Welch (training).

### 18.11 Reinforcement learning

- **Setup:** agent, environment, state s, action a, reward r, policy π(a|s); goal = maximize the expected **cumulative (discounted) reward** `G = r₁ + γr₂ + γ²r₃ + …`. **Discount factor γ ∈ [0,1]:** **γ close to 0 = short-sighted**, close to 1 = far-sighted. **Episode** = one run from start to terminal state.
- **MDP** (Markov Decision Process): (S, A, P, R, γ) with the **Markov property:** the future depends only on the current state, not the history.
- **Value functions:** V(s) = expected return from s; **Q-function Q(s,a)** = expected return after taking a in s. **Bellman equation:** `Q(s,a) = r + γ·max_a' Q(s',a')` (optimality form).
- **Exploration vs exploitation:** ε-greedy, UCB, softmax/Boltzmann.
- **Categories:** model-based (learns/uses transition dynamics: planning, value iteration, policy iteration) vs **model-free** (learns from experience). **Value-based** (learn Q, act greedily: Q-learning, DQN) vs **policy-based** (directly optimize π: REINFORCE, policy gradients) vs **actor-critic** (both: A2C, **PPO**, SAC).
- **Q-Learning update:** `Q(s,a) ← Q(s,a) + α[r + γ·max_a' Q(s',a') − Q(s,a)]` (uses the **max over next-state actions** → **off-policy**: learns the greedy policy while exploring). **SARSA is on-policy:** uses the action actually taken next, `r + γ·Q(s',a')`.
- **DQN:** a neural network approximates Q; stabilized with **experience replay** (sample past transitions randomly to break correlation) and a **target network** (frozen copy updated periodically). Applications: games (Atari, Go), robotics, recommendations, RLHF for LLMs.

### 18.12 Responsible AI, deployment and advanced topics

- **Explainable AI (XAI):** models as **black boxes** (deep nets, ensembles) vs interpretable models (linear, small trees). **XAI tools:** **SHAP** (Shapley values from game theory: each feature's fair contribution to a prediction; global + local), **LIME** (fits a simple local surrogate model around one prediction), permutation importance, partial dependence plots, saliency maps/Grad-CAM for images, attention visualization.
- **Ethics and fairness:** bias from data or labels (historical bias, sampling bias), fairness metrics (demographic parity, equal opportunity), transparency, accountability, consent. Models can be fooled **adversarially** (tiny input perturbations flip predictions: adversarial training defends).
- **Privacy:** **federated learning** (train on devices; only model updates are shared, so **privacy (data stays on the device)**), **differential privacy** (add calibrated noise so no individual can be identified), anonymization, secure aggregation.
- **Other topics:** **AutoML** (automated feature engineering, model selection, hyperparameter tuning: Auto-sklearn, H2O, Vertex AI), transfer learning, **meta-learning** ("learning to learn", few-shot), active learning (query the most informative labels), semi-supervised learning, **Edge AI / TinyML** (models on phones/microcontrollers: quantization, pruning), recommender **cold-start problem** (no history for new users/items → content features, popularity, onboarding).
- **Deploying a model:** save the model (pickle/joblib, ONNX, SavedModel) → **serve via a REST API (Flask/FastAPI)** → **package (Docker)** → deploy (cloud/Kubernetes) → monitor (drift, latency) → retrain.
- **Time series:** components **trend, seasonality, cyclic, noise (residual)**; **stationary** = constant mean/variance over time (ADF test; make stationary by differencing); **autocorrelation (ACF/PACF)** plots pick AR/MA orders; models: AR, MA, ARIMA/SARIMA, **exponential smoothing (Holt-Winters)**, Prophet, LSTM.
- **Computer vision tasks (recap):** classification, localization, object detection (boxes; metric mAP), semantic/instance segmentation (masks; metric mIoU), pose estimation, tracking; **IoU = intersection area / union area**.

### 18.13 Python and ML libraries

- **Mutable vs immutable:** **mutable** list, dict, set, bytearray; **immutable** int, float, str, tuple, frozenset, bytes. **Default mutable argument trap:** `def f(x=[])` shares one list across calls → use `x=None` then create inside. **Shallow vs deep copy:** `copy.copy`/`list[:]` copies only the outer container; `copy.deepcopy` copies nested objects too.
- **List comprehension:** `[x*x for x in nums if x % 2 == 0]`; dict/set comprehensions; generators `(x for x in ...)` are lazy. Slicing `a[start:stop:step]`: start **inclusive**, stop **exclusive**.
- **NumPy:** ndarray, vectorized **element-wise** operations, broadcasting, `reshape`, `axis`, boolean masks, `np.dot`/`@` for matrix products (`a * b` is element-wise). e.g. `np.array([1,2]) + np.array([2,5])` → `[3 7]`.
- **Pandas:** Series and **DataFrame**; `read_csv`, `head`, `info`, `describe`, `loc` (labels) vs `iloc` (positions), `isna`, `fillna`, `dropna`, `groupby().agg()`, `merge`/`join`, `pivot_table`, `apply`, `value_counts`.
- **Matplotlib / Seaborn (which chart?):** **line chart** (trend over time), **bar chart** (compare categories), histogram (distribution of one variable), box plot (spread and outliers), **scatter plot** (relationship between two numeric variables), **heatmap** (correlation matrix / 2-D intensity), pie chart (parts of a whole: use sparingly), pair plot (all pairwise relationships).
- **scikit-learn:** consistent API `fit`, `predict`, `transform`, **`fit_transform` on train, `transform` on test**; `train_test_split(X, y, test_size, stratify, random_state)` (**`random_state`** makes results reproducible); `Pipeline`, `GridSearchCV`, metrics module. X = features, y = **targets**.
- **Deep learning code basics:** PyTorch training loop (see 15.8); Keras `Sequential` + `compile` + `fit`; tensors, autograd, GPU via `.to("cuda")`.

*End of the Machine Learning and GenAI notes. Pair with the Projects_Prep notes for your resume deep-dives and with the DSA notes for coding rounds.*
