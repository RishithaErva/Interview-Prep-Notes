[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Language Model – Interview Prep.pdf](<Language Model – Interview Prep.pdf>)

# Language Model – Interview Prep

### How to use this doc

This is your individual project: two GPT-style language models built from scratch in PyTorch, Telugu (Model H, higher-resource) and Nepali (Model L, lower-resource), each with its own 500M-token corpus, its own tokenizer and its own weights, then finetuned on synthetic reasoning tasks. It is written from your code, the three phase reports and the final report.

This is the project to lead with in ML, NLP and GenAI interviews. Your seniors' sheet shows interviewers asking exactly what you built here: attention and its complexity, "what if a linear layer has no non-linearity", loss functions and cross-entropy, activation functions, regularisation, vanishing gradients, temperature sampling, "explain transformers", "explain LLMs in simple terms", plus Microsoft's "N-gram probability" and Flipkart's "language models and their probability formulations". Every one of those is answered in this doc from *your* implementation.

You have a rare advantage: you wrote attention, masking and the training loop yourself, so you can answer "how does it work" with "here is what my code does". Use it.

#### Suggested resume bullets

- Built two monolingual GPT-style language models (25.3M parameters, 6 layers, 8 heads) from primitive PyTorch layers for Telugu and Nepali, including causal multi-head attention, Pre-LN blocks and weight tying; pretrained each on about 500M tokens to test perplexity 38.7 / 33.1.
- Built the data engine: about 1.1 billion tokens across two languages from AI4Bharat Sangraha plus web crawls and GPU OCR (20 to 28% manually collected), with SHA-256 and MinHash-LSH deduplication and SentencePiece BPE tokenizers chosen by vocabulary ablation.
- Finetuned both models on synthetic comparative-reasoning data with answer-only loss masking and curriculum rebalancing (0% → 64.7% / 52.7% exact match) while limiting general-language degradation to +6% perplexity, down from +264% in the first attempt; traced numeric-comparison failures to BPE digit splitting.

### The pitch

#### 30 seconds

"I built two small GPT-style language models completely from scratch, one for Telugu and one for Nepali. I collected and cleaned about 500 million tokens per language, a fifth or more of it crawled and OCR'd myself, trained a tokenizer for each, wrote the transformer from basic PyTorch layers, and pretrained each model. Then I finetuned both to answer comparison questions. The interesting finding: the model with better perplexity was worse at reasoning, and most reasoning errors came from the tokenizer splitting numbers inconsistently, not from the model failing to reason."

#### 2 minutes (add in order, stop when interrupted)

1. **Setup.** Telugu as the higher-resource language, Nepali as the lower-resource one. Nothing shared between them: data, tokenizer, weights.
2. **Data.** About 80% from AI4Bharat's Sangraha corpus; the rest crawled myself from news and government sites, Wikimedia, literature sites, and OCR of scanned textbooks. Cleaned, normalised, then deduplicated exactly (SHA-256) and approximately (MinHash with LSH).
3. **Tokenizer.** SentencePiece BPE, 12,000 tokens, byte fallback so nothing is ever unknown. Vocabulary size picked by a compression-vs-parameters ablation.
4. **Model.** 25.3M parameters: 6 Pre-LN blocks, 8 heads, d_model 512, learned positions, tied input and output embeddings. No `nn.Transformer`, no Hugging Face. Pretrained 30,500 steps (about 500M tokens) with AdamW, warmup and cosine decay, mixed precision. Test perplexity 38.7 (Telugu) and 33.1 (Nepali).
5. **Reasoning finetune.** Synthetic comparison questions with loss only on the answer. First attempt destroyed general language ability (perplexity +264%); fixed with a lower learning rate and early stopping on accuracy, ending at +5 to 6%. Curriculum rebalancing lifted a stuck template from 4 to 12% up to 46%. Final exact match 64.7% and 52.7%, from 0%.
6. **Analysis.** Number comparisons fail because BPE splits numbers by frequency, not digit position. Attention entropy and distance per head; an ablation without positional embeddings made early attention much more local.

#### Why these languages, if asked

Telugu is your mother tongue, so you could judge whether generated text was actually good or just plausible-looking. Nepali is on the assignment's low-resource list, and its Devanagari script gave a useful contrast with Telugu's script for the tokenizer analysis.

### Architecture and flow

Three phases, run separately for each language. Be able to draw this, then zoom into any box.

project pipeline · 3 phases, run once per language

The model box is the one interviewers zoom into most; Concept 3 covers it line by line.

#### The model in one table

| Setting | Value | One-line reason |
|---|---|---|
| Type | Decoder-only (GPT-style), causal | Next-token prediction; generation |
| Layers / heads / d_model | 6 / 8 / 512 | Middle ground for 25M params; d_k = 64 per head |
| Feed-forward | 2048 (4 × d_model), GELU | Standard expansion ratio |
| Context length | 512 tokens | Fits memory at batch 32 on one GPU |
| Positions | Learned absolute (512 × 512 table) | Simple; tested by the no-position ablation |
| Normalisation | Pre-LN (LayerNorm before attention and MLP) | Stable training at depth without a fragile warmup |
| Embeddings | Tied input and output (saves 12,000 × 512 = 6.14M params) | A quarter of the model otherwise |
| Dropout | 0.1 | Mild regularisation |
| Init | Normal(0, 0.02); biases 0; LayerNorm weight 1 | GPT-2 convention |
| Parameters | 25,321,472 |  |

#### Where the 25.3M parameters go (do this sum in an interview)

- Token embeddings: 12,000 × 512 = 6.14M (shared with the output layer).
- Position embeddings: 512 × 512 = 0.26M.
- Per block: attention 4 × 512 × 512 ≈ 1.05M (Q, K, V and output projections) + feed-forward 2 × 512 × 2048 ≈ 2.10M, plus small biases and LayerNorms ≈ 3.15M. Six blocks ≈ 18.9M.
- Total ≈ 6.14 + 0.26 + 18.9 ≈ 25.3M.

Rule of thumb to quote: a transformer block has about **12 × d_model²** parameters (4d² attention + 8d² feed-forward).

#### The training run in numbers

- Batch 32 × context 512 = 16,384 tokens per step; 30,500 steps ≈ **499.7M tokens**, less than one epoch of the ~521 to 542M training tokens. Training stopped on the token budget, not on convergence: the loss curve was still going down.
- **Chinchilla check:** the compute-optimal rule of thumb is about 20 training tokens per parameter. 25.3M × 20 ≈ 506M tokens, almost exactly your budget. Say this: "the data budget was right for the model size".

