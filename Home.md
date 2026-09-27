# SwiftNetworkKit

A modern, composable, protocol-oriented networking framework for Apple platforms.

Zero external dependencies · Swift 6 strict concurrency · 13 isolated actors · Single-flight 401 token refresh · SPKI SSL pinning

- **Version:** 1.1.0 (public API frozen; see [Versioning-and-Roadmap](Versioning-and-Roadmap))
- **Swift:** 6.0 (`swift-tools-version:6.0`, Swift 6 language mode)
- **Platforms:** iOS 16+, macOS 13+, tvOS 16+, watchOS 9+, visionOS 1+
- **Distribution:** Swift Package Manager
- **License:** Source-available proprietary. Use it in your apps, including commercial ones; do not redistribute, publicly fork, or rebrand it. See [FAQ-Licensing-and-Support](FAQ-Licensing-and-Support).
- **Repository:** https://github.com/ihusnainalii/SwiftNetworkKit
- **Docs site:** https://swiftnetworkkit.vercel.app/

## Why it exists

SwiftNetworkKit is a reusable client networking layer you drop into an app instead of hand-rolling
`URLSession` plumbing per project. It exists because every app re-implements the same things badly:
token refresh races, retry with backoff, certificate pinning, request cancellation, response
caching, redacted logging, and a test seam.

**What it solves**

- One typed `Endpoint` per API operation, decoded straight into your model.
- A single `NetworkError` at the public boundary; every `URLError`, `DecodingError`, keychain
  `OSStatus`, and trust failure is mapped into it.
- A `TokenManager` actor that handles concurrent 401s with a single-flight refresh and request
  queueing, so ten simultaneous requests trigger exactly one refresh.
- Drop-in certificate pinning where the app ships a `.cer` and writes one line; the package owns
  the `URLSession` delegate.
- A test double (`MockNetworkTransport`) that ships in the library, so consumers never touch the
  network in unit tests.

**Who should use it:** app teams that want a consistent networking layer across projects, and anyone who
needs pinning, OAuth, offline queueing, or automatic refresh without pulling in a large framework.

**Design principles**

1. **Zero dependencies.** Foundation, and platform frameworks behind `#if canImport`.
2. **Composed, not a god object.** `NetworkClient` wires together small components
   (`RequestBuilder`, `TokenManager`, `InterceptorChain`, `RequestQueue`, caches, transport).
3. **Protocol-oriented.** Every collaborator is a protocol with a real adapter and a test double.
4. **Modern Swift.** ~95% async/await and actors under Swift 6 strict concurrency; Combine and
   SwiftUI are optional `#if canImport` adapters.
5. **Everything is configuration.** No hardcoded URLs, timeouts, or pins in the package.

## Get started

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Architecture and Core Concepts](Architecture-and-Core-Concepts)

## Guides

| Topic | Page |
|---|---|
| Defining endpoints, request/response shape | [Defining Endpoints](Defining-Endpoints) |
| Auth strategies, token storage, automatic refresh, OAuth 2.0 | [Authentication and Token Refresh](Authentication-and-Token-Refresh) |
| Certificate and public-key pinning, security posture | [Security and Certificate Pinning](Security-and-Certificate-Pinning) |
| Retry, backoff, jitter, `Retry-After` | [Retry Policy](Retry-Policy) |
| Request/response interceptors | [Interceptors](Interceptors) |
| Cancellation, deduplication, reachability, concurrency | [Request Management](Request-Management) |
| HTTP response caching | [Caching](Caching) |
| Persisted offline replay queue | [Offline Request Queue](Offline-Request-Queue) |
| Multipart upload, file download, progress | [Uploads Downloads and Progress](Uploads-Downloads-and-Progress) |
| Pagination and parallel batch requests | [Pagination and Batch](Pagination-and-Batch) |
| Combine publishers and SwiftUI helpers | [Combine and SwiftUI](Combine-and-SwiftUI) |
| The `NetworkError` model | [Error Handling](Error-Handling) |
| Environments, logging, metrics, tracing | [Observability](Observability) |
| Mock transport and other test doubles | [Testing and Mocking](Testing-and-Mocking) |
| Recommended patterns + a full login-to-API example | [Best Practices and a Complete Example](Best-Practices-and-a-Complete-Example) |
| Known platform quirks, thread safety, performance notes | [Platform Notes Thread Safety and Performance](Platform-Notes-Thread-Safety-and-Performance) |
| Common questions, licensing, where to get support | [FAQ Licensing and Support](FAQ-Licensing-and-Support) |
| Semantic versioning and the roadmap | [Versioning and Roadmap](Versioning-and-Roadmap) |

## Demos

- **CLI tour** (`Sources/NetworkKitDemo/`): a scripted run through every feature against the public
  `jsonplaceholder.typicode.com` API. `swift run NetworkKitDemo`
- **SwiftUI app** (`Examples/SwiftUIDemo/`): a standalone iOS app with a searchable paginated user
  list, a POST form, an image downloader with a live progress bar, and a Diagnostics screen with two
  narrated walkthroughs (401 → refresh → retry, and an account-switch showing cache isolation).

## Reporting an issue or asking a question

Open a [GitHub Discussion](https://github.com/ihusnainalii/SwiftNetworkKit/discussions) for questions,
or a [GitHub Issue](https://github.com/ihusnainalii/SwiftNetworkKit/issues/new/choose) for a bug, with
your OS/Xcode versions and a minimal reproduction. Report a security vulnerability privately per
`SECURITY.md`, never in a public issue.
