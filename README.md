![Zelijah — personal profile cover](https://github.com/user-attachments/assets/3a862727-5ad3-452c-80f6-213d692fbd2b)

# Hey, I'm Zelijah. 👋

**Founder · Software Engineer · Creative Technologist**

I build software and cryptographic infrastructure for a more verifiable digital world.

I'm the founder and lead developer of [Majikah Solutions OPC](https://majikah.solutions), a Philippine software and cryptographic technology company building privacy-first applications, reusable developer foundations, and security-conscious digital systems.

My work spans post-quantum cryptography, digital identity, content signing and verification, encrypted communication, developer infrastructure, and desktop applications.

I enjoy working across the entire stack—from cryptographic primitives and protocol design to APIs, SDKs, desktop applications, and the systems required to ship and maintain them.

[Website](https://www.thezelijah.world) · [LinkedIn](https://www.linkedin.com/in/jedlsf) · [ORCID](https://orcid.org/0009-0005-2795-7747) · [Zenodo](https://doi.org/10.5281/zenodo.23208491)

[![GitHub Sponsors](https://img.shields.io/github/sponsors/jedlsf?style=for-the-badge)](https://github.com/sponsors/jedlsf)

<a href="https://www.abuseipdb.com/user/267920" title="AbuseIPDB is an IP address blacklist for webmasters and sysadmins to report IP addresses engaging in abusive behavior on their networks">
  <img src="https://www.abuseipdb.com/contributor/267920.svg?theme=dark" alt="AbuseIPDB Contributor Badge" width="321" height="80" style="height: auto;">
</a>

---

## What I'm building

Most of my current engineering work lives in the [Majikah](https://github.com/Majikah) ecosystem.

**Majikah builds both the products and the underlying cryptographic infrastructure that powers them.**

| Project | What it does |
|---|---|
| **[Majik Signature](https://github.com/Majikah/majik-signature)** | Local-first digital signing and verification with hybrid classical and post-quantum signatures. |
| **[Majik Key](https://github.com/Majikah/majik-key)** | A mnemonic-based, multi-algorithm cryptographic identity and key-management system. |
| **[Majik File](https://github.com/Majikah/majik-file)** | A versioned encrypted file-container format with post-quantum key establishment and authenticated streaming. |
| **[Majik Envelope](https://github.com/Majikah/majik-envelope)** | Hybrid post-quantum encrypted message envelopes. |
| **[Majik Message](https://github.com/Majikah/majik-message)** | Privacy-oriented encrypted communication. |
| **[Majik Universal ID](https://github.com/Majikah/majik-universal-id)** | Cryptographic identity profiles and verifiable identity records. |
| **[Majik SLink](https://github.com/Majikah/majik-slink)** | Signed claims that associate cryptographic identities with public URLs and online resources. |
| **[Majik Notary](https://github.com/Majikah/majik-notary)** | Cryptographic hash anchoring and verification through blockchain integrations. |

Explore the [Majikah GitHub organization](https://github.com/Majikah) for the complete collection of public libraries, SDKs, specifications, and integrations.

## Engineering highlights

Some of the technical work I'm particularly proud of:

### Algorithm-agile post-quantum digital signatures

**Majik Signature · Protocol V2 · TypeScript + Rust**

Since Majik Signature 2.0.0, its V2 protocol supports algorithm-agile signing and verification through a registered signature-handler architecture.

Supported post-quantum signature families include:

| Algorithm family | Supported parameter sets | Standard / status |
|---|---|---|
| **ML-DSA** | ML-DSA-44, ML-DSA-65, ML-DSA-87 | NIST FIPS 204 |
| **SLH-DSA** | All 12 SHA2 and SHAKE parameter sets | NIST FIPS 205 |
| **Falcon** | Falcon-512 and Falcon-1024 (padded Round 3 implementations) | Experimental |

The default hybrid signing profile combines:

**Ed25519 + ML-DSA-87**

Applications can select alternative supported algorithm combinations through the V2 signing architecture.

### A multi-algorithm cryptographic identity

**Majik Key · TypeScript + Rust**

Designed a deterministic, recoverable identity model based on BIP-39 mnemonics.

Its core key families include:

- Ed25519 and X25519 for classical signing and key agreement.
- ML-DSA-87 (FIPS 204) for post-quantum signatures.
- ML-KEM-768 (FIPS 203) for post-quantum key encapsulation.

Additional registered algorithms include ML-DSA, SLH-DSA, and experimental Falcon implementations.

Private key material is encrypted at rest using AES-256-GCM, with an Argon2id-derived vault key.

Key generation and derivation are local-first operations.

### Custom encrypted file-container architecture

**Majik File · MJKB V4**

Developed a versioned encrypted binary container format featuring:

- ML-KEM-768 recipient key establishment.
- HKDF-SHA-256 key derivation.
- AES-256-GCM authenticated encryption.
- Deterministic CBOR metadata.
- Chunked encrypted records.
- An authenticated final manifest.
- Streaming workflows and legacy-format compatibility.

### Cross-language cryptographic infrastructure

**TypeScript + Rust + Tauri**

Built interoperable cryptographic libraries, native implementations, application clients, and Tauri v2 desktop integrations.

This includes version-aware signing and verification, batch operations, detached signature envelopes, multi-party signing workflows, and native-path streaming.

### Registered cryptographic file formats

Developed portable signature and signature-map formats with registered IANA media types:

- [`.mjksig` — Majik Signature](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksig)
- [`.mjksmap` — Majik Signature Map](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksmap)

These registrations make the formats identifiable through standard Internet media-type infrastructure.

## Products I've shipped

I care about taking projects beyond the repository: building the release pipeline, packaging the software, and making it available to actual users.

### Majik Signature

[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-Get_the_app-0078D4?logo=microsoft&logoColor=white&style=for-the-badge)](https://apps.microsoft.com/detail/9PL9G3XZVD1X)
[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-181717?logo=github&logoColor=white&style=for-the-badge)](https://github.com/Majikah/majik-signature-desktop-releases/releases/latest)
[![Web App](https://img.shields.io/badge/Web_App-Open-0A7E87?style=for-the-badge)](https://signature.majikah.solutions)

Majik Signature is available through the Microsoft Store, a browser-based application, and official Windows and Linux distribution channels.

The desktop release pipeline produces:

- Windows: `.exe`, `.msi`, and `.msix`.
- Linux: `.deb`, `.rpm`, `.AppImage`, and `.tar.gz`.
- SHA-256 release checksums.
- A machine-readable release manifest.
- An SPDX software bill of materials (SBOM).

[View the latest desktop release](https://github.com/Majikah/majik-signature-desktop-releases/releases/latest).

### LibreOffice integration

[![LibreOffice Extension](https://img.shields.io/badge/LibreOffice-Extension-18A303?logo=libreoffice&logoColor=white&style=for-the-badge)](https://extensions.libreoffice.org/)
[![Source Repository](https://img.shields.io/badge/GitHub-Source-181717?logo=github&logoColor=white&style=for-the-badge)](https://github.com/Majikah/majik-signature-libre-office)

Built **Majik Signature for LibreOffice**, bringing cryptographic signing, verification, multi-signer envelopes, and sealing workflows into the office suite.

The integration uses native LibreOffice UNO interfaces, a local Rust bridge, and the existing Majik Signature cryptographic SDKs.

[Product integration details](https://majikah.solutions/products/majik-signature/ext/libre-office).

## Recognition & security

### Philippine startup recognition

Majikah Solutions OPC is recognized as a **Qualified Startup Business under the Philippine Innovative Startup Act (Republic Act No. 11337)**.

The company's Certificate of Startup Registration was issued by the Department of Information and Communications Technology (DICT) following verification by the ISA Review Committee.

[![Qualified Startup Business](https://img.shields.io/badge/Startup_Philippines-Qualified_Startup_Business-0066A1?style=for-the-badge)](https://startup.gov.ph/verify/ISA-2026-00024)

[Verify Certificate · ISA-2026-00024](https://startup.gov.ph/verify/ISA-2026-00024) · [View Majikah on Startup Philippines](https://startup.gov.ph/startups/view/?id=6a71f10688cff71ca40b9fcf)

### Independent security software recognition

Majik Signature binaries from v0.15 onward have been whitelisted by both Avast and Kaspersky.

[![Avast Threat Labs — Whitelisted](https://img.shields.io/badge/Avast_Threat_Labs-Whitelisted-FF7800?logo=avast&logoColor=white)](https://www.linkedin.com/pulse/majik-signature-now-officially-whitelisted-avast-majikah-solutions-u9uhc)
[![Kaspersky — Whitelisted](https://img.shields.io/badge/Kaspersky-Whitelisted-006DAB)](https://www.linkedin.com/pulse/majik-signature-now-officially-whitelisted-kaspersky-ypcec/)

This recognition concerns submitted application binaries and distribution files. It is an additional software-distribution trust signal, not a security certification or a substitute for an independent security audit.

## Open-source package security · Socket.dev

I publish reusable TypeScript and Rust packages through npm and crates.io.

I also make package-security information accessible through [Socket.dev](https://socket.dev/), including package-level and dependency-risk visibility.

### TypeScript · npm

[![Majik Signature](https://badge.socket.dev/npm/package/@majikah/majik-signature/2.0.1)](https://socket.dev/npm/package/@majikah/majik-signature)
[![Majik Key](https://badge.socket.dev/npm/package/@majikah/majik-key)](https://socket.dev/npm/package/@majikah/majik-key)
[![Majik File](https://badge.socket.dev/npm/package/@majikah/majik-file)](https://socket.dev/npm/package/@majikah/majik-file)
[![Majik Envelope](https://badge.socket.dev/npm/package/@majikah/majik-envelope)](https://socket.dev/npm/package/@majikah/majik-envelope)

### Rust · crates.io

[![Majik Signature](https://badge.socket.dev/cargo/package/majik-signature)](https://socket.dev/rust/package/majik-signature)
[![Majik Key](https://badge.socket.dev/cargo/package/majik-key)](https://socket.dev/rust/package/majik-key)
[![Majik File](https://badge.socket.dev/cargo/package/majik-file)](https://socket.dev/rust/package/majik-file)
[![Tauri Signature Plugin](https://badge.socket.dev/cargo/package/tauri-plugin-majik-signature-client)](https://socket.dev/rust/package/tauri-plugin-majik-signature-client)

These are live package-level indicators, not claims of certification or guaranteed vulnerability-free dependencies.

## Independent projects & experiments

A few projects outside the core Majikah ecosystem, including independent mathematical and computational experiments:

- **[PPG Engine — Polynomial Permutation Geometry](https://github.com/jedlsf/ppg-engine)** — an experimental TypeScript mathematical engine combining cube-facelet geometry, exact modular polynomial arithmetic, and reversible geometric and algebraic transformations. Features a layered architecture for geometry, polynomial state, and transformations, with immutable state, composition, and undo/redo.
- **[Majik Blender Edu](https://github.com/jedlsf/majik-blender-edu)** — a Blender add-on and analysis toolkit for recording creative work sessions and helping educators review project activity and submission integrity.
- **[Majik Runway](https://github.com/jedlsf/majik-runway)** — a financial modelling engine for cash flow, operating runway, and burn-rate scenarios. [Live demo](https://www.thezelijah.world/tools/finance-majik-runway).
- **[PriceGenie](https://github.com/jedlsf/PriceGenie)** — a cost-based pricing calculator designed to help freelancers, makers, and small businesses reason about sustainable pricing.

## How I work

I care about building software that is useful, understandable, and maintainable—not just technically impressive.

- **Security with clear boundaries.** Standards-led engineering and honest explanations of what a system does and does not protect against.
- **Privacy and user control.** Local-first execution and minimal data collection are worth designing for from the beginning.
- **Developer experience.** Good APIs, strong types, clear documentation, and predictable behavior matter as much as the underlying implementation.
- **Practical architecture.** Systems should solve real problems without unnecessary complexity.

## Technologies I work with

| Area | Tools and technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, Rust, Python |
| **Frontend & desktop** | React, Next.js, Vite, Tauri, Three.js |
| **Backend & infrastructure** | Node.js, Cloudflare Workers, PostgreSQL, Supabase, Redis |
| **Cryptography** | Ed25519, X25519, ML-KEM-768, ML-DSA, SLH-DSA, Falcon, AES-256-GCM, Argon2id |
| **Data & protocols** | CBOR, JSON, binary formats, cryptographic hashing, versioned protocols |

This is a snapshot of the technologies I actively use, not an exhaustive list or a claim of equal depth across every technology.

## A little beyond software

Before focusing on software full-time in late 2023, I worked as a recording artist and producer under the name **Zelijah**.

That chapter included a Sony Music Philippines 360 deal and two Awit Award nominations.

I also have a background in 3D art, animation, and creative education. I taught 3D modelling and animation at [MINT College](https://mintcollege.com/), and created **[Maharlika](https://www.thezelijah.world/maharlika)**, an original alternate-history Filipino universe expressed through world-building, visual art, music, and design.

That creative experience still shapes how I approach engineering: software is not only logic and infrastructure; it is also a medium for making ideas tangible.

[Spotify](https://open.spotify.com/artist/2y064CoJnQj4Nix1RV0Rlu) · [YouTube](https://www.youtube.com/@ZelijahOfficial) · [Maharlika](https://www.thezelijah.world/maharlika)

## Writing & technical work

- **[Majik Key — Technical Whitepaper](https://doi.org/10.5281/zenodo.23208491)** — design notes on mnemonic-derived, multi-algorithm cryptographic identities.
- **[IANA `.mjksig` registration](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksig)** — registered media type for Majik Signature containers.
- **[IANA `.mjksmap` registration](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksmap)** — registered media type for signature maps.

## Protocol specifications & Internet-Drafts

### MajikTimestamp

**[MajikTimestamp: A Signed Timestamp Attestation Format](https://datatracker.ietf.org/doc/draft-fabian-majiktimestamp/)**

Authored an individual IETF Internet-Draft specifying a versioned signed timestamp-attestation format.

The specification defines:

- Digest-bound timestamp assertions.
- Timestamp-authority identity and nonce binding.
- Versioned V1 and V2 record models.
- Canonical signed-payload construction.
- Issuance and verification behavior.
- Explicit separation of cryptographic validity, external authority trust, and time accuracy.

The document is currently published as `draft-fabian-majiktimestamp-00`, with intended status Informational.

**This is an active Internet-Draft, not a published RFC or an IETF-endorsed standard.**

## Open source & collaboration

I publish and maintain reusable cryptographic libraries, SDKs, developer tools, and applications through [Majikah on GitHub](https://github.com/Majikah).

Project repositories are the source of truth for each package's current status, license, documentation, and contribution guidelines.

I'm glad to connect with developers, researchers, product teams, and people working on digital trust, cryptography, developer tooling, and creative technology.

## Connect

- **Personal:** [thezelijah.world](https://www.thezelijah.world)
- **Company & partnerships:** [Majikah Solutions](https://majikah.solutions) · [business@majikah.solutions](mailto:business@majikah.solutions)
- **Professional:** [LinkedIn](https://www.linkedin.com/in/jedlsf)
- **Research identity:** [ORCID](https://orcid.org/0009-0005-2795-7747)

---

**Building worlds—and the tools to protect what we create.**
