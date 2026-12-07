[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Political Answer Understanding – Interview Prep.pdf](<Political Answer Understanding – Interview Prep.pdf>)

# Political Answer Understanding – Interview Prep

### How to use this doc

This project (an INLP course project) is a **multi-task DistilBERT model** that does two things: classifies whether a politician's answer to an interview question is Non-Evasive, Partially Evasive or Evasive (QEvasion data, 3,448 question-answer pairs), and classifies a tweet's stance toward a politician as FAVOR or AGAINST (P-Stance-style data on Biden, Trump and Sanders, 17,224 training tweets). On top of the encoder it adds question-to-answer cross-attention, question-conditioned token gating, focal loss, a supervised contrastive loss, data augmentation for the rare class, and a clause-level explanation at inference. It is written from your code and the notebook outputs.

This is the project for **NLP and classical-ML questions**: class imbalance, focal loss, precision/recall/F1, confusion matrices, BERT internals, fine-tuning, attention, contrastive learning, multi-task learning, ablations. Atlassian's MLE interviewer asked a senior exactly this: design choices, normalisation, evaluation metrics, loss functions, and "what would you choose for a different problem?", then confusion matrix, softmax, regularisation, AUC-ROC.

**Before anything else, read Weak spots 1 to 4.** I found two training bugs and one problem in how variants were compared. An ML interviewer who opens the repo could find them, and the comparison issue changes how you should present your headline number.

If this was a team project, know which parts were yours.

#### Suggested resume bullets

- Built a multi-task DistilBERT model for political answer evasion (3 classes) and tweet stance detection, with question-to-answer cross-attention and question-conditioned token gating; evasion macro-F1 0.557, stance macro-F1 0.769 on held-out test sets.
- Tackled a 5% minority class with focal loss, class weights, a supervised contrastive objective and targeted text augmentation; ran ablations over 4 architectural variants to remove components that caused overfitting.
- Added clause-level explanations at inference that highlight the part of an answer most or least aligned with the question.

(Phrase the first number carefully: see Weak spot 3.)

### The pitch

#### 30 seconds

"Politicians often answer a question without really answering it. I built a model that reads an interview question and the answer and classifies the answer as non-evasive, partially evasive or evasive, and, in the same network, detects whether a tweet is for or against a politician. It is a DistilBERT encoder shared by both tasks, with a cross-attention layer that lets the question look at the answer and a gate that keeps the answer words relevant to the question. The hard part was the partially evasive class, only 5% of the data; focal loss, a contrastive loss and targeted augmentation took its F1 from about 0.1 to 0.4."

#### 2 minutes (add in order, stop when interrupted)

1. **Tasks.** Evasion: 3,448 interview Q-A pairs, nine fine labels collapsed into 3 classes. Stance: about 17,000 tweets about Biden, Trump and Sanders, FAVOR or AGAINST.
2. **Why one model for both.** Both need to judge how a text relates to a target (a question or a person). Sharing the encoder lets the large stance dataset help the small evasion one.
3. **Architecture.** DistilBERT encodes the question with the answer, and the question alone. Question tokens cross-attend over the answer to build a question representation; that representation gates each answer token (keep what is relevant); mean-pool; add log of length; a small classifier head per task.
4. **Imbalance.** Partially Evasive is 5% (17 test examples). Focal loss (γ = 3) plus class weights, 8× augmentation of that class, and a supervised contrastive loss that pulls same-label answers together.
5. **Training.** Mixed batches, 3 evasion per 1 stance; separate learning rates per task; cosine schedule with warmup; early stopping on average validation macro-F1.
6. **Process.** Three versions, then an ablation of the most complex one: graph reasoning and clause hierarchy were causing overfitting, and the simplest variant (gating only) won. The final model added the new losses to that.
7. **Results.** Evasion macro-F1 0.557 (accuracy 60%), stance macro-F1 0.769 (accuracy 77%). The main confusion is evasive vs non-evasive, which is genuinely subjective.

#### Why this project, if asked

Evasion is a hard language-understanding task: the answer can be fluent and on-topic and still not answer. It needs the model to compare two texts, not just classify one, which made it a good test for attention-based architectures.

### Architecture and flow

Each batch is all-evasion or all-stance, and only that task's gate and head run. Practise drawing this.

MultiTaskV3C · final model, final/model.py

The accented box is the component the ablation kept: gating alone beat the more complex variants.

#### Shapes, step by step (evasion batch of 16)

1. Tokenise `question, answer` as a pair: `[CLS] q [SEP] a [SEP]`, padded or truncated to 256 → `input_ids` (16, 256). Also the question alone, 64 tokens.
2. DistilBERT on the pair → h (16, 256, 768). DistilBERT on the question → (16, 64, 768). Same weights both times.
3. Cross-attention: queries from the question tokens, keys and values from h, 4 heads of 192 dims; padded positions of h masked with −∞. Output (16, 64, 768), averaged over real question tokens, LayerNorm → q (16, 768).
4. Gating: for every token of h, gate = sigmoid((W_a h_t + W_q q) / 0.7), a 768-dim vector of values between 0 and 1; gated token = gate × h_t; average over real tokens → (16, 768).
5. Evasion head: append log(number of real tokens) → 769 → Linear 256 → ReLU → Linear 3, with dropout 0.3 before each linear layer.
6. Loss: focal loss on the logits + 0.10 × supervised contrastive loss on the gated vectors.

