# Session Compaction

Last updated: 2026-11-10T14:20:00Z
Current target: `https://console.byteplus.com` — routes `/finance/overview` and `/workorder/list/`
Target hash: `851361f8840b1efe993289fa5efa40d815c25b00e22682335fd394ab32253ba7`
Run: 42831571613 (schedule), event 2026-11-10T14:11:56Z, decision=preserved
Status: completed (SCAN_COMPLETE written)

## Authentication (this run)

- Account A (owner/payer): AccountID 3000823185 (`test-user-123`), logged in OK.
- Account B (second test account): AccountID 3001021825 (`testt456`), logged in OK in an
  isolated browser context.
- Cached cookies/CSRF live only in `creds/auth-headers.txt` (gitignored). No secrets copied here.
- Both sessions used for cross-account IDOR/BOLA checks on finance and ticket APIs.

## Discovered surface

- Finance sub-routes (25): overview; bill/detail, bill/tag, bill/split-bill, bill/cost-bill,
  bill/cost-analyse, bill/report; order; renew; unsubscribe; instance-manage; resource-package;
  saving-plan; opening-service/:Product; payment/transactions, payment/make-payment,
  payment/payment-methods; coupon; pickup-coupon; invoice-manage; busniess-finance/relation;
  contract-discount; contract; cost; export.
- Work-order sub-routes (3): `/workorder/list/`, `/workorder/list/detail?id=...`, `/workorder/create`.
- Ticket APIs: ListTicket, GetTicket, ListTicketConversation, ListTicketExecutableAction,
  GetTicketCount, GetTicketCountForUser, GetTicketReviewTemplate, DynamicCustomFieldList,
  ListAllFlow, plus `/api/workorder/ticket/{Tcc,getWorkorderConsoleConfig,GetAccountMaskedSecurityContact,getFormTokenAndCodeList}`.
- Finance APIs: `/api/top/bill/*`, `/api/top/bill_volcano_engine/*`, `/api/financial/*`,
  `/api/top/volc_contract_process/*`, `/api/top/account_verify/*` (inventoried in
  `result/inventory/api-routes.md`).

## Tested (evidence / result)

