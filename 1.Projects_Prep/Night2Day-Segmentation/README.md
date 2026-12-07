[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Night2Day Segmentation – Interview Prep.pdf](<Night2Day Segmentation – Interview Prep.pdf>)

# Night2Day Segmentation – Interview Prep

### 0. How to use this doc

Read sections 1–2 the night before. Know the numbers in section 4 by heart: interviewers check whether you know your own results. Section 6 is where most marks are lost; read it twice. The question bank in section 7 is written so you can say the answers aloud.

**The one-line truth about this project:** a segmentation model trained only on daytime street scenes loses about 22 pixel-accuracy points at night. Translating night images to day with CycleGAN before segmenting recovers only a little (about +2.6 points at 1,000 training images, and mixed at 5,000). More daytime data helped night performance more than the translation did. That is a real, defensible finding, provided you say it plainly.

**What is in the repo**

- `classifier/`: a small Keras CNN that labels an image day or night (the router).
- `DeepLabV3/`: DeepLabV3-ResNet101 (ImageNet/COCO-pretrained, torchvision) fine-tuned on 1,000 and on 4,779 daytime images.
- `MaUNET/`: an Attention U-Net trained from scratch (5,000-image run, a 1,000-image 200-epoch checkpoint, and a 200→250-epoch retrain on 1,188 images). Note: `maunet_1000.ipynb` actually builds and saves a **DeepLabV3**, not the U-Net (see section 6).
- `predictions/`: predicted masks for the night and the CycleGAN-translated validation images (172 each).
- `papers/`: DANNet, the modified-CycleGAN low-light paper, DAFormer, GCMA/MGCDA/DMAda and others. Expect "how does your work compare to X?" from these.
- Not in the repo: the CycleGAN training code. The translated images (`daynew`) were made separately. Be ready to say how (section 6, point 3).

**Resume bullets (honest versions)**

- Built a day/night-aware street-scene segmentation pipeline (19 Cityscapes classes): a CNN day/night router, CycleGAN night→day translation, and DeepLabV3-ResNet101 / Attention U-Net segmenters trained only on daytime data.
- Measured the day→night domain gap at 22 pixel-accuracy points (82.9% → 60.6%) and showed that scaling daytime data from 1k to 4.8k images closed more of it (+5.7 points at night) than image translation (+2.6 points at 1k, −1.4 at 4.8k).
- Compared a pretrained DeepLabV3 against an Attention U-Net trained from scratch: within 0.5 points on day and night at 4.8k images; class-wise IoU analysis showed night failures concentrated in sky, vegetation and small objects.

Do not write "solved night-time segmentation" or "CycleGAN significantly improves accuracy". The numbers do not support either, and a good interviewer will ask for them.

### 1. The pitch

**30 seconds**

Self-driving and surveillance systems are trained mostly on daytime images, and their segmentation collapses at night. I studied how big that gap is and whether translating night images to day with CycleGAN closes it. A small CNN routes night images to a CycleGAN, and the translated image goes to a segmenter trained on day data: DeepLabV3 or an Attention U-Net. Day accuracy was about 83%, night about 61%, and the translation recovered only a couple of points at best. The bigger win was more daytime data. So the lesson was that pixel-level style transfer alone isn't enough, which is why recent work moves to feature-level adaptation and self-training.

**2 minutes (add these)**

1. *Problem.* Semantic segmentation gives every pixel a class: road, car, person, sky and so on. Night images differ from day in brightness, noise, glare from headlights and street lamps, and colour cast. Labelled night data is scarce and hard to annotate, so the realistic setting is *train on day, deploy at night*. That is a domain-shift problem.
2. *Pipeline.* Classifier → (if night) CycleGAN night→day → segmenter. CycleGAN is used because it needs no paired day/night photos of the same scene, and such pairs don't exist.
3. *Models.* DeepLabV3-ResNet101, pretrained, uses atrous convolutions and ASPP for multi-scale context. Attention U-Net, from scratch, is an encoder-decoder with skip connections where attention gates filter the skip features. Both used focal loss for class imbalance, 100 epochs and Adam.
4. *Results.* Day 82.9% / night 60.6% / translated 59.2% pixel accuracy (DeepLabV3, 4.8k images). The two models tied. Class-wise, sky fell from 0.92 to 0.31 IoU at night, and thin or rare classes (poles, lights, bikes) were near zero everywhere.
5. *Lesson.* CycleGAN changes the look, but it can also hallucinate or erase details. Since our masks come from the night image, any geometry change becomes label noise. Next steps would be feature-level adaptation or pseudo-label self-training (DAFormer-style), plus a twilight curriculum (GCMA / DMAda).

### 2. Architecture and data flow

Night2Day pipeline · 3 stages, 1 routing decision

The classifier picks the path, CycleGAN changes the image's appearance, and one segmenter trained only on day images labels every pixel.

**Inference flow, step by step**

1. An RGB street image comes in.
2. The CNN predicts day or night (resized to 256×266 because of a typo for 256×256, scaled to [0,1]).
3. Day images go straight to the segmenter. Night images first go through the CycleGAN night→day generator, which keeps the image size but changes brightness, colour and texture statistics so they look like the segmenter's training data.
4. The segmenter outputs a score per class per pixel; argmax picks the class, and a colour map turns the class ids back into the Cityscapes palette for viewing.

**Training flow**

