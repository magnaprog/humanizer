# Humanizer

Humanizer edits prose until it reads as if a careful person wrote it for a particular reader. The facts, the limits of the evidence, and the writer's voice stay as they were.

This is a fork of [blader/humanizer](https://github.com/blader/humanizer). Version 4 rebuilds the rules on [published measurements and a test of the skill](docs/evidence-20261225.md). It has 13 patterns, protects the source text first, and ends each edit with a comparison against the source.

**Before:**
> The tool caches results, allowing repeated queries to finish within a second. This matters because analysts run the same query many times a day.

**After:**
> The tool caches results, so repeated queries finish within a second. Analysts run the same query many times a day.

It is an editing skill. It cannot tell who wrote a text, and it promises nothing about detectors.

## Installation

Install this fork, using `magnaprog/humanizer` as the source. A copy installed from `blader/humanizer` follows the separate upstream repository.

### Claude Code

```text
/plugin marketplace add magnaprog/humanizer
/plugin install humanizer@humanizer
```

The plugin command is `/humanizer:humanizer`. Both forks use the marketplace name `humanizer`; check an existing marketplace's source before changing it. A manual skill installation or the Skills CLI is also available:

```bash
npx skills add magnaprog/humanizer --global --agent claude-code
```

### Codex

```bash
npx skills add magnaprog/humanizer --global --agent codex
```

Codex discovers user skills under `~/.agents/skills`. See [OpenAI's skill documentation](https://learn.chatgpt.com/docs/build-skills) for current discovery rules. A separate duplicate under `~/.codex/skills` is not needed for this installation.

### Free-code and other compatible agents

For a manual installation, copy the skill directory with its `references` and `docs` folders. Copying `SKILL.md` alone leaves those links unresolved. Follow your agent's configured skill directory.

On a free-code installation that uses `CLAUDE_CONFIG_DIR`, inspect that setting first. If its `skills/humanizer` is a symlink to Claude Code's skill, one update changes the shared target. Do not create another copy or replace that symlink without checking its purpose.

Check enabled plugins as well as manual skill directories in each configured
environment. An older `humanizer@humanizer` plugin can remain enabled after a
manual skill update. Inspect its marketplace source and installed version with
`claude plugin marketplace list` and `claude plugin list` under that environment's
`CLAUDE_CONFIG_DIR`. Update both routes when both are in use.

Before updating shared installations, preserve local modifications and coordinate with other writers. For an unmerged review branch, use the exact branch or commit named in the review instead of installing the current default branch. Reload skill discovery or start a fresh agent session after an update; existing conversations may retain previously loaded instructions.

## Usage

Call `/humanizer` with text, a file path, or a writing sample. You can also ask in ordinary language: "Humanize the prose in docs/launch-post.md."

The skill reads the whole text, marks the passages that have a problem, rewrites those, and compares the result with the source in both directions: what the edit added, and what it lost. If nothing needs a change, the text comes back unchanged.

- **Pasted text** returns the finished text and, if needed, one short note about an unclear fact or a missing detail.
- **A file** is edited in place. Code, data, and metadata stay as they are.
- **A review** lists the passages and their problems and changes nothing.

Your instructions, style guide, and writing sample outrank every pattern. A sample supplies style and never facts.

For papers, reports, manuals, captions, and READMEs, the skill also reads [papers and documentation](references/papers-and-docs.md). That file covers terms, numbers, evidence limits, figures, argument structure, and the audits you can ask for, such as a word list or a set of annotations.

## The 13 patterns

The order carries no ranking. A pattern is a reason to read a passage again.

| # | Pattern | Check |
|---|---------|-------|
| 1 | **Contrasts nobody needs** | State the claim once. Keep a contrast that corrects a likely misreading. |
| 2 | **Announced importance** | Cut the announcement and keep the reason. |
| 3 | **Endings that restate** | Cut the repeated point. Keep a new consequence, decision, or request. |
| 4 | **Trailing -ing phrases** | Give the phrase a subject and a verb, or cut it. |
| 5 | **Actions turned into nouns** | Return the action to a verb. Keep terms of the field. |
| 6 | **Long and approving words** | Take the shorter word if it means the same. |
| 7 | **Sets of three** | Keep every item that adds something. |
| 8 | **Even rhythm** | Keep long sentences that read easily, and join short ones that share a thought. |
| 9 | **A stiff voice** | In informal text, use contractions and speak to the reader. |
| 10 | **Inflated claims and sales language** | Say what happened or what the thing does. |
| 11 | **Vague links and borrowed authority** | Name the relation or the source if the text gives it. |
| 12 | **Leftovers from the chat** | Remove greetings, offers, and notes about the document. |
| 13 | **Decoration** | Follow the format of the target. |

Version 3 also told the editor to vary repeated openings and to avoid the passive voice. People do both at least as often as models, so version 4 leaves them alone.

## Sources and verification

The pattern list started from [Wikipedia's Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and upstream Humanizer. The [evidence page](docs/evidence-20261225.md) names the study behind each pattern, the rules that were dropped, the test of this version, and what nobody has shown. The [voice examples](references/voice-examples.md) are optional. Earlier decisions are in the [upstream review](docs/upstream-review-20261003.md) and the [scientific editing notes](docs/scientific-editing-20261005.md).

Run the package checks with:

```bash
python3 scripts/validate-package.py
python3 -m unittest discover -s tests
npx --yes skills@1.5.20 add . --list
claude plugin validate .
```

These checks cover the structure of the package. They say nothing about the quality of a rewrite.

## Version history

See [CHANGELOG.md](CHANGELOG.md). The fork and upstream have separate version histories; a higher local version number alone does not show that upstream changes were integrated.

## License

MIT. Upstream authorship and the original license are retained.
