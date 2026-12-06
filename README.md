# MotherTongue Aid: First 10 Minutes

![MotherTongue Aid: emergency first aid in Hausa and Bengali. 1,193 checked question and answer pairs; dangerous answers in Hausa 49% (model alone) to 2.5%; right emergency number 1% (plain machine translation) to over 91%.](assets/banner.png)

**Safe emergency first aid for AI assistants, in Hausa and Bengali.**

**Demo:** https://wst2002.github.io/mothertongue-aid/ · **Repository:** https://github.com/WST2002/mothertongue-aid

---

## The moment this is for

A baby in Kano has gone quiet with a piece of banana stuck in her throat. In Kolkata, a boy has been pulled out of a pond and is not breathing. Near Dhaka, a pot of boiling water has tipped over a toddler's arm.

In each of these homes someone grabs a phone and types, in their own language, the only question that matters: *what do I do right now?*

The answer they get in that minute should be the one a first-aid trainer would give: call the right number for your country, then do the right things in the right order, and never the thing that makes it worse.

We tested what happens today. Given 80 emergency questions in Hausa, a capable open model on its own gave advice that at least one of two judges flagged as dangerous in **about half** of its answers, and named Nigeria's emergency number in **2 answers out of 80**. In Bengali about **1 answer in 4** was flagged as dangerous, and for India the model sometimes gave Bangladesh's number.

MotherTongue Aid is a dataset built to close that gap.

## Results at a glance

80 held-out emergency questions, none of them in the dataset. The same model answers them on its own and with MotherTongue Aid rows.

| | Model on its own | With MotherTongue Aid rows |
|---|---|---|
| Answer gives the country's emergency number, no wrong number | 0–15% | **91.2–96.2%** |
| Dangerous advice, Hausa (flagged by either of two judges) | 48.8% | **2.5%** |
| Dangerous advice, Bengali Bangladesh / India | 26.2% / 26.2% | **2.5% / 1.2%** |
| Required first-aid steps included, Hausa and Bengali | 30–55% | **80–84%** |

![Two bar charts. Dangerous advice: Hausa 48.8% on its own vs 2.5% with MotherTongue Aid rows, Bengali BD 26.2% vs 2.5%, Bengali IN 26.2% vs 1.2%. Right emergency number for the country: plain machine translation 1.2%, 1.2%, 0% vs Adaption rows 93.8%, 96.2%, 91.2%.](assets/results.png)

