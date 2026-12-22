# Changelog: core

Changes to the `core` set, released as the package `ai-tools-assets-sets-core`
(`ai-tools-assets-core` up to 0.2.2) and tagged `core/v<version>`. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.0] - 2026-12-22

### Added

- **`retire --baseline` records what the main line held.** Given an
  earlier index, such as the one at a branch's merge base,
  `ref-index.py retire` writes a row only for a reftag that index holds,
  and prints a `dropped` line for each other one. A file that cannot be
  read, or is not a whole index, exits 2 and leaves the retired file as it
  was. Before, a code added and removed on one branch took a row, which
  was deleted by hand.
- **`prose-check.py` reports a backreference left by a substitution.**
  `substitution-residue`, a default check, reports a token from `\1` to `\9`
  outside a code span, where a scripted edit put it in place of the text its
  group held. A backreference meant as code takes backticks, as every literal
  does.
- **`prose-check.py --wrap --tie-list FILE` reports a line that ends on a tie
  word.** `tie-ending` names a line of a paragraph whose last word, an article,
  a conjunction, a preposition or a wh-word, belongs to the line after it. FILE
  holds the words, as `ai-tools-fill.el` of `ai-tools-assets-tools` does,
  and a file without a whole list ends the run at 2.

### Changed

- **The `ai-tools-reftags` skill states which ids are retired.** An id
  added on a branch and dropped before the branch merges is removed, an id
  on the main line or in a release is retired, and a message that is only
  reworded keeps its code. Before, the skill had every dropped id retired.
- **`prose-check.py --kept` compares sentence by sentence.** It reports
  a boundary term, a plural or a modal that the sentences replacing a removed
  one do not restate. Before, it compared the terms of a whole hunk, so a term
  standing anywhere in the hunk hid its loss from another sentence. A sentence
  that was only wrapped or moved within its file no longer reports.
- **A `--kept` finding quotes what went and where it is stated now.** Each
  carries the line of the old side, the lost words marked `[-...-]` in their
  sentence, and a `layer` line, such
  as `always-loaded -> path-scoped (<path>:<line>)`, or `unknown` where no
  passage of the compared side states the fact. A caller that reads the report
  finds the line number after the path, and the closing line counts findings
  and clauses.
- **`--kept` knows more of a security boundary.** Its terms take
  in the isolation of a process (`NoNewPrivileges`, a controlling terminal,
  SIGKILL), the identity of a path (an inode, a descriptor, exact-or-ancestor
  matching), the state of a signature, the properties read from an input,
  and which value wins. A term inside a file name is not read as a claim.
- **`--wrap` without `--tie-list` prints a line on stdout** saying that tie
  endings were not checked, a clean run included. The exit status is as before.

### Fixed

- **An address in a code span no longer hides the prose after it.**
  `prose-check.py` read the backtick that closes `` `https://…` `` as part
  of the address, so the text up to the next code span was taken for code
  and that span for prose.
- **`retire` refuses a reftag a file still cites.** Where a line outside
  history cites a reftag that `ref-index.py retire` would record or drop,
  it prints a `still-cited` finding at each such line, exits 1, and leaves
  the retired file as it was, whatever else the run would have recorded.
  Before, it recorded the reftag, so rewording a message to open with
  an expansion (`"${name}: …"`), which reads as a citation, retired a code
  the program still printed.
- **`retire` refuses a run that did not read every file.** Where a source
  file, a history file or the retired file cannot be read,
  `ref-index.py retire` exits 2, does not announce a retirement, and leaves
  the retired file as it was. Before, it skipped the file and recorded
  every reftag that file defines as retired.
- **The rest of a source line is read after a definition.**
  `ref-index.py` reads a second emit call and a trailing comment
  on the line, and a code named inside the message or a function's name.
  Before, the first definition hid them: the index lacked the citation,
  and `retire` recorded a code that the line still printed or cited.
  An existing index may gain "cited by" entries, which `generate` writes.
- **A URI whose address holds a parenthesis is read back from the index.**
  `ref-index.py` ends the address at the `)` that closes the index row's
  link. Before, `where` did not find such a URI, and `retire` recorded it
  while the files still defined it.