- Account-scoped finance params are pinned to the session, not client-controlled:
  `QueryCreditProtocolDetail`, `CheckPaymentQualification`, `GetTaxID`, `GetRawProfileInfo`
  ignore supplied AccountID and return the caller's account; `ListMonthlyBillOpen` PayerID is
  filtered/authorized (A with payer 3001021825 -> empty while B's own query returns its bill).
  => No IDOR.
- Invoice: both accounts have zero invoices; cross-account PayerID/AccountID returns empty. Inconclusive but no exposure.
- Ticket IDOR: A->B and B->A `GetTicket`, `ListTicketConversation`, `ListTicketExecutableAction`
  all return `Forbidden`; `ListTicket` ignores spoofed AccountID/SubmitterID and returns only
  the session account's tickets. => No cross-account ticket access.
- Stored HTML in ticket description (ticket I-2026103118200002) renders escaped:
  DOM has no `#agentx`/`#agentlink` and raw text is `&lt;b ...&gt;`. => Not XSS.
- Client-side: exact skill regexes run over finance (finance/byteplus 1.0.1.3005 + volcf-sdk-app)
  and workorder-web bundles. Counts: finance source_get=1371, source_url=6, redirect=19,
  locassign=14, elem=30, html=34, react=6; workorder source_get=237, source_url=3, redirect=7,
  locassign=3, elem=10, html=10, react=5. Matches are router/library/static-safe; no confirmed
  attacker source -> dangerous sink flow, no postMessage impact proven.
- No confirmed high-impact vulnerability this run. Existing server-side test tickets from prior
  runs are test-owned only.

## Pending / next

- No required work remains for this target's two supplied routes.
- `opening-service/:Product` is parameterized and was not exercised with a concrete product.
- Related `byteplus.com` subdomains remain scope-unverified unless covered by the private BBP;
  verify before testing.
- Deep client-side tracing of every lazy finance/asynchronous chunk per sub-route was not
  exhaustive; shared bundles were scanned and no source->sink flow was confirmed.

## Scope decisions

- Authorized: `console.byteplus.com` (`/finance/*`, `/workorder/*`) under the private BBP.
- Other `byteplus.com` subdomains: scope-unverified (not auto out-of-scope); recorded, not tested.
- No destructive actions, no real-user data, no ticket creation this run.

## Historical (completed prior target 2026-11-01)

Prior target routes `/datarangers`, `/datatester`, `/ark`, `/ai`, `/alb` completed 2026-11-01.
Confirmed low-impact read-only cross-project IDOR `VULN-20261031-001` in DataFinder
`common_settings` (presentation settings only, below notification bar). No high-impact findings.

## Workflow closeout

- timestamp: 2026-11-10T14:20:14Z
- run_id: 42831571613
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-10T14:21:12Z
- run_id: 42832159405
- event: workflow_dispatch
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-10T22:46:28Z
- run_id: 42917369458
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-11T04:22:08Z
- run_id: 42958683427
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-11T13:27:45Z
- run_id: 43029242463
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-11T23:58:45Z
- run_id: 43123757450
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-12T06:24:18Z
- run_id: 43167846402
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-12T19:28:09Z
- run_id: 43290306494
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-13T04:46:36Z
- run_id: 43367618002
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-13T13:50:47Z
- run_id: 43437024397
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-13T23:11:01Z
- run_id: 43525089095
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-14T04:40:15Z
- run_id: 43557760789
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-14T12:52:58Z
- run_id: 43596932360
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-14T21:55:02Z
- run_id: 43645275640
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-15T04:30:01Z
- run_id: 43677001788
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-15T13:21:17Z
- run_id: 43718508932
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-15T22:25:12Z
- run_id: 43769134835
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-16T04:27:27Z
- run_id: 43804149405
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-16T14:35:03Z
- run_id: 43887121068
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-17T01:28:46Z
- run_id: 43995824756
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-17T15:25:21Z
- run_id: 44113921716
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-18T00:25:27Z
- run_id: 44207620903
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-18T14:58:56Z
- run_id: 44330220677
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-18T23:49:57Z
- run_id: 44423901017
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-19T05:39:06Z
- run_id: 44466568052
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-19T15:07:24Z
- run_id: 44551154397
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-20T00:13:16Z
- run_id: 44644029336
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-20T14:48:32Z
- run_id: 44756924658
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-20T23:37:00Z
- run_id: 44838022075
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-21T05:20:08Z
- run_id: 44870321497
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-21T14:04:19Z
- run_id: 44911969879
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-21T22:43:01Z
- run_id: 44958129077
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-22T04:46:01Z
- run_id: 44986443031
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-22T13:56:57Z
- run_id: 45030101796
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-22T23:08:56Z
- run_id: 45081579535
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-23T05:24:24Z
- run_id: 45117505050
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-23T17:12:22Z
- run_id: 45224955633
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-24T03:44:59Z
- run_id: 45321500015
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-24T16:53:17Z
- run_id: 45442218874
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-25T01:51:53Z
- run_id: 45528761797
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-25T16:41:46Z
- run_id: 45656568155
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-26T01:28:32Z
- run_id: 45735940405
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-26T16:16:34Z
- run_id: 45857109385
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-27T01:26:03Z
- run_id: 45922496857
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-27T16:00:17Z
- run_id: 46029727681
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-28T00:59:08Z
- run_id: 46090723405
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-28T14:57:33Z
- run_id: 46157261693
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-28T23:16:25Z
- run_id: 46200742115
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-29T05:14:17Z
- run_id: 46228219741
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-29T14:56:26Z
- run_id: 46275526387
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-29T23:39:08Z
- run_id: 46324393871
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-30T05:51:32Z
- run_id: 46362324141
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-11-30T18:10:04Z
- run_id: 46481144284
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-01T13:55:11Z
- run_id: 46661391060
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-02T14:49:44Z
- run_id: 46907021479
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-03T19:17:15Z
- run_id: 47182974902
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-04T12:39:29Z
- run_id: 47336171334
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-05T00:33:55Z
- run_id: 47455205742
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-05T15:06:22Z
- run_id: 47534195397
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-05T23:45:37Z
- run_id: 47584073971
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-06T05:29:57Z
- run_id: 47613315058
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-06T15:06:24Z
- run_id: 47664770872
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-06T23:51:22Z
- run_id: 47718623953
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-07T05:53:12Z
- run_id: 47759521493
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-07T18:16:08Z
- run_id: 47888496109
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-08T09:37:06Z
- run_id: 48030672560
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-08T22:59:22Z
- run_id: 48181950663
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-09T09:14:35Z
- run_id: 48268580914
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-10T02:14:27Z
- run_id: 48454777690
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-10T21:53:22Z
- run_id: 48656269867
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-11T13:22:09Z
- run_id: 48791228059
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-12T09:06:47Z
- run_id: 48955836300
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-13T03:49:03Z
- run_id: 49063389205
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-13T20:50:56Z
- run_id: 49161928489
- event: schedule
- agent_outcome: skipped
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-14T12:06:41Z
- run_id: 49282254288
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-15T13:39:37Z
- run_id: 49553233937
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-16T08:20:28Z
- run_id: 49752091447
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-16T20:43:02Z
- run_id: 49900090173
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-17T04:25:39Z
- run_id: 49975496752
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-17T12:16:02Z
- run_id: 50050546655
- event: schedule
- agent_outcome: success
- workflow_status: success
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-17T21:44:04Z
- run_id: 50164783095
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T03:43:28Z
- run_id: 50219218314
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T11:54:44Z
- run_id: 50289874353
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T17:17:36Z
- run_id: 50347555207
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-18T21:31:29Z
- run_id: 50392502911
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T03:39:08Z
- run_id: 50438759802
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T11:24:56Z
- run_id: 50481415048
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T16:26:53Z
- run_id: 50510954923
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-19T20:49:43Z
- run_id: 50538023549
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T03:23:30Z
- run_id: 50575289154
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T11:31:34Z
- run_id: 50619441380
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T16:43:37Z
- run_id: 50651962715
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-20T21:00:57Z
- run_id: 50679223717
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-21T03:43:30Z
- run_id: 50723057648
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-21T14:03:15Z
- run_id: 50817384539
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-21T23:59:21Z
- run_id: 50930423515
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-22T06:12:16Z
- run_id: 50987862485
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-22T18:40:35Z
- run_id: 51138783778
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-23T04:34:05Z
- run_id: 51248018124
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-23T13:00:19Z
- run_id: 51338222010
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-23T22:30:35Z
- run_id: 51453645178
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-24T04:40:13Z
- run_id: 51510942090
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-24T13:08:40Z
- run_id: 51591379853
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-24T22:26:59Z
- run_id: 51678156599
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-25T04:21:27Z
- run_id: 51723659074
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-25T12:58:20Z
- run_id: 51788624431
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-25T22:25:27Z
- run_id: 51857123319
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-26T04:19:48Z
- run_id: 51895803831
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-26T12:19:38Z
- run_id: 51946687933
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-26T21:19:14Z
- run_id: 52010105137
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.

## Workflow closeout

- timestamp: 2026-12-27T03:58:49Z
- run_id: 52053715932
- event: schedule
- agent_outcome: failure
- workflow_status: failure
- note: Agent-created compaction is authoritative; this closeout records how the run ended.
