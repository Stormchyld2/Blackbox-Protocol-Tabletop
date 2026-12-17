# Development Log

Chronological record of actual development work. Append dated entries to this single file. Record the authorized task, actual changes, file paths, commit SHA, verification evidence, and outstanding work. Distinguish planned, attempted, committed, and verified work. Never report completion without checking the destination contents. Do not invent retrospective entries or duplicate controlling decisions from the Development Register.

## 2026-12-16 — Corporate histories directory

- Authorized task: Create a corporate histories directory only.
- Created: `History/Corporate Histories/README.md`.
- Branch: `main`.
- Commit: `4e5448f27d050eb68630fe2b8397dd9af1040cf8`.
- Evidence: GitHub returned the commit SHA; independent content readback has not yet been recorded.
- Outstanding: Individual corporate history files have not been added.

## 2026-12-16 — Development log and mandatory agent procedure

- Created root `Development Log.md` in commit `2a2f96a9699f4599489d2f8d3ea52e304bcd26d3`.
- Updated `AGENTS.md` to require all AI agents to maintain the log, commit `e2fde978c2a9c866b061f022166e80abd37cd5cb`.
- Verification: Read back both files and the corporate histories README on `main`; confirmed the log, mandatory procedure, and directory README are present.
- Outstanding: Individual corporate histories remain outside this assignment.


## 2026-12-16 — Malcolm Halden historical recovery

- Authorized: create History/Persons of Interest/Malcolm Halden.md and preserve the recovered document in one file.
- Recovered original 05C dossier from Blackbox-Protocol historical merge 583e8d4fbbb2734ac337be963accbd6841c8ea2d; retained all original text, approval labels and GM-only classification with provenance header.
- Commit: 4d7a7a5b756d406626e694af534e853e59c8fc2f. Read back from main and verified exact content equality.
- Outstanding: companion dossiers and later revisions not consolidated; historical cross-references not remapped. No new lore or mechanics introduced.

## 2026-12-16 — Migration Finding 002: F30 licensing recovery

- Authorized task: restore the licensing folder and eight Markdown documents on tabletop main; no rule or software work.
- Created: `Publications/Licensing/F30 - Licensing and Intellectual Property.md`, `Publications/Licensing/SRD Scope.md`, `Publications/Licensing/SRD License.md`, `Publications/Licensing/Community Content Policy.md`, `Publications/Licensing/Compatibility and Trademark Policy.md`, `Publications/Licensing/Proprietary Content Notice.md`, `Publications/Licensing/Commercial Homebrew Terms.md`, `Publications/Licensing/Blackbox SRD - Historical Draft.md`.
- Updated `Development/Development Register.md` with the scoped recovery and deferred release gates.
- Source: Blackbox-Protocol main `c7802a998b21f92d883dadb69f96e56fb7d1db89`. Seven companion texts retain their source contents with provenance/status warnings; F30 retains substantive publication governance while excluding software implementation and test passages. Historical SRD clearly non-authoritative.
- Commit: `b79cdbb0f197063e45927d4b3d7d06c9125d6032`. All nine changed documents read back from main and matched their prepared text exactly. Compared against starting main `9c97d9089982535c7424d073bc44178f52d7848d`: eight additions and one register append, no other files or mechanics changed. No CI or human playtests claimed.
- Finding 002 addressed by verified recovery; final closure remains owner decision. SRD extraction/reconciliation, legal and rights review, and release approval remain outstanding; no license activated. No phase advancement.