### Concept 1: The data engine – collection, cleaning, deduplication

"Data quality matters more than model size" is the line interviewers want to hear backed by specifics. You have them.

#### Collection

| Source | Telugu share | Nepali share |
|---|---|---|
| Sangraha (AI4Bharat, downloaded) | 70.95% | 79.78% |
| News websites (crawled) | 26.29% | 15.44% |
| Government portals (crawled) | – | 3.25% |
| OCR of textbooks and archive PDFs | 1.97% | 1.03% |
| Literature websites, Wikimedia APIs | 0.79% | 0.50% |
| Total tokens | 547.5M | 526.6M |

- **Crawling:** sitemaps and RSS feeds of news and government sites, breadth-first crawls of literature sites, Wikimedia API and dump passes, Internet Archive sweeps. **Per-domain rate limiting** so you do not overload a site (be ready to mention respecting robots.txt and terms of use).
- **Resumable by design:** crawls record `crawled_urls.json` and `failed_urls.json`, so a Colab or Kaggle session that dies can continue where it stopped. This is checkpointing applied to data collection.
- **OCR pipeline:** PyMuPDF renders each PDF page to an image; EasyOCR (on GPU) reads the text. A book is only committed once every page succeeds, so a crash never leaves a half book in the corpus (an atomic, all-or-nothing write).

#### Cleaning

- HTML unescaping (`&amp;` → `&`), URL and wiki-markup removal, stripping log and progress-bar text that leaked from early crawler versions.
- **Unicode NFC normalisation.** Indic scripts can encode the same visible character in more than one way: a precomposed code point, or a base letter plus combining marks. Without normalisation, two identical-looking words are different byte strings, so they become different tokens and escape deduplication. NFC converts every string to one canonical composed form.
- **Script-ratio filter:** keep a document only if enough of its characters are in the target script: 0.45 for web text, stricter 0.60 to 0.75 for OCR, because OCR misreads produce stray Latin characters. Plus a minimum of 30 words.

#### Deduplication: why

Duplicated text makes a model **memorise** instead of generalise, wastes compute on repeats, and, worst, if a document appears in both training and test data, test perplexity looks better than it really is (**leakage**). Web corpora are full of duplicates: syndicated news, boilerplate pages, mirrors.

#### Exact deduplication: SHA-256

Hash each normalised document with SHA-256 and keep the first of each hash. Catches identical copies in O(n) time with a hash set. Misses near copies (one changed date, a different footer).

#### Near-duplicate removal: MinHash + LSH

Comparing every pair of a million documents is about 5 × 10¹¹ comparisons: impossible. MinHash and LSH make it near-linear.

1. **Shingles:** represent each document as the set of its 5-word sequences.
2. **Jaccard similarity** of two documents = |A ∩ B| / |A ∪ B| of their shingle sets. Your threshold: 0.85.
3. **MinHash:** apply a random hash function to every shingle and keep the minimum. The key fact: **the probability that two documents have the same minimum equals their Jaccard similarity.** With 128 different hash functions ("permutations"), each document gets a 128-number signature, and the fraction of matching positions estimates Jaccard.
4. **LSH (locality-sensitive hashing) banding:** cut the signature into b bands of r rows (b × r = 128). Hash each band into a bucket. Two documents become **candidates** if they share a bucket in at least one band. Similar documents almost surely collide in some band; dissimilar ones almost never. The probability of becoming candidates rises in an S-curve around similarity ≈ (1/b)^(1/r), which is tuned to sit near the threshold.
5. Only candidates are compared, so cost is roughly linear in the number of documents.

**Your priority rule:** the manually collected tier is streamed through the shared index first, so when a downloaded document duplicates a manual one, the downloaded copy is dropped. That protects the hard-won manual data and the 20% manual-share requirement.

#### Splitting without skew

Each tier (manual, downloaded) is shuffled and split 99 / 0.5 / 0.5 with seed 42 separately, then the parts are concatenated. That keeps the manual share almost the same in train, validation and test (20.23%, 19.90%, 18.90% for Nepali), so validation measures the same distribution the model trains on. Deduplicating **before** splitting is what prevents near-copies landing on both sides.

#### The low-resource finding

Both corpora reached the token target, so "lower-resource" did not mean too few tokens. It meant **fewer independent, varied sources**: Nepali relied more on Sangraha (79.78%) and its manual data concentrated on news and government text. This links to a later result: a more homogeneous corpus is easier to predict, which may partly explain Nepali's lower perplexity.

### Concept 2: Tokenization – BPE, vocabulary size and numbers

#### Why subword tokens

- **Word-level:** a word not seen in training becomes unknown (`<unk>`). Telugu and Nepali attach suffixes and postpositions to words, so the number of distinct word forms explodes. Hopeless.
- **Character-level:** no unknowns, but sequences become very long (attention cost grows with the square of length) and each step carries little meaning.
- **Subword (BPE, Unigram, WordPiece):** frequent words become one token, rare words split into known pieces. The middle ground every modern model uses.

#### How BPE (byte-pair encoding) is trained

1. Start with every character (or byte) as its own symbol.
2. Count every adjacent pair of symbols in the corpus.
3. Merge the most frequent pair into a new symbol, and add it to the vocabulary.
4. Repeat until the vocabulary reaches the target size (12,000 for you).

To tokenise new text, apply the learned merges in the order they were learned. **Frequency decides everything**, which is exactly why numbers come out inconsistent (below).

**SentencePiece** treats the input as a raw stream including spaces (written as ▁), so it needs no language-specific pre-tokeniser: important for scripts where whitespace rules differ, and why it is standard for Indic languages. You used its BPE mode. Its alternative, the **Unigram** model, starts with a large vocabulary and prunes the pieces that least reduce corpus likelihood.

#### Byte fallback and the 0% UNK rate

With **byte fallback**, any character not in the vocabulary is written as its UTF-8 bytes (each a token), so the unknown rate is always exactly 0%. Consequence you noticed: the usual way to choose vocabulary size ("pick the size with acceptable UNK rate") cannot distinguish candidates at all, so you chose by a different criterion.

