# Managed in-app notification services for Cadence

**Research and source access date: 2026-11-15.** Prepared for [Compare managed notification services for Cadence][ticket], supporting [Cadence in-app notifications: decision map][map]. This is a dated public-documentation comparison, not an integration test or provider selection.

## Scope and evidence

The map requires a third party to handle notification storage and delivery, with low backend effort, straightforward setup, and affordable development as priorities. Provider components versus custom Cadence UI remains open. Events, recipient selection, production volume, and a numerical budget are not settled. The discovery includes Students, Instructors, Team Admins, and Platform Admins; these terms follow the [Cadence glossary][glossary]. Provider terms such as “user,” “subscriber,” and “workflow” below describe technical APIs, not new Cadence domain decisions. [Decision map][map]

**Alternatives chosen:** Knock is the requested baseline. **Novu Cloud** is the one comparator: its documentation explicitly establishes managed infrastructure, stored in-app messages, websocket delivery, and both prebuilt and headless React clients. It is therefore a relevant managed-backend alternative, rather than only a notification widget. Its Cloud offering is evaluated here; operating Novu's self-hosted infrastructure would not fulfill this planning effort's outsourcing constraint. [Novu Cloud billing][n-billing] · [Novu in-app delivery][n-retries] · [Novu headless UI][n-headless]

**Confirmed local baseline:** `package.json` declares React/React DOM `^19.2.7`, React Router and its Node/serve packages `8.3.0`, and TypeScript `^5.9.2`; `react-router.config.ts` sets `ssr: true`. These are repository declarations, not a claim about installed package versions. No notification SDK is declared in that manifest. [Cadence package manifest][local-package] · [SSR configuration][local-router]

Unless explicitly marked **Inference** or **Unknown**, vendor capabilities below are statements from the cited primary sources. All links were accessed on the date above. Package metadata is version-pinned; vendor documentation and prices are mutable snapshots. No account, live delivery, checkout, or browser compatibility test was performed.

## Short comparison

| Dimension | Knock | Novu Cloud |
| --- | --- | --- |
| Managed backend | Per-recipient feed API, status mutations, counts, managed websocket service. [Feed API][k-api] · [Sockets][k-sockets] | Stores in-app messages itself and pushes to connected clients over websocket; hooks fetch history, counts, and state. [Delivery][n-retries] · [Headless][n-headless] |
| End-user history | Feed items remain available indefinitely, including status updates after message logs expire. [Retention][k-retention] | Inbox retention: Free 30 days; Pro/Team 90 days; Enterprise custom. [Limits][n-limits] |
| Frontend choice | Prebuilt feed/inbox components, CSS overrides, custom rendering, or headless React/JS clients. [Feeds][k-feeds] · [Styling][k-style] · [Headless][k-headless] | Prebuilt Inbox, theme/element overrides, or headless React/JS clients. [Quickstart][n-react] · [Styling][n-style] · [Headless][n-headless] |
| React 19 evidence | Published `@knocklabs/react@0.15.1` accepts React and React DOM `^19.0.0`. [Manifest][k-package] | Published `@novu/react@3.19.2` accepts React and React DOM `^19.0.0`, among other ranges. [Manifest][n-package] |
| Free / first paid tier | Free: 10,000 messages/month. Starter: $250/month including 50,000, then $0.005/message. [Pricing][k-price] | Free: 10,000 workflow runs/month. Pro: from $30/month including 30,000, then $1.20/1,000 additional runs. [Pricing][n-price] |
| Trigger duplicate protection | Explicit trigger idempotency header, 24-hour successful-response cache. [Idempotency][k-idempotency] | API idempotency header, 24-hour response cache, but not enabled for all organizations; support enablement may be needed. `transactionId` is not equivalent. [Idempotency][n-idempotency] |

**Inference:** Both are credible candidates for outsourced backend storage/delivery while leaving the UI choice open. The comparison does not establish a winner: desired history, event/workflow count, actual usage, branding, and the reviewed experience can change the result.

## Backend capabilities and remaining Cadence work

### Storage, history, state, and updates

