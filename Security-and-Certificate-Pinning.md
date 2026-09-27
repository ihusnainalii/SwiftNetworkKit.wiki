# Security and Certificate Pinning

## Security posture

| Area | What SwiftNetworkKit does |
|---|---|
| Transport | System TLS via `URLSession` (TLS 1.2 floor). No ATS exceptions, no `allowsArbitraryLoads`. |
| Cryptography | SHA-256 only: `CryptoKit` on Apple platforms, a vetted pure-Swift FIPS 180-4 fallback where it is absent. No MD5 / SHA-1 / DES / RC4 / ECB anywhere. |
| Randomness | `SecRandomCopyBytes` for PKCE; `SystemRandomNumberGenerator` (CSPRNG on Apple platforms) elsewhere. |
| Certificate pinning | Opt-in, additive to system chain validation, fails closed. See below. |
| Token storage | Keychain, device-only, not iCloud-synced by default. |
| Logging | `Redactor` strips `Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`, token-bearing body keys, and sensitive URL query values (`access_token`, `api_key`, `signature`, `code`, …) at every log level. |
| At-rest | Disk cache and offline queue write with `.completeFileProtectionUnlessOpen` (encrypted while the device is locked). `Set-Cookie` and other credential headers are never written to the cache. |
| Metrics | Failure events sent to a `NetworkMetrics` sink carry no request or response body, and credentials in headers and URLs are masked. |
| Deserialization | Archived offline requests are stored as `Codable` JSON (no `NSKeyedUnarchiver`); `JSONDecoder` for responses. |
| CI | `gitleaks` secret scan, SwiftLint `--strict` (`force_cast` / `force_try` are errors), ThreadSanitizer + AddressSanitizer. |

Full review: `Documentation/SecurityAudit.md` in the repo. Reporting a vulnerability: `SECURITY.md`
(never a public issue).

## Certificate and public-key pinning

The app ships its `.cer` / `.der` files and writes one line. The package owns the `URLSession`
delegate, challenge handling, and trust evaluation.

```swift
var config = NetworkConfiguration(baseURL: "https://api.acme.com")

// pin the leaf/intermediate certificate (bundle it as a resource):
config.sslPinning = .certificateResources(["acme-2025", "acme-2026"])

// or pin the public key (SPKI SHA-256), which survives certificate renewal with the same key:
config.sslPinning = .publicKeys(["sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA="], hosts: ["api.acme.com"])

// or discover the values first (never blocks; logs the sha256/... to paste above):
config.sslPinning = .development(.publicKeys([]))

// default:
config.sslPinning = .disabled          // normal system TLS, no delegate installed
```

- The system chain is validated (`SecTrustEvaluateWithError`) **before** pin matching; pinning is
  additive, not a replacement.
- A mismatch fails the request with `NetworkError.sslPinningFailed(host:)` and never falls back to
  "allow". A failed pin check logs whether the system chain evaluation or the pin match failed, and
  which pins the server actually presented, so a rotation outage is diagnosable from the log.
- Hosts the configuration does not cover keep normal system TLS: enabling pinning for one host
  never weakens TLS for another.
- Multiple pins per host support certificate rotation: deploy the new pin alongside the old, then
  remove the old after the cert rolls.
- A missing or unreadable resource, or a malformed hash, fails `NetworkClient` initialization, not
  silently at request time.
- `.development` / record-only mode logs the observed pins for adoption; it does not enforce a pin,
  but the OS system-trust evaluation still applies.

**Best practice:** pin the public key, not the certificate, and always deploy two pins so a rotation
is not an outage.

## Next

- [[Retry Policy|Retry-Policy]]
- [[Observability]]: redaction of query items and headers in your own logging