You also used SentencePiece's `nmt_nfkc` normalisation rule: NFKC (compatibility normalisation, which folds variant forms such as full-width characters into standard ones) plus some cleanup used for translation corpora.

#### Choosing the vocabulary size (your ablation)

| Vocab | Telugu bytes/token | Nepali bytes/token |
|---|---|---|
| 8,000 | 10.15 | 11.05 |
| 12,000 | 10.99 | 11.90 |
| 32,000 | 12.87 | 13.55 |

(Trained on a ~10M-word subset, measured on test.) Bigger vocabulary = more bytes per token = shorter sequences, but with diminishing returns, while the embedding table costs vocab × 512 parameters. At 32,000 the embeddings alone would be 16.4M of a ~25M budget, leaving little for the layers that actually learn. At 12,000 they cost 6.1M (and are shared with the output layer). Both tokenizers use 98.7 to 98.8% of their vocabulary entries.

Another cost of large vocabularies to mention: the output softmax is over every token, and rare tokens get few training updates, so their embeddings stay poor.

#### Telugu vs Nepali tokenisation

Telugu gets fewer bytes per token at every size, so the same text needs more tokens. Telugu is more strongly **agglutinative** (suffixes stack onto words), so a fixed-size vocabulary keeps falling back to smaller pieces; its most frequent tokens are case markers and suffixes (లో, ను, లు), while Nepali's include standalone postpositions (को, मा).

Terminology check: your README calls characters-per-token "fertility". In the literature, **fertility usually means tokens per word** (lower is better). Say "compression, in characters per token" to avoid a pedantic follow-up.

#### The number problem (your best finding)

BPE merges by corpus frequency, not by place value. So numbers split inconsistently: Telugu tokenises 146 as [\_14][6], but 198 as one token [\_198], and 49735 as [\_49][7][3][5]. Only 2.2% (Telugu) and 2.4% (Nepali) of three-digit numbers are single tokens. To compare two heights the model must recover magnitude from fragments with no consistent alignment of hundreds, tens and units.

Evidence it is the tokenizer, not reasoning: within the same model, templates with no numbers (transitive chains) reach 99.6%, while numeric comparisons reach 46.0% (pairwise) and 21.2% (three-way), although transitive chaining is arguably the harder inference.

Fixes used in real models: **split every digit into its own token** (LLaMA and others do this), so place value is a consistent position pattern; or right-to-left grouping of digits in threes; or add number-specific training data.

### Concept 3: The transformer you wrote, piece by piece

#### What a language model computes

A language model assigns a probability to text by the chain rule:

```
P(w_1,\dots,w_n)=\prod_{i=1}^{n} P(w_i \mid w_1,\dots,w_{i-1})
```

It is trained to predict each next token from all previous ones. **N-gram models** (Microsoft asked a senior about these) approximate this by looking only at the last n − 1 words (the Markov assumption) and estimating probabilities from counts: P(w | previous two words) = count(trigram) / count(bigram). Unseen n-grams get probability zero, so they need **smoothing** (add-one / Laplace, Kneser-Ney, backoff to shorter n-grams). Neural models replace counts with learned vectors, so similar contexts share statistics, and transformers look at the whole context (512 tokens for you), not just n − 1 words.

#### Step by step, with shapes (B = batch 32, T = 512, d = 512)

1. **Token embedding:** ids (B, T) → vectors (B, T, 512) by table lookup.
2. **Position embedding:** attention itself has no notion of order (it treats input as a set), so add a learned vector for each position 0 to 511. Sum → dropout.
3. **Six blocks**, each Pre-LN: `x = x + Attention(LayerNorm(x))`, then `x = x + MLP(LayerNorm(x))`.
4. **Final LayerNorm**, then the output layer (tied to the token embedding) maps each position to 12,000 logits.
5. **Loss:** cross-entropy between position t's logits and the actual token t + 1, averaged over all positions. One forward pass gives 512 training examples per sequence.

#### Causal self-attention, exactly as you implemented it

1. One fused linear layer computes Q, K and V together (512 → 1,536), then splits and reshapes to 8 heads: (B, 8, T, 64).
2. **Scores** = Q Kᵀ / √64, shape (B, 8, T, T): how much each position wants to attend to each other position.
3. **Why divide by √d_k:** if Q and K entries have variance 1, their dot product over 64 dimensions has variance 64. Large scores push softmax to near one-hot, where its gradients vanish. Dividing by √64 = 8 keeps the variance at 1.
4. **Causal mask:** set every score above the diagonal (future positions) to −∞ before softmax, so their weight becomes exactly 0. Position t can only use positions 0..t. Without it, the model would see the token it must predict, and training loss would collapse while generation fails.
5. **Softmax** over each row → weights that sum to 1; attention dropout.
6. **Weighted sum** of V: (B, 8, T, 64). Concatenate heads → (B, T, 512) → output projection → residual dropout.

```
\text{Attention}(Q,K,V)=\text{softmax}\!\left(\frac{QK^\top}
{\sqrt{d_k}}+M\right)V
```

M is the mask: 0 on and below the diagonal, −∞ above.

**Why multiple heads:** each head works in its own 64-dimensional subspace and can learn a different pattern (previous token, a specific earlier word, broad context). Your attention analysis found exactly this: some heads sharply local, others long-range. The total compute is the same as one 512-wide head.

**Verifying the mask:** your unit test checks causal masking. The standard check: change a token at position k and confirm the outputs at positions before k do not change.

**Cost:** the score matrix is T × T per head, so time and memory grow with the **square** of context length: O(T² · d) per layer. That is why context was 512, and why long-context models use tricks like FlashAttention (computes attention in tiles without storing the full T × T matrix) or sparse and sliding-window attention.

#### The feed-forward network (MLP)

Linear 512 → 2,048, **GELU**, Linear 2,048 → 512, dropout. Applied to each position separately. Attention moves information between positions; the MLP transforms it within each position. About two thirds of each block's parameters are here.

**Why a non-linearity at all** (asked at IDfy): two linear layers in a row equal one linear layer (W₂W₁x is just Wx), so without a non-linearity depth adds nothing. **GELU** = x · Φ(x), a smooth version of ReLU that lets small negative values through slightly; used in GPT-2 and BERT. ReLU's hard zero can leave neurons permanently "dead".

#### Residual connections and LayerNorm

