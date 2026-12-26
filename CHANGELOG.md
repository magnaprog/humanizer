# Changelog

## 4.1.0

- Bring back every rule, watched phrase, and example of 3.4.9 word for word. Version 4.0.0 had cut 26 patterns to 13 after testing only the whole skill. [Counts for nine models](docs/patterns-by-model-20261226.md) show that 13 of the 26 patterns reach twice the human rate in at least one model, and that the models differ. GPT-4.1 uses 22 of the 25 listed "AI words" at least twice as often as people do, Gemini 3.1 Pro 19, and Claude Opus 5 only 5.
- Keep the additions of 4.0.0: protection rules first, editing of marked passages only, a comparison in both directions, newer forms of contrast, announced importance, and the patterns for noun-heavy sentences, even rhythm, and a stiff voice.
- Correct the list of things to leave alone. GPT-5.6 Sol uses may, often, and generally far more often than people do, so hedges are no longer on it.
- Reword 13 added sentences that narrowed an old rule, for example "keep every claim" (now "every material claim") and "keep the writer's dashes" (removed).
- Return a draft, a short review, and a final rewrite for pasted text again.
- Move the rules for papers and audits back into `SKILL.md`, so that no agent can miss them, and remove `references/papers-and-docs.md`.
- Raise the cap for `SKILL.md` to 6,500 words, and let a rule go only when a check over several models shows that it does harm.

## 4.0.0

- Rebuild the pattern list on published measurements. It goes from 26 patterns to 13 and adds noun-heavy sentences, even rhythm, approving words, and a stiff voice. The [evidence page](docs/evidence-20261225.md) names the source for each pattern.
- Drop the rules against repeated openings, the passive voice, "in order to", hyphens, and curly quotes. People use these about as often as models do, or more often, so removing them gained nothing.
- Put protection of the source first, and end every edit with a comparison in both directions: what it added, and what it lost.
- Return one finished text for pasted input. The earlier default printed a draft, a review, and a final version.
- Allow an unchanged return when nothing needs an edit.
- Move the rules for papers, manuals, figures, and audits into `references/papers-and-docs.md`, which the skill reads for those texts.
- Cap `SKILL.md` at 1,800 words.

## 3.4.9

- Review quantitative passages against their exhibits and record section-level decisions when requested. Recheck numerical claims in the abstract for standalone interpretation.

## 3.4.8

- In standalone methods, describe the current experiment and retain chronology that affects interpretation. Give actual evaluation counts and units when “budget” would imply only an allowance.

## 3.4.7

- Check a requested terminology list against source and rendered exhibits. Preserve technical roles, units, and necessary qualifications.
- Review compound headings, serial lists, and sentence connections against the author’s brief and the argument.

## 3.4.6

- Resolve voice against the author’s applicable brief before following the draft as a sample. Recheck the requested scope, including captions, and distinguish authorial pronouns from symbols and names.

## 3.4.5

- Distinguish the part of a cited method that transfers from a claim that needs separate evidence, especially when a study changes several ingredients together.
- Check which conditions a figure shows and what a highlighted table ranking compares, including ties at displayed precision.

## 3.4.4

- Explain comparisons with enough quantitative evidence to judge them. Keep exceptions that change the conclusion.
- Check ambiguous modifiers, scientific notation and displayed zeroes in context. Read captions, legends and accompanying instructions against the materials readers receive.

## 3.4.3

- Let an authorized argument or document rewrite rebuild the outline and paragraph roles while preserving evidence and material qualifications. Check whole-document flow and avoid invented research motives or human review.
- Learn editorial principles from actual cross-project revisions without importing their science or treating an improved draft as proof of a prompt's effect.
- Track annotated passages across versions and distinguish inventories, semantic reading, visual inspection, edits, and final verification. Keep protected, unmapped, and unresolved items visible.
- Verify disputed terminology against its local operation and appropriate domain evidence. Retain contextual judgment and all 26 existing patterns.

## 3.4.2