#### Training loop

- **Task mixing:** for each stance batch, 3 evasion batches (the evasion loader is cycled). The model learns mainly evasion but keeps seeing stance.
- **Separate learning rates:** evasion parts and the shared encoder 5 × 10⁻⁶, stance parts 1 × 10⁻⁵. AdamW, weight decay 0.01.
- **Gradient accumulation** over 2 batches (effective batch 32), gradient clipping at 1.0, cosine schedule with 10% warmup.
- **Model selection:** after each epoch, average of evasion and stance validation macro-F1; keep the best checkpoint; stop after 3 epochs without improvement; then evaluate once on test.

#### Inference and explanations ( inference.py )

Predicts evasion with its confidence and stance with its confidence, then splits the answer into up to 4 clauses (on sentence ends and words like *but*, *however*, *because*). For each clause it computes the cosine similarity between the mean-pooled question embedding and the clause embedding. For an Evasive prediction it shows the clause least related to the question (most "drift"); for Non-Evasive the most related; for Partially Evasive both. Modes: interactive, a 5-example demo, or batch CSV.

### Concept 1: The tasks, the labels and class imbalance

#### Evasion data and your label mapping

QEvasion: 3,448 question-answer pairs from US presidential interviews, each labelled with one of nine fine-grained response types. You collapsed them to three classes:

| Your class | Fine labels (count) | Share |
|---|---|---|
| Non-Evasive | Explicit (1,052), Implicit (488) | 44.7% |
| Partially Evasive | Clarification (92), Partial/half-answer (79) | 5.0% |
| Evasive | Dodging (706), General (386), Deflection (381), Declining to answer (145), Claims ignorance (119) | 50.4% |

Split 80 / 10 / 10, **stratified** by class (each split keeps the class proportions), seed 42: 2,758 train, 345 validation, 345 test. The test set has only **17** Partially Evasive examples.

Be ready to defend the mapping. "Implicit" (the answer is there but not stated directly) as non-evasive and "Clarification" (asking the interviewer to clarify) as partially evasive are judgement calls. The original dataset paper defines its own three-level grouping, which differs from yours, so your numbers are **not directly comparable** to published results on this data. Say: "I defined my own coarse scheme around how much of the question is answered".

#### Stance data

Tweets about Biden, Trump and Sanders labelled FAVOR or AGAINST (the P-Stance setup): 17,224 train, 2,193 validation, 2,157 test, roughly balanced (test: 1,032 FAVOR, 1,125 AGAINST). Input pair: (target name, tweet).

#### Why class imbalance is a problem

With 5% Partially Evasive, a model that **never** predicts that class loses only 5% accuracy, so standard training learns to ignore it. Early versions had Partially Evasive F1 of 0.10 to 0.14. **Accuracy hides this; macro-F1 exposes it** because it averages F1 per class equally, so a 0.1 on the small class pulls the average down a lot.

The standard toolbox, and which you used:

| Technique | How it works | You |
|---|---|---|
| Class-weighted loss | Multiply each example's loss by a weight inversely proportional to its class frequency | Yes ( compute_class_weight('balanced') : n_samples / (n_classes × n_class)) |
| Oversampling | Repeat or synthesise minority examples | Yes, 8× augmented copies |
| Undersampling | Drop majority examples | No (data is small) |
| Focal loss | Down-weight easy examples so hard ones dominate | Yes, γ = 3 |
| Threshold tuning | Change the decision threshold per class on validation data | No: a cheap next step |
| Metric choice | Macro-F1, per-class recall, PR curves instead of accuracy | Yes, macro-F1 |

Caution to volunteer: you stacked three corrections (augmentation, class weights computed on the augmented data, focal loss). They can over-correct, making the model predict the rare class too often. Your confusion matrix shows it did not here (only 10 test predictions of Partially Evasive), but it is the kind of interaction to check.

#### Data augmentation for text (EDA-style)

Only training-set Partially Evasive answers were augmented, 8 copies each, rotating five operations: synonym replacement from a hand-built political vocabulary; random word swaps inside clauses; conservative deletion (about 7% of non-stopwords); replacing evasive phrases with paraphrases ("I believe that" → "it is my conviction that"); and a chain of synonym + swap. This follows **EDA (Easy Data Augmentation**, Wei and Zou 2019).

What to say about it:

- **Done after the split, on training data only.** Augmenting before splitting would put near-copies of training answers into validation and test: leakage. You got this right.
- **Label-preserving is an assumption.** Swapping words can turn "I will not raise taxes" into nonsense; deleting a word can change how evasive an answer is. Better options: **back-translation** (translate to another language and back), paraphrasing with a language model, or mixing in embedding space.
- **8× copies of 137 examples** risk the model memorising those specific answers. Watch the gap between training and validation F1 on that class.

#### Stratified split and leakage checks