- **Residual (skip) connections** add each sub-layer's output to its input. Gradients flow straight back through the additions, so deep stacks train without vanishing gradients; each layer only learns a correction.
- **LayerNorm** normalises each token's vector to mean 0, variance 1 across its 512 features, then applies a learned scale and shift. **Why not BatchNorm:** BatchNorm averages over the batch, which depends on batch size and on other sequences and padding, and behaves differently at inference. LayerNorm works per token, identically in training and generation.
- **Pre-LN vs Post-LN:** the original transformer (2017) normalised *after* adding the residual (Post-LN). That puts LayerNorm on the main gradient path, and deep Post-LN models need a careful learning-rate warmup or diverge. **Pre-LN** normalises only the input to each sub-layer and leaves the residual path untouched, so gradients pass cleanly; GPT-2 onwards use it. Pre-LN needs a final LayerNorm before the output, which you have. Modern models often use **RMSNorm** (no mean subtraction, cheaper); your ablation code has an unused flag for it.

#### Weight tying

The output layer that turns a 512-vector into 12,000 logits uses the same matrix as the input embedding. It saves 6.14M parameters (about a quarter of the model) and puts input and output token representations in one space; it was shown to improve perplexity in small models (Press & Wolf 2017). Larger modern models often untie them because the saving is relatively small for them.

#### Positional embeddings: the options

| Kind | How | Used in |
|---|---|---|
| Learned absolute (yours) | A trained vector per position | GPT-2, BERT |
| Sinusoidal | Fixed sine and cosine waves of different frequencies | Original transformer |
| RoPE (rotary) | Rotates Q and K by an angle depending on position, so their dot product depends on relative distance | LLaMA, Qwen, Mistral |
| ALiBi | Adds a penalty to attention scores proportional to distance | BLOOM |

Learned absolute positions cannot handle sequences longer than the table (512 for you); RoPE and ALiBi extend better to longer contexts.

#### Initialisation

Weights from a normal distribution with standard deviation 0.02, biases 0, LayerNorm scale 1: the GPT-2 convention. Small random weights keep early activations and gradients in a sensible range; zero weights would make every neuron identical (no symmetry breaking).

#### Generation and decoding

Your generation-quality evaluation used **greedy decoding** (always the top token), which at this size produces visible repetition loops. Alternatives: **temperature** (divide logits by T before softmax; T < 1 sharper, T > 1 more random), **top-k** (sample from the k most likely tokens), **top-p / nucleus** (from the smallest set with cumulative probability p), **repetition penalty**, **beam search** (keep several best partial sequences; good for translation, bland for open-ended text). For fast generation, real implementations use a **KV cache**: keep each layer's keys and values for earlier tokens instead of recomputing them for every new token.

### Concept 4: Pretraining and evaluation

#### The optimiser: AdamW

- **SGD** moves every weight by learning rate × gradient. **Momentum** keeps a running average of gradients, smoothing noise and speeding up consistent directions (IDfy asked a senior what replaces plain gradient descent).
- **Adam** keeps two running averages per weight: the mean of gradients (m, controlled by β₁ = 0.9) and the mean of squared gradients (v, β₂). Each step is m / (√v + ε), so every weight gets its own step size: large where gradients are small and consistent, small where they are noisy. Bias correction fixes the fact that m and v start at zero.
- **β₂ = 0.95** instead of the default 0.999: v adapts faster to sudden gradient changes, which is more stable for language model training (GPT-3 and LLaMA use 0.95).
- **AdamW** applies weight decay directly to the weights, separate from the gradient. In plain Adam, L2 regularisation is added to the gradient and then rescaled by √v, which weakens it for weights with large gradients. AdamW keeps decay uniform.
- **Weight decay 0.1 only on 2-D parameters** (weight matrices and embeddings), not on biases or LayerNorm parameters. Decaying a LayerNorm scale or a bias toward zero just harms the model; they are not where overfitting lives.

#### Learning-rate schedule: warmup then cosine

- **Linear warmup over 1,000 steps** from 0 to 6 × 10⁻⁴. Early on, Adam's variance estimates are based on few steps and the weights are random, so a full-size step can blow the model up.
- **Cosine decay** down to 0.1 × peak at step 30,500. Large steps early to make progress, small steps late to settle into a minimum.

#### Stability and efficiency tricks

