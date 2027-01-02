# Security policy

This project is a development alpha, not a production-hardened service. Report security problems to GoreeCloud Support, as described under [Report a problem](#report-a-problem). Do not publish secrets, exploit payloads or sensitive device data in public issues.

## Current guardrails
- No account access, permissions to contacts or files, telemetry SDK, background service or embedded browser. GIF search queries are transmitted to Openverse only after an explicit Search action; no automatic launch query or per-keystroke remote requests. Local sticker filtering remains on-device.
- HTTPS-only external requests with DNS answers screened for loopback, private, link-local and reserved destinations. Downloads reject redirects; preview requests permit only same-scheme HTTPS redirects to publicly resolving hosts.
- Refuse loopback/private/link-local URL targets, non-GIF/PNG payloads and downloads larger than 25 MiB. Validate GIF logical dimensions or PNG IHDR fields/CRC before use; reject zero, excessive or malformed headers (16 million pixels, 8,192 per side). This is a header-level sanity check, not a full image decode, proof against decompression bombs or a malware scan.
- Local imports use Android's explicit system document picker or a single-image Android Share target with an additional in-app confirmation; inbound shares restrict GIF/PNG MIME declarations, `content://` provenance, a single ClipData item and consistent EXTRA_STREAM/ClipData URI sources. Both paths enforce the 25 MiB limit, apply GIF/PNG header validation, copy only to app-private files and roll back on DataStore failure. No broad storage access or persistent document-provider grant is requested.
- The Coil thumbnail/preview disk cache uses an explicit 64 MiB maximum under app-private Android cache storage, separately from durable favorites; cache pruning must not delete user-saved originals.
- Media revalidation before sharing/exporting: app-private favorites that fail GIF/PNG signature or size validation produce an actionable error and are never silently deleted. Invalid temporary cache is replaced; only files in cache/shares are eligible for quota eviction.
- Persisted local favorite filenames must exactly match the SHA-256-derived identifier and GIF/PNG extension expected for that media record; malformed paths cannot direct previews outside the private favorites directory.
- Scoped MediaStore exports are treated as successful only after the source byte count was copied and the row was published; incomplete/failed transactions attempt to delete the pending row without masking the original error.
- Unreadable or partially malformed DataStore favorite indexes fail closed rather than silently becoming empty; the app surfaces a persistent Saved warning and prevents overwriting those records. A failed index write attempts to roll back only a newly created favorite, not preexisting user media.
- The QA-only cross-app fixture is built as a separate Android package, not bundled into the consumer APK. Its generated media provider is non-exported, read-only and only accessible via explicit per-intent URI grants; the fixture has no network permissions.
- App-private favorites; explicitly permissioned temporary Android content URI sharing. `ACTION_GET_CONTENT` responses require an explicit item choice, restrict GIF/PNG MIME types and grant only temporary read access to the selected item.
- Gradle and dependency versions pinned; source review and CI remain ongoing.

## Open risks
- Third-party media can change or vanish; trust and content moderation is not exhaustive.
- Openverse anonymous rate limits and availability vary.
- DNS rebinding and providers' preview redirect behavior merit additional controls and testing.
- Memory/battery impacts of animated media and malicious crafted images need device tests.
- No penetration test, supply-chain SBOM acceptance, signed release or MIPS release clearance.

Do not install development APKs from untrusted sources.

## Report a problem

Security problems in GIF's go to **GoreeCloud Support**, like those of every GoreeCloud product. Please don't open a public issue.

1. Open the [private form](https://github.com/GoreeCloud/support/security/advisories/new). Only GoreeCloud can read what you write there. You need a GitHub account.
2. Write "GIF's", and the version or the commit.
3. Say what happens and how to make it happen again. Leave out passwords, keys and personal data, yours and those of other people.

Support has no server of its own yet. Until it has, this form on GitHub takes its place.