| Question | Knock | Novu Cloud |
| --- | --- | --- |
| How is history retrieved? | A user/channel feed endpoint returns paginated items in reverse chronological order. Filters include status, workflow, tenant, archived state, and trigger data. [List feed items][k-feed-list] | `useNotifications` supplies notification history, pagination, loading/error state, and real-time updates. The server message-list API is also paginated and filterable by subscriber, channel, and transaction ID. [Headless][n-headless] · [Message API][n-messages] |
| What state/counts are managed? | Separate seen/read timestamps; mark seen/unseen, read/unread, archive/unarchive. Metadata includes total, unread, and unseen counts. Archived messages are excluded by default but can be fetched explicitly. [API overview][k-api] · [Feeds][k-feeds] · [Authentication endpoint table][k-auth] | Read/unread and archive actions are documented; `useCounts` supports unread, unseen, and total counts, and the hooks refresh state following actions. Message records expose read/seen state and dates. [Headless][n-headless] · [Message API][n-messages] |
| What arrives in real time? | The managed websocket's `new-message` event carries updated badge metadata, not full message content, and may be throttled. SDKs manage connection lifecycle/reconnection and expose cross-browser synchronization options. [API overview][k-api] · [Socket behavior][k-sockets] | Stored in-app messages are pushed over websocket; notification/count hooks subscribe to events and update state. [Delivery policy][n-retries] · [Headless events][n-headless] |
| Is history the same as debug-log retention? | No. Free/Starter message and workflow logs have 30-day retention; Enterprise 90 days; API logs universally 30 days. Feed items remain accessible indefinitely even after their message logs disappear. [Retention][k-retention] | No. Inbox history is 30/90/90 days for Free/Pro/Team, while the operator Activity Feed is 1/7/90 days respectively. [Limits][n-limits] |
| Can sent content change? | Explicitly no: engagement statuses can change, but generated content/metadata cannot. Knock suggests archiving an obsolete item and triggering a replacement. [Feed FAQ][k-feeds] | The inspected headless/message APIs establish state mutations and message retrieval, not a general edit-in-place content contract. **Unknown:** verify any required post-send content editing before assuming it is supported. [Headless][n-headless] · [Message API][n-messages] |

**Inference:** Managed storage plus history retrieval means Cadence does not need its own notification-feed database merely to supply the documented list, counts, and state. However, a websocket event alone is not evidence of an exactly-once delivery guarantee or of a person having read the item. Recovery after disconnected tabs, multi-tab state reconciliation, and what “read” means in Cadence remain integration/experience questions.

### Triggering, identity, authentication, duplicates, and failures

**Knock**

- The server API triggers a named workflow with recipients, optional actor, data, and tenant. Recipients can be existing IDs or inline records; inline identification is guaranteed before that recipient's workflow executes. A trigger accepts up to 1,000 recipients and returns a workflow-run ID. The React quickstart supplies a server-side `@knocklabs/node` trigger example. [Trigger API guide][k-trigger] · [React quickstart][k-quickstart]
- Backend requests use a secret API key. Browser access uses a public key; production guidance calls for enabling **enhanced security mode**, then issuing an RS256-signed user JWT from Cadence's backend. JWTs support expiration and explicit resource grants; SDKs expose token-expiry handling. Enhanced security is off by default, so merely supplying an ID/public key is not production recipient authorization. [Authentication][k-auth]
- `Idempotency-Key` is supported specifically on workflow-trigger requests. Identical retries within 24 hours replay the successful response; changed parameters are rejected. Only `2xx` responses are cached, not failed responses. This is bounded request deduplication, not permanent domain-event deduplication. [Idempotency][k-idempotency]
- The Node SDK's pinned README documents two automatic retries by default for connection failures, 408, 409, 429, and server errors. Separately, workflow-debugging documentation says failing workflow steps are retried “up to 3 total times,” then the run halts. It documents debugger errors, API logs, and manually retrying a failed run once within seven days from its failed step. [Node SDK retries][k-node] · [Workflow debugging][k-debug]
- The general sending-pipeline policy documents up to eight send retries over 30 minutes for retryable failures. **Scope caution:** that provider-send schedule is not an in-app browser-acknowledgement guarantee; Knock's in-app channel has no downstream provider handoff. [Delivery policy][k-delivery] · [In-app channel behavior][k-plans]

**Novu Cloud**