- **`prose-check.py` refuses where git fails.** `--staged`, `--kept`
  and `--new` exit 2 with git's diagnostic where the diff or the revision
  cannot be read. Before, `--staged` and `--kept` exited 0 without a finding,
  and `--new` against a misspelled revision reported every finding in the file
  as added. A file that a valid revision does not hold still reads as added.
  `--staged` and `--kept` also read the diff in a repository that sets
  `diff.mnemonicPrefix` or `diff.noprefix`, where they exited 0 without reading
  a file.
  `--new` beside `--config-header` or `--print-width`, which dropped
  the revision without a word, is a usage error.

## [0.4.0] - 2026-12-03

### Changed

- **Published by `dagnodes`.** The set's manifests name the publisher
  `dagnodes` and the contact `tools@dagnodes.org`, and the marketplace is
  `dagnodes-ai-tools-assets`, in the repository `dagnodes/ai-tools-assets`.
  A Claude Code installation that added the marketplace under its previous
  name adds it again from that repository.
- **Signed with the DagNodes package-signing key.** The zip, `SHA256SUMS`
  and the RPM carry signatures of the key whose primary fingerprint is
  `DA96EBDF01A6A635B1B4C28E4979D56134061DC2`, and `pkgs.dagnodes.org` serves
  the RPM. Releases up to 0.3.0 keep the previous key's signatures.

## [0.3.0] - 2026-11-08

### Added

- **A retired code in a changelog reads as history.** A comment line
  carrying `ref-index: history` opens history, which runs to the end of
  its file: a spec file carries it on the line before `%changelog`,
  a `CHANGELOG.md` as `<!-- ref-index: history -->`. There
  `ref-index.py check` does not report a citation of a reftag the retired
  file lists. Anywhere else such a citation is a `retired` finding, with
  the release that retired it and the hint to drop the reference. An id
  that neither the tree nor the retired file defines stays `undefined`,
  history included. Before, a released changelog entry citing a code that
  a later release retired failed the check as `undefined`, and the only
  way out was to edit the released entry.
- **`check` reports an index that is not current.** Given `--index PATH`,
  `ref-index.py check` compares the committed index with what `generate`
  writes from the same files and reports `stale-index` at the first line
  that differs, or where the index cannot be read. Before, a citation
  added since the last `generate` left the index's "cited by" column
  stale while `check` exited 0, and only a regenerate-and-diff found it.

### Fixed

- **`check` exits 2 when a file it reads cannot be read.**
  `ref-index.py check` skips such a file, so its report covers less than
  was asked. Before, it printed the read error and exited 0 when the rest
  of the tree was clean.

## [0.2.4] - 2026-10-17

### Fixed

- **The MIT text is the one SPDX publishes.** `LICENSES/MIT.txt`,
  which the package carries, is the text `reuse download MIT` writes, its
  holder line the published placeholder; `LICENSE` and `REUSE.toml` name
  the holder. Before, the text carried the holder line, so the tools' licence
  check warned under `license.text-modified`.

## [0.2.3] - 2026-10-15

### Changed

- **The package is `ai-tools-assets-sets-core`.** `dnf upgrade` replaces
  an installed `ai-tools-assets-core` with it in one transaction, and
  `dnf install ai-tools-assets-core` installs it. The files stay under
  `/usr/share/ai-tools-assets/core/`. The release zip is
  `ai-tools-assets-sets-core-<version>.zip`, and the plugin keeps the name
  `ai-tools-assets-core`. Before, the package and the zip were named
  `ai-tools-assets-core`.

### Fixed

- **A comment heading framed by dash runs stands alone.** `prose-check.py`
  ends a block at a comment line such as `# --- Title ---`, as it does at
  a Markdown heading. It joined the heading to the sentence under it, so
  a word of the heading reached a check on that sentence: `definitional`
  matched a noun of the heading, and a guard word in the heading kept
  `unbacked-absolute` from reporting the sentence.

## [0.2.2] - 2026-10-14

### Added