- *Labels.* Masks are colour images in the Cityscapes palette (road = purple 128,64,128; car = dark blue 0,0,142; and so on). The dataset class compares every pixel to the 20 palette colours and writes a class-id matrix. Any colour not in the palette stays 0 (road). That is a subtle bug, see section 6.
- *Segmenters.* Trained on day images only: 1,000 images, or 4,779 for the larger runs. Batch 4, Adam lr 1e-2, focal loss (γ = 2, α = 0.25), 100 epochs, checkpoints every 20 epochs (Kaggle sessions time out, so training was resumed from checkpoints).
- *Classifier.* Trained separately in Keras: 80/20 split, 100 epochs, batch 32.
- *CycleGAN.* Trained or obtained outside this repo; only its translated validation images (`daynew`) are used.

**Evaluation sets (250 images each)**

| Set | Images | Masks |
|---|---|---|
| Day | real day photos | their own |
| Night | real night photos | their own |
| CycleGAN | the same night photos after night→day translation | the night masks, reused |

Reusing the night masks is the key assumption. It only holds if CycleGAN moves no object: same road, same car, same pixels. That is the question an interviewer will push on.

**Metrics computed:** pixel accuracy during evaluation, then predicted masks are saved as PNGs and a second script computes IoU per class and an "average IoU". How that average is computed matters; see section 6.

### 3. Concepts, in depth

#### 3.1 Semantic segmentation: what it is and what makes it hard

- **Definition.** Assign a class to every pixel. The output is an H×W map of class ids; the network outputs an H×W×C tensor of scores and takes argmax over C.
- **Versus the neighbours.** Classification gives one label per image. Detection gives boxes. *Semantic* segmentation gives one label per pixel but does not separate two cars. *Instance* segmentation separates objects (Mask R-CNN). *Panoptic* does both: "stuff" (road, sky) semantically and "things" (cars, people) as instances.
- **The core tension: "what" vs "where".** Recognising a car needs a large receptive field and deep, downsampled features. Drawing its exact boundary needs full resolution. Every architecture is a way of getting both: upsampling decoders, skip connections, dilated convolutions.
- **Loss.** Cross-entropy applied per pixel and averaged. It is just classification repeated H×W times, which is why class imbalance matters so much: road and sky pixels outnumber pole and traffic-light pixels by roughly 100 to 1.
- **Cityscapes labels.** 19 evaluation classes (road, sidewalk, building, wall, fence, pole, traffic light, traffic sign, vegetation, terrain, sky, person, rider, car, truck, bus, train, motorcycle, bicycle) plus an ignore label. This project stores masks as palette colours and adds class 19 "unknown" (black).

#### 3.2 From FCN to U-Net to Attention U-Net

- **FCN (Long et al., 2015).** Replace the classifier's fully connected layers with 1×1 convolutions so the network outputs a coarse score map, then upsample it (bilinear or transposed convolution) back to image size. FCN-8s adds scores from earlier, higher-resolution layers to recover detail.
- **Encoder-decoder.** The encoder halves resolution and doubles channels at each stage (conv → BN → ReLU → pool). The decoder reverses it with upsampling. The bottleneck has a large receptive field but little spatial detail.
- **U-Net (Ronneberger et al., 2015).** At each decoder level, *concatenate* the encoder feature map of the same resolution (the skip connection). The decoder then has both the deep "what" features and the shallow "where" features. Built for biomedical images with few training samples, which is why it trains reasonably from scratch.
- **Transposed convolution vs bilinear upsampling.** Transposed convolution learns the upsampling but can produce checkerboard artefacts when the kernel size is not divisible by the stride. Upsample-then-conv avoids that. The project's `UpConvBlock` uses upsample + conv.
- **Attention U-Net (Oktay et al., 2018).** Plain skips pass *everything*, including background clutter. An attention gate learns which skip pixels matter:
    1. Take the skip features *x* (high-res) and the gating signal *g* (the coarser decoder features, which know more about "what").
    2. Project both to the same channel count with 1×1 convolutions: W_x·x and W_g·g.
    3. Add, apply ReLU, apply a 1×1 conv ψ down to one channel, then a sigmoid. That gives an attention map α in [0,1] per pixel.
    4. Multiply the skip features by α, then concatenate as usual.

        This is *additive* (Bahdanau-style) attention applied spatially. It costs few parameters

        and suppresses irrelevant regions. Gradients flow through α, so the gate learns end to

        end with no extra supervision.
- **Why it might help at night.** Night images have large dark, noisy regions. A gate can learn to down-weight skip features from those regions. In our results it did not beat DeepLabV3, but it matched it while training from scratch.

#### 3.3 DeepLabV3: atrous convolution and ASPP