Stratification keeps the 5% class present in every split. A further check you should be able to discuss: in this dataset, several rows can come from the same interview answer (one row per sub-question of a multi-part question). The code uses the full `interview_question` and `interview_answer` columns, so identical input pairs may appear more than once, possibly with different labels, and a random split can put them on both sides. A **group split** by interview or by answer would prevent that. Check this in the data before claiming the test set is fully clean (Weak spot 4).

### Concept 2: BERT, DistilBERT and your added layers

#### BERT in five lines

- A **transformer encoder**: every token attends to every other token in both directions (no causal mask), so each output vector reflects the whole input.
- **Pretrained** on large text with **masked language modelling** (hide 15% of tokens, predict them) and, in the original BERT, next-sentence prediction.
- **WordPiece** tokenizer (about 30,000 sub-word pieces; "uncased" lowercases the text first).
- Input for a pair: `[CLS] text A [SEP] text B [SEP]`. `[CLS]` 's output is often used as the summary for classification; `[SEP]` separates the two texts.
- **Fine-tuning:** add a small head and train everything on your labelled data at a small learning rate (1e-5 to 5e-5), so the pretrained knowledge is adjusted, not overwritten.

#### Why DistilBERT

DistilBERT (Sanh et al. 2019) is BERT-base compressed by **knowledge distillation**: a smaller **student** (6 layers instead of 12, about 66M parameters instead of 110M) is trained to match the **teacher's** output probability distributions (soft targets), plus masked language modelling and a loss aligning hidden states. Result: about 40% smaller, about 60% faster, keeping roughly 97% of BERT's score on the GLUE benchmark. For you: it fit Kaggle GPUs while encoding every example twice, and trained faster. DistilBERT also drops the segment (token type) embeddings, so it tells A and B apart only by the `[SEP]` token.

**Distillation, if they ask:** the teacher's soft probabilities ("70% cat, 25% dog, 5% car") carry more information than a hard label; a **temperature** above 1 in the softmax softens them further so the student learns those relationships.

**What you might choose instead:** RoBERTa or DeBERTa-v3 (usually several points better on classification); **BERTweet** for the tweets (pretrained on Twitter text, strong on P-Stance-style data); a cased model, since capitalisation and names matter in politics.

#### Pooling: mean vs [CLS]

You mean-pool token vectors (respecting the attention mask so padding is excluded), after gating. Mean pooling is usually as good as or better than [CLS] for fine-tuned sentence-level tasks, and it is what Sentence-BERT uses; [CLS] needs fine-tuning to become a good summary.

#### Cross-attention (question looks at the answer)

In **self-attention**, queries, keys and values all come from one sequence. In **cross-attention**, queries come from one sequence and keys and values from another: here, queries from the question tokens and keys and values from the encoded question-answer pair. Each question token gathers the parts of the answer most relevant to it; the results are averaged into one question vector q. It is the same mechanism a transformer decoder uses to read the encoder's output in translation.

```
\text{CrossAttn}(Q_{\text{question}}, K_{\text{answer}}, V_{\text{answer}})=\text{softmax}\!\left(\frac{Q K^\top}{\sqrt{d}}\right)V
```

Padding positions in the answer are set to −∞ before the softmax so they get zero weight. Your implementation: 4 heads of 192 dimensions, output projection, LayerNorm.

A fair question to expect: BERT already lets every answer token attend to every question token inside the pair encoding. What does extra cross-attention add? Your answer: an explicit, inspectable alignment step, and a dedicated question vector to drive the gate. The ablation is the honest evidence: removing the earlier clause-level cross-attention barely changed test F1 (0.441 vs 0.446), while gating made the difference. The final token-level cross-attention was added together with the new losses and was never ablated on its own, so you cannot claim how much it contributes.

#### Question-conditioned gating

For each answer token h_t: gate = sigmoid((W_a h_t + W_q q) / 0.7), a vector of numbers between 0 and 1 (one per dimension); output = gate × h_t. The question decides how much of each feature of each answer token passes through. The **sigmoid** gives a soft on/off; dividing by 0.7 (a temperature below 1) makes the gate sharper, closer to 0 or 1. Same idea as the gates in LSTMs and GRUs, and as gated linear units in modern transformers. There is one gate per task, since "relevant to the question" and "relevant to the target person" differ.

Why it helps evasion: an evasive answer often contains plenty of fluent, on-topic-sounding words that do not address the question. Gating by the question lets the classifier focus on whether the answer content matches what was asked.

#### The length feature

log(number of tokens) is appended to the vector before the evasion head, so the model can use length explicitly instead of inferring it. Log compresses the range. Note: it counts the question tokens too, and is capped at log 256 by truncation (Weak spot 6).

#### The classification head

Dropout 0.3 → Linear 769 → 256 → ReLU → dropout → Linear 256 → 3. The output is **logits**; softmax turns them into probabilities. **Dropout** randomly zeroes 30% of activations during training so the network cannot rely on any single feature: a regulariser against overfitting, switched off at evaluation (`model.eval()`).

### Concept 3: The loss functions

Atlassian's interviewer asked a senior about loss functions and then "what would you choose for a different problem?". You used four; know each one's formula and reason.

#### Softmax and cross-entropy (the base)

