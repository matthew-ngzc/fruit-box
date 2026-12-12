# Fruit Box research and design

The TypeScript/Colyseus browser match is playable locally. Physical iPhone and Android acceptance remains pending. The selected Docker host supports [dev/prod CI/CD](ci-cd.md), with deployment authorization and production cutover tracked separately.

- [Architecture audit](#architecture-audit)
- [Research and project guides](#research-and-project-guides)
- [Visual routes](#visual-routes)

## Architecture audit

The [13 December 2026 audit](research/architecture-audit-2026-12-13.html) covers [PR #39 at `d1c6609`](https://github.com/matthew-ngzc/fruit-box/tree/d1c6609a0060cb8bf4e906a92b214edd19981f73). It records six proposals for review. The [ADR register](adr/README.md) remains the source of accepted decisions.

Open `docs/research/architecture-audit-2026-12-13.html` in a browser from a checkout to see the diagrams, screenshots and recordings offline. GitHub shows the HTML source. The recordings are also available separately.

- [Solo deadline recording](assets/architecture-audit-2026-12-13/solo-deadline.webm) shows the clock stuck at 0:01 after Back, then Game over after Pause.
- [Versus recording](assets/architecture-audit-2026-12-13/versus-delayed-replies.webm) shows a pending highlight disappearing early and a late reconnect replacing a new room.

Both clips use controlled timing in Edge against a local server.

## Research and project guides

The original research dates from 29 October 2026 (Singapore time).

1. [Repository and deployment](research/repository.md): inspected commit, game engine, generator, UI, running instructions, docs, tests, license, and limits of the public repo's relationship to the live site.
2. [Origins and board generation](research/origins-and-generation.md): original 2007 release, 2019 HTML5 update, newer 2026 project dates, and exact generator comparison.
3. [Architecture and game modes](research/architecture-and-modes.md): proposed browser/room-server architecture, P2P trade-offs, collision processing, timers, pause, reconnect, and future modes.
4. [Solvers and computational complexity](research/solvers-and-complexity.md): likely remembered video and contest, source-checked algorithms, guarantees, and limits.
5. [Design interview](design-session.md): confirmed preferences, design tree, and unresolved questions.
6. [Conflict ordering ADR](adr/0001-order-contested-clears-at-the-room-server.md): accepted first-valid-server-arrival decision.
7. [Language and runtime options](research/technology-options.md): TypeScript/Node, modern Java, Python, Rust, and the learning-versus-delivery trade-off.
8. [Development workflow](development-workflow.md): GitHub issues and PRs, vertical slices, behavior tests, review, and handoff expectations.
9. [Resume on another machine](agents/resume.md): prerequisites, issue/PR context, and repository-contained skills.
10. [ADR register](adr/README.md): decision status, rationale, ownership, and supersession.
11. [Documentation maintenance](doc-maintenance.md): owning pages, canonical diagrams, and navigation.
12. [ADR media](assets/README.md): pictures and recordings in per-ADR folders beside `adr/`.
13. [CI/CD](ci-cd.md): checks, dev branch selection, ARM64 delivery, deployment setup and rollback.
14. [Private versus rooms](versus-rooms.md): setup, public state, real-client demo and implementation limits.
15. [TypeScript/Colyseus ADR](adr/0003-typescript-colyseus.md): accepted stack and rules/room ownership.

## Visual routes

- [Delivery and evidence loop](development-workflow.md#detailed-review-contract).
- [Stacked PR dependencies and restacking](development-workflow.md#stacked-pr-delivery).
- [ADR lifecycle](adr/README.md#when-and-how-to-record-a-decision).
- [Proposed system components](research/architecture-and-modes.md#proposed-components); historical proposal; see ADR 0003 for the accepted stack.
- [CI gates and deployment boundary](ci-cd.md#implemented-ci).

[CONTEXT.md](../CONTEXT.md) contains the game's domain glossary. Source links in the reports point to the inspected upstream commit; the first implementation vendors the pinned MIT engine with [provenance](../vendor/fruit-box-game/README.md).


[Playable versus contract and state diagram](versus-gameplay.md) · [Upstream licensing](licensing.md)

[Local Docker server controls](local-docker.md): Docker Desktop visibility, start/stop/status/logs and container verification.

[Mobile interaction preview](mobile-interaction.md): free-box center selection, landscape layout and fullscreen capability limits.

[Solo play preview](solo-play.md): one-player entry, shared match/interface rules, mode-specific display and verification.

[Same-room rematch decision](adr/0005-rematch-in-the-same-room.md): solo replay and both-player consent, round resets and lifecycle.

[Interface wording](interface-copy.md): direct labels, factual status, named pauses and concise instructions.

[Temporary friend hosting and security checks](temporary-hosting.md): loopback container profile, Caddy/tunnel boundary, resource budgets and host/CVE verification still required.
