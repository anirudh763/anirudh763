# Anirudh Yadav Boosa

I’m a computer science senior at the University of North Texas, graduating in May 2027. I build backend and systems software, and I work on accessibility research at UNT’s DiscoverABILITY Lab.

[Portfolio](https://anirudh763.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/anirudhyadavboosa/) · [Email](mailto:anirudhyadav2686@gmail.com)

## Start here

### LeaseQ · PostgreSQL job queue

A FastAPI service that hands out jobs under time-limited leases. A worker that loses its lease to a replacement cannot complete the job with its old token. The queue can run a handler again after worker failure, so external side effects need their own idempotency.

[Claim code](https://github.com/anirudh763/leaseq/blob/fa6d9515f3e803ee6d5f00e32cb3ebd3da9018c5/leaseq/queue.py#L82) · [Completion guard](https://github.com/anirudh763/leaseq/blob/fa6d9515f3e803ee6d5f00e32cb3ebd3da9018c5/leaseq/queue.py#L139) · [Stale worker test](https://github.com/anirudh763/leaseq/blob/fa6d9515f3e803ee6d5f00e32cb3ebd3da9018c5/tests/test_api.py#L147) · [Run it with PostgreSQL](https://github.com/anirudh763/leaseq#try-it)

### FlightSeal / HashWing · Verifiable flight logs

A C++17 tool for sealing flight logs and detecting later changes with signed receipts. A reviewer needs a trusted key and a receipt retained independently of the log. The browser console processes files on-device in its public mode.

[Record scanner](https://github.com/anirudh763/flightseal/blob/9edb8a4d5e797d7c0dc2837645aec5764b130ad0/src/fseal.cpp#L142) · [CLI verification](https://github.com/anirudh763/flightseal/blob/9edb8a4d5e797d7c0dc2837645aec5764b130ad0/src/main.cpp#L190) · [Benchmark notes](https://github.com/anirudh763/flightseal/blob/9edb8a4d5e797d7c0dc2837645aec5764b130ad0/handbook/results.md)

### Apple pkl-swift · Open-source contribution

Fixed a settings merge that dropped custom CA certificates supplied in a Pkl project. A maintainer approved and merged the change.

[Review the merged diff](https://github.com/apple/pkl-swift/pull/138/files)

## More projects

- [Mavframe](https://github.com/anirudh763/mavframe) — a heap-free C99 MAVLink parser shared by the native CLI and browser. The real-capture comparison matched the reference reader over 163,851 MAVLink v1 frames. The repo documents v2 coverage separately.
- [Issue Warehouse](https://github.com/anirudh763/a11y-issue-warehouse) — a reproducible Python and SQLite pipeline for Android accessibility issues, with a browser SQL explorer and tests for rebuilding the same snapshot.
- [CueReport](https://github.com/anirudh763/talkback-triage-pilot) — a deterministic checker for missing reproduction details in accessibility bug reports, alongside a separately documented exploratory study.

I also study accessible Android software at UNT. Our lab work examined 26 apps and 8,286 user reviews, and the manuscript is under review. My senior thesis studies command validation and anomaly detection for drone flight controllers.

Each project’s README describes its development process, evidence, and limits, including AI assistance where used.
