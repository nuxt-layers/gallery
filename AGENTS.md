# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Gallery is a presentation kit (`@nuxt-layers/gallery`). It owns three album type declarations, its presentation, the ordered-image editor field, its settings, messages and help, and transient view state. It owns no records, storage, HTTP API, events, scheduled work, permissions or business state: Publisher, Media, Workflow, IAM, Profile, Moderation and Content Editor keep theirs.

This repository holds a target contract and declarations. [CONTRACT.md](CONTRACT.md) opens with the status table; keep it accurate and keep lifecycle status there. Change the contract, [capability.json](capability.json), [infrastructure-requirements.json](infrastructure-requirements.json), [RESOURCES.md](RESOURCES.md) and other documents together, in the same pull request. The *Gallery conceptual design* and the contract are what code is built from: resolve a conflict at its source, not by local reinterpretation. `docs/design.md` is superseded; do not build from it. Items under *Open reconciliation* in the contract need their owners; do not settle them locally or invent another artefact's interface.

When implementing:

- keep the composition, service and type declarations independent of Nuxt, Vue and the browser; put screens and routes only in the Nuxt layer, and add root `help/` and `i18n/`;
- reach providers only through the contract's ports; never import a provider's private code, call Storage or add an endpoint, store, cache, job or event;
- treat route values, props and earlier results as selectors, never as authority; hidden and missing answer alike, and every failed check denies;
- validate every port result; render text as text; drop unsafe addresses; keep protected data out of logs, metadata, caches, prefetch and history;
- never emulate a missing provider feature; refuse the affected mode;
- use Theme Manager semantic tokens only, and meet the contract's accessibility requirements;
- maintain the test specification under `docs/`, derived from the design and contract, before implementing behaviour, and a threat model and storage register;
- demonstrate the contract's verification section, including a minimal host within 50 lines, before claiming behaviour.
