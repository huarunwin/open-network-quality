# Open Network Quality · ONQ

[中文](README.md) · [Submission protocol](docs/submission.md) · [Privacy](PRIVACY.md) · [Contributing](CONTRIBUTING.md)

ONQ aims to help people compare network performance across regions, providers and times of day through voluntary contributions from proxy subscription and VPS users. Our goal is for anyone to inspect the conditions behind each measurement, check the samples and recalculate published statistics locally.

> **Design preview only. Please do not submit real measurements.** This repository contains a draft 1.0 protocol for proxy subscriptions, two JSON Schemas and synthetic examples. The VPS format is still open. Client submissions and SQLite releases are not yet available.

## What can one submission tell us?

The [sample submission](examples/airport.json) contains two test rounds for one subscription. Each round covers three nodes. Times are local to Beijing (UTC+8).

| Time | Access network | Successful request latencies | Unsuccessful requests |
| --- | --- | --- | --- |
| 10:00 | China Unicom fixed broadband in Beijing | 38 ms, 52 ms | 1 timeout |
| 20:00 | China Mobile cellular service in Beijing | 56 ms, 96 ms | 1 connection failure |

Both successful requests took longer in the second round. The access network and time of day changed together, so these observations alone cannot tell us which factor explains the difference.

- **Two nodes can share a label.** Each round includes two entries labeled “脱敏节点” (redacted node). Keep both results. Neither the label nor the position in the list reliably identifies a node across rounds.
- **One person can share multiple results.** All six observations come from one submission. Participants choose which tests to share, so the sample success rate cannot establish service uptime.

## How participation would work

Participants would select test rounds and nodes locally, then preview the names, subscription domains and network details to be published. The client would create a public GitHub issue under the participant’s account only after confirmation. Submissions would go directly to GitHub without passing through HuarunWin servers. Saving preferences or authorizing GitHub would never submit data automatically.

**A public issue links your GitHub account to the posting time and contents.** Archive filenames and metadata would also include your numeric GitHub ID. Redacting node names does not make a submission anonymous. Never post subscription URLs, credentials, node addresses or personal labels. See the [privacy guide](PRIVACY.md).

## From an issue to a dataset

Maintainers plan to review submissions periodically and archive each accepted issue as one JSON file. Compare the [archive](examples/archive.json) with the [submission](examples/airport.json). The `data` field preserves the measurements. The `metadata` field adds the issue number, numeric author ID, creation time and acceptance time.

We plan to use GitHub Actions to build SQLite snapshots from specific Git commits and publish compressed databases, manifests and checksums in [GitHub Releases](https://github.com/huarunwin/open-network-quality/releases). Readers could query a snapshot offline and use its manifest to find the exact source revision.

## What you can do now

- Follow the [contribution guide](CONTRIBUTING.md) to validate the examples and reproduce the median latency of the four successful requests (54 ms).
- Compare the [submission protocol](docs/submission.md) with the [submission schema](schemas/submission-v1.schema.json) and [archive schema](schemas/archive-v1.schema.json).
- Review the [storage and release design](docs/storage.md) and suggest improvements.

The detailed guides are in Chinese. Review procedures, code and data licenses, and contribution terms are still under discussion. Please use synthetic examples.