- Server code calls `POST /v1/events/trigger` or the TypeScript `@novu/api` SDK with a workflow identifier, subscriber(s), and payload. A subscriber object can create a missing recipient inline. Production workflows must be published; the trigger API documents a maximum of 100 explicit recipients, with topics providing another targeting mechanism. Responses include transaction IDs for tracing. [Trigger guide][n-trigger] · [Trigger reference][n-trigger-api]
- The public application identifier and subscriber ID initialize the client. Production guidance requires enabling the in-app **HMAC** option and generating `HMAC-SHA256(secretKey, subscriberId)` server-side, passed as `subscriberHash`. This is a signature, despite the docs calling it “encryption.” A context hash is also documented for scoped context. **Unknown:** the cited production guide does not establish Cadence-session-aligned expiry/revocation for this deterministic subscriber hash; validate session teardown and credential lifecycle if selected. [Production authentication][n-auth]
- `Idempotency-Key` performs API-layer deduplication before queueing; an in-progress duplicate receives 409, later duplicates replay a cached response, and a changed body receives 422. Success **and error** responses have a 24-hour cache TTL; in-progress entries have a five-minute TTL. Crucially, this feature is **not enabled for every organization** and the docs direct customers to support. `transactionId` is checked during processing and does not provide the same atomic deduplication/billing protection. Its deduplication retention is described only as billing-tier dependent in the trigger reference. [Idempotency][n-idempotency] · [Trigger reference][n-trigger-api]
- The pinned TypeScript SDK README documents configurable API-request retry strategies globally or per operation; it does not establish one universal default retry count. In-app delivery itself stores the message in Novu and sends websocket updates, rather than calling an external provider. The delivery-policy page's “no automatic provider-send retries” statement applies to email/SMS/chat/push, so it is not evidence that Inbox storage is unreliable. **Unknown:** the inspected docs do not specify an exact retry/acknowledgement contract for an Inbox storage or websocket failure. [TypeScript SDK retries][n-node] · [Delivery policy][n-retries]
- Activity Feed exposes per-subscriber workflow status, step timelines, failures, payloads, and trigger requests correlated by transaction ID. Its success state for an in-app step means the notification was stored, not that the recipient opened it. The Free tier's one-day Activity Feed retention is a practical diagnostic limit. [Monitoring][n-monitor] · [Limits][n-limits]

**Inference — common minimum integration responsibilities:** Cadence still decides which committed activity deserves a notification, resolves recipients, supplies payload/destination data, authenticates the current person, signs browser credentials, and handles its outbound trigger failures. Neither cited API establishes an atomic transaction spanning Cadence's database and the provider. The later contract must determine acceptable loss/duplication behavior and whether durable trigger retry bookkeeping is necessary. This does not select an outbox, queue, event list, or recipient model.

## Frontend flexibility and compatibility

### Provider UI and custom UI are independent of backend selection

- **Knock prebuilt:** its in-app channel supports feed, inbox, and toast experiences. React styling supports `--rnf-` CSS variables, replacement CSS, custom notification rendering, avatar/icon changes, and light/dark modes. Click/button handlers can control navigation. The default badge counts **unseen**, while opening the prebuilt feed marks items seen; seen and read are distinct states. [Feeds][k-feeds] · [Styling][k-style] · [Interactivity][k-interactivity]
- **Knock custom:** `@knocklabs/react` hooks plus the JS client expose feed items, metadata, and actions over the same managed Feed API/real-time service. Headless consumers must explicitly decide when to mark items seen; custom presentation does not imply building storage or websocket infrastructure. [Headless guide][k-headless]
- **Novu prebuilt:** the Inbox quickstart integrates a bell/feed and demonstrates React Router navigation through `routerPush`. The `appearance` API supports themes, variables, element styles/classes (including Tailwind), custom icons, and animation controls. [React quickstart][n-react] · [Styling][n-style]
- **Novu custom:** `NovuProvider`, `useNotifications`, `useCounts`, and `useNovu` provide data, mutations, pagination, loading/errors, and real-time updates without requiring the prebuilt Inbox; a JavaScript client is also documented. Cadence supplies layout and interactions. [Headless guide][n-headless]

### What the React evidence does and does not establish