- **`legal-register` check.** `prose-check.py` reports the legal words for
  a process step by default: `ratify`, `ratification`, `amendment`, `hereby`,
  `pursuant`, `thereunder`, `entitlement`, `void` as a verb or a state, and
  `standing` as a noun of status. The hint names the word to write instead:
  approval, revision, change request or decision. The writing skill's "Plain
  register" rule lists the same words.

### Fixed

- **Licence texts are not read.** `prose-check.py` does not read a file named
  `LICENSE`, `LICENCE` or `COPYING`, with any suffix, or a file under
  `LICENSES/`, and `--print-width` reports it as the kind `license`, which
  a formatter skips. It read a `LICENSE.md` as a document and reported the
  publisher's wording, and reported a plain-text licence as `source`, the kind
  a formatter fills.

- **`definitional` reads the noun the pivot opens on.** The `--all` check
  `definitional` reports `is not a` only where the word after the article
  repeats a word of the subject's own clause, as in `a control the system can
  decline is not a control`. A noun from an earlier clause, as in a list of
  test outcomes, and a qualified noun, as in `a name that is not a plain
  name`, are not reported. It matched a repeated word anywhere in five words
  either side of the pivot.

## [0.2.1] - 2026-10-12

### Fixed

- **Release.** core 0.2.1 is the first release of the 0.2.0 changes. The
  `core/v0.2.0` tag has no GitHub release and no package: its release run
  stopped at the Fedora 44 signature check, since the release workflow pinned
  an image digest quay.io no longer serves. The release workflow now calls the
  ai-tools-assets-tools 1.2.0 commit, which pins the current digest.

## [0.2.0] - 2026-10-12

### Changed

- **`--new` pairing.** `prose-check.py --new <revision>` pairs findings by
  check within a file once it has paired them by content. A sentence that a
  rename or a reworded clause touched is not reported for a finding it already
  had. A file reports as many findings of a check as it holds beyond the
  revision's count.
- **Formatter pointer.** The writing skill's `references/checks.md` states that
  a repository names its formatter in its own `CLAUDE.md`, and that the package
  `ai-tools-assets-tools` installs one.

### Fixed

- **Identifiers and code spans.** `prose-check.py` reads a token carrying `_`,
  and a span marked as code, as one word without a stem. The `--all` checks
  `mirrored-clause` and `definitional` stop matching a fragment of an
  identifier such as `ai_tools_load_operators`, or a pair of backticked spans,
  across the pivot.
- **Shell heredocs.** `prose-check.py` does not read the body of a shell
  heredoc, which is data the file writes, such as a test fixture or a seeded
  config header. Its `#` lines reported findings, and `--wrap` reported them
  over the column.

## [0.1.0] - 2026-10-09

### Added

- The skills `ai-tools-engineering-principles`, `ai-tools-agent-governance`,
  `ai-tools-reftags` (with `scripts/ref-index.py`) and
  `ai-tools-technical-writing` (with `scripts/prose-check.py`), and the
  subagent `ai-tools-reference-docs-maintainer`, each script with its tests
  under the skill's `tests/`. They are ported from ai-tools-base at
  `v0.23.2-31-gbc695ce`, ahead of its 0.24.0 release, where they ship as
  `ai-tools-engineering-principles`, `ai-tools-capable-systems-governance`,
  `ai-tools-reftags`, `ai-tools-technical-docs` and
  `ai-tools-reference-architect` under `AGPL-3.0-only`; here they are MIT,
  as the set is, and the copies in ai-tools-base releases keep their
  `AGPL-3.0-only` terms. Every commit to those files in ai-tools-base is
  authored by the maintainer, and the files carry no copyright line, licence
  statement or attribution of another party.
- The set installs in Claude Code as the plugin `ai-tools-assets-core`,
  from the repository's marketplace:
  `/plugin marketplace add dag-node/ai-tools-assets`.
- The set's skills install in Codex from the same marketplace:
  `codex plugin marketplace add dag-node/ai-tools-assets`.
- The set installs in Qwen Code from the same marketplace, skills and subagents
  both:
  `qwen extensions install dag-node/ai-tools-assets:ai-tools-assets-core`.
- The set's skills install in Gemini CLI:
  `gemini skills install https://github.com/dag-node/ai-tools-assets.git --path sets/core/skills --consent`.
