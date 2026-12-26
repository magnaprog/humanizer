# Counts of each pattern by model

December 26, 2026. Version 4.0.0 cut the skill from 26 patterns to 13. We had tested that version only as a whole, on drafts that held few of the words on the old list, with one model as the editor. This page checks 17 of the 26 patterns of version 3.4.9 against nine models. The other nine cannot be judged from the available texts. Most of the rules that were removed or shortened catch a strong habit of at least one model. Version 4.1.0 therefore brings back every rule of 3.4.9.

## Method

The texts are Graphite's [public article data](https://graphite.io/five-percent/research/ai-tells): human web pages from before ChatGPT and articles on the same topics by nine models. We used the 1,432 topics on which every text has at least 250 words, about 0.95 to 1.4 million words for each source. Fixed search rules counted each pattern. The table gives the human rate per 1,000 words and, for each model, how many times that rate it reaches. Bold marks twice the human rate or more.

| Pattern | What was counted | Human rate | GPT-4.1 | GPT-5 | GPT-5.6 Sol | GPT-6 Astra | Claude Opus 4 | Claude Opus 4.6 | Claude Opus 5 | Gemini 2.5 Pro | Gemini 3.1 Pro |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | rather than | 0.12 | **3.6** | **4.6** | **11.8** | **20.2** | **10.4** | **7.8** | **17.9** | 1.5 | **3.8** |
| 1 | "X, not Y" | 0.11 | **2.1** | **5.1** | 1.4 | **6.3** | 1.4 | 1.6 | **4.8** | **2.6** | 0.7 |
| 1 | "isn't X. It's Y" | 0.07 | **4.8** | **6.4** | **4.0** | **6.3** | **3.2** | **8.7** | **10.2** | **10.7** | **3.0** |
| 1 | not just, only, merely, simply | 0.26 | **6.5** | 1.9 | 1.8 | **3.3** | **2.7** | **3.2** | 1.3 | **3.8** | **2.3** |
| 3 | the real question, at its core, the heart of, the power of | 0.06 | **9.1** | **3.2** | 1.0 | 1.4 | **8.3** | **5.6** | **2.5** | **10.1** | **7.8** |
| 4 | this matters | 0.01 | **2.6** | **11.9** | **3.3** | **15.3** | 1.8 | **8.3** | **18.2** | 1.4 | 1.2 |
| 4 | let's, here's how, in today's, honestly | 0.27 | **2.1** | 1.3 | 0.1 | 0.2 | 1.1 | 1.2 | 1.9 | 1.7 | 0.5 |
| 5 | to be clear, some might say, a common mistake | 0.04 | 1.0 | 0.3 | 0.3 | 0.2 | 0.5 | 1.6 | 1.0 | 1.2 | **2.2** |
| 6 | three joined items | 6.03 | **2.5** | **3.0** | **3.1** | **2.3** | 1.6 | 1.8 | **2.1** | 1.6 | 1.4 |
| 8 | em dash | 2.51 | **3.1** | **2.6** | 0.1 | 0.1 | 0.6 | 0.1 | 1.2 | 0.6 | 0.0 |
| 9 | may, might, could, often, usually, generally | 3.72 | 1.1 | 1.0 | **2.8** | 1.8 | 1.7 | 1.2 | 1.1 | 1.1 | 0.9 |
| 10 | hyphenated pairs | 10.04 | 1.1 | 1.3 | 0.7 | 0.6 | 0.9 | 0.8 | 0.8 | 1.0 | 0.5 |
| 11 | passive | 5.89 | 0.9 | 0.7 | 1.2 | 0.7 | 0.5 | 1.0 | 1.0 | 1.1 | 1.0 |
| 12 | the 25 words of the old list | 1.00 | **4.9** | **2.4** | 1.5 | 1.5 | **4.9** | **2.3** | 1.2 | **4.3** | **3.8** |
| 13 | testament, pivotal, enduring, legacy, milestone, transformative | 0.15 | **7.7** | **2.5** | 1.6 | 1.6 | **6.0** | **3.3** | 1.3 | **6.3** | **5.9** |
| 14 | associated with, linked to, connected to, related to | 0.20 | 1.2 | 1.4 | **3.4** | **2.9** | 1.2 | 1.6 | 1.3 | 1.3 | 1.2 |
| 15 | a trailing -ing phrase with a common verb | 0.39 | **7.0** | **3.0** | **3.3** | **3.7** | **8.5** | **4.2** | 1.9 | **7.5** | **5.6** |
| 16 | seamless, profound, stunning, elevate, unlock, commitment to | 0.37 | **6.1** | **2.0** | 0.9 | 0.8 | **4.2** | **2.9** | 1.0 | **6.3** | **6.0** |
| 17 | experts say, studies show, research suggests | 0.06 | 1.6 | 0.6 | 0.7 | 0.5 | 1.7 | 2.0 | 1.0 | 0.8 | 0.9 |
| 18 | serves as, stands as, acts as | 0.10 | **4.7** | 1.7 | 1.9 | 1.4 | **8.1** | **4.8** | **2.2** | **5.1** | **6.8** |
| 18 | boasts, features, offers, represents, marks | 0.60 | **2.4** | 1.7 | **2.3** | **2.5** | **4.1** | **2.1** | 1.3 | 1.6 | 1.9 |
| 27 | nouns made from verbs or adjectives (-tion, -ment, -ness, -ity) | 26.89 | 1.8 | 1.6 | **2.0** | **2.1** | **2.3** | 1.5 | 1.4 | 1.4 | 1.4 |