**Softmax** turns logits z into probabilities: p_i = e^{z_i} / Σ_j e^{z_j}. **Cross-entropy** for the true class y is −log p_y: 0 when the model is certain and right, large when it gives the true class low probability. Its gradient with respect to the logits is simply p − one_hot(y), which is why the pair trains so well.

**Class weights:** multiply each example's loss by its class's weight (n / (k × n_c), 'balanced'), so mistakes on rare classes cost more.

#### Label smoothing (stance head)

Instead of a target of 1.0 on the true class and 0 elsewhere, use 0.95 and 0.05 (ε = 0.1 spread over 2 classes). The model stops pushing logits to extreme values, which reduces **overconfidence**, improves **calibration**, and helps with noisy labels (tweets are often ambiguous). You did not combine it with focal loss: focal loss computes its weight from the predicted probability of the true class, and smoothed targets distort that. Your code comment says exactly this; say it in the interview.

#### Focal loss (evasion head)

From object detection (Lin et al. 2017, RetinaNet), where almost every candidate box is easy background:

```
\text{FL}(p_t) = -\alpha_t\,(1-p_t)^{\gamma}\,\log(p_t)
```

p_t is the predicted probability of the true class; α_t the class weight; γ the focusing parameter (3 for you; 2 is the common default). The factor (1 − p_t)^γ shrinks the loss of examples the model already gets right:

| p_t (confidence in the right class) | (1 − p_t)³ | Effect |
|---|---|---|
| 0.9 (easy) | 0.001 | Loss almost removed |
| 0.5 | 0.125 | Reduced 8 times |
| 0.2 (hard) | 0.512 | Mostly kept |

So training time goes to hard and misclassified examples, which are disproportionately the rare class. With γ = 0 it is ordinary weighted cross-entropy.

**What it does not do:** it does not fix label noise. Since evasion labels are subjective, some "hard" examples are simply mislabelled, and focal loss will focus on them too. A high γ like 3 makes that worse. That is a good trade-off to mention.

#### Supervised contrastive loss (NT-Xent style, on the evasion vectors)

**Contrastive learning** shapes the embedding space: vectors of examples that belong together are pulled close, others pushed apart. **SimCLR** does this without labels (two augmentations of the same image are positives) with the **NT-Xent** loss (normalised temperature-scaled cross-entropy). **Supervised contrastive learning** (SupCon, Khosla et al. 2020) uses labels: every other example **with the same label** in the batch is a positive.

Your implementation:

1. L2-normalise each gated vector (so similarity is cosine similarity).
2. Similarity matrix of the batch, divided by temperature τ = 0.1. A low τ sharpens the softmax, so the hardest negatives dominate.
3. Remove self-similarity (set the diagonal to −∞).
4. For each example, log-softmax over all others; average −log-probability over all same-label pairs.
5. Added to the focal loss with weight 0.10.

Why add it: with only about 140 rare-class training examples, a classifier head alone may draw a poor boundary. Pulling all Partially Evasive vectors together gives them their own region.

Limits to know: with a batch of 16 and a 5% class (before augmentation), many batches contain zero or one Partially Evasive example, so there is no positive pair for it; the loss then mainly organises the two big classes. Larger batches, or a sampler that guarantees each class appears, make contrastive losses work better. Your code also guards against NaN (manual norm clamp, skipping batches without positive pairs).

#### Total loss and regularisation

Evasion batch: focal + 0.1 × contrastive. Stance batch: cross-entropy with label smoothing and class weights. Regularisers in play: dropout 0.3 in heads (0.1 in attention), AdamW weight decay 0.01 (an L2-style penalty that pulls weights toward zero), label smoothing, gradient clipping at 1.0, early stopping.

**L1 vs L2** (IDfy asked a senior): L1 (sum of |w|) pushes weights exactly to zero, giving sparse models and feature selection; L2 (sum of w²) shrinks all weights smoothly. Weight decay in AdamW is the decoupled form of L2.

#### "What would you choose for a different problem?"

- Balanced classes, clean labels: plain cross-entropy.
- Many noisy labels: label smoothing or noise-robust losses (symmetric cross-entropy); avoid high-γ focal loss.
- Extreme imbalance (fraud, 0.1%): focal loss or weighted loss plus threshold tuning, measured with precision-recall AUC.
- Ordinal labels (non < partial < evasive is an order!): ordinal regression losses (predict "at least partial", "at least evasive"), which penalise confusing the two ends more than neighbours. A strong idea for this very task.
- Ranking or retrieval: contrastive or triplet losses.

### Concept 4: Multi-task learning and the training recipe

#### Multi-task learning (MTL)

One model learns several tasks at once. **Hard parameter sharing** (yours): one shared encoder, separate task-specific layers on top. **Soft sharing:** each task has its own model, with a penalty keeping their weights similar.

Why it can help:

- **Data efficiency:** the large stance set (17k) gives the shared encoder more training signal than evasion alone (2.8k).
- **Regularisation:** the encoder must work for both tasks, so it is less likely to overfit the small one.
- **Related skills:** both tasks judge how one text relates to another (question ↔ answer, person ↔ tweet).