| Evidence | Knock | Novu |
| --- | --- | --- |
| Published React package checked | `@knocklabs/react@0.15.1`; React/React DOM peers include `^19.0.0`. Optional Next/TanStack Router peers do not require those routers for the base package. [Versioned manifest][k-package] | `@novu/react@3.19.2`; React/React DOM peers include `^19.0.0`. Package exports include server/browser-related entry points and a hooks entry point. [Versioned manifest][n-package] |
| Official integration examples | Generic React/Vite quickstart, with client-side React APIs and configurable click handlers. [Quickstart][k-quickstart] · [Interactivity][k-interactivity] | Explicit React Router navigation example plus a Remix quickstart. [React][n-react] · [Remix][n-remix] |
| React Router 8.3 SSR certification | **Not established by the inspected sources.** Generic React compatibility and callbacks are not proof of this exact framework configuration. | **Not established by the inspected sources.** The Router/Remix examples are useful evidence, but do not certify Cadence's exact versions or server build. |

**Inference:** Both published peer ranges admit Cadence's declared React 19.2 version. A small candidate-specific build/hydration/navigation experiment is still needed before treating the selected UI package as verified on React Router 8.3 SSR. Headless mode reduces UI coupling but does not remove client initialization, authentication, reconnection, or state-semantics work.

## Setup, development costs, and current limits

Prices below are the public USD monthly figures observed on **2026-11-15**, not a quote or forecast. Usage units differ.

| Item | Knock | Novu Cloud |
| --- | --- | --- |
| Initial setup documented | Account, in-app channel/configuration, keys/channel ID, workflow with in-app step and content, publish/commit, identify recipient, client integration, server trigger. New accounts start with production; separate environments can be enabled. [Quickstart][k-quickstart] | Cloud account, application identifier/subscriber, React client, dashboard workflow/in-app step/content, test trigger; server trigger and production HMAC configuration complete the application integration. [React quickstart][n-react] · [Trigger guide][n-trigger] · [Authentication][n-auth] |
| Free plan | $0, no credit card; up to 10,000 messages/month; unlimited stored profiles, workflows, delivery channels, and environments. [Pricing][k-price] | $0, no credit card; 10,000 workflow runs/month, five workflows, two environments, three team members. [Pricing][n-price] · [Limits][n-limits] |
| First paid tier | Starter $250/month, 50,000 messages included, then $0.005 each; branding removal included. [Pricing][k-price] | Pro from $30/month, 30,000 runs included, then $1.20/1,000; 20 workflows, two environments; branding removal included. [Pricing][n-price] · [Limits][n-limits] |
| Next tier | Enterprise custom pricing, including an optional monthly-notified-user model. [Pricing][k-price] | Team from $250/month, 250,000 runs included, then $1.20/1,000; 100 workflows and up to ten environments. Enterprise custom. [Pricing][n-price] · [Limits][n-limits] |
| Billable unit | Successfully delivered message to one recipient on one channel, not workflow triggers. Failed/bounced sends excluded. Guides have separate metering and are not the feed being compared. [Pricing FAQ][k-price] · [Plan usage][k-plans] | One workflow execution for one subscriber, irrespective of steps/messages/channels inside it. Topic fan-out counts per subscriber whose subscription passes the pre-run filters. [Billing][n-billing] |
| Development usage | Usage can accrue in any environment. The in-app channel does not support sandbox suppression; use conditions to control message creation. [Plan usage][k-plans] | Development, production, and custom-environment runs aggregate into the organization's monthly total. [Billing][n-billing] |
| Free-limit behavior | Pricing FAQ says messages are not hard-capped; Knock contacts customers about setting up billing for the following month. This is not a promise of unlimited free use. [Pricing FAQ][k-price] | Free stops new runs at 10,000 until reset/upgrade, with HTTP 402. Paid Pro/Team overages are on-demand by default; optional usage limits can pause runs. [Billing][n-billing] |

**Inference:** Novu has the lower advertised entry price for paid usage/branding removal, while Knock's free tier allows more distinct workflows and indefinite feed history. Both permit no-card initial evaluation, but actual in-app development deliveries consume their stated usage allowances. Without a workload, neither “cheapest in production” nor a monthly cost estimate is justified. For a single in-app message per recipient run the units may align; batching, skipped sends, or multiple messages can make them diverge.

