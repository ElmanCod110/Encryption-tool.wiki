# Threat Model

This document summarizes the active V14 threat model and its security boundaries.

## Assets

The primary assets are:

- plaintext project contents
- user password
- user pattern
- package root keys
- recovery keys
- package metadata
- encrypted filenames
- package access tokens
- restore tokens
- account credentials
- audit records
- release signing keys

## Adversaries

V14 considers an attacker who may be able to:

- modify package/archive bytes
- upload malformed archives repeatedly
- tamper with encrypted blobs
- replay operation identifiers
- attempt path traversal
- exploit platform-specific device-name/path behavior
- perform repeated authentication attempts
- obtain access to public package artifacts without decryption credentials
- replace a release artifact after publication

## Security goals

### Confidentiality

A storage-only attacker should not be able to recover plaintext project contents or plaintext filenames merely by obtaining the encrypted package.

### Integrity

Modified metadata or ciphertext should fail authenticated verification before restore output is produced.

### Restore safety

A malicious package should not be able to traverse outside the restore destination, overwrite existing output, or create silently conflicting paths.

### Resource safety

Parsing and archive extraction should be bounded so malformed input cannot request unbounded resources through metadata alone.

### Credential safety

Repeated credential failures should be rate-limited, and operational error messages should avoid revealing unnecessary internal distinctions.

### Release trust

The release artifact should be verifiable against an independent trust root rather than trusting only a key embedded inside the artifact.

## Explicit non-goals

V14 does not claim to protect against:

- malware already running with full host privileges;
- arbitrary code execution already controlling the PHP process;
- compromised operating-system administrators;
- forgotten passwords;
- lost recovery keys;
- every possible side channel;
- every future implementation flaw;
- a compromise of the user's endpoint;
- cryptographic equivalence between the V13 browser client and V14 server engine.

## Main controls

| Threat | Main controls |
|---|---|
| Credential guessing | Argon2id13, strong input policy, rate limiting |
| Package tampering | AEAD, blob SHA-256, Merkle verification |
| Header swapping | Header binding in authenticated context |
| Filename tampering | Authenticated encrypted names |
| ZIP traversal | Strict archive path validation |
| Restore traversal | Strict restore-name/path validation |
| Existing-path overwrite | Preflight + fail-on-existing-path |
| Partial writes | Temporary files + atomic rename |
| Blob smuggling | Unreachable-blob rejection |
| Replay | Locked replay guard |
| Cross-site state changes | CSRF + same-origin checks |
| Session theft impact | strict cookies, session ID regeneration |
| Public release replacement | Ed25519 + external trust root |
| Dependency risk | Composer plugin disabled + audit |
| Audit manipulation | SHA-256 hash chain |
| Resource exhaustion | entry, size, depth, count and request limits |

## Assumptions

The system assumes:

- the PHP runtime and Sodium implementation are not already compromised;
- the filesystem permissions are correctly configured;
- production secrets are protected;
- TLS is correctly deployed when required;
- release keys remain private;
- users protect their password, pattern, and recovery key;
- administrators do not expose `storage/` publicly.

## Residual risk

The major residual risks documented by the project are:

- host compromise
- deployment misconfiguration
- credential loss or theft
- dependency supply-chain compromise
- browser-side compromise of V13
- operational mistakes involving release keys
- absence of an independent third-party cryptographic audit

## Security posture language

Avoid statements such as:

```text
"100% secure"
"unbreakable"
"99.99% secure"
```

Prefer statements tied to evidence:

```text
"V14 implements an authenticated package format with explicit key separation,
fail-closed parsing, bounded archive processing, preflight no-overwrite restore,
and release integrity verification."
```

The project treats the combination of a documented threat model, adversarial tests, reproducible builds, and independent review as the appropriate long-term security evidence.
