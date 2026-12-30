# Open Network Quality · ONQ

[中文](README.md) · [Submission example](examples/airport.json) · [Archive example](examples/archive.json)

ONQ is a proposed community dataset for comparing proxy subscription and VPS network performance across regions, access networks and time periods. Each published observation should be traceable to its measurement conditions and reproducible in an offline query.

**Design preview only.** The repository includes a draft proxy subscription format, JSON Schemas and synthetic examples. Please do not submit real measurements. Client integration, review automation, database builds and scheduled releases are pending. A separate VPS format is planned.

## Follow a measurement

1. A participant selects local test rounds and nodes, reviews the exact public payload and confirms each submission. The proposed client posts directly to GitHub Issues under the participant’s account.
2. An accepted issue becomes one JSON file. Its `data` object is the submission. The archive adds `metadata` from GitHub and the acceptance record.
3. A scheduled build will import accepted JSON at a pinned commit into a fresh SQLite database. Versioned releases will include a compressed snapshot, a manifest and checksums.

The sample contains six observations in two rounds on different networks. Four succeeded, one timed out and one failed. Identical redacted names do not identify the same node across rounds. The measurements describe a voluntary sample. They cannot establish regional uptime or prove provider identity.

**Publication is identifiable.** GitHub accounts, timestamps and contributions can be linked. Never post credentials, subscription URLs, node endpoints, personal labels or raw logs. Review [privacy boundaries](PRIVACY.md) and [contribution guidance](CONTRIBUTING.md) before participating. Code and dataset licenses are pending.

Detailed design documents in Chinese cover the [submission protocol](docs/submission.md) and [storage and release process](docs/storage.md).
