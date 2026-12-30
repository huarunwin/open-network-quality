# Open Network Quality · ONQ

**Voluntary sharing · Local redaction · Direct to GitHub · Open & transparent · Anyone can view and download**

[中文](README.md) · [Submission protocol](docs/submission.md) · [Privacy](PRIVACY.md) · [Contributing](CONTRIBUTING.md)

ONQ is an open network quality initiative that invites people to voluntarily share network measurements from proxy subscriptions and VPS services to help others understand how performance varies by region, provider and time of day.

The client will redact sensitive information on your device and ask for confirmation before submission, without passing through any relay server. Once the dataset is published, anyone will be able to download samples, inspect test conditions and recalculate the statistics locally.

> **Design preview and [synthetic data](examples/airport.json) only. Please do not submit real measurements.** Client submissions and SQLite releases are not yet available.

## How would ONQ protect my privacy?

Under the proposed design, you choose test rounds and nodes on your device and review what will become public.

- **Local redaction.** The client excludes full subscription URLs, credentials, node addresses and your IP address from the submission. If a node name cannot be safely shared, the client replaces it with “脱敏节点” (redacted node) and keeps the protocol, latency and status.
- **Confirmation every time.** You can preview the full JSON, including subscription domains, network details and measurement times. Saving preferences or authorizing GitHub never submits data automatically.
- **Direct submission to GitHub.** Once you confirm, the client opens a public issue under your account directly on GitHub. No HuarunWin server or other submission relay handles the upload. The client includes no shared access token.

**Anyone can see your GitHub account, posting time and submission as soon as the issue opens.** Archive filenames and metadata would also include your numeric GitHub ID. Even with node names redacted, the combination of domains, cities and test times could reveal personal information. See the [privacy guide](PRIVACY.md).

## Who can download and verify the data?

Once the dataset is published, **anyone can download and inspect it without contributing first**. You can read individual accepted JSON records or download a SQLite database for offline queries.

The [submission protocol](docs/submission.md) and [data format](schemas/submission-v1.schema.json) are public. We plan to open source the validation, build and analysis code so anyone can rebuild the database from the same JSON files and verify the statistics.

## What can one submission tell us?

The [sample submission](examples/airport.json) contains two test rounds for one subscription. Each round covers three nodes. Times are local to Beijing (UTC+8).

| Time | Access network | Successful request latencies | Unsuccessful requests |
| --- | --- | --- | --- |
| 10:00 | China Unicom fixed broadband in Beijing | 38 ms, 52 ms | 1 timeout |
| 20:00 | China Mobile cellular service in Beijing | 56 ms, 96 ms | 1 connection failure |

Both successful requests took longer in the second round. The access network and time of day changed together, so these observations alone cannot tell us which factor explains the difference.

- **Two nodes can share a label.** Each round includes two entries labeled “脱敏节点” (redacted node). Keep both results. Neither the label nor the position in the list reliably identifies a node across rounds.
- **One person can share multiple results.** All six observations come from one submission. Participants choose which tests to share, so the sample success rate cannot establish service uptime.

## From an issue to a dataset

Maintainers plan to review submissions periodically and archive each accepted issue as one JSON file. Compare the [archive](examples/archive.json) with the [submission](examples/airport.json). The `data` field preserves the measurements. The `metadata` field adds the issue number, numeric author ID, creation time and acceptance time.

We plan to use GitHub Actions to build SQLite snapshots from specific Git commits and publish compressed databases, manifests and checksums in [GitHub Releases](https://github.com/huarunwin/open-network-quality/releases). Readers could query a snapshot offline and use its manifest to find the exact source revision.

## What you can do now

This repository contains a draft 1.0 protocol for proxy subscriptions, two JSON Schemas and synthetic examples. The VPS format is still open.

- Follow the [contribution guide](CONTRIBUTING.md) to validate the examples and reproduce the median latency of the four successful requests (54 ms).
- Compare the [submission protocol](docs/submission.md) with the [submission schema](schemas/submission-v1.schema.json) and [archive schema](schemas/archive-v1.schema.json).
- Review the [storage and release design](docs/storage.md) and suggest improvements.

The detailed guides are in Chinese. Review procedures, code and data licenses, and contribution terms are still under discussion. Please use synthetic examples.
