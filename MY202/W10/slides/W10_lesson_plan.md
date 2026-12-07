# MY202 · Lab 10 — Finding themes in text: similarity and topics

Lesson plan and slide outline, based on the student workbook and solutions of 2 December 2026: `W10/notebooksanddata/my202-10-lab-student.qmd` (370 lines; **all line numbers on the slides and in this plan refer to this file**). The workbook mixes given chunks (everything except one) with one thing students write: the document-feature matrix (lines 68–78, the same pipe as Lab 9). The rest is reading and interpreting: the LSA loadings (131), the most similar pair (247), the topic words (275), the effect plot (321) and the choice of *K* (366).

The data are the same `NHS-reviews.csv` as Lab 9. The download held it next to the notebooks; the notebook reads `data/NHS-reviews.csv`, so a `data/` subfolder was made (git-ignored, like the whole folder). Rendering takes about 30 seconds (topic models ~5 s, `searchK` ~16 s; nothing is cached).

**Packages.** New this week: `quanteda.textmodels` (LSA), `stm` and `tidystm`. `stm` and `quanteda.textmodels` were installed from CRAN on the machine this deck was built on; `tidystm` from GitHub (`remotes::install_github("mikajoh/tidystm")`). Check all three are in the Nuvolos image.

## Lesson plan