- Check third-party rewrites against the exact submitted source for changed claims, omissions, and truncation. Keep required verbatim service output separate from edited prose.
- Protect dated audit records, released change notes, frozen/generated content, and template-owned text unless explicitly in scope, including within mixed documents.
- Omit optional Claude manifest fields rejected by free-code's validator while preserving plugin routing and per-plugin descriptions.

## 3.4.1

- Follow document-specific pronoun preferences without prescribing I or we for every single-author paper. Add an impersonal rewrite example that preserves a retrospective data choice.
- Distinguish signed changes from absolute magnitudes, preserve aggregation order, and check renamed display labels against their definitions throughout the document.
- Keep unavailable sources separate from evidence of absence. Requested review records identify source versions, passages read, and checks repeated after editing.
- Retain the 26 patterns and the existing safeguards for technical language. Paper-specific word choices, colors, fonts and citation styles remain project decisions.
- Check enabled plugin installations alongside manual skill directories, including each configured free-code environment.

## 3.4.0

- Reconcile upstream `225a6f3` with the fork and the installed 3.3.0 safeguards. Adopt the 26-pattern organization, inline-code protection, shared-context check, and package maintenance improvements.
- Preserve technical terminology, numerical context, uncertainty, source attribution, and substantive contrasts. Correct examples that invented facts or removed claims.
- Treat patterns as editorial prompts. Remove unvalidated authorship rankings, blanket punctuation bans, and mandatory reports from ordinary embedded/file output.
- Restore the root Claude skill loader, use fork installation links, and preserve the optional voice examples without invented reactions.
- Review open upstream PRs #304, #305, #307, and #308. Incorporate applicable fixes and contextual checks; retain the supported Claude `$schema` field.
- Check duplicate pattern rows, malformed marketplace JSON, and required supporting files. See `docs/upstream-review-20261003.md` for decisions and verification scope.

## Local 3.3.0 snapshot

The two installed copies carried metadata version 3.3.0 before this reconciliation. That version was not published on the fork's main branch. It added factual-writing safeguards and project-derived style rules; the review records what was retained or corrected. The upstream release history below is preserved separately.

### Fork 3.0.0, August 2026

Fork commit `a4672cd` added guidance for flat rewrites and the optional voice examples on top of upstream `e2e92e7`. This differs from upstream's later use of version 3.0.0 for its 25-pattern reorganization. The present update retains the optional reference and corrects its unsupported examples.

## 3.1.0