Pattern 7 was counted as the share of sentences that begin with the same word as the sentence before: 5.4% for people and 1.5 to 5.0% for the models.

Single words differ even more. Values are times the human rate, and only words with at least 20 uses count:

- **GPT-4.1** uses 22 of the 25 words on the old list at least twice as often as people do: underscore 42, tapestry 35, enduring 17, testament 15, pivotal 14, robust 12, delve 11, vibrant 9, crucial 8.
- **Claude Opus 4** does so with 18: tapestry 24, underscore 23, crucial 16, valuable 9, "align with" 8, testament 7, showcase 6, enhance 6.
- **Gemini 2.5 Pro** does so with 21: tapestry 29, underscore 21, testament 19, meticulous 13, crucial 12, enduring 10, vibrant 9, intricate 9.
- **Gemini 3.1 Pro** does so with 19: underscore 25, meticulous 12, enduring 12, testament 12, intricate 10, vibrant 10, crucial 9, robust 7, landscape 6. Others are furthermore 26, profound 26, deeply 21, ensures 17, seamless 13, ultimately 9, and comprehensive 8.
- **GPT-5.6 Sol** favors practical 28, deliberate 17, meaningful 14, substantial 11, reliable 9, valuable 9, generally 4.5, and may 4.
- **GPT-6 Astra** favors practical 35, deliberate 22, underscore 19, substantial 18, thoughtful 17, meaningful 14, and approach 8.
- **Claude Opus 5** does so with only 5. It favors genuinely 56, genuine 41, quietly 39, deliberate 35, practical 20, and substantial 10.

Patterns 28 and 29 rest on these counts. The first four rows are per 1,000 words, the others are shares of all sentences in paragraphs.

| What was counted | Human | GPT-4.1 | GPT-5 | GPT-5.6 Sol | GPT-6 Astra | Claude Opus 4 | Claude Opus 4.6 | Claude Opus 5 | Gemini 2.5 Pro | Gemini 3.1 Pro |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Contractions | 9.4 | 5.5 | 4.1 | 0.0 | 0.2 | 5.0 | 0.0 | 5.6 | 6.5 | 0.0 |
| Parentheses | 5.1 | 2.2 | 2.4 | 0.1 | 0.1 | 0.5 | 0.1 | 0.3 | 1.9 | 0.0 |
| I, we, my, our, me, us | 13.1 | 1.2 | 1.5 | 0.5 | 0.5 | 1.9 | 0.7 | 1.3 | 3.6 | 2.5 |
| "There is," "there are," and their past forms | 0.96 | 0.25 | 0.22 | 0.21 | 0.24 | 0.07 | 0.83 | 0.66 | 0.35 | 0.66 |
| Sentences of 35 words or more | 6.3% | 2.1% | 1.7% | 0.2% | 0.2% | 1.1% | 2.5% | 3.3% | 2.1% | 2.0% |
| Sentences of 8 words or fewer | 18% | 6% | 14% | 11% | 13% | 5% | 10% | 20% | 9% | 6% |
| Sentences that begin with So or But | 2.1% | 0.7% | 0.4% | 0.1% | 0.3% | 0.2% | 1.3% | 1.0% | 1.1% | 0.4% |

## What this changes