**Documentation limitation:** Knock's pricing table says unlimited feed retention “can be configured,” while its retention guide warns custom retention windows are not currently supported. Indefinite feed availability is explicit in both; configurable deletion/retention should be confirmed if it becomes a requirement. Novu's pricing and limits pages agree on the Inbox/history figures used here. [Knock pricing][k-price] · [Knock retention][k-retention] · [Novu limits][n-limits]

## Portability and constraints

- **Knock documented escape surfaces:** paginated feed retrieval exposes content, IDs, data, and engagement timestamps; the CLI can pull workflows/templates to local files. These are useful read/configuration surfaces, not a documented turnkey migration of historical state to a competing provider. Message logs/content fetched via log-oriented APIs expire even while feed items remain available. [Feed API][k-api] · [Feed pagination][k-feed-list] · [CLI][k-cli] · [Retention][k-retention]
- **Novu documented escape surfaces:** the server API lists messages with subscriber/channel/transaction filters and content/read/seen fields. The open-source and Cloud products are not feature-identical; Novu's own matrix distinguishes Cloud-only capabilities, and self-hosting transfers infrastructure work back to the operator. [Message API][n-messages] · [Cloud/self-host comparison][n-cloud]
- **Inference:** custom UI reduces dependence on provider visual components but still depends on provider identifiers, workflow definitions, payload schemas, status semantics, and authentication. Open source alone does not establish a lossless managed-to-managed migration.
- **Unknown for either:** a complete export/import procedure preserving original IDs, chronology, read/seen/archive state, and expired history was not established by the inspected docs. If exit-history preservation matters, request a documented migration contract and test representative exports before relying on it. Do not interpret the absence of evidence here as proof that an export service does not exist.

## Implications and questions for the existing decisions