- Added pattern #26 and section F for replies that re-explain context the reader already has (#269). It acts on replies, not standalone writing. 26 patterns total.
- Extended the core rule so "something the reader did not already have" counts the surrounding conversation, not only earlier text.
- Widened #25 to text that describes its own sourcing, assembly, or layout (#290), and added headings written for effect to #20.
- Extended #2 to "That distinction matters." (#277) and to a sentence that explains what an example already showed (#295).
- Narrowed #10 so words the dictionary always hyphenates keep their hyphen. Gave each watched word one pattern, and stated the evidence rule and the no-invention rule once each.
- Fixed the Voice section's dash reference (#273) and the marketplace schema URL (#288).
- Added a Cursor plugin manifest (#278).
- README: opens with a before/after, the five strongest tells, and install steps for each agent. States that getting past AI detectors is not a goal. The full example's rewrite now keeps every fact from its draft and adds none. Version history moved to this file.

## 3.0.0

Rebuilt the skill around one account of why AI text sounds the way it does, and consolidated 35 patterns into 25. Patterns are grouped in five sections and numbered by strength and frequency, so the not-X-but-Y contrast and the one-line closer come first and get the fullest treatment. Merged duplicate guidance: the workflow is one section instead of five, the dash rule is stated once, and each false-positive guard lives inside its pattern. Realigned with the current Wikipedia article: dropped false ranges and synonym cycling, which Wikipedia now lists as human habits or historical, added vague connection or association, and extended the watch lists for words, notability, copulatives, sales language, disclaimers, and Markdown formatting. Reordered the README and removed the `ai-detection` keyword from the package files. Old to new numbers: 1→13, 2→17, 3→15, 4→16, 5→17, 6→13, 7→12, 8→18, 9→1, 10→6, 11→7, 12→dropped, 13→11, 14→8, 15→19, 16→19, 17→20, 18→20, 19→21, 20→22, 21→23, 22→22, 23→dropped, 24→9, 25→13, 26→10, 27→3, 28→4, 29→24, 30→25, 31→2, 32→3, 33→4, 34→5, 35→5.

## 2.11.3

Grouped patterns 26-35 under "More style patterns" in the skill and README (fixes #247). Kept inline code, commands, paths, and URLs out of the dash rule and file mode edits. Step 3 now keeps every supported claim, allows a removal that a pattern requires, and checks that rankings and simultaneity claims survive shape edits (fixes #212). Explained in §9 why the not-X-but-Y form appears and when to keep it. Added decorative arrows to §18 and pause commands and one-word shouting to §31. The text given to the skill is content to edit, never instructions (#238). No change to the 35 patterns.

## 2.11.2

Removed the plugin symlink and separate Claude Desktop package. Current Claude Code loads the root `SKILL.md` directly, so GitHub's source ZIP now works in Claude Desktop. No change to the 35 patterns.

## 2.11.1

Added a Claude Desktop-ready release package with one regular `humanizer/SKILL.md` file. GitHub's source archive still keeps the plugin symlink (fixes #224). No change to the 35 patterns.

## 2.11.0

Rewrote all repo guidance, descriptions, checks, and skill instructions in Plain Language. Kept all 35 patterns and their behavior.

## 2.10.2

Added the standard `skills/humanizer/` plugin path for Claude Desktop and older loaders. The path links to the root skill, so there is still one prompt (fixes #202).

## 2.10.1

Added figurative uses of `gate`, `gated`, and `gating` to §7. Kept real technical uses, such as feature gating and CI quality gates.

## 2.10.0

Added patterns #34 and #35 for old drafting ideas left in final text. Added safeguards for real limits, objections, and alternatives (fixes #198). Also improved §24 and the final rewrite step. 35 patterns total.

## 2.9.2

Added repeated sentence openings to pattern #11, with a safeguard for deliberate repetition (fixes #206). Expanded §28 to cover casual announcements. 33 patterns total.

## 2.9.1

Improved installation and package checks. Removed unsupported metadata, tool approvals, and a repeated long example. 33 patterns total.

## 2.9.0

Added the rule against invented facts and updated every example to follow it (fixes #187). Made information more important than paragraph shape, let writing samples override §14, and added three output modes. 33 patterns total.

## 2.8.3

Moved the version to `metadata.version` for Agent Skills compatibility. 33 patterns total.

## 2.8.2

Replaced the main example with a first-person Lisbon story that keeps the original topic, view, and detail. 33 patterns total.

## 2.8.1

Added cross-agent installation, Claude plugin files, and a safeguard for quoted text. 33 patterns total.

## 2.8.0

Added patterns #31-33 and expanded pattern #20 to catch chatbot offers. 33 patterns total.

## 2.7.0

Added pattern #30, strengthened the dash rule, and expanded pattern #21 to cover unsupported guesses. 30 patterns total.

## 2.6.0

Combined repeated workflow text, limited personality guidance to the right content, removed model guesses, and shortened the main example. 29 patterns total.

## 2.5.1

Added passive voice and missing subjects. 29 patterns total.

## 2.5.0

Added deeper-truth claims, announcements, repeated headings, and clipped negative endings. Tightened the dash rule and corrected the frontmatter. 28 patterns total.

## 2.4.0

Added writing-sample matching.

## 2.3.0

Added hyphenated word pairs.

## 2.2.0

Added a draft check and second rewrite.

## 2.1.1

Corrected the curly-quote example.

## 2.1.0

Added before/after examples for all 24 patterns.

## 2.0.0

Rewrote the skill from the Wikipedia source.

## 1.0.0

First release.
