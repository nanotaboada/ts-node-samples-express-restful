---
name: create-adr
description: Write a new Architecture Decision Record in docs/adr/ using the project template and numbering, or supersede an existing one. Use when a change introduces or reverses an architectural, technology, API contract, or workflow decision.
---

# Create an ADR

1. Check the Index in `docs/adr/README.md` for the next number.
2. Copy `docs/adr/template.md` to `docs/adr/NNN-short-title.md` (zero-padded
   three-digit number) and fill in every section.
3. Set Status to `Proposed` until agreed, then `Accepted`.
4. Never edit an accepted ADR's decision. To replace one, set the old ADR's
   Status to `Superseded` with a reference to the new ADR.
5. Add the new row to the Index table in `docs/adr/README.md` and update the
   ADR range mentioned in `CLAUDE.md` ("ADR-001–NNN").
6. Reference the ADR from the issue and the CHANGELOG entry.
