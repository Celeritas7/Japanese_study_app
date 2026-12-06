# OL-3C Technical compatibility preparation

Repository-only candidate on source base `55cd2c0a687e4fcac305d9c29e6b91d5d40328fc`. Keep draft; do not merge or deploy independently of the consolidated shared-access correction. No hosted calls, records, policies, account enrollment, activation, General_apps changes or additional expenditure are part of this preparation.

## Active source and exact dependencies

The active `index.html` contains the application module. It already has its own Technical Auth client and Google sign-in. This candidate keeps that client, origin-specific session storage, existing account identities and callback URL. It pins the previously floating Supabase CDN SDK to 2.120.0. `ol3c/verified-rest.mjs` is byte-identical to the consolidated KG adapter. A factory reuses the already-created Technical client, so no second Auth client or token transfer is introduced.

Observed source operations: `japanese_vocabulary` (GET), `japanese_user_markings` (GET/POST upsert/DELETE), `japanese_kanji_story_groups`, `japanese_kanji_stories`, `japanese_kanji_similar_groups` (GET), `japanese_story_alerts`, `japanese_daily_test_log` (POST).

These names come from public checked-in callers, not a production catalog inventory or an approval to make content public. All other endpoints are denied by this source adapter. Temporary/historical HTML copies and conversion scripts remain unchanged; if any are deployed or actively downloaded, they remain an explicit coverage dependency before server enforcement. This PR does not retire those copies.

## Operation and preservation behavior

Every load verifies the current confirmed, non-anonymous Technical account through Auth. One lease pins all reads in the operation, and private data is published only after the final lease and page-generation checks. Auth changes, a silent account change, rejected verification or HTTP denial cannot leave old private data displayed. Sign-out holds presentation before awaiting the server and does not clear local data.

The existing `(user_id, kanji)` marking key and study/alert payload fields are retained. All five initial loaders share one lease, including both pagination loops. Story acknowledgement checks the original comment/type/group/source and cannot clear a newer draft; SRS acknowledgement checks the original test kind/date/outcome. The current canvas, SRS results/configuration and alert draft are suspended under their original owner in memory on an access boundary. Empty later sign-ins do not replace an earlier recoverable snapshot. The Restore retained study control re-verifies the same account and also retains any newer current work before restoring. Snapshot configuration is copied, so another account's settings cannot change the original test semantics. This preserves the base application's in-tab work, not a new durable offline canvas store; discarding the tab still loses in-memory canvas data.

Async write/status rendering first preserves the current same-owner canvas, including newer handwriting entered while the request was pending. Queued canvas initialization is bound to the exact rendered element, account and page generation, preventing an old callback from clearing a newer drawing. Navigation keeps its existing intentional fresh-canvas behavior.

Each requested mutation captures its original owner and payload before awaiting network work. A unique immutable local intent is stored before dispatch; different tabs cannot overwrite each other's intent, including edits to the same target. A matching returned representation and unchanged session are required before a separate acknowledgement receipt is written. The source does not claim a save on an empty or mismatched response. A storage failure blocks dispatch and retains the intent in memory with a keep-this-tab-open message.

An uncertain response retains the original intent and holds private presentation. This also covers a silent account change during a write, which can surface as an uncertain response without an Auth event. A further action on the same unresolved target is also retained but is not sent automatically. No operation is reassigned to a different account, no local store is deleted, and no server owner or record ID is rewritten. Original intents/receipts remain available for private reconciliation; this is not an automatic replay engine. Local storage cannot provide an atomic cross-tab/server compare-and-swap, and legacy aggregate/log tables have no durable idempotency contract. Reconciliation and concurrent-owner compatibility remain rollout gates. The base page has no service-worker/IndexedDB offline-pack system to migrate.

## Combined validation

`node --test ol3c/compatibility.test.mjs` passes **22 actual-source fixture checks**. The test extracts and executes the real page class with fictional Auth/HTTP, covering the complete read chain, original payloads, no signed-out dispatch, no-event rejection, silent account switching, delayed response fencing, confirmed versus uncertain writes, local storage failure and two-tab preservation. The shared canonical transport's independent tests remain in KG. The Japanese page additionally checks repeated boundary recovery, original SRS configuration, newer work retained during restore, exact story/SRS acknowledgement fields, non-replayed log inserts, and the actual render/init/restore canvas lifecycle with fictional DOM/canvas objects.

PR-only CI repeats the actual-source suite at the exact proposed head. No test contacts Technical, Google or another hosted provider. These fixtures do not prove OAuth callback acceptance, current server grants, actual browser/device updates or private Storage byte delivery.

## Coordinated holds

Private trusted identities and public/reference classification remain separate owner decisions. Exact object grants/RLS, views/routines/sequences/default privileges, deployed-source inventory, original-owner compatibility and the eventual coordinated rollback must be approved and rehearsed before enforcement. Existing deployed access is unchanged by this candidate.

Branch-specific `vercel.json` disables this branch's Git deployment. Publication commits carry `[CF-Pages-Skip]`. These controls are repository-preparation safeguards, not approval to merge, deploy or activate friend access.

## Complete retained vocabulary and marking reads

The retained archive review reported 4,159 prefixed vocabulary rows and 3,753 original-owner marking rows, including unmatched keys. The previous single marking request could silently stop at a gateway limit. The candidate now requires exact visible counts on every page, advances by the actual returned size (not a guessed server limit), checks unique vocabulary IDs and marking keys, validates the returned marking owner and original 0–5 scale, and publishes only the complete verified result. An unmatched marking and an explicit zero remain present; no mark is deleted, reassigned or filtered out just because its vocabulary key is absent. Missing count headers, repeated keys, count drift, malformed ownership or premature empty pages hold the entire load rather than claiming that progress is missing. The actual-source fixture exercises the retained structural counts with fictional data and a lower server page cap, invalid pages and a late account change.

The original marking mutation, retained intent storage, and route selection are unchanged. Existing story loaders, original marking deletion/upsert behavior and retained handwriting are unchanged. Exact counts and duplicate detection do not provide a database snapshot under concurrent edits, prove all owner-visible rows against the actual catalog, or authorize production publication. Actual hosted PostgREST count behavior, legacy ownership, dataset semantics and installation remain HOLD. No hosted read/write was performed.


## Retained historical marking compatibility

A structurally complete, verified owner collection may contain an unsupported historical scalar marking. Do not turn that into a full collection rejection or a replacement rating. The reader retains its exact value and key, renders a separate display-only held category, excludes it from ordinary marking filters/counts, and refuses both zero and nonzero rating writes for the held word. Missing marking fields, malformed objects, duplicate keys, owner mismatches and count errors still hold the whole read. The original zero mutation and route selection are unchanged. Fixture tests use fictional rows only. This follow-up is coordinated OL-3C repository preparation; no automatic record repair, ownership remapping, route activation, deployment or independent merge is authorized.