Why it can hurt: **negative transfer**. If tasks pull the shared weights in conflicting directions, both get worse. Evidence to watch: stance stayed flat across all your versions (0.75 to 0.77), so evasion changes did not hurt it; but you never trained an evasion-only model with the same setup, so you cannot prove stance *helped* evasion. That single-task baseline is the first thing an interviewer will ask for (Weak spot 5). Remedies when tasks conflict: per-task loss weighting (for example by uncertainty), gradient surgery (PCGrad projects away conflicting gradient components), or separate task-specific layers higher up.

#### Task sampling: 3 evasion batches per stance batch

The stance set is about 6 times larger. Sampling in proportion to size would let stance dominate; strict alternation would over-train evasion's small set. You chose a fixed 3:1 favouring the main task, cycling through the evasion loader. Alternatives: **proportional**, **temperature sampling** (probability ∝ size^{1/T}, used in multilingual models to balance large and small languages), or round-robin.

#### Gradient management

- Each batch is one task; `freeze_inactive_head` turns off gradients for the other task's head, so a stance batch cannot change the evasion classifier.
- **Different learning rates per parameter group:** evasion parts and the encoder 5e-6, stance parts 1e-5. Small rates because the encoder is pretrained: large steps destroy pretrained knowledge (catastrophic forgetting). A common refinement is **layer-wise learning-rate decay** (lower layers, which hold general language knowledge, get smaller rates).
- **Gradient accumulation** (2 batches): add up gradients over two forward-backward passes before one optimiser step, giving an effective batch of 32 without the memory of 32 at once. Note the loss is divided by 2 so the sum is an average.
- **Gradient clipping** (max norm 1.0) prevents one bad batch from wrecking the weights.
- **Warmup + cosine:** learning rate rises linearly over the first 10% of steps (Adam's statistics are unreliable at first and random head weights send large gradients into the pretrained encoder), then decays along a cosine curve.
- **Freezing the encoder for the first 3 epochs** was intended to let the new layers settle before the encoder changes. Check Weak spot 1: in the current code it does not actually happen.

#### Model selection and early stopping

After each epoch: macro-F1 on evasion validation and stance validation, averaged. The best average is saved; training stops after 3 epochs without improvement; the saved model is evaluated once on test. Key points:

- Selecting on **validation, then testing once** is the correct protocol; testing many times and keeping the best is leakage.
- **Validation loss went up while F1 went up** in your logs (evasion validation loss rose from about 1.0 to 2-3 across epochs in the ablation runs). The model becomes overconfident on its mistakes, which raises cross-entropy, while the argmax predictions still improve. That is why selecting on F1, not loss, was right, and it is a sign of overfitting in confidence: calibration (temperature scaling) would fix the probabilities.
- With only 345 validation examples (17 Partially Evasive), validation F1 is noisy, so "best epoch" partly reflects luck.

#### Reproducibility

Seeds for Python, NumPy and PyTorch; `cudnn.deterministic = True` and `benchmark = False` (deterministic GPU algorithms, slower). Even so, one run per variant: differences of 1 to 2 F1 points between variants are within run-to-run noise.

### Concept 5: Evaluation, the ablation and the results

#### The development story

notebooks/final.ipynb and ablation.ipynb outputs · 345 evasion test examples, one run per version

Read it as: adding graph reasoning and a clause hierarchy (V3) made things worse than simple gating (V2); the ablation removed components one at a time and found that the simplest variant, gating only, was best. V3-C also had the best validation score (0.604 average macro-F1), so choosing it did not depend on looking at the test set. That is a good "we simplified" story: **more architecture is not better on 2,758 training examples.**

#### Final test results

| Task | Accuracy | Macro-F1 | Notes |
|---|---|---|---|
| Evasion (345) | 60.3% | 0.557 | Non-Evasive F1 0.62, Partially 0.45 (7 of 17 found), Evasive 0.60 |
| Stance (2,157) | 77.0% | 0.769 | FAVOR F1 0.75, AGAINST 0.79 |

Evasion confusion matrix (rows = true):

|  | Pred Non-Evasive | Pred Partially | Pred Evasive |
|---|---|---|---|
| Non-Evasive (154) | 103 | 3 | 48 |
| Partially Evasive (17) | 5 | 7 | 5 |
| Evasive (174) | 72 | 4 | 98 |

The main error is not the rare class: it is **72 evasive answers called non-evasive and 48 the other way**. Dodging and deflection often sound like answers: fluent, on topic, confident. Even human annotators disagree here, which caps achievable accuracy.

#### Metrics, defined (asked constantly)

- **Precision** of a class: of the examples predicted as that class, the share that truly are. **Recall:** of the examples truly in that class, the share predicted. **F1** = 2PR / (P + R), the harmonic mean, low if either is low.
- **Macro-F1:** average F1 over classes, each class counted equally. **Weighted-F1:** weighted by class size (dominated by big classes). **Micro-F1:** pooled over all decisions; equals accuracy for single-label classification.
- **Confusion matrix:** counts of true class × predicted class; everything above comes from it.
- **ROC-AUC:** for a binary task, the probability that a random positive scores higher than a random negative, over all thresholds. **PR-AUC** (area under precision-recall) is more informative when positives are rare, because ROC can look good while precision is poor. For 3 classes, use one-vs-rest per class.
- **Why macro-F1 here:** your model gets only 7 test examples right in that class, so ignoring it entirely would cost about 2 points of accuracy but drop macro-F1 by about 0.15.

#### How uncertain are these numbers?

Partially Evasive F1 rests on 17 test examples: one more correct prediction moves its F1 by about 0.03 and macro-F1 by about 0.01. A bootstrap confidence interval on evasion macro-F1 with 345 examples would likely span several points. Differences of 0.01 to 0.02 between variants are noise; the gap between V3-C (0.506) and the other ablation variants (0.44 to 0.45) is more convincing but still one run each.

#### The explanation feature ("task 3")

For each clause of the answer: cosine similarity between the mean DistilBERT embedding of the question and of the clause. Evasive → show the least similar clause; non-evasive → the most similar. Useful for a demo, but be clear what it is: a **post-hoc similarity heuristic**, not an explanation of the classifier's decision (it does not use the gate or the classifier at all). Mean-pooled BERT vectors are also known to have high cosine similarity to each other in general (**anisotropy**), so differences between clauses can be small. More faithful alternatives: the gate values per token, attention weights from your cross-attention (computed but unused in the current inference), **integrated gradients**, **LIME** or **SHAP**, or training a model to predict the evasive span directly with labelled spans.

### Design decisions: why A and not B

The last column is the answer to "what would you choose for a different problem?".

| Decision | Why here | Alternative | Choose the alternative when |
|---|---|---|---|
| Fine-tune a pretrained encoder | 2,758 examples is far too few to learn language from scratch | TF-IDF + logistic regression; train from scratch | A quick baseline (always build one); huge labelled data |
| DistilBERT | Fits Kaggle GPUs with two encodings per example; fast | RoBERTa, DeBERTa-v3; BERTweet for tweets | Accuracy matters more than speed; social-media text |
| Encoder fine-tuning, not a generative LLM | Cheap, fast, strong for classification | Prompting or fine-tuning an LLM (zero/few-shot) | Very little labelled data; need for explanations in text |
| Pair input [CLS] Q [SEP] A | Lets every answer token attend to the question | Encode Q and A separately (bi-encoder) | Retrieval at scale, where you precompute embeddings |
| Extra cross-attention + gating | Explicit question-answer alignment; gating won the ablation | Plain [CLS] or mean pool + head | Strong baseline already good enough; small data |
| Mean pooling | Robust; uses all tokens | [CLS] token; attention pooling | Long inputs where a learned pooling helps |
| Multi-task with stance | More data for the shared encoder; regularisation | Train evasion alone | Tasks conflict (negative transfer) |
| 3:1 task sampling | Main task gets most updates | Proportional; temperature sampling | More balanced task importance |
| 3 coarse classes | Enough data per class | Keep 9 fine labels; hierarchical classification | More data, or users need the fine type |
| Focal loss γ = 3 | Focus on hard, rare examples | Weighted cross-entropy; γ = 2 | Noisy labels (focal amplifies them) |
| Supervised contrastive loss | Clusters the rare class in embedding space | None; triplet loss | Larger batches available; or no benefit shown |
| Label smoothing for stance only | Calibration on noisy tweets; conflicts with focal | Plain cross-entropy | Clean labels |
| EDA-style augmentation, train only | Cheap, no extra models | Back-translation; LLM paraphrases | Quality of synthetic text matters |
| Stratified random split | Keeps the 5% class in every split | Group split by interview | Rows share source answers (likely here) |
| Select on average validation macro-F1 | Balances both tasks; fair to rare class | Validation loss; evasion F1 only | Only one task matters |
| Cosine-similarity clause explanation | Simple, model-agnostic demo | Gate values, integrated gradients, SHAP | You need explanations faithful to the model |

epochs, but `freeze_inactive_head()` runs on every batch and sets `requires_grad = True` on the encoder (it is in the list of modules to switch on). So from the very first step the encoder is trained, and the "BERT UNFROZEN" message at epoch 4 changes nothing. The ablation code has the same pattern. *Fix:* only toggle the heads in `freeze_inactive_head`, or check the epoch there. *How to talk about it:* "I later found the freeze schedule had no effect; results reflect full fine-tuning from step 1."

2. **The learning-rate schedule is sized for twice as many steps as happen.** It is built for `len(stance_train) × 4 × EPOCHS` steps, but `scheduler.step()` only runs every 2 batches (gradient accumulation). So warmup covers about 20% of real training instead of 10%, and at the end of 7 epochs the cosine has only reached about 0.44 of its course: the learning rate is still roughly 60% of its peak instead of decayed. *Fix:* divide the step count by `GRAD_ACCUM`.

#### Problems in how results are compared

3. **The final score was measured on a different label scheme from the variants it is compared with.** The ablation runs' test set has 8 Partially Evasive examples; the final run has 17, because Clarification moved from Evasive to Partially Evasive. Different test labels, different task: 0.557 vs 0.506 does not show that the new losses added 5 points. *Present it as:* "final model 0.557 macro-F1 on my final 3-class scheme". To claim the improvement, re-run V3-C on the new mapping (or the final model on the old one).
4. **Possible duplicate inputs across splits.** In this dataset, one interview answer can produce several rows (one per sub-question of a multi-part question). The code uses the full `interview_question` and `interview_answer`, not the sub-question, so identical inputs may appear more than once, sometimes with different labels, and the random split can put them in both train and test. *Check:* count duplicate (question, answer) pairs and how many cross splits. *Fix:* use the sub-question column as the question, and split by interview (group split).

#### Missing baselines and evidence

5. **No single-task baseline and no simple baseline.** Without an evasion-only model with the same architecture, you cannot claim multi-task learning helped. Without TF-IDF + logistic regression and plain DistilBERT fine-tuning, an interviewer cannot tell how much the extra modules add. These are the first two experiments to run.
6. **The "answer length" feature counts question tokens too,** and is capped at log(256) by truncation. Long political answers are truncated at 256 tokens, which can cut off exactly the part that dodges. Options: head + tail truncation, a sliding window, or a long-input model (Longformer).
7. **One run per variant.** Differences of 1 to 2 points are within noise; Partially Evasive F1 rests on 17 examples. Report means over 3 or more seeds and bootstrap confidence intervals.
8. **The final token-level cross-attention and the two new losses were added together** and never ablated individually, so their separate contributions are unknown.

#### Inference and explanation

9. **Stance at inference is applied to interview question-answer pairs,** with the question in the "target" slot. The stance head was trained on (person name, tweet). Its output on interview pairs is out of distribution and its meaning is unclear. Either drop it from the interview demo or pass the politician's name as the target.
10. **The clause explanation is not an explanation of the model.** It is cosine similarity between mean-pooled embeddings of the question and each clause; the classifier's gate and attention are not used (the cross-attention weights are retrieved and then ignored). Say "a heuristic for highlighting", not "the model's reason".

#### Smaller points

11. **Augmentation can change meaning:** random word swaps produce ungrammatical text; deleting a word can change how evasive an answer is. 8 copies of 137 answers risks memorisation.
12. **Three imbalance corrections stacked** (augmentation, class weights on augmented counts, focal loss). Fine in the final confusion matrix, but explain that you checked for over-prediction of the rare class.
13. **Efficiency:** the question is encoded twice per example, and every training example also builds 4 clause encodings that the final model never uses: slower data loading and training.
14. **Uncased model** loses capitalisation, which carries information in political text (names, emphasis).

#### What you would do next (have three ready)

1. Fix the freeze and scheduler bugs, re-run with 3 seeds, and report mean ± standard deviation against single-task and TF-IDF baselines.
2. Group split by interview, using the sub-question column; treat the labels as ordinal (non < partial < evasive).
3. Swap DistilBERT for DeBERTa-v3 (evasion) and BERTweet (stance), and replace the cosine explanation with gate values or integrated gradients.

### Question bank

First sentence first; go deeper only when pulled. Many of these are from your seniors' ML rounds.

#### The project

1. **Explain the project.** The 2-minute pitch, then draw the architecture.
2. **What is evasion, and why is it hard?** An answer that sounds responsive but does not address the question; fluent, on-topic text fools surface features, and even annotators disagree.
3. **Hardest problem?** The 5% Partially Evasive class: F1 0.1 in early versions, 0.45 at the end.
4. **What did the ablation show?** Graph reasoning and clause hierarchy overfitted; gating alone scored best on both validation and test.
5. **Biggest lesson?** More architecture is not better on a small dataset; check the simple version first.

#### Data and imbalance

6. **How did you handle class imbalance?** Class weights, focal loss, 8× augmentation of the minority class (training only), contrastive loss, macro-F1 for evaluation.
7. **Why not just accuracy?** Ignoring the rare class costs about 2 points of accuracy but about 0.15 of macro-F1.
8. **Why augment after the split?** Augmenting before would leak near-copies into validation and test.
9. **What is stratified splitting?** Each split keeps the overall class proportions.
10. **Other ways to handle imbalance?** Undersampling, SMOTE-style synthesis (for embeddings, not raw text), threshold tuning, cost-sensitive learning.

#### Model

11. **What is BERT, and how is it pretrained?** A bidirectional transformer encoder pretrained with masked language modelling.
12. **What is DistilBERT?** A 6-layer student trained by knowledge distillation from BERT-base: about 40% smaller, 60% faster, about 97% of the performance.
13. **What is knowledge distillation?** Training a small model to match a large model's soft output probabilities.
14. **What does [CLS] / [SEP] do?** Summary token / separator between the two texts.
15. **Self-attention vs cross-attention?** Queries, keys and values from one sequence vs queries from one and keys and values from another.
16. **What does your gate do?** sigmoid((W_a h + W_q q) / 0.7) decides, per answer token and feature, how much passes, based on the question.
17. **Mean pooling vs [CLS]?** Mean pooling averages all real tokens; usually as good or better for classification.
18. **What is dropout?** Randomly zeroing activations during training to prevent co-adaptation; off at inference.
19. **What if a layer has no non-linearity?** Stacked linear layers collapse to one linear map.
20. **Sigmoid vs softmax?** Sigmoid: independent 0-to-1 values (gates, multi-label); softmax: a distribution over mutually exclusive classes.

#### Losses

21. **Explain cross-entropy.** −log of the probability assigned to the true class.
22. **Explain focal loss.** Cross-entropy multiplied by (1 − p_t)^γ, which shrinks the loss of easy examples.
23. **Why not label smoothing with focal loss?** Smoothing changes the target probability that the focal factor depends on.
24. **What is supervised contrastive loss?** Pull same-label embeddings together, push different labels apart, using temperature-scaled cosine similarities.
25. **What does the temperature τ do?** Lower τ sharpens the distribution, emphasising the hardest negatives.
26. **L1 vs L2 regularisation?** L1 gives sparse weights (feature selection); L2 shrinks all weights; weight decay is decoupled L2.

#### Training

27. **What is multi-task learning, and when does it hurt?** Shared encoder, task heads; hurts under negative transfer when tasks conflict.
28. **How did you schedule the two tasks?** 3 evasion batches per stance batch.
29. **Why different learning rates?** The small main task and the pretrained encoder need gentle updates.
30. **Why warmup?** Early random-head gradients and unreliable Adam statistics can damage pretrained weights.
31. **What is gradient accumulation?** Summing gradients over several batches before one update to simulate a bigger batch.
32. **Why did validation loss rise while F1 improved?** Overconfidence on wrong predictions raises cross-entropy while argmax predictions get better; select on F1, calibrate with temperature scaling.
33. **Did freezing the encoder help?** Honest answer: the code never actually froze it (Weak spot 1).

#### Evaluation

34. **Precision, recall, F1?** Correct among predicted; found among actual; harmonic mean.
35. **Macro vs micro vs weighted F1?** Equal per class; pooled (= accuracy); size-weighted.
36. **Read me your confusion matrix.** Most errors are evasive ↔ non-evasive (72 and 48), not the rare class.
37. **ROC-AUC vs PR-AUC?** PR-AUC is more informative for rare positives.
38. **How confident are you in 0.557?** One run, 345 test examples, 17 in the rare class: a few points of uncertainty; and it uses a different label scheme from the ablation runs.
39. **How would you explain a prediction faithfully?** Integrated gradients, SHAP, attention or gate values, or a model trained to output the evasive span.

#### Broader

40. **Would an LLM do better?** Possibly zero-shot on clear cases, and it can explain itself; but it costs more per prediction, and a fine-tuned encoder is usually stronger with a few thousand labels. Worth testing as a baseline.
41. **How would you deploy it?** Export the model (TorchScript or ONNX), serve behind an API with batching, monitor the predicted-class distribution and confidence for drift, and label a sample of production data regularly.
42. **Ethics?** Labelling a politician "evasive" is consequential: disagreement between annotators, possible bias by party or topic, and the need for a human in the loop before publishing any claim.

### HR angle and words to avoid

#### HR and managerial questions about this project

- **A time you simplified something:** the ablation. You had built an elaborate V3 (graph reasoning, clause hierarchy); removing parts one at a time showed the simplest variant was best, and you went with it. Shows judgement over attachment to your own work.
- **Handling failure:** Partially Evasive F1 stuck around 0.1 across early versions; you went through several remedies (augmentation, focal loss, contrastive loss, remapping Clarification) until it reached 0.45.
- **Learning from a mistake** (if you fix the bugs): "While preparing for interviews I re-read my training code and found the encoder freeze never took effect. I fixed it and re-ran." Interviewers value this a lot.
- **Explain it simply:** "When a politician is asked a question, did they actually answer it, half answer it, or dodge? I trained a model to read the question and the answer together and decide. The tricky part is that dodges sound like answers."
- **Ethics and responsibility:** a tool that labels public figures as evasive needs care: annotator disagreement, possible bias toward particular parties or topics, and a human check before any public use.

#### Words to use only if you can defend them

| If you say | Expect | Safer wording |
|---|---|---|
| "New losses improved F1 from 0.506 to 0.557" | Different test labels (Weak spot 3) | "0.557 macro-F1 on my final label scheme" |
| "Multi-task learning helped evasion" | "Show the single-task baseline" | "Stance stayed stable while I shared the encoder" |
| "State of the art" | Your label scheme differs from published work | "Not directly comparable to published results" |
| "Explains its predictions" | The explanation ignores the classifier | "Highlights the clause least related to the question" |
| "Freezing then unfreezing BERT" | The code never froze it | "Full fine-tuning with a warmup schedule" |
| "Cross-attention improved results" | Never ablated on its own | "Gating was the component the ablation supported" |

#### Final checklist

Pitch in 30 seconds and 2 minutes

Draw the architecture with shapes

Explain cross-attention vs self-attention, and the gate formula

Explain focal loss with the (1 − p_t)³ table, and why no label smoothing with it

Explain supervised contrastive loss and the temperature

Explain macro-F1 and read the confusion matrix aloud

Tell the ablation story (simpler won)

Know Weak spots 1 to 4 and how you would fix each

Name three next experiments: baselines + seeds, group split + ordinal labels, stronger encoders
