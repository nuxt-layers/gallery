# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Gallery conceptual design | Ownership, modes, models, operations, screens and acceptance | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/gallery/presentation-record.md) |
| Gallery descriptor | Interface identifiers and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/gallery/artefact.json) |
| Capability standard | Public contracts, repository files and resources | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition standard | Composition and public resource contributions | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering standard | Engineering and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Security standard | Protection of access and data | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Personal data and storage | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Identity and access standard | Permissions and assurance | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Presentation standard | Screens, help, messages and accessibility | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Nuxt layer standard | The Nuxt layer | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| TypeScript package standard | Framework-independent entries | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| ADR-0001 | Capability repositories and composition shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0008 | Independent layer delivery | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless capability layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, rich text, help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled layer specialisation | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0019 | Framework-independent architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Outcome-directed machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Shared discovery | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| Declaration schemas | Shape of the three JSON declarations | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |

## External specifications

Normative where the contract applies them. Listing them claims no certification or legal compliance.

| Entry | Governs | Reference |
|---|---|---|
| WCAG 2.2 | Accessibility, level AA | [Recommendation](https://www.w3.org/TR/WCAG22/) |
| BCP 47 | Language tags | [BCP 47](https://www.rfc-editor.org/info/bcp47) |
| RFC 3339 | Instants in results | [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) |
| Semantic Versioning 2.0.0 | Contract versions | [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html) |
| UK GDPR data protection by design | Personal data in images and captions | [ICO guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-by-design-and-by-default/) |
| Online Safety Act duties | User-generated content, where the host service is in scope | [Ofcom guidance](https://www.ofcom.org.uk/online-safety/illegal-and-harmful-content/illegal-content-duties-under-the-online-safety-act) |

## Provider contracts and designs

Informative. The provider owns each; this contract states only what Gallery consumes.

| Entry | Governs | Reference |
|---|---|---|
| Publisher contract | Album documents, publication and type registration | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Media contract | Storage-facing facet only; not yet a consumer contract | [CONTRACT.md](https://github.com/nuxt-layers/media/blob/master/CONTRACT.md) |
| Theme Manager contract | Semantic theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | Shared components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Configuration contract | Setting declarations | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Profile contract | Display names | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) |
| Error Normalisation contract | Error catalogue and projections | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Logging contract | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Help contract | Help resource contribution | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| Publisher design | Constraints, restricted types and contribution intake not yet in its contract | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/publisher/capability-record.md) |
| Media design | Image resolution, picker, upload and originals | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/media/capability-record.md) |
| Content Editor design | Editor field registration | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/content-editor/presentation-record.md) |
| Workflow design | Review behind contributions | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/capability-record.md) |

## Other

Informative.

| Entry | Governs | Reference |
|---|---|---|
| Architecture resource register | Authoritative links and editions of other external references | [RESOURCES.md](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md) |
| Nuxt layers | How the layer is extended | [Nuxt documentation](https://nuxt.com/docs/getting-started/layers) |
| schema.org | Public image metadata types | [ImageGallery](https://schema.org/ImageGallery) |

## Shared repository resources

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | Contribution, security and agent instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
