![MiTracker](assets/cover.svg)

# MiTracker

Private product · Reviewed 2026-12-17

A fleet operator needs to reconstruct a route, review camera footage and reconcile driver earnings. Each task depends on a different kind of evidence.

**Stack** · React · Vite · TypeScript · Node.js · Express · Prisma · MySQL · Traccar · Go · JT/T 808 · HLS · Docker Compose · NGINX · Certbot · Playwright

The main application implements GPS tracking, dashcam sessions, fleet administration, earnings imports, commission calculations and payout reporting. Separate release branches add bulk payout and business account workflows. Deployment status is unverified.

Proprietary source remains private. The assessment reflects source inspection, with no independent production verification.

[GitHub repository](https://github.com/varmaakhil1/mitracker-showcase)

[Product website](https://mitracker.eu)

## Fleet operations and workforce

The React dashboard calls an Express API for drivers, vehicles, device assignments, maintenance records and subscriptions. Prisma models the relational records in MySQL. Traccar handles positions separately from workforce records. An earlier Django ERP supported workforce administration. The current platform brings these workflows together without assuming identical behaviour.

![Conceptual diagram · Fleet operations and workforce](diagrams/system-architecture.svg)

## Position history and camera playback

Tracking devices feed Traccar. The application queries positions for live views, route history and geofence evaluation. The camera path has dedicated Go components for JT/T 808 device communication and media handling. Session controls govern playback and clips. A current map position does not guarantee that camera footage is available.

![Conceptual diagram · Position history and camera playback](diagrams/data-flow.svg)

## From earnings to a payout record

The application imports earnings, applies commission rules and offers payout previews and reports. The calculation uses integer monetary units. A payout record documents the calculation. It does not establish that funds moved. Separate December release candidates include bulk salary previews, business account ledger entries, task reminders and revised fleet navigation. The API and web changes were reviewed separately and were not tested together.

![Conceptual diagram · From earnings to a payout record](diagrams/workforce.svg)

## Deployment and recovery

Docker Compose defines the frontend, API, worker, database, tracking and media services. NGINX handles ingress and Certbot supports certificate renewal. Health checks, worker heartbeat records, retention logic and backup and restore scripts are present. API integration tests and Playwright specifications exist. This review did not execute those tests or connect to live devices.

![Conceptual diagram · Deployment and recovery](diagrams/deployment-architecture.svg)

## Architecture assessment

The following trade-offs are a current engineering assessment. Proposed checks describe future work unless execution is recorded above.

### Requirements

An operator needs to tell the difference between an offline vehicle, a stale location and a playback failure. A payroll reviewer needs to trace a payout back to the imported statement and commission rules.

### Technology selection

Traccar supplies tracking functions while Express and Prisma support fleet and workforce records. A custom device gateway could offer finer protocol control but would expand compatibility testing and maintenance.

### Decision and alternative

Keep video processing separate from route queries. Serving footage through the application API could simplify routing, but long media transfers would compete with routine fleet queries. Separate services need independent health and access checks.

### Data consistency

Preserve event time when a device reconnects. Replay a synthetic route out of order and verify the newest position remains current. For payroll, reconcile imported totals against previews and recorded payouts. Test repeated submissions before relying on duplicate prevention.

### Deployment, signals and scaling

Monitor the age of the last device report alongside worker heartbeat age, camera start failures and payout processing duration. Test worker restarts and measure queueing before adding capacity. These are proposed operating checks.

### Security and recovery

Source review identified Argon2 password handling, refresh tokens, audit records and dashcam access policies. Test role boundaries with synthetic accounts. Restore database and tracking records into isolation, compare record counts and timeline continuity, then test worker resumption. No recovery objective has been measured.

### Limits and next steps

Next steps include testing device reconnects, expired playback sessions, duplicate imports and a matched restore of fleet and tracking records. Verify the release branches together before claiming bulk payroll or account features are generally available. Payment execution, historical ERP parity and production recovery times remain unverified.

[Synthetic exercise](examples/README.md) · [Decision record](docs/ADR-001.md)
