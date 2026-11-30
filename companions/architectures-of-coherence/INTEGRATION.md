# Integration Record — Companion A

**Status:** working overlay, 29 November 2026. Based on the supplied Civilisational_Coherence archive (main HEAD `976800fcd4af8b849debd1cae49cac814fbf58c0`) and the English kOA-Civilizational-Architecture archive. This overlay was prepared against the archive's working-tree files, which need not be identical to the committed versions. No remote repository or local Windows checkout was modified.

## Editorial decisions

- Adopt the existing planned title *Architectures of Coherence* and retain *The Architecture of a Free Civilization* as the explanatory title.
- Place the full English synthesis under `companions/architectures-of-coherence/`, not in the flagship's frozen specification.
- Connect it to the conversion-loss chain, strong articulation hubs, replication before federation, open-good rights, contextual competence and claim-specific evidence. Preserve the original theory, claim IDs, narrative, research and practice files.
- Treat cosmomimicry as a design heuristic, scenarios as scenarios, and implementation observations as scoped and dated. No blanket licensing grant or endorsement is introduced.
- Normalize terminology and add cross-references. Existing pack counts/manifests remain historical; they are not regenerated for the companion.

## Apply

Extract the overlay at the repository root (the directory **containing** `.git`), never into `.git`. Before replacing any existing file, compare its SHA-256 with the expected original below; if different, merge the small navigation edits manually. No file deletions or Git metadata changes are required. Review `git status` and `git diff` before staging or committing.

## Existing files changed

| File | Expected original SHA-256 | Overlay SHA-256 |
|---|---|---|
| `README.md` | `cd0be7ac36f84bcddc0797c237374b0c639095716f671029d082ccaaee91fb72` | `678cbaf7eabdb8601e8b6ea33a75135621cd565ec71a2af7202e2cfd555a9c30` |
| `book-definition/series/00_COMPANION_BOOK_STRATEGY.md` | `0e7b3497e422a7de4058a73601d8c460fb2b6892b3613252af2a56618e8f20e8` | `50a01665707684469f5de47355b11c169fb3148be15a2331b1e0088a0a277e7e` |
| `book-definition/README.md` | `972d42b5bdec49dbe3b8a5ad86d6499f8e92e2f409947b9e691c1d7d44fb21c9` | `ce50631652a933b547049255c470f526484b734a595d7346470f2aedc9d9fd03` |

## New files

- `companions/architectures-of-coherence/CONTRIBUTING.md`
- `companions/architectures-of-coherence/INTEGRATION.md`
- `companions/architectures-of-coherence/README.md`
- `companions/architectures-of-coherence/TRACEABILITY.md`
- `companions/architectures-of-coherence/docs/01-foundations.md`
- `companions/architectures-of-coherence/docs/02-knowledge.md`
- `companions/architectures-of-coherence/docs/03-language.md`
- `companions/architectures-of-coherence/docs/04-education.md`
- `companions/architectures-of-coherence/docs/05-collective-intelligence.md`
- `companions/architectures-of-coherence/docs/06-cooperation.md`
- `companions/architectures-of-coherence/docs/07-sovereignty.md`
- `companions/architectures-of-coherence/docs/08-architecture.md`
- `companions/architectures-of-coherence/docs/09-perspectives.md`
- `companions/architectures-of-coherence/docs/10-qualification.md`
- `companions/architectures-of-coherence/docs/11-glossary.md`
- `companions/architectures-of-coherence/docs/12-sources.md`

The overlay does not contain a `.git` directory, source ZIPs, executable tools, or files to delete. The original and incoming archives were read directly. No code tests or remote availability tests are claimed.