- **Thirteen of the 26 old patterns** (1, 3, 4, 5, 6, 8, 9, 12, 13, 14, 15, 16, and 18) reach twice the human rate in at least one of the nine models. Which ones do depends on the model. No model shows them all, so a rule that looks useless on one model can be the most useful one on the next.
- **The word list** was dropped as out of date. That was wrong. Six of the nine models use its words 2.3 to 4.9 times as often as people do, and Gemini 3.1 Pro is a current model.
- **Hedges** were on the 4.0.0 list of things to leave alone. That was wrong for GPT-5.6 Sol, which uses such words 2.8 times as often as people do.
- **Dashes** show how fast a habit can change. GPT-4.1 and GPT-5 use 3.1 and 2.6 times as many as people do, and GPT-5.6 Sol a tenth.
- **Patterns 7, 10, 11, and 17** stay below twice the human rate in all nine models (Claude Opus 4.6 comes closest, with 1.97 for pattern 17). They remain in the skill, because they also improve text by people and because other models or other kinds of text may need them. Pattern 7 now says that people do the same, so that a repeated opening alone is no reason to edit.
- **Patterns 2 and 19 to 26** cannot be judged from these texts. The articles were written to one prompt, mostly without Markdown and without any chat around them. Editors report these habits in chat answers and in documents pasted from a chat ([Wikipedia](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)). They stay.

## Test of version 4.1.0

A second agent first compared version 3.4.9 with a draft of 4.1.0, rule by rule. Every old rule was in place. But 13 added sentences narrowed an old rule, for example by protecting every hedge or all markup. We reworded them. Then Claude Opus 5.6 edited the same texts with versions 3.4.9, 4.0.0, and 4.1.0, each text in a fresh session, and fixed search rules counted the result.

**Sixteen model drafts from the test of 4.0.0.** We had read these drafts before we wrote 4.1.0, so this is not a fresh confirmation. Rates are per 1,000 words unless the row says otherwise.

| Measure | Drafts | 3.4.9 | 4.0.0 | 4.1.0 | People |
|---|---:|---:|---:|---:|---:|
| Stock contrasts | 3.1 | 1.4 | 0.7 | 0.5 | 0.7 |
| Trailing -ing phrases | 2.7 | 0.7 | 1.2 | 0.5 | 1.1 |
| Nouns for actions | 34.7 | 32.0 | 29.7 | 29.0 | 19.0 |
| Sets of three | 7.1 | 8.4 | 7.4 | 7.6 | 2.9 |
| Sentences of 35 words or more | 0.4% | 2.2% | 2.8% | 2.6% | 5.5% |
| Contractions | 1.3 | 3.1 | 10.1 | 10.9 | 12.1 |
| Facts flagged as changed or lost, of 388 | | 23 | 14 | 19 | |

No version removes the sets of three, and all of them leave more nouns for actions than people use.

**Sixteen human articles.** The median share of words changed was 20% with 3.4.9, 7% with 4.0.0, and 11% with 4.1.0. Version 4.1.0 still changed 46% of one article.

**Sixteen new model drafts, chosen because they are full of the phrases that 4.0.0 had dropped,** four each from the four newest models. The drafts held 148 such phrases. After the edit, 76 were left with 3.4.9, 82 with 4.0.0, and 78 with 4.1.0. Most of what remains is topic words such as "API key" and "legacy". A second session flagged 35, 29, and 36 of 384 facts as changed or lost. Many of these are praise that the skill is meant to cut, such as "stunning".

Three other models edited eight of these drafts, which hold 87 such phrases. The two open-weight models did so twice. The table gives the phrases that were left:

| Editor | 3.4.9 | 4.0.0 | 4.1.0 |
|---|---:|---:|---:|
| Claude Opus 5.6 | 56 | 61 | 61 |
| GPT-6.3 Astra (a draft of 4.1.0) | 51 | 55 | 53 |
| Gemma 4 12B, two runs | 57, 62 | 68, 61 | 62, 63 |
| gpt-oss-20b, two runs | 73, 67 | 71, 69 | 72, 73 |

In the first run, Gemma left more phrases with 4.0.0 than with 3.4.9. The second run did not repeat that. gpt-oss-20b also put 5 to 13 long dashes into drafts that had none, in spite of pattern 8. We did not check the facts in the edits by these three models.

In both sets, the differences in flagged facts between 4.1.0 and the other two versions are within chance (the 95% intervals include zero). With each of the four editors, the three versions leave about the same number of phrases. So we found no clear harm from the shorter version 4.0.0. That does not justify the removal. Four editors are not all editors, and the tables above show how much models differ.

## Limits

All counted texts are English web articles, with one prompt for each model. Graphite is a marketing agency, and its study is not peer reviewed. Rates of rare phrases rest on few uses. Other model families, chat answers, and scientific papers were not counted. Only four models were tested as editors, and none of them was a Gemini or Grok model. Two runs of the same model and version differ by up to 7 of the 87 phrases, so small differences between versions mean little. A language model wrote the search rules, ran the test, and wrote this page. No human reader has judged the rewrites.

## Rule for later changes

A rule leaves the skill only if a check shows that it does harm, and the check must cover several models and the kind of text that the rule is about. That one model or one data set lacks a habit is no reason to delete the rule.
