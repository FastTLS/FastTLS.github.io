# imitate profile generator

## Source maintenance and released data (2026-12-17)

Published `imitate v0.1.4` includes Windows profiles based on Chrome **159.0.8154.108**, Edge **159.0.4402.55** and Firefox **162.0.1**, at data revision `browser-269fba07cce9aef8`, with 154 entries in the complete catalog. Select `chrome/159/windows`, `edge/159/windows` or `firefox/162/windows` explicitly. Existing default selectors remain compatible and do not necessarily select these measured versions. The services accept explicit names `chrome159`, `edge159` and `firefox162`.

The [source-maintenance workflow](https://github.com/FastTLS/imitate/blob/8adc1867c3c8729aa9ed5518d648079cee6d6eea/.github/workflows/browser-maintenance.yml) offers six daily opportunities with cron `17 2,6,10,14,18,22 * * *` (UTC). Repeated capture is skipped only when the actual successful Chrome, Edge and Firefox captures are all less than 18 hours old; a green lightweight skip does not refresh that clock. GitHub scheduling can be delayed and queued jobs can be dropped. Configuration alone is not automatic-event acceptance. The new configuration's [real schedule event 50010137571](https://github.com/FastTLS/imitate/actions/runs/50010137571) was created on December 17 at 08:26:52 UTC and completed successfully at 08:28:45 UTC. Workflow/selector content hashes matched both the default branch and the run's source; select, all three capture jobs and adopt succeeded. This was a three-product pipeline execution, not a lightweight skip. It does not establish a changed catalog, automatic consumer upgrades or whole-browser/H3-fingerprint equivalence. Manual execution is separate evidence, and the earlier 08:04 UTC unobserved state remains an as-of historical record. See [GitHub scheduling limits](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).

Each product collects five fresh cold processes in each of three TLS/H1/H2 scenarios. An independent adoption job checks raw observations, complete Specs and six online/offline replays before a normal fast-forward data commit to the default branch. Capture is read-only and adoption has limited write permission. Failures retain evidence; tags are not moved and branches are not force-updated. Unchanged versions and inputs can reuse verified evidence from the same source while still exporting a fixed snapshot.

Evidence covers only Windows x64 cold navigation: Chrome en-US headed/minimized, Edge en-US offscreen with software graphics, and Firefox zh-CN headless. Chromium extension membership/parameters do not establish randomized-order distribution equivalence. Resumption, ECH, other systems, H3 and whole-browser behavior remain unverified; ML-DSA remains advertised-only. Chrome's local SHA256 is not a vendor-published checksum.

**Source adoption, module publication and consumer upgrades are verified separately.** Python **0.7.4** and Node **0.16.4** have completed formal publication, provenance and installation checks. Fetch **v0.3.3**, RPC **v0.3.4**, MITM **v0.1.5** and fcurl **v0.2.4** have completed formal publication and installation validation with this module. The November 22 Python 0.7.3, Node 0.16.3 and corresponding service/CLI releases were delivered with imitate v0.1.3. Source maintenance does not publish consumers, and import/session/request operations never download updates. Older installations require an explicit upgrade or a digest-reviewed per-product Bundle import/pin/rollback through the existing `ProfileStore`. Raw captures and snapshots are available in [Actions](https://github.com/FastTLS/imitate/actions/workflows/browser-maintenance.yml); the published source module is [v0.1.4](https://github.com/FastTLS/imitate/releases/tag/v0.1.4).

```sh
go get github.com/FastTLS/fastls@v0.2.1
go get github.com/FastTLS/imitate@v0.1.4
go run github.com/FastTLS/imitate/cmd/imitate-export@v0.1.4 -output fingerprints.json
```

A Go offline Provider loads the complete catalog export. Python/Node ProfileStore accepts per-product ProfileBundle v1, not the full catalog snapshot. A Bundle is a fixed version, not a subscription to future data. Normal Python/Node platform packages include the native library and fixed data without requiring Go. Manual capture remains available for [Firefox](https://github.com/FastTLS/imitate/blob/v2/tools/firefox/README.md), [Chrome/Edge](https://github.com/FastTLS/imitate/blob/v2/tools/chromium/README.md), with [maintenance and recovery instructions](https://github.com/FastTLS/imitate/blob/v2/tools/maintenance/README.md).


The independent generator at github.com/FastTLS/imitate produces protocol profiles and identity headers. It does not send HTTP requests. Fastls applies its output through the request library's imitate adapter.

## Install and resolve

```sh
go get github.com/FastTLS/imitate@v0.1.4
```

```go
provider := imitate.New()
result, err := provider.Resolve(context.Background(), profile.ResolveRequest{
    Selector: "chrome/155/windows",
    Policy:   profile.AllowCompatible,
})
```

Generator/Provider values may be shared; use separate request Options. The complete application setup imports the generator and request adapter separately:

```go
import (
    fastls "github.com/FastTLS/fastls"
    "github.com/FastTLS/fastls/imitate"
    generators "github.com/FastTLS/imitate"
)

options := fastls.Options{FingerprintProvider: generators.New()}
match, err := imitate.Use(&options, "chrome/155/windows")
```

## IDs, catalogs, and evidence

Canonical browser IDs use product/version/platform[/variant]. Only the installed finite catalog is supported. Legacy short names, old platform/version orderings, compat-v1, and LegacyUAFirst routing are removed from official generation. Downstream adapters may translate old names. Resolve no longer selects or validates using the user's actual HTTP UA; explicit user header overrides belong to Fastls Options and do not change protocol recipes/order.

UA utility coverage is broader than the fingerprint catalog. Use List for actual profile availability. Browser profiles may use recorded protocol baselines without establishing complete current real-browser equivalence.

The 2026-10-25 source catalog migrated 149 browser profiles and three native baselines to complete Spec for both online resolution and offline export. browser-specs.json is the maintained protocol source; internal/recipes remains historical compatibility tooling, not the official TLS execution path. Canonical historical IDs, including legacy-ja4r, retain their names but now resolve complete Spec. Migration does not itself add browser validation. Unsupported cryptographic claims are explicitly advertised_only rather than negotiation support.

Edge 151–156 Windows profiles were compared with official stable browsers for en-US top-level navigation headers, H1 case, protocol-specific fields, signature lists, GREASE, and extension ordering. Offline bundles preserve per-connection randomization. Evidence is testdata/edge-windows-20261025.json. Other platforms, patch releases, scenarios, and full ECH random distributions remain unverified. Current uTLS cannot verify ML-DSA CertificateVerify; RSA/ECDSA regression coverage is separate. RecordedOnly does not upgrade that limited evidence into complete equivalence.

Protocol-header/signature-capability revisions require matching profile/core versions. A local workspace may bind unpublished modules; remote releases must publish the matching specification/backend first. Do not assume data-only updates implement backend features.

## Native baselines

- library/fastls/2/any/portable-h1
- library/fastls/2/any/portable-h2
- client/fastls-probe/1/any/portable-h1

These are executable project-defined TLS1.2/1.3 baselines, not captured curl/Python/other clients. library profiles generate no UA/Client Hints; client uses fastls-probe/1. Browser entries provide compatible profiles; library/client entries resolve complete Spec directly.

## Offline export

List returns this version's canonical IDs without old aliases/compat-v1. Export returns a closed Bundle with specification/provider/data revisions. Individual exports do not establish that all real-browser random distributions were verified.

```sh
go run ./cmd/imitate-export -output fingerprints.json
go test ./...
```

Fastls imitate.Register(data) creates an isolated read-only Provider, without global registration or download scripts. The data repository stores evidence and fixed outputs; executable recipe maintenance lives here.

Stable module version is v0.1.4. Default-branch data revisions are not automatically new published module releases. Explicit user header values, including empties, override defaults. WithUserAgent changes HTTP UA, not TLS. Unknown profiles fail. See [fingerprint concepts](../concepts/fingerprints.md).

Owned code uses [Apache-2.0](https://github.com/FastTLS/imitate/blob/v2/LICENSE); consult [NOTICE.md](https://github.com/FastTLS/imitate/blob/v2/NOTICE.md) for origins and rights boundaries. Product names belong to their owners and imply no endorsement. Report redacted issues at [the repository](https://github.com/FastTLS/imitate/issues); see [authorized use and disclaimer](../legal.md).


---

Source: [FastTLS/imitate · README.md](https://github.com/FastTLS/imitate/blob/98e5d3b7f86c90607a5c18153ae53694a830fc09/README.md). Reviewed 2026-12-17.

v0.1.1 updates license and origin materials without refreshing the browser catalog. The profile module remains v0.1.0.