- **The problem with pooling.** Each stride-2 layer halves resolution. A ResNet ends at 1/32 of input size, so a 512-pixel image becomes 16×16 and thin objects (poles) vanish.
- **Atrous (dilated) convolution.** A 3×3 kernel with dilation *r* samples pixels *r* apart. It covers a (2r+1)×(2r+1) area with the same 9 weights. The receptive field grows *without* downsampling and *without* extra parameters.
- **Output stride.** DeepLabV3 replaces the strides in the last ResNet blocks with dilation, so features stay at 1/8 or 1/16 resolution (output stride 8 or 16). The trade-off is more memory and compute, because feature maps are bigger.
- **Gridding artefact.** Stacking the same dilation leaves holes: some input pixels are never seen. The fix is varied rates (DeepLabV3's "multi-grid", e.g. 1,2,4) or hybrid dilated convolution.
- **ASPP (Atrous Spatial Pyramid Pooling).** Run parallel branches on the same feature map: a 1×1 conv, three 3×3 atrous convs at rates 6, 12 and 18 (for output stride 16), and image-level global average pooling (whole-scene context). Concatenate, apply a 1×1 conv, BN, then the classifier. Each branch sees a different scale, so a near car and a far car are both handled. The global pooling branch exists because at very large dilation most taps fall into padding, so a large-rate conv degenerates into a 1×1.
- **Decoder.** DeepLabV3 just upsamples bilinearly by 8 or 16. DeepLabV3+ adds a light decoder with a low-level skip for sharper boundaries. That is an obvious next step.
- **torchvision specifics.** `deeplabv3_resnet101(weights="DEFAULT")` is pretrained on a COCO subset with the 20 Pascal VOC classes plus background, so **21 output channels**. It also has an auxiliary FCN head on layer3, used for an auxiliary loss during training.
- **Transfer learning.** The ImageNet/COCO features (edges, textures, object parts) transfer well, which is why the 1,000-image DeepLabV3 already reaches 79.5% on day images.

#### 3.4 Domain shift and domain adaptation

- **Domain shift.** The training distribution P_s(x, y) differs from the test distribution P_t(x, y). Day→night is mostly *covariate shift*: P(x) changes (dark, noisy, glare, colour cast, motion blur, light sources) while P(y|x), "what a car is", stays the same. A network that learned "sky = bright blue" fails when the sky is black.
- **Why not just label night data?** Night annotation is slow and ambiguous: annotators cannot see what is in the dark. Dark Zurich and ACDC exist precisely because of this. Unsupervised domain adaptation (UDA) uses labelled source (day) plus *unlabelled* target (night).
- **Three families of UDA.**
    1. *Input/pixel level.* Make target images look like source (or the reverse) with image translation: CycleGAN, or the modified-CycleGAN low-light paper in `papers/`. That is this project. Pro: the segmenter is untouched. Con: translation errors become segmentation errors.
    2. *Feature level.* Train the encoder so a domain discriminator cannot tell day features from night features: DANN's gradient reversal layer, AdaptSegNet's output-space adversarial training. DANNet (in `papers/`) is a one-stage adversarial network for night segmentation.
    3. *Self-training.* Predict on night images, keep confident pixels as pseudo-labels, retrain, repeat. DAFormer adds rare-class sampling and a thing-class ImageNet feature distance. The WACV 2024 paper refines pseudo-labels. This family is the current state of the art.
- **Curriculum through twilight.** GCMA, MGCDA and DMAda adapt day → twilight → night step by step, because the jump is smaller each time. DMAda ("dark model adaptation") is in `papers/`.
- **Where this project sits.** A pixel-level baseline. Its finding, a small and inconsistent gain, matches why the field moved on to feature-level adaptation and self-training.

#### 3.5 GANs and CycleGAN

- **GAN.** A generator G maps noise or an input image to an output. A discriminator D tries to tell real from generated. They play a min-max game: min_G max_D E[log D(real)] + E[log(1 − D(G(z)))]. At the optimum, G's distribution matches the real one. Known problems are mode collapse, vanishing gradients when D wins too easily, and unstable training.
- **Paired vs unpaired translation.** Pix2pix needs aligned pairs (the same scene by day and by night) and trains with an L1 loss plus a GAN loss. Aligned day/night pairs of the same street at the same moment don't exist, so we need **unpaired** translation.
- **CycleGAN (Zhu et al., 2017).**

    Two generators: G: night→day and F: day→night.

    Two discriminators: D_day judges whether an image is a real day image, D_night

    whether it is a real night image.

    *Adversarial loss* on both directions; CycleGAN uses the least-squares GAN loss

    for stability.

    *Cycle-consistency loss*: ‖F(G(x)) − x‖₁ + ‖G(F(y)) − y‖₁, weight λ ≈ 10. Translating

    night→day→night must give back the original. This is what stops G from

    producing *any* day image: it must keep enough information to undo the

    translation.

    *Identity loss* (optional): G(day) ≈ day. It stops G from changing colours

    unnecessarily.

    Architecture: a ResNet-based generator (downsample, 9 residual blocks,

    upsample) and a **PatchGAN** discriminator that classifies 70×70 patches as

    real/fake, so it judges local texture and style.
- **Why cycle consistency does not guarantee semantics.** The cycle can be satisfied while objects change. G can hide information in imperceptible high-frequency patterns (the "steganography" finding of Chu et al., 2017) and F can decode it. G can also hallucinate: invent windows on a dark wall, turn a headlight glare into a white car, erase a dark pedestrian. Nothing in the loss says "a car must stay a car". This is why **CyCADA** adds a semantic-consistency loss: a pretrained segmenter must give the same labels before and after translation.
- **Consequence for this project.** We score translated images against the *night* masks. Any moved boundary or hallucinated object becomes an "error" even if the segmenter is right about what it sees. Part of the small gain could be due to this label mismatch, not only to segmenter weakness.

#### 3.6 Focal loss and class imbalance

- **Formula.** FL(p_t) = −α (1 − p_t)^γ log(p_t), where p_t is the predicted probability of the true class.
- **What γ does.** With γ = 2, a pixel predicted correctly with p_t = 0.9 is down-weighted by (0.1)² = 0.01 compared with cross-entropy. A hard pixel with p_t = 0.1 keeps (0.9)² = 0.81. The loss therefore focuses on hard and rare pixels instead of the millions of easy road and sky pixels. With γ = 0 it is ordinary cross-entropy.
- **What α does.** In the original binary setting (RetinaNet, object vs background), α weights the positive class. With a single scalar α = 0.25 in multi-class segmentation, as here, it just scales the whole loss by 0.25. That is the same as a 4× smaller learning rate on the gradient and does *not* rebalance classes. Per-class α (e.g. inverse frequency) would.
- **Alternatives.** Weighted cross-entropy (median-frequency balancing), Dice / soft-IoU loss (directly optimises overlap and is less sensitive to class pixel counts), Lovász-softmax (a convex surrogate for IoU), OHEM (online hard example mining: keep only the hardest k% of pixels), and rare-class sampling (DAFormer).
- **Did it work here?** Partly. Rider, train, motorcycle and bicycle are still around 0 IoU in every run, and poles and traffic lights are under 0.13. Focal loss alone cannot create examples the data barely contains.

#### 3.7 Metrics: pixel accuracy, IoU, mIoU

- **Pixel accuracy** = correct pixels / all pixels. It is dominated by big classes: a model that labels everything as road, building, sky or vegetation can score 70%+. That is why it overstates quality.
- **IoU per class** = TP / (TP + FP + FN) = |pred ∩ truth| / |pred ∪ truth|, computed from the confusion matrix: diagonal / (row sum + column sum − diagonal).
- **mIoU** = the mean of per-class IoU over the 19 classes. It is the Cityscapes standard because each class counts equally, so failing on poles hurts as much as failing on road.
- **How to accumulate.** The standard is to accumulate the confusion matrix over the *whole dataset*, then compute IoU per class, then average. Averaging per-image IoU instead is noisy, because a class with 10 pixels in one image gets the same weight as a full road.
- **Other metrics.** Frequency-weighted IoU (weighted by class frequency, which sits between pixel accuracy and mIoU), mean class accuracy (per-class recall averaged), and boundary F1 (edge quality).
- **What this repo reports** is neither of the standards; see section 6. The honest numbers are in section 4.

#### 3.8 The day/night classifier (a small CNN)

- Three conv blocks (32, 64, 128 filters, 3×3, ReLU) each followed by 2×2 max pooling, then flatten → Dense 128 → Dropout 0.5 → Dense 2 with softmax. Trained with categorical cross-entropy and Adam.
- **Why convolutions.** Weight sharing and local receptive fields give translation equivariance and far fewer parameters than a dense net on raw pixels. Pooling adds some translation invariance.
- **Dropout.** Randomly zeroes 50% of activations during training, so neurons cannot co-adapt. At test time all units are used with scaled activations (Keras scales during training, "inverted dropout").
- **Honest framing.** Day vs night is nearly a brightness problem. A mean-luminance threshold or a histogram + logistic regression would be a strong baseline, and a pretrained MobileNet would be the robust option. Expect "why a CNN for this?" Answer: it learns cues beyond brightness, such as lit street lamps, headlight glare and a dark sky with a bright road. But I should have compared it with a brightness baseline.
- **Its errors matter downstream.** Night recall was 61%: 39% of night validation images would be called "day" and skip CycleGAN. A false "night" on a day image would send it through CycleGAN unnecessarily, which mostly does little harm because of the identity loss.

#### 3.9 Training mechanics worth knowing

- **Adam.** Per-parameter adaptive step sizes from running estimates of the gradient mean (m) and the squared gradient (v), with bias correction. lr 1e-2 is high for fine-tuning a pretrained network: it can wreck the pretrained features in the first steps. 1e-4 for the backbone and 1e-3 for the head is typical, with a poly or cosine schedule (DeepLab uses poly: lr·(1 − iter/max)^0.9).
- **BatchNorm with batch 4.** BN estimates mean and variance from the batch. With 4 images the estimates are noisy. Common fixes are freezing BN statistics in the pretrained backbone, using GroupNorm, or SyncBN across GPUs. Night images also shift the BN statistics, which is why AdaBN (recomputing BN statistics on target data) is a cheap domain-adaptation trick.
- **Input normalisation.** Pretrained torchvision models expect inputs normalised with the ImageNet mean and std. Here images are only scaled to [0,1]. It still trains, but the first layers see a shifted distribution.
- **Overfitting.** Final training pixel accuracy is about 95% vs about 79–83% on day validation. With 1,000 images and 100 epochs, the model memorises. Augmentation (random scale and crop, flips, colour jitter, *brightness/gamma jitter that simulates darkness*) is the standard remedy, and brightness augmentation is itself a cheap night-robustness baseline.

### 4. Results

Notebook outputs: deeplabv3-1000, retrained-maunet (200-epoch checkpoint), deeplabv3-5000, maunet-5000

- bracket = change vs raw night

Three readings to say aloud. First, the domain gap is about 22 points and roughly constant across models and data sizes. Second, going from 1k to 4.8k day images lifted night accuracy by about 4–6 points, more than CycleGAN ever did. Third, at 4.8k images CycleGAN *hurt* DeepLabV3's pixel accuracy (−1.4) and the U-Net's (−0.7), even though the printed IoU rose slightly. The translation is not a reliable win.

**mIoU: the honest numbers vs what the notebooks print**

| Run | Notebook "average IoU" (day / night / CycleGAN) | Standard 19-class mIoU (day / night / CycleGAN) |
|---|---|---|
| DeepLabV3, 1k | 0.534 / 0.352 / 0.375 | 0.275 / 0.123 / 0.137 |
| DeepLabV3, 1k (rerun in maunet_1000.ipynb ) | 0.530 / 0.345 / 0.379 | 0.272 / 0.124 / 0.134 |
| Attention U-Net, 1k, 200-epoch checkpoint | 0.511 / 0.335 / 0.374 | 0.244 / 0.113 / 0.129 |
| Attention U-Net, retrained to 250 epochs on 1,188 imgs | 0.515 / 0.326 / 0.379 | 0.245 / 0.111 / 0.129 |
| DeepLabV3, 4.8k | 0.571 / 0.377 / 0.402 | 0.325 / 0.163 / 0.164 |
| Attention U-Net, 4.8k | 0.553 / 0.365 / 0.391 | 0.310 / 0.152 / 0.155 |

The right-hand column is the mean of the notebooks' own printed class-wise IoUs over the 19 Cityscapes classes. The left-hand number averages per image and drops every class whose IoU is 0, which roughly doubles it (section 6). Quote the right-hand column if asked for mIoU. Day mIoU of 0.33 is low next to published Cityscapes models (around 0.80) because of small data, no augmentation, a high learning rate and short training. Say that before they do.

**Class-wise story (DeepLabV3, 4.8k)**

- *Survives at night:* road (0.79 → 0.63) and car (0.71 → 0.51). Large, geometrically regular, and lit by headlights and street lamps.
- *Collapses at night:* sky (0.92 → 0.31) and vegetation (0.72 → 0.29). The model learned "sky = bright, blue-grey" and "vegetation = green texture", and at night both turn black and become confused with each other and with buildings.
- *Never learned, day or night:* train, motorcycle, bicycle, rider at about 0. Pole 0.08 and traffic light 0.13 by day. These are rare, thin classes, and focal loss with 4.8k images was not enough.
- *CycleGAN by class:* it helps sky slightly (0.31 → 0.35) and road (0.63 → 0.68) but hurts vegetation (0.29 → 0.23), bus (0.06 → 0.03) and truck (0.25 → 0.18). That pattern fits "translation fixes global colour, then garbles textures and objects".

**Classifier:** class-wise validation accuracy was day 0.947 and night 0.611. It is good at recognising day and misses about 4 in 10 night images.

**Retraining experiment:** taking the 200-epoch Attention U-Net and training 50 more epochs on 1,188 images (the 1,000 day images plus 188 extra, likely translated) changed nothing meaningful: CycleGAN mIoU 0.129 → 0.129, night 0.113 → 0.111.

### 5. Design decisions: why A, not B

| Decision | Why we chose it | When the alternative wins |
|---|---|---|
| CycleGAN (unpaired) over pix2pix (paired) | No aligned day/night pairs of the same scene exist. | When pairs exist (e.g. a fixed camera at the same spot by day and night) or can be simulated: pix2pix is sharper and keeps geometry because of its L1 loss. |
| Translate night→day at test time instead of day→night at training time | The segmenter stays unchanged and any day model can be reused. | Day→night translation of the labelled day set produces night-looking training images with exact labels. No label mismatch, and usually better results. |
| Pixel-level adaptation over feature-level or self-training | Simple, modular, visual: you can look at the translated images. | Self-training (DAFormer-style) and adversarial feature alignment are the current state of the art and avoid hallucination. |
| A classifier as router | Day images skip CycleGAN, which saves compute and avoids altering clean images. | Translate everything if CycleGAN's identity loss keeps day images unchanged. Or skip routing entirely and train one model robust to both, which is simpler to deploy. |
| DeepLabV3-ResNet101 | Pretrained, strong multi-scale context (ASPP), ready in torchvision. | DeepLabV3+ for sharper boundaries; SegFormer/DAFormer transformers for robustness; a lighter model (MobileNet, BiSeNet) for real-time use in a car. |
| Attention U-Net from scratch | Compare a light from-scratch model with a big pretrained one; attention gates to suppress dark clutter. | With an ImageNet encoder (U-Net with a ResNet backbone) it would likely beat both. From scratch only made sense as a comparison. |
| Focal loss | Down-weights easy road/sky pixels. | Dice or Lovász for directly optimising IoU; weighted CE with per-class weights for real rebalancing; OHEM. |
| Pixel accuracy as the training metric | Cheap, readable during training. | mIoU should be the headline metric; pixel accuracy hides small-class failures. |
| Batch 4, 100 epochs, lr 1e-2 | Kaggle GPU memory limits; checkpoints every 20 epochs to survive session limits. | With more memory: larger crops, batch 8–16, a poly schedule and a lower backbone LR. |
| Day-only training data | Matches the realistic "labelled day, unlabelled night" setting. | If even a few hundred labelled night images exist, fine-tuning on them usually beats any translation trick. |

**The comparison you should be ready to draw:** our method changes the *input*. The papers in `papers/` change the *model* (DANNet: adversarial; DAFormer: self-training) or the *training schedule* (GCMA/DMAda: twilight curriculum). Ours is the simplest baseline in the family, which is exactly why it should be reported honestly.

### 6. Weak spots and honest answers

Raise these yourself before the interviewer finds them. "I found this after the project and here is the fix" scores far better than being caught.

1. **The printed "average IoU" is inflated.** The IoU script computes IoU per image, drops every class whose IoU is exactly 0 (meant to drop the ignored class, but it also drops classes the model completely missed), and averages over images. Classes the model fails on vanish from the average. Recomputed properly from the script's own class-wise numbers, DeepLabV3-4.8k is 0.325 / 0.163 / 0.164, not 0.571 / 0.377 / 0.402. *Answer:* "The standard is a dataset-wide confusion matrix and a mean over all 19 classes. Our standard mIoU is about 0.33 by day and 0.16 by night. The relative conclusions don't change."
2. **CycleGAN images are scored with night masks.** If CycleGAN shifts a boundary or hallucinates an object, the segmenter is penalised for CycleGAN's change. *Answer:* "This conflates translation errors with segmentation errors. A fix is a semantic-consistency check (CyCADA), or translating the labelled day set to night for training, where the labels stay exact."
3. **The CycleGAN training is not in the repo.** Know how the translated images were produced: which data, how many epochs, whether it was a pretrained model. If you don't know because a teammate did it, say so: "My part was X; CycleGAN was trained by a teammate on unpaired day/night images with the standard losses."
4. **`maunet_1000.ipynb` trains DeepLabV3, not the Attention U-Net.** It builds `deeplabv3_resnet101` and saves `deeplabV3.pth`. Its results (79.3 / 56.4 / 57.1) are a second DeepLabV3 run, which incidentally shows run-to-run variance of about ±1.5 points at night. The 1k U-Net numbers come from a 200-epoch checkpoint loaded in `retrained-maunet`. That notebook also contains a leftover cell that builds a DeepLabV3 for one epoch.
5. **Run-to-run noise is as big as the CycleGAN effect.** The two DeepLabV3-1k runs differ by 1.5 points at night, and the CycleGAN gain at 1k is 2.6. With one seed and 250 images, the gain is not clearly significant. *Answer:* "I'd need 3–5 seeds and a paired bootstrap over images to claim it."
6. **Test sets were used for every comparison.** There is no separate validation set for choosing epochs or variants, and no validation during training. Reported numbers are therefore slightly optimistic.
7. **Learning rate 1e-2 with Adam on a pretrained backbone, no schedule.** That is about 100× higher than typical fine-tuning and can damage the pretrained features. A `scheduler_counter` exists but no scheduler is used.
8. **DeepLabV3 head not replaced.** The model keeps its 21 output channels for 20 classes. It works (channel 20 is never a target, so it is pushed down), but it is untidy. The auxiliary head is unused. Inputs are not ImageNet-normalised.
9. **"Unknown" (class 19) is trained as a real class,** but ignored in evaluation. The standard is `ignore_index` in the loss, so the model doesn't waste capacity on unlabelled pixels. In addition, any mask colour not in the palette silently becomes class 0 (road), because the label matrix starts at zeros.
10. **Focal loss α = 0.25 does nothing useful.** A single scalar α in multi-class just scales the loss; only γ has an effect here.
11. **The classifier is weak and not wired in.** Night accuracy is 61%. There is no test set, only an 80/20 split. The resize is 256×266 (a typo). In the evaluation, every night image goes to CycleGAN, so the end-to-end pipeline with real routing errors was never measured. With 39% of night images misrouted, the real pipeline would gain even less.
12. **Overfitting and low absolute numbers.** Training accuracy is 95% vs day validation at 80–83%. There is no augmentation, and day mIoU of 0.33 is far below published Cityscapes models. Small data, short training and the hyperparameters above explain it.
13. **Rare classes at zero.** Rider, train, motorcycle and bicycle have 0 IoU everywhere. No resampling of rare classes.

**How to frame all of this in one sentence:** "The pipeline works and the measurement is real, but the gain is small, within run-to-run noise at 1k images and negative at 4.8k. If I redid it I'd fix the metric, add seeds, and try day→night translation of the training set or self-training instead."

**If you had two more weeks (a ready answer)**

1. Fix evaluation: a confusion-matrix mIoU over 19 classes, 3 seeds, and a bootstrap confidence interval.
2. Lower LR (1e-4 backbone, 1e-3 head), a poly schedule, ImageNet normalisation, random crop/scale/flip plus gamma/brightness jitter.
3. Translate the labelled *day* set to night with CycleGAN and train on day + fake-night.
4. Add self-training on unlabelled night images with confident pseudo-labels.
5. Wire in the classifier and measure end to end; compare with a brightness-threshold router.

### 7. Question bank with answers

Tagged by the company whose seniors faced that style of question. ML-heavy panels (Atlassian MLE, Apple, Qualcomm, MathWorks, Flipkart) go deep into sections A–D. Service and generalist panels (TCS, Oracle, Chubb, IDfy, SAP, Navi) stay at A and F.

#### A. Project basics

**Q1. Explain your project in one minute.** Use the 30-second pitch, then add the one result: "day 83%, night 61%, CycleGAN at most +2.6".

**Q2. Why is night-time segmentation hard?** Low light means low signal-to-noise. Sensor noise, motion blur from long exposure, glare and lens flare from point lights, colour casts from sodium lamps, and very dark regions with no visible texture. On top of that is domain shift: models trained on day images learn colour and texture cues that disappear at night. And labelled night data is scarce because annotation is hard.

**Q3. What was your contribution?** *(Fill in honestly. If you did the segmenters: "I trained and evaluated DeepLabV3 and the Attention U-Net, built the IoU evaluation and did the class-wise analysis." Don't claim CycleGAN if a teammate did it.)*

**Q4. What dataset did you use?** Cityscapes-style day street scenes with 19-class palette masks (1,000 and 4,779 training images) and 250 labelled night images for evaluation, plus their CycleGAN-translated versions. Be ready to name the night source (e.g. Dark Zurich / ACDC / NightCity) if you know it.

#### B. Segmentation and architectures (Atlassian MLE, Qualcomm, Apple)

**Q5. Semantic vs instance vs panoptic segmentation?** Semantic: a class per pixel, no object identity. Instance: separate masks per object, only for countable "things". Panoptic: both, with every pixel getting a class and things getting an instance id.

**Q6. Explain atrous convolution. Why not just use pooling?** A dilated kernel samples with gaps, so the receptive field grows with no extra parameters and no loss of resolution. Pooling grows the receptive field too, but throws away spatial detail that segmentation needs. Receptive field of a 3×3 kernel with dilation r is 2r+1.

**Q7. What is ASPP and why the global pooling branch?** Parallel atrous convs at rates 1 (as a 1×1), 6, 12 and 18, plus global average pooling, concatenated. Each rate captures context at a different scale. At large rates on small feature maps most taps hit padding, so the large-rate filters lose context. The global pooling branch restores scene-level context.

**Q8. Why do U-Nets use skip connections? Concatenate or add?** The decoder needs fine spatial detail lost during downsampling. Skips bring it back from the encoder. U-Net concatenates, which keeps both feature sets and lets later convolutions learn how to mix them. ResNet-style adds, which is cheaper and helps gradient flow but forces the same channel count.

**Q9. How does an attention gate work?** The gating signal g from the coarser decoder and the skip features x are each projected by a 1×1 conv, added, passed through ReLU, a 1×1 conv to one channel and a sigmoid. That gives a per-pixel weight in [0,1] that multiplies the skip features. It is additive attention over space and is learned end to end.

**Q10. Why did the from-scratch U-Net match the pretrained DeepLabV3?** Both are limited by the same things: little data, no augmentation, a high LR and the domain gap. The pretrained advantage shows mostly with tiny data. At 4.8k images U-Net's skips also help boundaries. And the night gap is a data problem, not a capacity one, so a bigger model doesn't fix it.

**Q11. Transposed convolution vs bilinear upsampling?** Transposed conv learns the upsampling but can produce checkerboard artefacts from uneven kernel overlap. Bilinear upsampling followed by a conv avoids them and has fewer parameters.

**Q12. What is the receptive field and why does it matter here?** The input area that affects one output pixel. Classifying a dark pixel as road needs context from far away (the road continues into the lit area), so a large receptive field helps more at night.

#### C. GANs and domain adaptation (Apple, Qualcomm, MathWorks)

**Q13. Explain CycleGAN's losses.** Two generators (G: night→day, F: day→night) and two discriminators. Adversarial loss makes G's output look like real day images. Cycle-consistency L1 loss (λ ≈ 10) forces F(G(x)) ≈ x so content is preserved. An optional identity loss keeps day images unchanged by G.

**Q14. Why is cycle consistency needed?** Without it, G could map every night image to the same realistic day image (mode collapse) and still fool the discriminator. Cycle consistency forces G to keep information about the input.

**Q15. Does cycle consistency guarantee the semantics are preserved?** No. G can hide the information needed to reconstruct x in invisible high-frequency patterns, and it can hallucinate or delete objects while the cycle still closes. CyCADA adds a semantic-consistency loss for this reason.

**Q16. Why did CycleGAN help so little?** (1) It fixes global appearance but invents texture in regions with no information, since black pixels have no detail to recover. (2) Artefacts become new noise the segmenter has never seen. (3) We score translated images with night masks, so any shift counts as error. (4) The segmenter's weakness is partly not appearance at all: rare and thin classes fail even by day.

**Q17. What is a PatchGAN discriminator?** A fully convolutional discriminator that outputs a grid of real/fake scores, each for one patch (70×70 in CycleGAN). It judges local texture and style with fewer parameters and works on any image size.

**Q18. What is mode collapse, and how do you detect it?** The generator produces a small set of outputs regardless of input. You see it as low diversity in samples, in FID/KID going up, and in a discriminator loss that oscillates.

**Q19. Other ways to do domain adaptation?** Feature-level adversarial (DANN with a gradient reversal layer, AdaptSegNet on output space), self-training with pseudo-labels (DAFormer, the WACV paper), entropy minimisation (ADVENT), AdaBN (recompute BatchNorm statistics on target data), twilight curricula (GCMA, DMAda), and plain augmentation with brightness, gamma and noise.

**Q20. How would you use CycleGAN better?** Translate the *labelled day* images to night and train on them. The labels stay exact and the segmenter learns night appearance directly. Add a semantic-consistency loss so translation can't change classes.

**Q21. What is the gradient reversal layer?** An identity in the forward pass that multiplies gradients by −λ in the backward pass. The feature extractor is pushed to *maximise* the domain classifier's loss, so its features become domain-invariant.

#### D. Losses, metrics, training (Atlassian MLE, Flipkart, MathWorks)

**Q22. Derive or explain focal loss. What do γ and α do?** FL = −α(1−p_t)^γ log p_t. γ down-weights easy, well-classified pixels (with γ = 2 and p_t = 0.9, weight 0.01). α balances positive and negative in the binary case. As a single scalar in multi-class it only scales the loss, which was the case in our code.

**Q23. Pixel accuracy vs mIoU: which and why?** mIoU. Pixel accuracy is dominated by road, sky and buildings: a model can score 80% and get every pole and person wrong. mIoU weights all classes equally and penalises both false positives and false negatives.

**Q24. How do you compute mIoU correctly?** Accumulate a C×C confusion matrix over the whole dataset, excluding ignore pixels. Per class, IoU = diagonal / (row sum + column sum − diagonal). Average over classes. Don't average per image and don't drop classes with zero IoU. (This is the bug in our script; say you found it.)

**Q25. Dice vs IoU?** Dice = 2TP / (2TP + FP + FN), IoU = TP / (TP + FP + FN). They are monotonically related (Dice = 2·IoU / (1 + IoU)) and rank models the same way. Dice loss is a smooth version used for training, common in medical segmentation.

**Q26. Your training accuracy is 95% and validation 80%. What do you do?** Augmentation (crop, scale, flip, colour and brightness jitter), weight decay, early stopping on a validation set, a lower LR with a schedule, and more data. Our own result shows that more data helped most.

**Q27. Why might lr 1e-2 with Adam be a problem?** On a pretrained network, large early updates destroy useful features (catastrophic forgetting of ImageNet features). Use a lower LR for the backbone than for the head, warmup, and a poly or cosine decay.

**Q28. BatchNorm with batch size 4?** Batch statistics are noisy with so few samples. Freeze backbone BN, use GroupNorm, or SyncBN across GPUs. At test time BN uses running statistics learned on day images, which is part of why night images break the model; AdaBN fixes that by recomputing them on night data.

**Q29. How do you handle class imbalance in segmentation?** Loss side: weighted CE, focal, Dice, Lovász, OHEM. Data side: rare-class sampling, copy-paste augmentation of rare objects, crops centred on rare classes. Evaluation side: report mIoU and class-wise IoU, not pixel accuracy.

**Q30. Is the CycleGAN gain significant?** Not clearly. Two DeepLabV3 runs at 1k differ by 1.5 points at night and the gain is 2.6, with one seed and 250 images. I'd run 3–5 seeds and a paired bootstrap over images, or a paired permutation test, before claiming it.

#### E. Classifier and pipeline (IDfy, Navi, SAP)

**Q31. Why a CNN for day/night? Wouldn't brightness do?** Mean brightness is a strong baseline and I should have compared it. A CNN can also use cues like lit street lamps, headlight glare or a dark sky with a lit road, which matters for dusk, tunnels and overexposed night shots.

**Q32. Your classifier gets 61% on night. What does that do to the pipeline?** About 39% of night images skip CycleGAN and go straight to the segmenter, so the real end-to-end gain would be even smaller than measured. Fixes are class weighting, a pretrained backbone, a calibrated threshold, or removing routing entirely.

**Q33. How would you deploy this in a car?** Latency matters: CycleGAN plus DeepLabV3-ResNet101 is too slow for real time at full resolution. I'd drop the translation step, train one robust lightweight model (BiSeNet / SegFormer-B0 / MobileNet-DeepLab) on day + augmented or adapted night data, quantise it to INT8, and run it with TensorRT. Qualcomm-style follow-up: quantisation-aware training and checking accuracy per class after quantisation.

**Q34. How would you monitor it in production?** Track the input brightness distribution and the model's confidence/entropy per frame. Sudden low confidence signals a domain shift. Log low-confidence frames for labelling.

#### F. Generic but likely (TCS, Oracle, Chubb)

**Q35. What was the hardest part?** Kaggle limits: training 100 epochs of DeepLabV3-ResNet101 needed checkpointing every 20 epochs and resuming across sessions, and handling optimizer state on resume. Then realising the numbers didn't support the original hypothesis and reporting them anyway.

**Q36. What would you do differently?** Fix the metric first, fix seeds and a validation set, then run experiments. Try day→night translation of the training set and self-training rather than test-time translation.

**Q37. What did you learn?** Measure first: the biggest effect came from data size, not the clever component. Pixel accuracy can hide failures, and evaluation code needs as much testing as model code.

### 8. HR angle, words to avoid, final checklist

**HR / behavioural stories this project gives you**

- *A result that didn't go your way:* "We expected CycleGAN to close the night gap. It recovered 2.6 points at best and lost points at 4.8k. Instead of hiding it, we reported it and found that more data mattered more. That taught me to test the hypothesis, not defend it."
- *Working under constraints:* Kaggle GPU session limits, so checkpoints every 20 epochs and resuming with optimizer state.
- *Reading research:* we read DANNet, DAFormer and the twilight-curriculum papers to position our baseline, so you can say where the field is and why.
- *Teamwork:* if this was a team project, say clearly who did CycleGAN, who did the segmenters and who did the classifier. Interviewers respect precise credit.

**Words to avoid and what to say instead**

| Avoid | Say instead | Why |
|---|---|---|
| "CycleGAN improves night segmentation" | "It gave up to +2.6 points at 1k images and was negative at 4.8k" | The numbers don't support a general claim. |
| "mIoU of 0.57" | "Standard mIoU 0.33 day, 0.16 night" | The 0.57 comes from a flawed averaging method. |
| "Solved night-time segmentation" | "Measured the day→night gap and tested a pixel-level baseline" | Overclaiming gets punished in follow-ups. |
| "Attention U-Net is better" | "It matched DeepLabV3 while training from scratch" | It was within 0.5 points, not better. |
| "End-to-end pipeline" | "Each stage built and evaluated; routing assumed oracle in evaluation" | The classifier was never wired into the evaluation. |
| "Accuracy" (alone) | "Pixel accuracy" or "mIoU" | Segmentation interviewers will ask which. |
| "Focal loss handles imbalance" | "Focal loss down-weights easy pixels; rare classes were still near zero" | Class-wise results show it didn't fix rare classes. |

**Final checklist (night before)**

Can I say the 30-second pitch without notes?

Do I know: day 83.0 / night 60.6 / CycleGAN 59.1 (DeepLabV3-4.8k) and the +2.6 at 1k?

Can I explain atrous convolution, ASPP and the attention gate on a whiteboard?

Can I write CycleGAN's three losses and say why cycle consistency doesn't guarantee semantics?

Can I write the focal-loss formula and explain γ and α?

Can I explain why mIoU beats pixel accuracy and how to compute it from a confusion matrix?

Do I volunteer the IoU-averaging bug and the night-mask reuse before being asked?

Do I know which part of the project was mine, and how CycleGAN was trained?

Do I have the "two more weeks" answer ready (section 6)?

Can I name one paper from `papers/` per family: DANNet (adversarial), DAFormer (self-training), DMAda/GCMA (twilight curriculum)?