- **Gradient clipping at norm 1.0:** if the combined gradient vector is longer than 1, scale it down to length 1. Protects against a rare huge gradient (exploding gradients) wrecking the weights.
- **Mixed precision (AMP):** `autocast` runs most operations in float16, roughly halving memory and speeding up matrix multiplies on GPU tensor cores; sensitive operations (softmax, losses, reductions) stay in float32. **GradScaler** multiplies the loss by a large factor before backward so tiny float16 gradients do not underflow to zero, then divides it back before the optimiser step (and skips steps that overflowed). You unscale before clipping, which is the correct order.
- **memmap dataset:** the token stream (half a billion int32 tokens, about 2 GB) is written to a binary file once and read with `np.memmap`, so the OS loads only the pages needed. Keeping it as Python lists would need about 20 GB of RAM and crash a Kaggle session.
- **Checkpoint and resume:** model, optimiser and scheduler state are saved regularly (the GradScaler's state is not, a small gap: it simply re-calibrates its scale after a resume), with milestone snapshots and only the last few kept, so a session timeout costs minutes, not the run. Resuming without the optimiser state would reset Adam's averages and cause a loss spike.
- **Sequence packing:** every document is tokenised with BOS and EOS markers and appended to one long stream; training examples are consecutive fixed-length windows of that stream (input = tokens 0 to 511, target = the same shifted by one). No padding is wasted, but a window can span two documents and attention can cross the boundary; the EOS token tells the model a new document started. Standard practice in GPT-style pretraining.

#### Loss, perplexity and bits per byte

- **Loss:** average cross-entropy in nats (natural log) per token. Telugu test 3.656, Nepali 3.499.
- **Perplexity = e^loss:** 38.7 and 33.1. Intuition: the model is as uncertain as if it chose uniformly among about 33 to 39 tokens at each step. Lower is better.
- **Perplexity cannot be compared across different tokenizers.** It is per token, and a tokenizer with longer tokens has fewer, harder predictions. Telugu and Nepali use different tokenizers, so 38.7 vs 33.1 is not a fair comparison by itself.
- **Bits per byte (BPB)** fixes this: total loss in nats, converted to bits (divide by ln 2), divided by the number of UTF-8 bytes of the text. It measures compression of the raw text, independent of tokenizer. 0.483 vs 0.426: Nepali still better. Say: "I used BPB precisely because perplexity is not comparable across tokenizers."
- **Validation and test almost equal** (Nepali 33.58 vs 33.09): no overfitting to the validation split you watched. Training ended while the loss was still falling, so both models were **under-trained**, not over-fitted: more tokens would have helped.

#### Generation metrics (and their limits)

Each test document's first part is a prompt; the model continues it greedily; the continuation is compared with the real text.

- **BLEU-4:** precision of matching 1- to 4-word sequences, with a penalty for short output. Built for translation, where wording should match.
- **chrF++:** F-score on character n-grams plus word unigrams and bigrams. More forgiving of different word endings, so better suited to morphologically rich languages. You weighted it above BLEU for that reason.
- **ROUGE-L:** based on the longest common subsequence; built for summarisation.
- **Distinct-1 / Distinct-2:** unique words (or word pairs) divided by total; higher = more diverse. **4-gram repetition:** share of repeated 4-grams; high values reveal loops.
- **The honest caveat:** for open-ended generation, a fluent, sensible continuation can share almost no words with the reference and score near zero. Your BLEU of 3 to 4 says little about quality. Better options: human judgement on a sample, or perplexity on held-out text. This is why you also read outputs yourself (Telugu being your mother tongue).

#### Why Nepali had lower perplexity but worse reasoning

Perplexity depends on how predictable the evaluation text is. Nepali's corpus was more homogeneous (more Sangraha, manual data concentrated in news and government), so it may simply be easier to predict. Telugu's more varied sources made it harder to predict but possibly a better foundation for tracking entities, which reasoning needs. Your report is careful to call this a possible explanation needing more runs: keep that caution in the interview.

### Concept 5: Attention analysis and the no-position ablation

#### The two measures

For every layer and head, you extracted the attention weight matrix on sample sentences and computed:

- **Attention entropy** per query row: H = −Σ pⱼ log pⱼ, averaged over rows. Low = the head puts almost all weight on one token (sharp); high = weight spread over many tokens (diffuse). Maximum for a row that can see k tokens is ln k.
- **Mean attention distance:** Σ pⱼ · |i − j|, the average number of positions back the head looks, weighted by attention. Low = local; high = long-range.

#### What you found

- **Early layers are diffuse, late layers are sharp,** in both languages: the most diffuse heads are in Layer 1, the sharpest in Layers 5 to 6. Early layers gather broad context; later ones specialise.
- **Telugu L5H4:** entropy 0.044, distance 0.86: almost all weight on the immediately previous token. A classic **previous-token head**, a known building block (combined with a later head it forms an **induction head**, which copies patterns like "A B ... A → B").
- **Nepali L5H4:** entropy 0.125 but distance 2.87: sharply focused on one token several positions back, which suggests matching by content rather than by a fixed offset.

#### The ablation: removing positional embeddings

Model L retrained from scratch with the position table set to zero, everything else identical.

| Metric | Standard | No positions |
|---|---|---|
| Test perplexity | 33.09 | 36.00 |
| BLEU-4 / chrF++ / ROUGE-L | 3.21 / 22.73 / 6.94 | 2.28 / 21.82 / 5.76 |
| L1H1 attention entropy | 1.108 | 0.546 |
| L1H1 attention distance | 1.929 | 0.562 |

**Two findings, and how to explain each:**

1. **Perplexity only got 9% worse, not catastrophically worse.** A decoder-only model still gets position information from the **causal mask** itself: position t can see exactly t + 1 tokens, so, for example, attending evenly to everything gives each token a weight of 1 / (t + 1), which encodes where it is. Research on "NoPE" (no positional encoding) models shows causal transformers can learn positions this way. An encoder like BERT, with no mask, would see its input as an unordered bag and fail much worse.
2. **Attention became more local, not more diffuse** (entropy halved, distance down about 3 times). You expected the opposite. Your interpretation: without a position signal to tell near from far, the head falls back on matching nearby or repeated content. Be careful with this: it is one head (L1H1) on a few sentences; say "one head showed this" rather than "the model".

#### After reasoning finetuning

|  | Telugu before → after | Nepali before → after |
|---|---|---|
| Layer 1 entropy | 1.839 → 1.845 | 1.992 → 2.001 |
| Layer 6 entropy | 1.256 → 1.277 | 1.369 → 1.357 |
| Layer 6 distance | 6.479 → 6.063 (−6.4%) | 8.041 → 7.467 (−7.1%) |

Early layers barely changed (under 1%); the last layer changed most and its heads look slightly closer, toward the answer entities. Consistent with the idea that early layers hold general language and morphology while late layers adapt to the task, which is also why finetuning only the last layers (or LoRA) often works. Your report rightly treats this as an observation: two prompts per language is too few for a firm claim.

#### Limits of attention analysis (good to volunteer)

Attention weights show where a head looks, not what it uses: the value vectors and the MLP layers also matter, and "attention is not explanation" is a known debate. Stronger tools: ablate (zero out) a head and measure the loss change; probing classifiers; activation patching.

### Concept 6: Reasoning finetuning, forgetting and the curriculum

#### The task and the data

Four template families, generated by your own scripts in each language: **pairwise** (two entities, one numeric attribute: which is greater?), **three-way** (maximum or minimum of three), **transitive** (two chained inequalities, ask about the endpoints), and **transitive 4-hop** (three chained relations over four entities, generated **only for the test set** as a held-out pattern). Splits: about 4,500 / 735 / 1,150 per language.

Two design choices that stop the model from cheating:

- **Entity names are split into disjoint train / validation / test pools before generating anything,** so the model cannot memorise answers for particular names.
- **Several phrasings per template, chosen at random,** so it cannot key on one sentence shape.

#### Supervised finetuning with loss masking

Each example is `[BOS] prompt answer [EOS]`. Every label before the answer is set to `ignore_index`, so the loss (and gradient) comes only from predicting the answer tokens and the EOS. Without masking, most of the gradient would teach the model to reproduce prompts, which it does not need. The EOS matters: it teaches the model to **stop** after the answer.

Why the pretrained models scored exactly **0%**: they are next-token predictors over news text that have never seen "Answer:" used as an instruction. Given a comparison prompt, Telugu continued with a fluent list, Nepali with "This is a height.": sensible continuations, never an answer. Exact match must score zero. This is the gap that instruction tuning closes in real LLMs.

final report Table 8 · test set, 1,147 Telugu and 1,149 Nepali examples

The same model, in the same run, solves relation chains but fails number comparisons: the tokenizer, not reasoning depth, is the bottleneck (Concept 2). The 4-hop result is the generalisation evidence: training never had a chain longer than two statements, yet accuracy stayed at 82% and 69%. Pure template memorisation would have collapsed there.

#### Catastrophic forgetting (your best "challenge" story)

Your first finetuning configuration looked fine on reasoning accuracy while quietly wrecking general language: perplexity on ordinary validation text rose from **38.7 to 140.9 (+264%)**. Reasoning accuracy could not reveal this, because the reasoning outputs come from a tiny closed set of names; a model can get very good at emitting one of two names while getting worse at everything else.

**Catastrophic forgetting:** training on a narrow new task moves shared weights away from what earlier training learned. Three changes fixed it:

1. **Learning rate 3 × 10⁻⁵ → 1 × 10⁻⁵.** The biggest effect: large updates on 4,500 narrow examples move pretrained weights a lot in a few hundred steps.
2. **Dropout 0.15 tried, then reverted:** validation accuracy rose, peaked, then fell, not what a healthy regularised run looks like.
3. **Early stopping on validation accuracy, not loss.** Loss kept climbing even where accuracy was flat: cross-entropy penalises predictions that are right but not confident enough, so loss tracked confidence, not capability.

| Step | Telugu general PPL | Telugu reasoning acc. | Nepali general PPL | Nepali reasoning acc. |
|---|---|---|---|---|
| 0 | 38.73 | – | 33.58 | – |
| 600 | 41.06 (+6.0%) | 82.5% | 35.30 (+5.1%) | 78.0% |
| 2,100 | 45.53 (+17.6%) | 77.8% | 38.49 (+14.6%) | 76.1% |

(Validation accuracy; test accuracy is in the chart.) Accuracy peaked at step 600 in both languages and perplexity kept rising, so step 600 was chosen. **Always monitor a general-ability metric while finetuning, not just the target task.** Other remedies to mention: mix some pretraining data into finetuning batches (replay), LoRA or freezing early layers so fewer weights move, or regularising toward the original weights (as EWC does).

#### Curriculum rebalancing

With uniform sampling over templates, Telugu pairwise accuracy stuck at 4 to 12% whatever you changed: learning rate, more data, longer training. That it did not respond to anything was the clue the problem was the **sampling distribution**, not optimisation. The transitive template was solved almost immediately, and solved examples give almost no loss and so almost no gradient: most of each batch was wasted.

Fix: sample 3:1 toward the easy template early, then shift linearly to 3:1 toward the hard templates by the end. Telugu pairwise rose to 46.0%, and transitive did not drop (99.6%). This is a simple form of **curriculum learning** (easy first) combined with **hard-example emphasis** (like focal loss or hard-example mining, which spend more training on what the model still gets wrong).

Final settings for both: learning rate 1 × 10⁻⁵, weight decay 0.01, dropout 0.1, batch 16, 150-step warmup + cosine, up to 3,000 steps with early stopping (patience 12).

#### Error analysis

- **Telugu:** every logged pairwise error names an entity that is in the prompt: right two candidates, wrong one picked. A clean **polarity** error: copying works, magnitude comparison fails.
- **Nepali** shows that, plus two more: (1) naming an entity not in the prompt but in the training name pool, a small **hallucination** where the model pulls a plausible name from the finetuning distribution instead of copying from context; (2) **boundary errors**: the postposition fused onto the answer (हेडफोनको instead of हेडफोन) or a truncated name. Strict exact match marks these wrong although the right entity was identified, so part of Nepali's 12-point gap is a **scoring artifact**. A fairer metric would normalise postpositions or match on the entity.

### Design decisions: why A and not B

The last column answers "what would you choose for a different problem?".

| Decision | Why here | Alternative | Choose the alternative when |
|---|---|---|---|
| Decoder-only (GPT) | The task is generation and next-token prediction | Encoder (BERT) or encoder-decoder (T5) | Classification and retrieval (encoder); translation or summarisation (encoder-decoder) |
| Build from primitives | Assignment requirement; full understanding and control | nn.TransformerDecoder , Hugging Face GPT-2 | Production: tested, optimised kernels such as FlashAttention |
| 6 layers × 512 wide | Balanced for 25M params: deeper-narrower shrinks d_k per head, shallower-wider gives up depth that multi-hop reasoning may need | 4 × 640, 8 × 448 | Other budgets: scaling studies favour depth up to a point |
| Pre-LN | Stable without a long warmup | Post-LN (original) | Shallow models; some report slightly better final quality with careful tuning |
| Learned absolute positions | Simple; fixed 512 context | RoPE, ALiBi | Longer or variable context; extrapolation |
| GELU | Smooth; GPT-2 standard | ReLU; SwiGLU | SwiGLU in modern LLMs (LLaMA): slightly better per parameter |
| Tied embeddings | Saves 6.14M of 25.3M params | Untied | Large models where the saving is small |
| BPE, 12k vocab | Compression vs parameter budget (ablation) | Unigram LM; 32k vocab | Bigger models can afford bigger vocabularies |
| Byte fallback | No unknown tokens, ever | Plain <unk> | Never better for open text |
| AdamW, β₂ = 0.95, warmup + cosine | Standard, stable LLM recipe | SGD + momentum; Lion; constant LR | SGD often for vision CNNs; constant LR for continued training |
| Mixed precision float16 + GradScaler | Speed and memory on Kaggle GPUs | bfloat16 (no scaler needed) | GPUs with bfloat16 (A100, H100) |
| memmap + packing | 500M tokens without RAM blow-up; no padding | In-memory lists; padding per document | Tiny datasets |
| 500M tokens for 25M params | About 20 tokens per parameter (Chinchilla) | More tokens | If inference cost matters more than training cost, train smaller models longer (LLaMA did) |
| SHA-256 + MinHash-LSH | Exact and near duplicates at scale | Suffix arrays (exact substring dedup); embedding similarity | Removing repeated passages inside documents; semantic duplicates |
| Full finetuning, small LR, early stop | Small model; simple | LoRA; freezing early layers; replay of pretraining data | Larger models, or stronger protection against forgetting |
| Curriculum easy → hard | Stuck template due to wasted gradient on solved examples | Uniform sampling; loss-based weighting | Balanced difficulty |
| Early stopping on accuracy | Loss tracked confidence, not capability | Stop on validation loss | When the target is a likelihood, not exact match |
| Exact match | Clear, strict, no judge needed | Entity-normalised match; LLM judge | Languages with fused postpositions (Nepali) |

### Weak spots and honest answers

Your reports are already careful, so most of these are "be ready to explain", not hidden bugs. Two of them are overclaims in the README worth fixing before an interviewer opens your GitHub.

#### Overclaims to fix in the README

1. **"Proving explicit position embeddings are necessary."** The evidence is softer: perplexity got 9% worse in one run, and the model still worked because the causal mask carries position information. Better: "removing them cost 9% perplexity and made early attention more local in one run". An interviewer who knows NoPE results will challenge "proving".
2. **"Fertility" for characters per token.** Fertility usually means tokens per word. Rename it "compression (characters per token)".

#### Questions a sharp interviewer will ask

3. **"Is Nepali really better than Telugu at language modelling?"** You cannot say that from these numbers. Perplexity is per token and the tokenizers differ, so compare BPB; and even BPB depends on how predictable each test set is, and the corpora differ in source mix. The comparison is between two *systems* (data + tokenizer + model), not two languages.
4. **"Telugu beat Nepali on reasoning by 12 points. Significant?"** One training run each, no seeds, and part of Nepali's gap is the exact-match scoring artifact (fused postpositions). Treat it as suggestive. Next step: several seeds and an entity-normalised metric.
5. **"Is 38.7 perplexity good?"** There is no baseline in the project to compare with. Useful context: a bigger model or more tokens would lower it, and the loss was still falling. Adding a simple baseline (an n-gram model, or a public multilingual model's BPB on the same test text) would make the number interpretable.
6. **"Your models are under-trained."** Yes, deliberately: training stopped at the token budget (about 20 tokens per parameter) with the loss still falling, less than one epoch.
7. **"BLEU of 3 to 4: are the generations bad?"** Reference-overlap metrics are weak for open-ended continuation; low scores are expected even for fluent text. You read samples yourself; both models write fluent, grammatical text but loop under greedy decoding.
8. **"How solid is the attention analysis?"** Observational: a few sentences, one highlighted head in the ablation, two prompts after finetuning. Attention weights are not a full explanation; head ablation or probing would be stronger.
9. **"Synthetic reasoning data: does it test reasoning?"** It tests a narrow kind (comparisons and chains) with templated language. The disjoint name pools, several phrasings, and the held-out 4-hop pattern are your evidence it is not pure memorisation, but it says little about general reasoning.
10. **"Learned positions limit you to 512 tokens."** True; RoPE or ALiBi would allow longer contexts.
11. **Greedy-decoding loops** in generation evaluation; sampling with temperature, top-p and a repetition penalty would read better.
12. **Small engineering gaps:** checkpoints do not save the GradScaler state (it re-calibrates after a resume, harmless), and packed windows let attention cross document boundaries (standard practice; an attention mask per document is the stricter alternative).
13. **Data ethics:** crawling news and government sites: be ready to say you rate-limited per domain and should respect robots.txt and site terms; OCR of textbooks raises copyright questions for any public release of the corpus.

#### What you would do next (have three ready)

1. Digit-level tokenisation of numbers, then re-run Phase 3: the single change most likely to lift pairwise and three-way accuracy.
2. Several seeds per model, and an entity-normalised accuracy metric for Nepali.
3. Replace learned positions with RoPE and repeat the ablation; or train longer to see where the loss flattens.

### Question bank

First sentence first; go deeper only when pulled. Many of these are the exact questions in your seniors' sheet.

#### The project

1. **Walk me through the project.** The 2-minute pitch, then the three-phase diagram.
2. **Most surprising result?** Lower perplexity did not mean better reasoning; and number comparisons failed because of tokenisation, not reasoning.
3. **Hardest problem?** Catastrophic forgetting: +264% perplexity hidden behind good task accuracy. Fixed with a 3× smaller learning rate and early stopping on accuracy at step 600 (+5 to 6%).
4. **How did you know the problem was sampling, not optimisation?** Pairwise accuracy did not move whatever I changed in the optimiser or data size; solved examples contributed almost no gradient.
5. **Why did both models score 0% before finetuning?** They had never seen an answer format; they continued the text fluently instead of answering.

#### Data and tokenisation

6. **How did you deduplicate?** SHA-256 for exact copies; MinHash with LSH on 5-word shingles at Jaccard 0.85 for near copies; manual tier first so its copy survives.
7. **Explain MinHash.** The probability two sets share the minimum hash under a random hash function equals their Jaccard similarity; 128 hashes give a signature that estimates it.
8. **Why LSH?** Avoids comparing all pairs: only documents colliding in some band are compared.
9. **Why Unicode normalisation?** The same visible Indic text can have different code-point sequences; NFC makes them identical.
10. **How does BPE work?** Repeatedly merge the most frequent adjacent pair until the vocabulary is full.
11. **Why 12,000 tokens?** Compression gains flatten while the embedding table eats the parameter budget.
12. **What is byte fallback?** Unknown characters become UTF-8 byte tokens, so nothing is ever unknown.
13. **Why do LLMs struggle with numbers?** Frequency-based tokenisation splits numbers inconsistently; digit-level tokens fix much of it.

#### Architecture

14. **Explain self-attention.** Each token forms a query, compares it with all keys, softmaxes the scores, and averages the values.
15. **Why divide by √d_k?** Keeps dot-product variance at 1 so softmax does not saturate and gradients do not vanish.
16. **What does the causal mask do and how?** −∞ above the diagonal before softmax: a token cannot see the future.
17. **Why multi-head?** Different heads learn different relations in their own subspaces, at the same total cost.
18. **Complexity of attention?** O(T² · d) time and O(T²) memory per head per layer.
19. **Pre-LN vs Post-LN?** Pre-LN keeps the residual path clean, so deep models train stably without a long warmup.
20. **LayerNorm vs BatchNorm?** Per-token vs per-batch statistics; LayerNorm is independent of batch size and behaves the same at inference.
21. **Why residual connections?** A direct gradient path through depth; each layer learns a correction.
22. **Why positional embeddings, and what happened without them?** Attention is order-blind; without them perplexity rose 9%, and the causal mask still leaks position.
23. **What is weight tying?** The output layer reuses the input embedding matrix; saved 6.14M parameters.
24. **What if a linear layer has no non-linearity?** Stacked linear layers collapse into one linear map.
25. **GELU vs ReLU?** GELU is smooth and passes small negatives; ReLU can leave dead neurons.
26. **Count the parameters of your model.** About 12 × d² per block × 6 + embeddings: 18.9M + 6.4M ≈ 25.3M.
27. **Transformers vs LSTMs?** Parallel over positions in training; direct paths between any two tokens; no recurrence to vanish gradients through.

#### Training

28. **Explain Adam / AdamW.** Per-weight steps from running averages of gradient and squared gradient; AdamW applies weight decay directly.
29. **Why warmup?** Early updates with random weights and noisy Adam statistics can diverge.
30. **Why cosine decay?** Big steps early for progress, small steps late to settle.
31. **Why gradient clipping?** Caps rare huge gradients (exploding gradients).
32. **What does GradScaler do?** Scales the loss up so small float16 gradients do not underflow; unscales before the step.
33. **Why no weight decay on biases and LayerNorm?** Shrinking them toward zero harms the model and does not reduce overfitting.
34. **How did you handle 500M tokens in memory?** Tokenised once to an int32 file, read through `np.memmap`.
35. **How do you know you did not overfit?** Validation and test losses match, and training ended while loss was still falling.
36. **Chinchilla scaling?** About 20 training tokens per parameter for compute-optimal training: 25.3M × 20 ≈ 500M, my budget.

#### Evaluation

37. **What is perplexity?** e raised to the average cross-entropy per token: the effective number of choices.
38. **Why bits per byte?** Perplexity depends on the tokenizer; BPB normalises by raw bytes, so it compares across tokenizers.
39. **Why is BLEU weak here?** It rewards matching the reference wording, which open-ended continuations need not do.
40. **chrF++ vs BLEU?** Character n-grams tolerate different word endings, better for morphologically rich languages.
41. **What are Distinct-n and repetition rate?** Share of unique n-grams; share of repeated 4-grams. Diversity and loop detection.
42. **Why exact match for reasoning, and its flaw?** Strict and judge-free; it penalises a correct entity with an attached postposition.

#### Finetuning

43. **What is loss masking?** Labels before the answer set to `ignore_index` so only the answer is trained.
44. **What is catastrophic forgetting, and how do you prevent it?** Narrow finetuning overwrites general ability; small LR, early stopping, replay of pretraining data, LoRA or freezing layers, and always monitoring a general metric.
45. **Why did loss rise while accuracy was flat?** Cross-entropy also penalises low confidence on correct answers.
46. **What is curriculum learning?** Ordering or weighting training examples by difficulty.
47. **How do you know it generalised?** Disjoint name pools; random phrasings; the held-out 4-hop pattern scored 82% / 69%.

#### Decoding and LLMs in general

48. **What does temperature do?** Divides logits before softmax: below 1 sharper, above 1 more random; 0 is greedy.
49. **Greedy vs beam vs sampling?** Greedy and beam find likely but repetitive text; sampling with top-k or top-p gives variety.
50. **What is a KV cache?** Stored keys and values of earlier tokens so each new token costs one step instead of recomputing the prefix.
51. **How does your model relate to ChatGPT?** Same architecture family and pretraining objective, thousands of times smaller (GPT-3 alone had 175B parameters, about 7,000 times yours); ChatGPT adds instruction tuning and preference tuning (RLHF), which is what your 0% → 64.7% finetune is a tiny version of.
52. **Explain an LLM to a non-technical person.** "It has read a huge amount of text and learned to guess the next word very well; by guessing word after word, it writes. Teaching it a specific task is showing it many examples of questions and the answers we want."

### HR angle and words to avoid

#### HR and managerial questions about this project

- **Individual project:** you did everything, so say "I" confidently. Expect "how did you plan it?": three phases with reports at each; checkpoints and resumable crawls because free GPU sessions die.
- **A failure and what you learned:** the first finetune destroyed general language ability while the task metric looked fine. Lesson: always watch a second metric for what you do not want to break. Strong, true, technical and humble.
- **Persistence:** the stuck pairwise template (4 to 12%) that ignored every optimiser change, until you questioned the data distribution instead.
- **Working under constraints:** free Kaggle and Colab sessions; memmap to avoid running out of RAM; all-or-nothing OCR commits; resume from checkpoints.
- **Why it matters (motivation):** most language models serve Indian languages poorly; building one for your mother tongue showed you where the problems actually are (tokenisation of agglutinative words, numbers, scarce varied data).
- **Explain it simply:** "I taught two small AI models to write Telugu and Nepali by having them read about 500 million words each, then taught them to answer comparison questions. The interesting part was discovering why they failed: the way they chop up numbers."

#### Words to use only if you can defend them

| If you say | Expect | Safer wording |
|---|---|---|
| "Proved positional embeddings are necessary" | NoPE: causal models learn position anyway | "Removing them cost 9% perplexity in one run" |
| "Nepali model is better" | Different tokenizers and corpora | "Lower BPB on its own test set" |
| "Fertility 4.48" | Fertility = tokens per word | "4.48 characters per token" |
| "The model reasons" | It is templated comparisons | "It learned comparative and transitive patterns, including an unseen 4-hop pattern" |
| "Converged" | Loss still falling | "Trained to a fixed 500M-token budget" |
| "Good generation quality (BLEU 4)" | BLEU is weak here | "Fluent text by inspection; reference metrics are a weak signal" |
| "Telugu is 12 points better at reasoning" | One run, scoring artifact | "Higher on every template in one run; part of the gap is exact-match strictness" |

#### Final checklist

Pitch in 30 seconds and 2 minutes

Draw the three phases, then the transformer block with shapes

Write the attention formula and explain √d_k and the mask

Count the parameters to 25.3M

Explain BPE, byte fallback, the vocabulary trade-off and the number problem

Explain MinHash + LSH

Explain AdamW, warmup + cosine, clipping, mixed precision

Perplexity vs BPB, and why cross-language perplexity is unfair

Forgetting: +264% → +6%, and the three fixes Curriculum: 4-12% → 46%, and why it worked

The no-position ablation and the causal-mask explanation