1. **[Choose Cadence's first notification use cases][use-cases]:** selected events and recipients determine workflow count, fan-out, useful follow-up destinations, and rough monthly run/message volume. No candidate event has been approved by this research.
2. **[Explore Cadence's in-app notification experience][experience]:** prototype both realistic frontend directions as needed. Decide badge meaning (unseen versus unread), when state changes, how far back someone needs to revisit history, and whether the stock component can express the desired interactions. These choices materially affect the retention and UI comparison.
3. **[Choose the notification provider and UI integration approach][selection]:** establish a development/production budget and expected usage with the human, then weigh history, workflow limits, branding, and setup. If Novu remains a candidate, confirm whether API idempotency is enabled on the intended Cloud organization and what support/plan requirements apply. This is a conditional access/feasibility question, not a reason to provision an account during research.
4. **[Define the notification integration contract and acceptance criteria][contract]:** settle committed-event-to-trigger reliability, stable retry keys and replay beyond 24 hours, recipient authorization, session switching, stale destinations/content, and service-failure behavior. In particular, account for Novu's cached errors and Knock's immutable sent content where relevant.

### Focused experiments once the candidate and experience are narrowed

| Unverified question | Smallest useful evidence to obtain | Existing owner |
| --- | --- | --- |
| Does the chosen frontend work on React Router 8.3 SSR / React 19.2? | Pin the candidate SDK; build and hydrate an isolated route, use client navigation, exercise empty/error states and logout/person-switch cleanup. Compare the selected prebuilt or headless mode. | [Provider/UI selection][selection] |
| Does recipient isolation match the intended session? | Two test identities with server-issued credentials: verify cross-identity requests are rejected and switching people clears the old feed/socket. For Novu, establish hash/session expiry or revocation behavior. | [Integration contract][contract] |
| Does safe retry behave as documented? | With idempotency enabled, send concurrent identical keys, simulate timeout/retry, inspect billing/run IDs, then test changed-body and cached-error responses. Document behavior after the deduplication window. | [Provider/UI selection][selection] and [Integration contract][contract] |
| How does the inbox recover and preserve useful history? | Disconnect/reconnect, update read state from a second tab, paginate accumulated messages, and compare counts. Confirm chosen-plan retention and any required export/old-item behavior with the provider. | [Experience][experience] and [Integration contract][contract] |

These questions fit the existing downstream tickets. No new prerequisite ticket is warranted before use cases, experience, and a candidate-dependent need establish one. This research resolves only the factual comparison; it supplies no human approval, domain decision, provider selection, or implementation contract.

## Primary-source references

All external sources accessed **2026-11-15**. Registry links contain vendor-published metadata for the exact package version; SDK README links are pinned to the package's reported `gitHead`. Local source links resolve within the same committed repository snapshot. Documentation examples are evidence, not tested Cadence code.

[ticket]: https://github.com/VGLoic/cohort-005-project-slourp/issues/3
[map]: https://github.com/VGLoic/cohort-005-project-slourp/issues/1
[use-cases]: https://github.com/VGLoic/cohort-005-project-slourp/issues/2
[experience]: https://github.com/VGLoic/cohort-005-project-slourp/issues/4
[selection]: https://github.com/VGLoic/cohort-005-project-slourp/issues/5
[contract]: https://github.com/VGLoic/cohort-005-project-slourp/issues/6
[glossary]: ../../GLOSSARY.md
[local-package]: ../../package.json
[local-router]: ../../react-router.config.ts
[k-price]: https://knock.app/pricing
[k-plans]: https://docs.knock.app/manage-your-account/knock-plans.md
[k-retention]: https://docs.knock.app/manage-your-account/data-retention.md
[k-api]: https://docs.knock.app/in-app-ui/api-overview.md
[k-feed-list]: https://docs.knock.app/api-reference/users/feeds/list_items.md
[k-feeds]: https://docs.knock.app/integrations/in-app/feeds.md
[k-sockets]: https://docs.knock.app/in-app-ui/feeds/socket-behavior.md
[k-auth]: https://docs.knock.app/in-app-ui/security-and-authentication.md
[k-trigger]: https://docs.knock.app/send-notifications/triggering-workflows/api.md
[k-idempotency]: https://docs.knock.app/api-reference/overview/idempotent-requests.md
[k-debug]: https://docs.knock.app/send-notifications/debugging-workflows.md
[k-delivery]: https://docs.knock.app/send-notifications/delivering-notifications.md
[k-quickstart]: https://docs.knock.app/getting-started/quick-start/react.md
[k-headless]: https://docs.knock.app/in-app-ui/react/headless/feed.md
[k-style]: https://docs.knock.app/in-app-ui/feeds/styling.md
[k-interactivity]: https://docs.knock.app/in-app-ui/feeds/handling-interactivity.md
[k-package]: https://registry.npmjs.org/@knocklabs/react/0.15.1
[k-node]: https://github.com/knocklabs/knock-node/blob/2d523c69d9259ce7b5024a90fa521bdfa97c3920/README.md#retries
[k-cli]: https://docs.knock.app/developer-tools/knock-cli.md
[n-price]: https://novu.co/pricing/
[n-billing]: https://docs.novu.co/platform/account/billing.md
[n-limits]: https://docs.novu.co/platform/developer/limits.md
[n-retries]: https://docs.novu.co/platform/developer/delivery-retries.md
[n-trigger]: https://docs.novu.co/platform/workflow/trigger-workflow.md
[n-trigger-api]: https://docs.novu.co/api-reference/events/trigger-event.md
[n-idempotency]: https://docs.novu.co/api-reference/idempotency.md
[n-auth]: https://docs.novu.co/platform/inbox/prepare-for-production.md
[n-monitor]: https://docs.novu.co/platform/workflow/monitor-and-debug-workflow.md
[n-headless]: https://docs.novu.co/platform/inbox/headless-mode.md
[n-react]: https://docs.novu.co/platform/quickstart/react.md
[n-remix]: https://docs.novu.co/platform/quickstart/remix.md
[n-style]: https://docs.novu.co/platform/inbox/configuration/styling.md
[n-package]: https://registry.npmjs.org/@novu/react/3.19.2
[n-node]: https://github.com/novuhq/novu-ts/blob/1a2a2fa522a6044816eaf19fd80c282c489721d7/README.md#retries
[n-messages]: https://docs.novu.co/api-reference/messages/list-all-messages.md
[n-cloud]: https://docs.novu.co/community/self-hosted-and-novu-cloud.md
