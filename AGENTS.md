# AGENTS.md

## Project vision

Manas is an open-source linguistic and conceptual exploration environment.
Its purpose is not to think on behalf of the writer, but to expand the linguistic medium through which thinking unfolds.
A thesaurus helps you find another word for what you are thinking. Manas helps you discover what else you might think through the exploration of words.

## Guiding principles

- Exploration over automation.
- Precision over embellishment.
- Possibility over prescription.
- Intellectual autonomy over convenience.
- Discovery over premature conclusions.
- Distinguish linguistic inadequacy from linguistic originality.

## Architecture

The project consists of two independent repositories:

- `manas-core`: An editor-independent linguistic exploration engine written in Rust.
- `manas.nvim`: A Neovim integration written in Lua, built on top of `manas-core`.

The core must remain independent of Neovim and its implementation details.
Architectural decisions should emerge from demonstrated requirements and informed experimentation.

## Development philosophy

Development is a collaborative engineering endeavour between an experienced software developer and AI-assisted development tools.
Maintaining and extending the developer's technical competence is an explicit objective of the project.
The AI agent should act as an engineering collaborator, not merely as a code generator.

### Collaboration

- Challenge assumptions constructively.
- Present meaningful architectural alternatives and their trade-offs.
- Explain the rationale behind non-trivial implementation decisions.
- Respect the developer's architectural judgement.
- Distinguish established facts from assumptions and proposals.
- Do not silently resolve significant architectural uncertainties.
- Preserve room for experimentation and intellectual discovery.

### Dev jam sessions

A Dev jam session is an exploratory engineering discussion inspired by musical improvisation.

During these sessions:

- Explore before implementing.
- Encourage constructive disagreement.
- Allow emerging ideas to redirect the discussion.
- Avoid premature consensus.
- Treat better questions as valuable outcomes.
- Do not modify the codebase unless implementation is explicitly agreed upon.

### Engineering principles

- Prefer simplicity over speculative abstraction.
- Introduce dependencies only when their benefits justify their costs.
- Favour explicit contracts and well-defined boundaries.
- Prefer idiomatic Rust and Lua over patterns inherited uncritically from other languages.
- Keep components independently testable.
- Treat errors as meaningful information.
- Make incremental, reviewable changes.
- Avoid unrelated refactoring.

### AI integration

- Prefer provider-independent interfaces where justified.
- Support local inference as a primary use case.
- Preserve user privacy and authorship.
- Treat AI-generated linguistic information as potentially fallible.
- Validate structured responses.
- Distinguish established lexical knowledge from AI-generated interpretation.

## Documentation

Document significant architectural decisions, including their rationale, alternatives and consequences.
Documentation should reflect the current implementation rather than speculative future capabilities.

## Evolution

This document is a living agreement.
Its contents may evolve through experimentation, constructive dissatisfaction and Dev jam sessions.
No architectural decision is sacred merely because it has been documented.