**Format:** 90-minute computer lab. Each part runs **concept** (a hand-sized example, built up click by click) → **run together** → **your turn** (pairs, a timer, then answers on the notebook's own plots). Four your-turns: A rebuild the DFM, B name the LSA dimensions, C name the topics, D choose *K*.

| Time | Block | Mode | Notebook lines |
|---|---|---|---|
| 0:00–0:03 | Welcome, overview, run the library chunk | Whole class | 39–53 |
| 0:03–0:07 | **Which reviews belong together?** (café, no labels) | Concept | |
| 0:07–0:15 | **Your turn A** (5 min) + answers (3) | Pairs | 55–80 |
| 0:15–0:31 | **Counts or proportions?** (3) · **No shared words, same theme** (2) · **How LSA does it** (3) · **LSA in code** (3) · **A dimension is a scale** (3) · **Reading a dimension** (2) | Concept, then run | 82–129 |
| 0:31–0:42 | **Your turn B** (7 min) + answers (4) | Pairs | 110–167 |
| 0:42–0:49 | **Cosine similarity** (3) · **The most similar pair** (4) | Concept, then run | 169–249 |
| 0:49–0:59 | **LSA places reviews, it does not say what they are about** (3) · **A review is a mix of topics** (3) · **Fitting a topic model, and FREX** (4) | Concept, then run | 251–273 |
| 0:59–1:08 | **Your turn C** (6 min) + answers (3) | Pairs | 263–279 |
| 1:08–1:17 | **Topics that depend on a column** (3) · **effects plot** (4) · **MCQ** (2) | Concept, then run | 281–325 |
| 1:17–1:27 | **How many topics?** (3) · **Your turn D** (4) + answers (3) | Concept, pairs | 327–370 |
| 1:27–1:30 | Summary, exit question (2) · feedback (1) | Whole class | |

**Will it fit?** 90 minutes planned, **no spare**. Checkpoints: your turn A starts by 0:07, Part II by 0:15, your turn B by 0:31, Part III by 0:49, your turn C by 0:59, "how many topics" by 1:17. **If behind, skip in this order:** (1) the MCQ, 2 min; (2) the bridge slide "LSA places reviews", 3 (say its one sentence); (3) "counts or proportions", 3 (say its one sentence on the LSA slide); (4) the "how many topics" concept slide, 3 (go straight to your turn D); (5) shorten your turns B and C by 2 each. Do not cut the three picture slides of Part II (how LSA does it, a dimension is a scale, cosine): the exercises depend on them. **Start `searchK()` on Nuvolos early:** it may take minutes there.

**Every idea is a picture that builds.** No concept is only stated. Each one gets a picture that is built up one click at a time, and each click adds one thing:

| Idea | The picture, click by click |
|---|---|
| Proportions, not counts | "staff" as a count in two reviews → as a share → every review: length against a dimension's score, raw counts (r 0.99) beside proportions (0.42) |
| What LSA does | a table of eight tiny made-up reviews → coloured by which words keep company → the same reviews as points on two new dimensions (similarity of reviews 1 and 2: 0 → 1) |
| What a dimension is | the words of dimension 2 on a line by loading → a real review that uses words from one end → one that uses the other |
| Cosine similarity | three made-up reviews as dots → as arrows → the distances between tips (C nearer) → the angles (B nearer). A = (4, 1), B = (8, 4), C = (1, 4): the arrows of A and B are 13° apart, so they do not overlap |
| Why LSA is not enough (the bridge into Part III) | dimension 2 with the phoning-only and jab-only reviews at its ends → a real review about both lands in the middle (−0.04), next to one about neither (0.00) → what we want instead: a share per theme (booking 36%, phoning 18%, jabs 16%) |
| A review is a mix | one real review → its words coloured by topic → the two topics as weighted word lists → the review's mix as bars |
| FREX | two topics by their most probable words → the words they share → where "phone" and "told" sit across topics → the same topics by FREX |
| The effect of a column | the ten topic names (predict) → average share in negative reviews → add positive reviews, the gap as a line → the gap with its confidence interval |
| The `searchK` statistics | exclusivity (the phone/told picture) → coherence (how often a topic's top five words turn up together: 39% against 16%) → fit → the trade-off |

**Running examples**

- *The café* (opening). Six made-up reviews, no labels: coffee, service, waiting. "The staff were friendly and kind" and "Our waiter was polite and quick" share no word after cleaning (checked in the deck).
- *A pair with no shared word* (reviews 1011 and 1607). TF-IDF cosine 0.00, LSA cosine 0.90.
- *Eight toy reviews* ("staff friendly", "team helpful", … "call wait hold"): a real LSA with two dimensions; reviews 1 and 2 go from cosine 0 to 1. The two singular values are equal, so the picture's orientation is arbitrary; the deck flips signs so that the staff family points up.
- *A review about both* (review 1668, "Was fine for flu jab but in general can never get through …"): dimension 2 score −0.04, beside review 1023 (a smear test, 0.00); the topic model gives it booking 36%, phoning 18%, jabs 16%.
- *Three arrows* A (4, 1), B (8, 4), C (1, 4): distance A–B 5.00, A–C 4.24; cosine 0.98 and 0.47.
- *One mixed review* (review 1155, "Terrible … can take 2 weeks to get a repeat prescription"): 49% topic 4 (booking), 33% topic 2 (prescriptions and the website).
- *Ten topics* (`K = 10`, deterministic, no seed needed), our names: 1 consultations and results, 2 prescriptions and the website, 3 praise for the staff, 4 booking appointments, 5 blood tests, 6 flu and Covid jabs, 7 family and the team, 8 phoning the practice, 9 the vaccination process, 10 friendly advice. The deck checks that the top words still match these names.

Every claim on the slides about the data is checked with `stopifnot()` in the deck's setup (the 1,986 × 1,033 table, no shared word in the pair, LSA signs of the loadings, the effects' ranking and their match to the raw group means, the shape of the `searchK` curves), so a changed file or package version fails the render instead of showing a wrong reading.

**Learning objectives.** The notebook lists four. By the end, students can:

1. Build a document-feature matrix with quanteda (slide 5)
2. Say why TF-IDF uses proportions, and what LSA does to a TF-IDF table (slides 7–10)
3. Read an LSA dimension as a contrast between two sets of words (slides 11–14)
4. Compute and interpret cosine similarity, and say what a high score does not show (slides 15–16)
5. Fit a topic model, name its topics from their FREX words, and read a topic as a list of words and a review as a mix (slides 18–22)
6. Read the effect of a covariate on topic prevalence (slides 23–25)
7. Weigh the four `searchK` statistics to choose *K* (slides 26–28)

**Before class**

- Check on Nuvolos that the workspace has the workbook and `data/NHS-reviews.csv`, and that the library chunk (lines 39–53) runs, including `tidystm`.
- Time `stm()` and `searchK()` on Nuvolos (the notebook says "a few minutes").
- Render once (`quarto render W10/slides/W10-lab-slides.qmd` from `MY202/`).

**For fast finishers:** dimensions 6–10 of the loadings table (`1:5` → `6:10`, line 113); `findThoughts(nhs_tm, texts = nhs_reviews$review_text, topics = 4, n = 2)`; refit with `K = 12` and compare the topics.

**Fix before release** (the workbook of 2 December)

- **The title says "Week 08 - Student Solutions"** (line 2).
- **`quanteda.textmodels` is missing from the install chunk** (lines 24–28) and the text says "two new packages": there are three (`stm`, `tidystm`, `quanteda.textmodels`).
- **Line 331 says "K (3 to 20)"**; the code runs `seq(4, 20, 4)`, so 4, 8, 12, 16, 20.
- **Line 259 refers to a "bonus section"**; it is the last section, and not marked as a bonus.
- **The model uses K = 10, the solution to the last question says about 12.** Fine, but say it.
- **`estimateEffect()` is random** (no seed): the estimates vary slightly between runs. The deck sets a seed and quotes rounded values.
- **Signs of LSA dimensions are arbitrary**; a student's table can be the mirror image of the slides'.
- **Semantic coherence has a small uptick at K = 20**; the solution text says "falls steadily".

**Key numbers**

*LSA.* With raw counts, the dimension most related to review length has |r| 0.99; with proportions 0.42. Median cosine similarity 0.18; 1 pair in 100 is above 0.90; the most similar pair scores 0.997 (reviews 219 and 1882) out of 1,971,105 pairs.

*Topics.* Effects, positive minus negative: topic 3 +0.20, 6 +0.11, 10 +0.09, 1 +0.07, 9 +0.07, 7 ≈ 0, 5 −0.05, 2 −0.08, 4 −0.20, 8 −0.22 (rounded; varies with the simulation).

*`searchK`* (K = 4, 8, 12, 16, 20): exclusivity 8.81, 9.22, 9.42, 9.52, 9.49; semantic coherence −77, −87, −92, −97, −96; lower bound −352,880 to −345,938 (steps shrink); residual 1.77 to 1.46 (above 1 throughout).

---

## Slides

31 slides. Every slide was checked at 16:9 (1200 × 675) in headless Chrome, and the picture slides at **each click state**: content stays above the footer and no labels or arrows overlap. The deck's rule: a slide never shows an answer before the room has been asked for it, and no idea is only stated. The script is in the speaker notes (press `S`). The tracker bar reads: No labels · I Rebuild the table · II Which are alike? · III Themes · Wrap-up.

- **1 Title · 2 Lab overview**
- **3 Which reviews belong together?** six café reviews with no labels; clicks: the themes, the words boxed, "staff"/"waiter", no labels given.
- **4 Your turn A** (55–80, 5 min) · **5 Answers A**
- **6 Divider · 7 Counts or proportions?** · **8 No shared words, same theme** · **9 How LSA does it: words that keep company** (toy table) · **10 Latent semantic analysis, in code** · **11 A dimension is a scale** · **12 Reading a dimension** (the table)
- **13 Your turn B** (110–167, 7 min) · **14 Answers B** names and scatter plot
- **15 Cosine similarity: the angle, not the distance** (four steps) · **16 The most similar pair**
- **17 Divider · 18 LSA places reviews. It does not say what they are about** (the bridge) · **19 A review is a mix of topics** · **20 Fitting a topic model, and FREX**
- **21 Your turn C** (6 min) · **22 Answers C** ten topics and names
- **23 Topics that depend on a column** · **24 Which topics are more common in negative reviews?** · **25 Class discussion: read one coefficient** (MCQ)
- **26 How many topics?** · **27 Your turn D** (4 min) · **28 Answers D**
- **29 Summary** · **30 Further reading** · **31 Feedback**
