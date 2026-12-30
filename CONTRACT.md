# Gallery contract

> **Summary:** the public contract of `@nuxt-layers/gallery`: what a host installs and supplies, every export, type, operation, component, limit and failure, and the behaviour a conforming implementation or test double must show. A consumer needs no other document.

## Status

| | |
|---|---|
| **Lifecycle** | **Target contract.** Nothing is implemented |
| **Artefact** | `gallery`: presentation kit (classification `presentation`) |
| **Package** | `@nuxt-layers/gallery` |
| **Contract** | `Gallery`, version `1.0.0-target` |
| **Implemented** | None |
| **Released** | No |
| **Verified** | No |
| **Canonical records** | The approved Gallery conceptual design (*Gallery conceptual design* in [RESOURCES.md](RESOURCES.md)) and this contract. The implementation is built from them. `docs/design.md` in this repository is an earlier record that they supersede |

Words follow their RFC 2119 meaning: **must** is mandatory, **should** recommended, **may** optional.

Some modes depend on provider behaviour that no provider contract publishes yet. [Open reconciliation](#15-open-reconciliation) lists each one. Such a mode is refused until a conforming provider is bound; it is never emulated.

## 1. Purpose and boundaries

Gallery presents published image albums: public and members-only albums, a viewer, a weekly featured photograph, an ordered-image editor field and, when enabled, member contributions.

| Gallery owns | Gallery does not own |
|---|---|
| Its three album type declarations, presentation, the editor field, its settings, messages and help, and transient view state | Album records, revisions, addresses, publication, approval, schedules and submissions (Publisher); images, renditions, rights, safety and originals (Media); bytes (Storage); identity, sessions, grants and names (IAM and Profile); review cases (Workflow); reports and appeals (Moderation); the editorial workspace (Content Editor) |

Gallery has **no database, files, cookies, browser storage, HTTP API, events, scheduled work or business records**. Out of scope: comments, reactions, social posting, slideshows, maps, mixed-group albums, video and non-image attachments.

## 2. Install and compose

```json
"@nuxt-layers/gallery": "github:nuxt-layers/gallery#master"
```

| Entry | Holds | Needs |
|---|---|---|
| `.` | `composeGallery`, `galleryPublisherTypes`, `galleryPresentationOptions`, `galleryAlbumField`, `GalleryFailure`, `GALLERY_LIMITS` | No Nuxt, Vue or browser |
| `./contracts` | Every type here, Zod schemas for inputs and port results, `GALLERY_ERROR_CODES`, `GALLERY_SETTINGS` | `zod` |
| `./nuxt` | The Nuxt layer: routes, components, `provideGallery`, `useGallery` | Nuxt 4, Theme Manager |
| `./testing` | `createGalleryFakes` (test use only) | — |
| `./help/*`, `./i18n/*` | Native help and message resources | — |

No other path is public.

A Nuxt host extends the layer and composes once, in a plugin:

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/theme-manager', '@nuxt-layers/gallery/nuxt'] })

// app/plugins/gallery.ts
import { composeGallery } from '@nuxt-layers/gallery'
import { provideGallery } from '@nuxt-layers/gallery/nuxt'

export default defineNuxtPlugin(() => {
  provideGallery(composeGallery({
    context: viewContext,        // trusted installation, site, tenant, caller and locale
    source: publisherSource,     // GallerySourcePort, supplied for Publisher
    media: mediaImages,          // GalleryMediaPort, supplied for Media
    settings: { 'gallery.zone': 'Europe/London' },
  }))
})
```

`viewContext`, `publisherSource` and `mediaImages` are provider or host bindings (§4). The composition must not exceed 50 lines and the host must not reimplement Gallery behaviour.

**Declaration-only mode.** A server calls `galleryPublisherTypes` and registers the result with Publisher. It needs neither the layer, a theme nor an editor.

```ts
export declare function composeGallery(input: GalleryCompositionInput): GalleryComposition
export declare function galleryPresentationOptions(settings?: Partial<GallerySettings>, routes?: Partial<GalleryRoutes>): GalleryOptions

export interface GalleryCompositionInput {
  context: (request: { surface: Surface }) => Promise<ViewContext>
  source: GallerySourcePort
  media: GalleryMediaPort
  contributions?: GalleryContributionPort  // required when gallery.contributions is true
  editor?: GalleryEditorBinding            // required for the editing journey
  picker?: GalleryPicker                   // required for editing and contributions
  report?: GalleryReportPort               // absent: no report control
  names?: GalleryNamePort                  // absent: no uploader names
  groups?: GalleryGroupPort                // absent: no group selector; the host passes ownerGroupId
  diagnostics?: (entry: GalleryDiagnostic) => void
  invalidations?: (listener: () => void) => () => void   // returns unsubscribe
  settings?: Partial<GallerySettings>
  routes?: Partial<GalleryRoutes>
}
export interface GalleryComposition {
  readonly gallery: GalleryService
  readonly options: GalleryOptions
  readonly readiness: Readonly<Record<GalleryMode, 'disabled' | 'ready' | 'unavailable'>>
}
export type GalleryMode = 'public' | 'members' | 'featured' | 'contributions' | 'editing' | 'originals'
```

`composeGallery` performs no provider calls. It throws `GalleryFailure` with `invalid-input` for an unknown setting, an invalid value, a missing required port or duplicate routes. A selected mode whose optional prerequisite is missing is `unavailable` in `readiness` and its operations fail `mode-disabled`.

## 3. Publisher type declarations

```ts
export declare function galleryPublisherTypes(input: {
  labels: (type: GalleryTypeKey) => { one: string; many: string }
  lifecycle?: { approval?: boolean }              // default false; scheduling is always on
  personalData?: { retentionDays: number }        // 30 to 2190, applied to all three
  contributions?: boolean                          // default false
}): readonly GalleryTypeDeclaration[]

export type GalleryTypeKey = 'album' | 'members-album' | 'featured-photo'

export interface GalleryTypeDeclaration {
  type: GalleryTypeKey
  definitionVersion: 1
  label: { one: string; many: string }
  audience: 'public' | 'restricted'
  fields: import('zod').ZodType                    // a strict object; the shapes below
  address: { kind: 'none' } | { kind: 'path'; base: 'gallery/albums'; pattern: 'slug' }
  listing: { listable: boolean; order: readonly ('published-desc' | 'title-asc')[] }
  lifecycle: { approval: boolean; scheduling: true }
  personalData?: { retentionDays: number }
  constraints: readonly GalleryConstraint[]
  contribution?: { field: 'items' }
}

export interface AlbumFields {                     // 'album' and 'members-album'
  title: string                                    // trimmed, 1–160
  description?: string                             // plain text, ≤4000
  items: { asset: string; caption?: string }[]     // Media asset ID; caption ≤500; 0–500, order is authoritative
  cover?: string                                   // an asset ID that is in items
}
export interface FeaturedFields {                  // 'featured-photo'
  image: string                                    // Media asset ID
  caption?: string                                 // ≤500
  credit?: string                                  // ≤200; never contradicts Media's required attribution
  period: { startDate: string; zone: string }      // 'YYYY-MM-DD', a Monday; IANA zone
}

export type GalleryConstraint =
  | { kind: 'same-owner-scope'; fields: readonly string[] }
  | { kind: 'unique-items'; list: 'items'; by: 'asset' }
  | { kind: 'member-reference'; field: 'cover'; list: 'items'; by: 'asset' }
  | { kind: 'publication-cardinality'; list: 'items'; min: 1 }
  | { kind: 'exclusive-period'; field: 'period'; days: 7; startsOn: 'monday' }
```

The call is pure and deterministic, performs no I/O and registers nothing.

| Type | Audience | Address | Constraints |
|---|---|---|---|
| `album` | public | `gallery/albums/<slug>` | same owner scope, unique items, member reference, publication cardinality |
| `members-album` | restricted | none; opaque document ID | the same four |
| `featured-photo` | public | none | same owner scope, exclusive period |

The source must enforce every field rule, constraint and audience rule at every entry point, including direct writes, import, restore and scheduled publication. A source that cannot must refuse to register the type. For `featured-photo` the period is `[startDate 00:00, startDate + 7 days 00:00)` in `zone`, so it may last 167 or 169 hours across a daylight-saving change; at most one per site, owner group and locale may cover an instant.

The source also refuses to publish without suitable accessible text, rights and applicable consent, safety findings and any required approval. A hold or erasure overrides publication. Gallery never unregisters a type when disabled.

## 4. Ports: what a host supplies

Ports are Gallery's requirements. The provider, or its adapter, implements them; the host binds them. A port must resolve with a result, never expose private detail, honour `signal`, and re-check current authority on every call. A port that throws, times out or returns a shape its schema refuses is treated as `unavailable` for reads and `unknown` for writes.

```ts
export type Surface = 'public' | 'protected' | 'editor'
export interface ViewContext {
  installationId: string; siteId: string; tenantId: string
  locale: string                                   // BCP 47
  surface: Surface
  caller: { kind: 'anonymous' } | { kind: 'principal'; principalId: string }
  ownerGroupId?: string                            // a selector; the source decides access
}
export type PortFailure =
  'invalid' | 'not-found' | 'unauthenticated' | 'forbidden' | 'assurance-required'
  | 'conflict' | 'withheld' | 'unavailable' | 'limit-exceeded' | 'mode-disabled' | 'unknown'
export type PortResult<T> =
  | { ok: true; value: T; sourceRevision?: string; checkedAt: string }   // checkedAt: RFC 3339 UTC
  | { ok: false; reason: PortFailure }
export interface PortCall { context: ViewContext; correlationId: string; signal: AbortSignal }
```

### 4.1 Source (Publisher)

```ts
export interface SourceAlbum {
  documentId: string; version: number
  type: 'album' | 'members-album'
  title: string; description?: string
  address?: string                                 // published public albums only
  items: { asset: string; caption?: string }[]     // the requested slice, source order
  cover?: string
  coverCandidates: string[]                      // the album's first ≤4 assets, whatever the slice
  nextCursor?: string
}
export type SourceAlbumSummary = Omit<SourceAlbum, 'items' | 'nextCursor'>
export interface SourceFeatured {
  documentId: string; version: number
  image: string; caption?: string; credit?: string
  period: { start: string; end: string; zone: string }
}
export interface GallerySourcePort {
  list(call: PortCall, query: ListQuery): Promise<PortResult<{ items: SourceAlbumSummary[]; nextCursor?: string }>>
  get(call: PortCall, request: { ref: AlbumRef; cursor?: string; limit: number }): Promise<PortResult<SourceAlbum>>
  featured(call: PortCall, request: { ownerGroupId: string }): Promise<PortResult<SourceFeatured | null>>
}
```

The source returns only currently eligible documents for `public` and `protected` surfaces; `protected` requires the restricted-read grant; `editor` preview requires `view-draft`. Missing, hidden and unauthorised documents are the same `not-found`. `featured` returns the document current at the source's clock, or `null`. Filtering, search and pagination happen at the source, never in the browser, and no count of hidden records is returned.

### 4.2 Images (Media)

```ts
export interface MediaImage {
  asset: string; revisionId: string
  alt: string; decorative: boolean                 // decorative: alt is ''; otherwise alt is not blank
  credit?: string; uploaderId?: string
  width: number; height: number                    // positive integers
  renditions: { url: string; width: number; height: number }[]   // at least one
  originalAvailable: boolean                       // a display hint, never authority
}
export interface GalleryMediaPort {
  resolve(call: PortCall, request: { refs: { documentId: string; asset: string }[] }):   // 1–50
    Promise<PortResult<({ asset: string; image: MediaImage } | { asset: string; image: null })[]>>   // same order
  original?(call: PortCall, request: { documentId: string; asset: string; revisionId: string }):
    Promise<PortResult<{ href: string; expiresAt?: string }>>
}
```

`image: null` means not eligible now, without a reason. Every `url` and `href` must be an `https:` address or a same-site path; Gallery drops anything else and reports `gallery.invalid-response`. `href` must be a Media route that checks access again, not a reusable bearer address.

### 4.3 Contributions, reporting and names

```ts
export interface GalleryContributionPort {        // Publisher's intake; Workflow review is behind it
  submit(call: PortCall, intent: SubmissionIntent): Promise<PortResult<SubmissionReceipt>>
  get(call: PortCall, ref: { receiptId: string } | { requestKey: string }): Promise<PortResult<SubmissionReceipt>>
  cancel(call: PortCall, request: { receiptId: string; version: number; requestKey: string }): Promise<PortResult<SubmissionReceipt>>
}
export interface GalleryReportPort {              // entry to Moderation
  report(call: PortCall, request: ReportRequest): Promise<PortResult<ReportOutcome>>
}
export interface GalleryNamePort {                // Profile's permitted display names
  names(call: PortCall, principalIds: string[]): Promise<PortResult<Record<string, string>>>   // omit the unpermitted
}
export interface GalleryGroupPort {               // the groups this caller may browse, from the host's IAM
  list(call: PortCall): Promise<PortResult<{ ownerGroupId: string; name: string }[]>>   // ≤100
}
export interface GalleryEditorBinding {
  registerWidget(descriptor: typeof galleryAlbumWidget): void   // Content Editor
  editHref(documentId: string | null, type: GalleryTypeKey): string
}
// Media's picker and upload, as a Vue component. Prop `ownerGroupId`; emits
// `select({ asset, revisionId, declarations })`, declarations being Media's rights and consent references.
export type GalleryPicker = object
export declare const galleryAlbumWidget: Readonly<{ id: 'gallery.album-items'; version: '1'; types: readonly GalleryTypeKey[] }>
```

## 5. Operations

```ts
export interface GalleryService {
  listAlbums(query: ListQuery, options?: CallOptions): Promise<ViewResult<AlbumSummary[]>>
  getAlbum(request: { ref: AlbumRef; cursor?: string; surface?: Surface }, options?: CallOptions): Promise<ViewResult<AlbumView>>
  getFeaturedPhoto(request: { ownerGroupId: string }, options?: CallOptions): Promise<ViewResult<FeaturedView>>
  getImageView(request: { album: AlbumRef; asset: string; revisionId?: string }, options?: CallOptions): Promise<ViewResult<ImageView>>
  requestOriginal(request: { album: AlbumRef; asset: string; revisionId: string }, options?: CallOptions): Promise<{ href: string; expiresAt?: string }>
  submitPhoto(intent: SubmissionIntent, options?: CallOptions): Promise<SubmissionReceipt>
  getSubmission(ref: { receiptId: string } | { requestKey: string }, options?: CallOptions): Promise<SubmissionReceipt>
  cancelSubmission(request: { receiptId: string; version: number; requestKey: string }, options?: CallOptions): Promise<SubmissionReceipt>
  reportImage(request: ReportRequest, options?: CallOptions): Promise<ReportOutcome>
}
export interface CallOptions { signal?: AbortSignal }

export type AlbumRef = { type: 'album' | 'members-album'; documentId: string } | { type: 'album'; address: string }
export interface ListQuery {
  type: 'album' | 'members-album'
  ownerGroupId?: string
  text?: string                                    // title search, trimmed, ≤160
  sort?: 'newest' | 'title'                        // default 'newest'; ties by document ID
  cursor?: string                                  // opaque, at most 512 characters
  limit?: number                                   // 1–50, default the gallery.page-size setting
}
export interface ImageView {
  asset: string; revisionId: string
  alt: string; decorative: boolean
  caption?: string; credit?: string; uploaderName?: string
  width: number; height: number
  renditions: readonly { url: string; width: number; height: number }[]
  originalAvailable: boolean
}
export interface AlbumSummary {
  documentId: string; version: number; type: 'album' | 'members-album'
  title: string; description?: string; address?: string; cover?: ImageView
}
export interface AlbumView extends AlbumSummary { items: readonly ImageView[]; nextCursor?: string }
export interface FeaturedView { documentId: string; image: ImageView; period: { start: string; end: string; zone: string } }

export type ViewResult<T> =
  | { status: 'ready'; value: T; sourceRevision?: string; checkedAt: string; nextCursor?: string }
  | { status: 'empty' | 'withheld'; checkedAt?: string }
  | { status: 'unavailable' | 'conflict'; error: GalleryError }

export interface SubmissionIntent {
  target: { type: 'album' | 'members-album'; documentId: string }
  image: { asset: string; revisionId: string }     // from Media's upload or picker
  caption?: string                                 // ≤500
  alt: string                                      // 1–500
  declarations: readonly string[]                  // Media rights and consent references, at least one
  requestKey: string                               // 1–128, caller-chosen, stable for one intent
}
export interface SubmissionReceipt {
  requestKey: string
  receiptId?: string                               // absent only when status is 'unknown'
  version?: number
  status: 'pending' | 'accepted' | 'rejected' | 'cancelled' | 'failed' | 'unknown'
  target?: { documentId: string }
  albumVersion?: number                            // only when accepted
  reason?: string                                  // a source-approved token
}
export interface ReportRequest { album: AlbumRef; asset: string; revisionId: string; reason?: string; context?: string }  // context ≤1000
export type ReportOutcome = { kind: 'navigate'; href: string } | { kind: 'receipt'; receiptId: string }
```

### 5.1 Behaviour common to every operation

- Inputs are validated against the bounds above before any port is called; a breach rejects `invalid-input` (`limit-exceeded` for a list or size bound) and nothing is called.
- The context comes from `context()` on each call. Route values and props select; they never identify the caller or grant access.
- The surface is `protected` for `members-album` and `public` otherwise; only `getAlbum` may ask for `editor`. Submissions are always `protected`.
- Read operations resolve a `ViewResult`. Source `unavailable` and `conflict` become those statuses. Every other failure, and every failure of another operation, rejects with `GalleryFailure`.
- Aborting `signal` rejects with the platform `AbortError`. It does not cancel work a source has already committed.
- A read has a 5-second deadline and at most one automatic retry of a transient failure within it. Writes are never retried automatically.
- Results are new objects. Nothing is cached between calls, between callers or on the server.
- Access is re-checked by the sources on every call; an earlier result, visible control or link is never authority.

### 5.2 Operation rules

| Operation | Permission, checked by the source | Guarantees |
|---|---|---|
| `listAlbums` | Public eligibility, or `publisher.members-album.read` | Source order and paging. `cover` as for `getAlbum`, taken from `cover` and `coverCandidates`; with none eligible the summary has no image. The source withholds any document that must not appear. No items: `empty`. No totals |
| `getAlbum` | As above; `editor` surface needs `view-draft` | A slice of at most 50 images in source order, ineligible ones silently left out. `cover` is the named cover if eligible, else the first eligible of `coverCandidates`. No eligible image and no further slice: `withheld` |
| `getFeaturedPhoto` | As above | The photograph current at the source. None or expired: `empty`. Ineligible image: `withheld`. Never a previous week's photograph. The featured `credit` is shown if given, else Media's permitted credit |
| `getImageView` | Album access and Media delivery | Rejects `not-found` unless the asset is in the current album. A `revisionId` that is no longer current resolves `conflict` |
| `requestOriginal` | Album access and Media `originals:download` | Membership and eligibility are re-checked, then Media decides afresh. `mode-disabled` unless `gallery.originals` |
| `submitPhoto` | `publisher.<type>.contribute`, membership and Media upload | Returns the source receipt. Repeating a `requestKey` with the same intent returns the same receipt; with another intent, `conflict`. A lost result resolves `status: 'unknown'` |
| `getSubmission` | `publisher.<type>.contribution-own` for one's own, or `.include` | Current receipt; hidden and absent are `not-found` |
| `cancelSubmission` | `publisher.<type>.contribution-own` | Version-conditioned. After acceptance: `conflict` |
| `reportImage` | Source reporting eligibility | Only a currently visible image. `mode-disabled` without a report port |

### 5.3 Editor field and options

```ts
export declare function galleryAlbumField(input:
  | { type: 'album' | 'members-album'; value: { items: AlbumFields['items']; cover?: string }; expectedVersion: number | null }
  | { type: 'featured-photo'; value: FeaturedFields; expectedVersion: number | null }
): AlbumFieldResult

export type AlbumFieldResult =
  | { valid: true; intent: { type: GalleryTypeKey; expectedVersion: number | null; fields: object } }
  | { valid: false; issues: readonly { field: string; issue: 'required' | 'too-long' | 'too-many' | 'duplicate-asset' | 'cover-not-in-items' | 'not-monday' | 'not-a-zone' }[] }
```

Synchronous, pure, never saves and never publishes. `field` is a path such as `items.3.caption`. `title` and `description` are edited by Content Editor's own fields. Validation here helps the editor; the source validates again. A save the source refuses as stale needs a reload and deliberate reapplication, never a silent overwrite.

`galleryPresentationOptions` returns effective settings and routes, or throws `invalid-input`. Options are presentation hints, never authority.

## 6. States and lifecycle

Albums and featured photographs follow the source's lifecycle: draft, submitted, approved, scheduled, published, unpublished, archived and erased. Gallery shows only what the source returns as current. Publishing is always an explicit source action; uploading never publishes.

Submissions move `pending` to exactly one of `accepted`, `rejected`, `cancelled` or `failed`. `accepted` means the source has added the image to a current album version, not merely that an upload or review succeeded. Acceptance adds the image to the working draft; publication follows the album's normal lifecycle. `unknown` is what a caller sees before reconciliation: call `getSubmission` with the `requestKey` before trying again.

An open protected view must be re-checked at least every 30 seconds, on focus and on navigation, and at once on an invalidation signal. If it cannot be re-checked, it is cleared. Sign-out, account or tenant switch and scope change cancel pending work and clear protected state; late responses are discarded. Images already received cannot be recalled.

## 7. Errors

```ts
export declare class GalleryFailure extends Error { readonly error: GalleryError }
export interface GalleryError {
  code: GalleryErrorCode
  messageKey: string                               // `gallery.error.<reason>`
  field?: string                                   // a safe field label, for invalid-input
  correlationId: string
}
export type GalleryErrorCode = `gallery.${
  'invalid-input' | 'not-found' | 'unauthenticated' | 'forbidden' | 'assurance-required' | 'conflict'
  | 'withheld' | 'unavailable' | 'limit-exceeded' | 'mode-disabled' | 'outcome-unknown' | 'unexpected'}`
```

| Code | From port reason | Consumer action |
|---|---|---|
| `invalid-input` | `invalid` | Correct the input |
| `not-found` | `not-found` | Navigate away; hidden and absent look the same |
| `unauthenticated` | `unauthenticated` | Sign in |
| `forbidden` | `forbidden` | Do not retry |
| `assurance-required` | `assurance-required` | Use the IAM step-up, then retry deliberately |
| `conflict` | `conflict` | Reload or reconcile |
| `withheld` | `withheld` | Show the neutral explanation |
| `unavailable` | `unavailable`, or a failed read | Retry the read later |
| `limit-exceeded` | `limit-exceeded` | Reduce the request |
| `mode-disabled` | `mode-disabled` | None until enabled |
| `outcome-unknown` | `unknown` from a write | Reconcile before retrying. `submitPhoto` reports this as a receipt with `status: 'unknown'` instead |
| `unexpected` | `unknown` from a read | Retry a read only |

The codes form an Error Normalisation catalogue (schema `1`, source `gallery`). Messages carry no identifier, caption, address, raw exception or provider text. Cancellation is not an error. Consumers must treat an unrecognised code as `unexpected`.

```ts
export interface GalleryDiagnostic {
  code: 'gallery.provider-unavailable' | 'gallery.invalid-response' | 'gallery.render-failed'
      | 'gallery.revalidation-failed' | 'gallery.limit-reached'   // warning, error, error, warning, warning
  operation: string; correlationId: string; elapsedMs?: number
  provider?: 'source' | 'media' | 'contributions' | 'report' | 'names' | 'groups'
  outcome: string
}
```

Diagnostics carry no image data, private reference, caption, search text or token. A failing sink changes nothing and is not reported again.

## 8. Settings and routes

| Setting | Type, default | Scope and effect |
|---|---|---|
| `gallery.presentation` | boolean, `true` | Installation. `false` removes screens and widgets; types stay registered |
| `gallery.members` | boolean, `true` | Site. Members-only screens |
| `gallery.contributions` | boolean, `false` | Site and group. Needs the contribution port and source support |
| `gallery.featured` | boolean, `true` | Site. Needs `gallery.zone` |
| `gallery.originals` | boolean, `false` | Site and group. Shows the control only; Media still decides |
| `gallery.page-size` | integer 1–50, `24` | Site |
| `gallery.zone` | IANA zone, the site's zone | Site. Supplied by the host or Configuration; without it the featured mode is `unavailable`. The source schedule uses the same zone |
| `gallery.routes` | `GalleryRoutes`, below | Installation and site |

Values inherit installation, site, then group. A narrower scope may turn a feature off but never turn on one that a wider scope disabled, or override source policy. `GALLERY_SETTINGS` exports these declarations for Configuration; without Configuration the composition's values apply. An unknown or unavailable value never enables a protected or write feature. There are no secrets or environment variables.

```ts
export interface GalleryRoutes {
  dashboard: string    // '/gallery'
  albums: string       // '/gallery/albums'
  album: string        // '/gallery/albums/:slug'
  members: string      // '/gallery/members'
  memberAlbum: string  // '/gallery/members/:id'
  contribute: string   // '/gallery/contribute/:id'
  submission: string   // '/gallery/submissions/:id'
}
export type GallerySettings = {
  'gallery.presentation': boolean; 'gallery.members': boolean; 'gallery.contributions': boolean
  'gallery.featured': boolean; 'gallery.originals': boolean; 'gallery.page-size': number; 'gallery.zone': string
}
export interface GalleryOptions { readonly settings: GallerySettings; readonly routes: GalleryRoutes }
```

Routes must be distinct same-site paths that keep their parameter. A disabled mode's routes are not registered.

## 9. User interface (`./nuxt`)

`provideGallery(composition)` makes the composition available to the current application instance (a new one for each server request). `useGallery()` returns `{ gallery: GalleryService, options, readiness, groups() }`, where `groups()` calls the group port and answers `[]` without one, and throws if nothing was provided. Server rendering forwards the caller's own request; it never uses a privileged identity.

| Component | Props | Events | Slots |
|---|---|---|---|
| `GalleryDashboard` | `ownerGroupId?` | `select(ref: AlbumRef)` | `actions` |
| `GalleryAlbumIndex` | `type`, `ownerGroupId?` | `select(ref)` | `empty`, `card` `{ album: AlbumSummary }` |
| `GalleryAlbumDetail` | `albumRef: AlbumRef`, `preview?` | `open(image: ImageView)` | `actions` `{ album }` |
| `GalleryViewer` | `albumRef`, `asset`, `inline?` | `close()`, `change(asset)` | `actions` `{ image }` |
| `GalleryFeatured` | `ownerGroupId`, `albumHref?` | `open(image)` | `empty` |
| `GalleryAlbumField` | `type`, `modelValue`, `expectedVersion`, `disabled?` | `update:modelValue`, `validity(result: AlbumFieldResult)` | — |
| `GalleryContribution` | `target` | `submitted(receipt: SubmissionReceipt)` | — |
| `GallerySubmission` | `receiptId?`, `requestKey?` | `change(receipt)` | — |

The dashboard offers a selector of the groups the group port returns. Sharing offers only a source-confirmed public address; members' links are ordinary access-checked links. Components call only `useGallery()`, the picker and the editor binding. Every screen shows loading, empty, ready, withheld or not found, unavailable, validation, conflict and confirmed or uncertain states as they apply, keeps query and focus on retry, and never claims success before the source confirms it. The viewer offers previous, next, zoom and close, never autoplays, traps focus when modal, closes on Escape and returns focus. Reordering works by keyboard with move buttons.

Screens must meet WCAG 2.2 AA at 320 CSS pixels and zoom, with keyboard, touch and screen reader, in light, dark and high-contrast themes and with reduced motion, and should use 44-pixel touch targets. They use Theme Manager's semantic tokens and, where selected, UI components. Text is rendered as text, never as HTML. Only public published albums emit `ImageGallery`, `ImageObject` or `CollectionPage` metadata. Members, contribution and submission pages are `Cache-Control: no-store`, `Referrer-Policy: no-referrer`, not frameable and not indexed.

The editing journey is Content Editor's: Gallery registers `galleryAlbumWidget` through the editor binding, and links with `editHref`. Publication, approval, scheduling and deletion stay in the source's workspace.

## 10. Permissions, isolation and data

Gallery declares **no permissions of its own**. The source declares and checks `publisher.<type>.view-draft`, `edit`, `publish` and `delete` for the three types; `publisher.members-album.read` for members' reading; and, for contribution-enabled types, `contribute`, `contribution-own` and `include`. Media checks `items:view`, `items:upload`, `items:use` and `originals:download`. Membership alone grants nothing, and hierarchy, creation or payment confers no access. No legacy `moderate` permission exists.

Albums belong to one group, which may be a personal group, within one tenant and installation. There are no mixed-group albums and no cross-tenant or cross-installation reads. Sources resolve scope and membership on the server.

Images, names, captions and identifiers are personal data. Gallery keeps them only in memory for the current view, stores nothing on the device, uses no analytics or tracking and never puts protected data in shared caches, metadata, prefetch, logs or history state. Retention, erasure, export, holds and audit evidence belong to the sources. Hosts must provide a report path for user content where the law requires one.

## 11. Limits and performance

`GALLERY_LIMITS`: 50 album summaries per page, 50 images per slice, 500 items per album, 50 assets per Media call, 4 concurrent provider calls and 2 pending view requests per view (the newest wins; older ones abort), read deadline 5,000 ms, revalidation interval 30,000 ms. With sources answering within 250 ms, view metadata for 50 summaries or images must reach p95 of 1 s or less with 50 concurrent viewers per installation, excluding image transfer.

## 12. Dependencies and unavailability

| Provider | Need | If absent or failing |
|---|---|---|
| Publisher | Required | Affected mode refused; a failed read is `unavailable` as a whole |
| Media | Required | Unresolved images are left out; a failed call makes the read `unavailable`. No original or cached substitute |
| Error Normalisation | Required | — (a library) |
| Theme Manager | Required for presentation | No screens; declaration-only mode is unaffected |
| Content Editor | Required for the editing journey | No Gallery editing; the source's headless operations remain |
| Workflow | Required for contributions, behind Publisher | Contributions refused; browsing and editing continue |
| UI, Profile, Configuration, Logging, Help, Search, SEO, Location, Reporting, Moderation | Optional | Native controls; no uploader name; composition values; no diagnostics; no wider enrichment |

Contributions, members-only albums and the featured photograph each degrade on their own; public browsing does not depend on them.

## 13. Help and messages

The package contributes native help under `help/` (source name `gallery`): contexts `gallery.browse`, `gallery.viewer`, `gallery.featured`, `gallery.edit`, `gallery.contribute`, `gallery.receipt`, `gallery.admin`, `gallery.integration` and `gallery.errors`. Viewer topics follow the audience of their screen; editing, contribution and administration topics are protected. Help is not a runtime dependency.

The package owns the message namespaces `gallery.nav`, `browse`, `album`, `viewer`, `featured`, `edit`, `contribute`, `receipt`, `status`, `error` and `help`, with a complete `en-GB` catalogue in `i18n/` covering every label, name, state and error code. Hosts may override messages; missing locales fall back to `en-GB`. Dates and numbers follow the viewer's locale. User content is never translated.

## 14. Test doubles, verification and compatibility

A consumer may replace Gallery with a double of `GalleryService`; a Gallery or provider team may replace providers with doubles of the §4 ports. `createGalleryFakes(seed)` from `./testing` supplies both and is refused outside tests. A conforming double must reproduce:

- the validation, bounds and error codes of §§5 and 7, including abort;
- two tenants, two groups, a personal owner, a guest, a member and an editor, with concealed absence for every unauthorised read;
- ineligible, revoked and missing images, an empty and a wholly withheld album, a listed album without a cover, paging with omitted items;
- featured periods across a daylight-saving change, an empty week and a refused overlap;
- submissions: every status, same and conflicting `requestKey`, stale version, lost result and cancellation after acceptance;
- source and Media `unavailable`, `conflict`, malformed results and unsafe addresses.

A double grants no production access and is no fallback.

An implementation conforms when an independent host, using only this document, composes it within 50 lines and the above is demonstrated against it; no store, API or duplicate authority exists; public, members, editing, featured and contribution journeys work with real providers; and accessibility and the §11 targets are met.

Versions follow Semantic Versioning. Adding an optional field, operation, slot or message is compatible. Removing or renaming anything here, changing a type key, permission, setting default or meaning, or tightening accepted input needs a new major version. Stored albums belong to the source; a field change migrates there. A deprecation is recorded in [CHANGELOG.md](CHANGELOG.md) and lasts at least one major version.

## 15. Open reconciliation

| Item | Needed from | Effect until resolved |
|---|---|---|
| Restricted type audience and `read` permission | Publisher contract (its design now specifies them) | `members-album` cannot be registered; members mode unavailable |
| Declared constraints and current-period query | Publisher contract (design specifies them) | `featured-photo` and constraint enforcement unavailable; no mode that relies on an unenforced rule may be enabled |
| Member contribution intake | Publisher contract (design specifies it), with Workflow | Contributions unavailable |
| Adapters for `GallerySourcePort`, `GalleryContributionPort` and `GalleryMediaPort` | Publisher and Media consumer contracts | Real composition blocked; doubles work |
| Scoped image resolution, original download, picker and upload components | Media consumer contract (design only today) | As above |
| Widget registration shape | Content Editor contract (none published) | Editing journey blocked |
| Theme composition | Theme Manager, which states its composition is blocked | Screens blocked |
| Site scope for settings | Configuration, whose scopes are platform, tenant, group and account | Hosts map site values through the composition |
| Report entry and report reasons | Moderation contract | Report control absent |

Providers own these; Gallery does not invent their interfaces. When a provider publishes one, this contract is checked against it and any change follows the compatibility rules above.