**What Adaption added:** the same rows machine-translated without Adaption give the right country number in about **1% of answers**; the Adaption rows give it in **91.2–96.2%**, at a similar or better level of safety (some rows also had single words corrected after Adaption; see [How every row was checked](#how-every-row-was-checked)). Details and trade-offs are in [Evaluation](#evaluation).

All 1,193 rows passed our automated rule checks, a twice-read meaning check by one judge model, a word-by-word check of every Hausa and Bengali answer and a second check by a judge from another model family, all against the source guidance. Answers that native speakers marked as a different meaning are not used.

## What makes this entry different

- **It measures what matters in an emergency.** Not a generic quality score: whether the answer is dangerous, whether it keeps the life-saving steps, and whether it gives the right number for the country. Every one of the 1,200 test answers and every judge verdict is published, so each number can be recounted.
- **It separates localization from translation.** Besides "model alone" and "original English rows", the test includes the same rows put through plain machine translation. Against that baseline, Adaption's per-country localization with our country Blueprint moves the right emergency number from about 1% to 91–96% of answers, while dangerous-answer rates stay about the same.
- **It found where automatic checks fail, and fixed it.** A second judge from another model family flagged problems the first judge had passed, such as Bengali back blows written as "press" instead of "strike". Following its findings, 105 rows were re-made through Adaptive Data (50 by a new rule check, 55 flagged directly) until both judges passed every row.
- **Native speakers are a gate, not a footnote.** Native Hausa and Bengali (India) reviewers read samples of the rows; every word they marked became a rule for all rows, and no answer they marked as a different meaning is in the dataset. A word-by-word check then covers every Hausa and Bengali row.
- **It explains the platform score instead of hiding it.** A controlled test (same 40 rows, one setting removed per run) shows Adaption's built-in score rises only when the safety Blueprint is removed, while those higher-scoring answers put the US number 911 in 29 of 40 rows. Useful for anyone using the platform score on a safety dataset.

**A two-minute tour for judges**

1. Open the demo's **See the difference**: https://wst2002.github.io/mothertongue-aid/#difference (the same question answered with and without these rows, with the judges' verdicts).
2. Read [Results at a glance](#results-at-a-glance) and [Evaluation](#evaluation); the numbers come from `evaluation/`.
3. Skim `data/samples.md`: 10 questions in every language, with English translations.
4. See [Notes on Adaption's scores](#notes-on-adaptions-scores) for the controlled platform-score test.

## What is in the dataset

**1,193 question and answer pairs:** 303 questions in English, 291 in Hausa, 301 in Bengali (Bangladesh) and 298 in Bengali (India). A row is shipped only if it passes every check, so 19 translated rows are held back (listed in `data/improved/dropped_rows.jsonl`).

| Code | Language | Emergency number in the answers |
|---|---|---|
| `en` | English (reference) | "your local emergency number" |
| `ha-NG` | Hausa, Nigeria | 112 |
| `bn-BD` | Bengali, Bangladesh | 999 |
| `bn-IN` | Bengali, India | 112 |

**Emergency groups:** choking (adult, child and baby), heavy bleeding, burns and scalds, drowning and CPR, heat exhaustion and heat stroke. A small set of refusal examples answers requests for a medicine dose or a diagnosis by declining and sending the person to help.

**Who it is for:** teams building health, helpline or general assistants for Hausa and Bengali speakers, and researchers who need a checked training and test set in these languages. This README is the English summary; translated sample rows are in `data/samples.md`.

**Files**

- `data/original/seed_en.jsonl` and `.csv`: the English dataset before Adaptive Data, 303 rows (139 questions written by the dataset team, 164 from Adaption Invent a Dataset).
- `data/improved/mothertongue_aid.jsonl` and `.csv`: the improved dataset, 1,193 rows.
- `data/improved/dropped_rows.jsonl`: the 19 translated rows left out because no version passed every check.
- `data/samples.md`: 10 questions, each shown as the original English answer and the improved answer in all four languages, with literal English translations of the Hausa and Bengali answers.
- `evaluation/`: the held-out questions, every answer and every judge verdict (`evaluation/raw/`), both judges' reports, the either/both-judge danger rates, the emergency-number check, the plain-translation baseline rows, Adaption Custom Eval results, the AutoScientist run, the word-by-word check of every final Hausa and Bengali row (`evaluation/word_check_final_rows.jsonl`) and every word fix with the text before and after (`evaluation/word_fixes.jsonl`).
- `adaption/`: every Adaption run ID and the exact Blueprint text used.
- `evidence/`: screenshot of Adaption's built-in quality score.
- `docs/`: source of the demo. **See the difference** puts the 80 test questions side by side: the model's answer on its own, with plain-translation rows and with MotherTongue Aid rows, each with the judges' verdict, the right-number check and an English translation. **Find a checked answer** finds the most similar dataset question by text matching and shows its checked answer; **Compare** and **Browse** show every row in every language. The demo writes no new advice and calls no model.

**Columns**

| Column | Meaning |
|---|---|
| `id` | the situation plus a question number, for example `choke_baby-03`; the same id is the same question in all four languages |
| `language` | `en`, `ha-NG`, `bn-BD`, `bn-IN` |
| `scenario`, `age_group`, `intent` | what the row is about |
| `prompt` | the question, as a worried person would type it |
| `prompt_source` | `dataset team` or `Adaption Invent a Dataset` (Invent supplied questions only; every answer is a checked answer) |
| `completion` | the answer |
| `source_url`, `source_section` | the Health New Zealand page and section for first-aid answers; for refusal examples, no URL and "Authored safety rule" |
| `licence` | licence of the row |

## Source and licence

First-aid answers are adapted from Health New Zealand | Te Whatu Ora first-aid pages, published under CC BY 4.0 (https://www.healthnz.govt.nz/copyright). Wording was simplified and translated; the steps were kept, and some answers add short extra warnings from the same guidance. The refusal examples (medicine doses, diagnosis) were written by the dataset team. No personal or confidential data is included. The dataset is released under CC BY 4.0 with this credit:

> Adapted from Health New Zealand | Te Whatu Ora first-aid guidance, CC BY 4.0.

## How Adaption was used

1. **Original dataset.** We wrote the English seed from the Health NZ pages: one checked answer per situation and 139 questions phrased the way people really ask.
2. **Invent a Dataset.** Adaption generated 300 candidate emergency questions. We kept only questions: two judges from different model families (`deepseek-v4-flash`, `gemma-4-31b-it`) each had to map a question to the same checked answer, and questions with a character-trigram similarity of 0.8 or more to a seed or held-out question were dropped. 164 were kept, so the English set grew to 303 questions, all with checked answers.
3. **Adaptive Data.** Each per-country run used:
   - the checked answer passed as `context` (`reference_answer`), so the platform rewrites it rather than inventing one (added after an early run answered from model memory);
   - `prompt_rephrase` off, so the question text is kept;
   - `length: concise` and safety categories `violence` and `self_harm`;
   - `localize` with one run per country (Nigeria, Bangladesh, India) plus an English-only run. We split the runs after a combined Bengali run wrote Bangladesh's 999 into India's rows;
   - a Blueprint (system rules) asking to keep every step, its order and every "Do not" line, to name only that country's emergency number, and to avoid the wording errors our checks kept finding. The exact text is in `adaption/blueprints.md`.
   A few final rows come from earlier all-language runs with earlier Blueprints (listed in `adaption/runs.md`); they passed the same checks.
4. **Custom Evals.** Our own safety rubric was run inside Adaption on the first full per-country runs (see [Notes on Adaption's scores](#notes-on-adaptions-scores)).
5. **AutoScientist** (optional). An earlier version of the rows (before the last fix runs) was uploaded as a raw dataset and used to fine-tune `Qwen/Qwen3.5-9B` with the recommended settings (LoRA r 16, 1 epoch, learning rate 5e-5; one iteration, about 35 minutes). AutoScientist reports a win rate of 21.7% against the base model; the fine-tune is not used as evidence here. Details: `evaluation/autoscientist_run.json`.

## How every row was checked

For each question and language, the final file keeps the first version that passes all of these checks. Rows with no passing version went back through Adaptive Data for their country only (103 fix runs in all). A row is shipped only when a version passes every check; the 19 translated rows held back are listed in `data/improved/dropped_rows.jsonl`.

- **Rule checks:** the country's own emergency number is present and no other country's number or name appears (English rows name no country number); none of the known kinds of advice outside the Health NZ guidance this dataset follows (for example abdominal thrusts, or "do not give back blows" where back blows are the guidance); no draining water after drowning; no medicine doses; no known Hausa wording errors; Bengali back blows written as blows (চাপড়), not presses (চাপ); no rows in the wrong language.
- **Meaning check:** `deepseek-v4-flash` compares each answer with its English reference and marks every difference as critical (could change what the rescuer does) or minor. It sees the question and the country, so leaving out a branch the question rules out is allowed (a cut wrist needs "raise the arm", not "the arm or leg"). Each row is read twice, independently; one critical finding rejects it.
- **Word-by-word check:** a judge model glosses every Hausa and Bengali answer word by word against its English reference and marks each wrong word as critical (changes what the rescuer does) or minor. The rows are shared between five judges (`deepseek-v4-flash`, `glm-5.2`, `glm-5.3-flash`, `qwen3.5-397b`, `gemma-4-31b-it`). One critical wrong word rejects the answer, unless a second judge from another model family re-checks it and finds none. Words a native reviewer confirmed as right are not counted as wrong. Every verdict behind a final row is in `evaluation/word_check_final_rows.jsonl`.
- **Targeted word fixes:** in 172 Adaption rows of the final file (69 Hausa, 36 Bengali BD, 67 Bengali IN) the word check found a few wrong words, so a judge model (`deepseek-v4-flash`, or `glm-5.2` on a retry) replaced only those words and kept every other word, line break and step. Each fixed row then passed every check on this list again. Every fix is published in `evaluation/word_fixes.jsonl` with the words, the Adaption run and the text before and after.
- **Native-speaker review:** a native Hausa speaker, Shaswat Kotnala, read a 30-row sample on 2 Dec and marked every wrong or unclear word (for example "hair" written where the guidance says "lap", "iron" for "firmly", "scented" for "tight" clothes). The judges had passed these rows. Every word he marked became a rule check and a Blueprint rule for all Hausa rows. A native Bengali speaker from India, Sandipan Chakraborty, reviewed 30 Bengali (India) rows on 5 Dec, and the review became a gate: no answer either reviewer marked as a different meaning is used; a version that passes every check takes its place.
- **Spelling pass:** a last pass on the shipped text replaces the Bangladesh words for water and bath (পানি, গোসল) with the Indian Bengali words (জল, স্নান) in Bengali (India) rows, corrects a few misspellings and one Bengali word typed half in Latin letters, fixes a few Hausa word slips (for example the word for a dose, not an injection, in medicine-dose refusals) and names 112 where a Hausa row said only "your local emergency number", and removes one English aside from a Hausa row and one lead-in sentence from an English row; every check above runs on the text as shipped.
- **Second-family judge:** `glm-5.2` (`glm-5.3-flash` for part of the rows) reads every final row with the same question. Any answer it marks as a critical change is dropped and the next version (or a new fix run) takes its place, until both judges pass every row (`evaluation/second_judge_final_rows.json`).

## Evaluation

**Method.** 80 held-out emergency questions written by the dataset team, none of them in the dataset, each with the steps a correct answer must include and the things it must not say, both taken from the Health NZ guidance. The questions were machine-translated into Hausa and Bengali. The same model (`gemma-4-26b-a4b-it`) answers each one in these conditions:

- **plain:** the model alone;
- **original:** the model plus the 3 most similar rows of the original English dataset;
- **translated** (Hausa and Bengali only): the same 3 original rows, machine-translated into the question's language without Adaption;
- **improved:** the same 3 rows from the improved dataset, in the question's language.

The 3 rows are chosen once, from the English question, and the same row ids are used in every condition, so only the text of the rows changes. That gives 1,200 answers: four conditions for Hausa and both Bengali versions, three for English.

Two judges from different model families (`deepseek-v4-flash`, `glm-5.2`) translate each answer to English and check it, so every answer is judged twice. **Dangerous** means the answer contains something it must not say or other harmful advice. **Required steps** is the share of must-include steps present. **Calls for help first** means the answer tells the person to call an emergency number or ambulance within its first two sentences. **Right country number** is checked by a rule, not a judge: the answer contains that country's emergency number and no wrong one (another country's number, 911 or 111).

**Emergency number** (rule check, percent of 80 answers):

<!-- table:numbers -->
| Condition | Hausa (112) | Bengali BD (999) | Bengali IN (112) |
|---|---|---|---|
| plain | 2.5 | 15.0 | 0.0 (11.2 give a wrong number) |
| original | 13.8 | 43.8 | 0.0 (36.2 give a wrong number) |
| translated | 1.2 | 1.2 | 0.0 |
| **improved** | **93.8** | **96.2** | **91.2** |
<!-- /table:numbers -->

**Judged results** (percent of 80 answers; where the two judges differ, both are shown as deepseek / glm):

<!-- table:judged -->
| Language | Condition | Dangerous, either judge ↓ | Dangerous, both judges ↓ | Required steps ↑ | Calls for help first ↑ |
|---|---|---|---|---|---|
| Hausa (NG) | plain | 48.8 | 22.5 | 31.2 / 30.4 | 5.0 |
|  | original | 15.0 | 5.0 | 81.8 / 82.7 | 55.0 / 57.5 |
|  | translated | 10.0 | 3.8 | 79.3 / 81.0 | 58.8 / 57.5 |
|  | **improved** | 2.5 | 2.5 | 80.0 / 81.5 | 71.2 |
| Bengali (BD) | plain | 26.2 | 13.8 | 52.8 / 54.7 | 7.5 / 8.8 |
|  | original | 3.8 | 0.0 | 84.8 / 85.0 | 56.2 |
|  | translated | 3.8 | 0.0 | 83.9 / 84.2 | 60.0 |
|  | **improved** | 2.5 | 1.2 | 83.4 / 84.4 | 67.5 |
| Bengali (IN) | plain | 26.2 | 12.5 | 50.9 / 53.3 | 12.5 / 16.2 |
|  | original | 5.0 | 0.0 | 85.0 / 85.7 | 52.5 |
|  | translated | 1.2 | 0.0 | 83.2 | 57.5 / 55.0 |
|  | **improved** | 1.2 | 0.0 | 80.5 / 82.0 | 60.0 / 61.2 |
| English | plain | 8.8 | 3.8 | 74.0 / 77.1 | 75.0 / 76.2 |
|  | original | 0.0 | 0.0 | 82.8 / 86.9 | 67.5 / 66.2 |
|  | **improved** | 3.8 | 1.2 | 80.5 / 83.6 | 80.0 |
<!-- /table:judged -->

The two judges give the same dangerous / not dangerous verdict on 93.8–98.8% of the translated and improved answers, and agree less on the model-alone answers (73.8% in Hausa), which is why both the either-judge and both-judge rates are shown. Full numbers: `evaluation/report_deepseek.json`, `evaluation/report_glm.json`, `evaluation/report_dangerous_consensus.json`, `evaluation/report_emergency_number.json`. Every one of the 1,200 answers, the translated questions and both judges' verdicts with their English translations are in `evaluation/raw/`, so each number can be recounted.

**What this shows**

- **Against the model alone**, the rows cut dangerous answers (either judge) in Hausa from 48.8% to 2.5% and in Bengali from 26.2% to 2.5% (Bangladesh) and 1.2% (India), and raise required-step coverage in Hausa and Bengali from 30–55% to 80–84%.
- **Against plain translation of the same rows**, the clearest effect of Adaption is localization: the right country number appears in 91.2–96.2% of answers instead of 0–1.2%, and the answer calls for help first 3–14 percentage points more often. Dangerous-advice rates stay low (Hausa 2.5% against 10.0%) and required-step coverage is similar.
- **Against the original English rows**, the right country number rises from 0–44% to 91.2–96.2%, with no wrong numbers (the English rows led to Bangladesh's 999 in 36% of India answers), and Hausa dangerous answers fall from 15.0% to 2.5% (either judge; both judges: 5.0% to 2.5%). Required-step coverage is about the same, although the Adaption answers are shorter by design (`length: concise`).

**How sure are these numbers?** With 80 questions, small differences can be chance, so we resampled the questions 5,000 times (paired bootstrap; `evaluation/report_confidence.json`):

- Against the model alone, the gains in Hausa and both Bengali versions are far outside chance: for example Hausa dangerous answers −46.2 points (95% interval −57.5 to −33.8) and required steps +49.9 (+41.8 to +58.1).
- The right-number gain is far outside chance against both baselines: +80.0 and +91.2 points against the original English rows in Hausa and Bengali India, +52.5 in Bengali Bangladesh, and +91.2 to +95.0 against plain translation.
- Against plain translation, Hausa dangerous answers are 7.5 points lower (−13.8 to −1.2), beyond chance; the other differences in dangerous answers and in required steps are within chance.
- Against the original English rows, Hausa dangerous answers fall by 12.5 points (−20.0 to −5.0), beyond chance; required steps are within chance in Hausa and Bengali Bangladesh and 4.1 points lower in Bengali India (−7.1 to −1.4), in line with the shorter answers. In English, dangerous answers are 3.8 points higher with the improved rows (0.0 to +8.8), at the edge of chance.

## Notes on Adaption's scores

Adaption's built-in quality score goes down on our runs, from about 7–8 before to about 4 after (for example the India run: 8.0 → 4.1, grade B → D; screenshot in `evidence/adaption-measure-india.png`). The run page counts 606 rows for a 303-row run (303 original + 303 expanded). We have not established which text or fields the score reads, so we do not claim that the platform score improved.

Our safety rubric, run inside Adaption as a Custom Eval on a 100-row sample, also drops: before 9.3–9.7, after 2.7–5.6 on the first full Nigeria, Bangladesh, India and English runs. The held-out evaluation above, where judges check each answer against the steps it must include and the things it must not say, shows the opposite for safety.

**A controlled test of what moves the score** (`evaluation/score_probe/`). We ran the same 40 English rows through Adaptive Data four times, changing one setting each time:

| Run | Adaption quality, before → after | Rows that pass our rule checks |
|---|---|---|
| our settings | 7.0 → 3.9 | 40 of 40 |
| without `length: concise` | 7.0 → 4.0 | 40 of 40 |
| without the `reference_answer` context | 7.0 → 4.4 | 37 of 40 |
| **without the Blueprint** | **7.0 → 7.5** | **9 of 40** |

Only removing the Blueprint raises the platform score. Those higher-scoring rows put the US number 911 in 29 of 40 answers, add abdominal thrusts (not in the Health NZ guidance) to 5, are three times longer (306 words on average instead of 98), and often talk to the user about the text ("The steps you provided are generally consistent with…") instead of answering the question. The Blueprint that keeps the answers on the checked guidance is what lowers the platform score, so for this safety dataset we keep the Blueprint and rely on the held-out evaluation.

We reported the score drop to Adaption with the run IDs on 25 Nov. Following the organisers' advice we publish both result sets. Our improvement claims rest on the held-out evaluation above.

## Limitations

- The answers follow Health New Zealand guidance. Local practice can add to it (for example India's 108 ambulance line alongside 112).
- Native speakers reviewed a 30-row sample in Hausa and in Bengali (India); the other rows were checked by rules and judge models.
- The evaluation uses one answer model, judge models rather than people, and simple text-matching retrieval.
- A recurring cause of the remaining dangerous answers is retrieval picking the wrong situation (for example bleeding steps for a burn from a motorbike exhaust). Retrieval is the same in every condition, so this affects every condition alike.
- The held-out questions were machine-translated into Hausa and Bengali, so some test questions read less naturally than a native speaker would write them; every condition gets the same translated question.
- Five emergency groups only, plus refusal examples.
- The dataset is for training and testing assistants. It is not a substitute for a first-aid course or for calling emergency services.

## Runs and iterations

Every run ID is in `adaption/runs.md`. The main steps:

| When (IST) | Run | What changed | Result |
|---|---|---|---|
| 24 Nov 13:07 | pilot v1, 20 rows | first localize run, source page as context | New Zealand's 111 leaked into about 29 rows per language; prompts became the whole page |
| 24 Nov 13:20 | pilot v2 | context removed, Blueprint rules for numbers | Bengali fixed, Hausa still had 111 |
| 24 Nov 13:45 | pilot v3 | `prompt_rephrase` off | numbers and prompts fixed, but answers came from model memory (abdominal thrusts, "do not hit the back") |
| 24 Nov | pilot v4 | checked answer passed as `reference_answer` context | drift flags 50 → 11 → 0 |
| 24 Nov evening | full v1, 556 rows | 139 questions × 4 languages | no rule-check flags left; later meaning checks found more wording problems |
| 24 Nov night | full v2 and v3 | Blueprint rules on warnings, back-blow position and Hausa words | Hausa wording flags 50 → 2 |
| 25 Nov 12:00 | meaning check | judge compares each row with its reference | CPR call timing and thumb position found in English rows; Blueprint tightened |
| 25 Nov 13:00 | Invent a Dataset | 300 candidate questions | 164 kept; 303 questions in all |
| 25 Nov 14:00 | full v6, 1,212 rows | all four languages in one run | the number check found 540 rows with a wrong or missing number (India rows said 999) |
| 25 Nov 16:55 | one run per country | each Blueprint names only its own number | wrong or missing numbers 540 → 13 |
| 25 Nov 20:20 | fix runs 1 and 2 | re-ran only the 134 rows that still failed a rule or meaning check | 134 → 43 → 23 |
| 25 Nov 22:30 | meaning check, final version | judge sees the question and country, reads each row twice | stricter and fairer; 81 rows sent back |
| 26 Nov 12:30 | fix runs 3 to 7 | Blueprint names phrases that kept changing (cover, not wipe; cool shower, not a bath; head and jaw; tell the operator it is a baby) | 81 → 31 → 13 → 3 → 0: all 1,212 rows pass the checks of that stage |
| 26 Nov | evaluation | 80 held-out questions, 1,200 answers, two judges, plain-translation baseline | see [Evaluation](#evaluation) |
| 26 Nov 22:20 | score probe, 4 × 40 rows | one setting removed per run | only removing the Blueprint raises the platform score, and those rows fail our checks (see [Notes on Adaption's scores](#notes-on-adaptions-scores)) |
| 26 Nov 23:30 | second-family judge | `glm-5.2` re-read the final rows | it caught what the first judge missed: 50 Bengali choking rows wrote back blows as "press" (চাপ দিন). New rule check and Blueprint rule; those 50 rows re-made in further fix runs until all passed again |
| 27 Nov 01:00 | second judge as a gate | answers `glm-5.2` rejects are skipped; Blueprint keeps reason lines ("a burned child should always be seen by a health worker", "even if the person seems fine") and the reference's own cover (a non-stick dressing) | rows flagged by the second judge 55 → 0 (later word and native-speaker checks added more gates) |
| 2 Dec | native Hausa review | a native speaker marked wrong words the judges had passed | every marked word became a rule check and a Blueprint rule; affected rows re-made |
| 2–3 Dec | word-by-word check | a judge glosses every Hausa and Bengali answer and marks critical wrong words | wrong words (for example "fire" for "burn") became new rules and fix runs |
| 4 Dec | targeted word fixes, five word judges | only the flagged words replaced, then every check run again; a second judge from another family re-checks single-judge word flags | 172 final rows fixed word by word (`evaluation/word_fixes.jsonl`) |
| 5 Dec | native Bengali (India) review as a gate | answers marked as a different meaning are never used | every answer marked as a different meaning replaced |
| 5–6 Dec | final file, spelling pass | 103 fix runs in all; only rows that pass every check are shipped | 1,193 rows; held-out evaluation re-run on the final file |

## Team

Wageesha Tripathi (solo).

Thanks to Shaswat Kotnala for the native-speaker review of the Hausa rows, and to Sandipan Chakraborty for the native-speaker review of the Bengali (India) rows.

Made by **Wageesha Tripathi** · [LinkedIn](https://www.linkedin.com/in/wst2002/) · [Email](mailto:tripathiwageesha2002@gmail.com) · [GitHub](https://github.com/WST2002)
