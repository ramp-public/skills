---
name: ramp-manage-contracts
area: Vendor Management
supported_surfaces: [cli, mcp]
compatibility: Requires authenticated Ramp CLI or Ramp MCP access and permissions to view or edit contracts and vendors.
description: |-
  Search, inspect, benchmark, and manage Ramp vendor contracts and upcoming
  renewals — list and filter agreements, read terms and attached document text,
  compare pricing against market benchmarks, edit contract terms, link or unlink
  contract renewals, update owners, renewal status, or reminders, attach files,
  create tracked agreements from uploaded documents, and start renewal brief
  generation. Use when: 'what contracts are up for renewal', 'check our Figma
  contract terms', 'benchmark our contract pricing', 'update contract end date
  or auto-renewal', 'link this contract as a renewal of the prior one', 'unlink
  a renewal', 'change contract owners', 'mark a contract cancelled or renewed',
  'snooze renewal reminders', 'attach an addendum to a contract', or 'generate a
  renewal brief'. Do NOT use to upload general vendor documents like W-9s or
  COIs (use ramp-manage-vendors) or to submit a new purchase or renewal spend
  request (use ramp-submit-procurement-request).
---

# Manage Contracts

Use this skill to find, inspect, benchmark, and update vendor agreements (contracts) and renewal workflows in Ramp.

For uploading general vendor documents (W-9s, W-8s, COIs, payment instructions, or bulk vendor document batches), use `ramp-manage-vendors`. For creating or submitting a new procurement or renewal spend request that requires approval, use `ramp-submit-procurement-request`.

## Non-Negotiables

- **Pass `--rationale` on every command** — it is a required field on these agent-tools (a non-empty string, max 1024 chars). With `--json`, include `"rationale"` in the JSON body. On MCP, pass `rationale` on every tool call.
- **Run CLI commands with `--agent`** when you need structured output to parse. Command aliases are kebab-case, option names are snake_case, and required `*_id` / `*_uuid` inputs are positional unless passed inside `--json`.
- **Confirm before every write.** Show the target contract (name, vendor, `payee_agreement_uuid`) and the exact changes before calling any mutating command. Never write without explicit user confirmation.
- **Keep contract records separate from legal execution.** Updating a contract in Ramp does not amend the signed contract or notify the vendor.
- **Keep contract ownership separate from vendor ownership.** Contract owners are managed on the agreement; vendor owners are managed on the vendor profile.
- **Never share one-time upload URLs with the user.** `contract-upload-link` returns a single-use API upload URL that does not work in a browser.
- **Use only tools available in your session.** Some contract write or price-benchmark tools depend on the user's Ramp permissions and account configuration. If a tool is unavailable or returns an access error, state the limitation clearly and do not guess or work around it.

## Workflow

### Mode 1: Find contracts and upcoming renewals

List and filter agreements the acting user can view (`list-vendor-agreements` on MCP). All filters are optional; `limit` is at most 100.

```bash
# Active contracts expiring in a date window (use end_date filters for expiration dates)
ramp vendors list \
  --is_active \
  --min_end_date "<today_YYYY-MM-DD>" \
  --max_end_date "<plus_90d_YYYY-MM-DD>" \
  --include_vendor_spend \
  --sort_by END_DATE \
  --limit 50 \
  --rationale "List active contracts expiring within the next 90 days with vendor spend" --agent

# Contracts for a specific vendor (case-insensitive partial match on vendor name)
ramp vendors list \
  --vendor_name "Figma" \
  --is_active \
  --rationale "Find active contracts for Figma" --agent

# Filter by renewal status or owner UUIDs using --json for array fields
ramp vendors list \
  --json '{"rationale": "List active contracts under evaluation", "is_active": true, "renewal_status": ["PLANNING", "EVALUATING"], "limit": 50}' \
  --agent
```

Useful filters:

- `--vendor_name` matches the vendor record's name, not product aliases. If no contract returns, retry once with a confident legal or parent vendor name, or resolve `payee_uuid` first with `ramp vendors search`.
- `--is_active`, `--auto_renews`, `--has_end_date`, `--include_archived`.
- `--is_up_for_renewal` matches Ramp's 90-day renewal queue, but excludes contracts with snoozed reminders and remains true after the renewal date. For a complete list of upcoming expirations, use `--is_active` with `--min_end_date` and `--max_end_date` (and `--sort_by END_DATE`). To find upcoming cancellation notice deadlines, use `--min_last_date_to_terminate` and `--max_last_date_to_terminate`.
- `--min_days_remaining`, `--max_days_remaining` filter on `days_remaining`, which counts to `last_date_to_terminate` when set and otherwise to `end_date` — so a contract whose notice deadline already passed can have negative `days_remaining` before its `end_date`.
- `--min_end_date`, `--max_end_date`, `--min_last_date_to_terminate`, `--max_last_date_to_terminate`, `--min_total_value`, `--max_total_value` (dollars).
- `--include_vendor_spend` attaches vendor-wide trailing 30-day, YTD, trailing 365-day, and all-time Ramp card and bill spend when the user has global vendor read permission.
- `--evaluate_price_benchmarks` computes `has_price_benchmarks` for every returned contract (otherwise evaluated only when filtered to a single vendor).
- `--sort_by` accepts `NUM_DAYS_REMAINING` (default, ascending), `END_DATE`, or `TOTAL_AMOUNT`.
- `renewal_status` filter values: `NOT_STARTED` (active), `PLANNING` (draft), `EVALUATING`, `TERMINATED`, `RENEWED`, `CANCELLED`, `INITIATED` (requested), `REJECTED`, `EXPIRED` (ended).

Results and `total_count` are scoped to agreements the acting user has permission to view, so qualify portfolio summaries and empty results as covering accessible contracts rather than the entire business. If `total_count` exceeds the returned count, tell the user the list is partial and narrow the filters before drawing portfolio conclusions.

### Mode 2: Inspect a contract and read attached document text

Retrieve full details for one agreement by UUID (`get-vendor-agreement` on MCP):

```bash
ramp vendors get "<payee_agreement_uuid>" \
  --rationale "Inspect contract terms, line items, owners, and linked requests" --agent
```

This returns contract metadata, dates (`start_date`, `end_date`, `last_date_to_terminate`, `last_date_to_action`, `days_remaining`), `auto_renewal`, `total_value`, `currency`, `payment_term`, `payment_frequency`, `renewal_term`, `termination_for_convenience`, `line_items` / `detail_line_items`, `contract_owners`, `documents`, `linked_spend_requests`, `renewal_history`, `vendor_spend`, `notifications_on`, and `has_price_benchmarks`.

`get-vendor-agreement` does **not** return document text. To read clauses or wording from contract files uploaded to the vendor, call `ramp vendors documents` (`get-vendor-documents` on MCP) with `include_full_text: true`:

```bash
# Search contract text for specific clauses or terms
ramp vendors documents \
  --json '{"rationale": "Search contract document text for termination notice terms", "payee_uuids": ["<payee_uuid>"], "document_category": "VENDOR_CONTRACT", "search_query": "termination notice", "search_mode": "hybrid", "include_full_text": true}' \
  --agent
```

Document text rules:

- `ramp vendors documents` searches across all documents for the vendor (`payee_uuids`), not just one agreement. Before attributing clauses to a specific contract, match each returned document's UUID against the `documents` list from `ramp vendors get` for that agreement; if none of the agreement's documents have available text, say so rather than citing another contract's file.
- Pass at most one `document_category` per call (for example `VENDOR_CONTRACT`, `MSA`, `ORDER_FORM`, `SOW`, or `NDA`), or omit it to search across categories.
- Narrow by `payee_uuids`, category, or upload dates before setting `include_full_text: true` to keep responses bounded.
- Default `max_text_chars` is 20,000. If `full_text_truncated` is `true`, call again with a higher `max_text_chars` (maximum 100,000).
- Files attached from a procurement request or intake form always return `full_text: null`.

### Mode 3: Benchmark contract or vendor pricing

Choose the right benchmark tool:

1. **Saved contract comparison (`get-agreement-price-benchmarks` on MCP):** Authoritative benchmark for a saved contract's line items. Always resolve the agreement and inspect it with `ramp vendors get` first.

   ```bash
   ramp price_intelligence agreement-benchmarks "<payee_agreement_uuid>" \
     --rationale "Benchmark saved contract line items against market prices" --agent
   ```

2. **Market pricing or vendor quote lookup (`get-vendor-sku-benchmarks` on MCP):** Use when the user asks what companies pay for a vendor, product, SKU, or tier, or supplies quote details in chat. Do **not** use this to rematch the line items of a saved contract.

   ```bash
   ramp price_intelligence sku-benchmarks \
     --vendor_name "Figma" \
     --product_name "Full Seat" \
     --rationale "Look up market price benchmarks for Figma Full Seat" --agent
   ```

   You may pass `--payee_uuid` instead of `--vendor_name` when you already have the vendor UUID.

Interpretation rules:

- **Units and currency:** SKU benchmark prices are normalized USD per unit per month — never divide them by billing cadence. Published `catalog_benchmarks` rows (and `price_unit: "catalog_unit"` lines) keep each row's returned currency and `unit_label` (including for monthly prices); always report each catalog row in its returned currency and unit, and never compare across currencies without conversion. For saved contracts, explicit non-USD contract prices have no benchmark.
- **Market position:** Below `p25` is below market (competitive); `p25` through median (`p50`) is in line with market; above median is above market. Report the `p25`–`p75` range and median for context.
- **Term vs. cadence:** Billing cadence is payment frequency, not contract term length. Benchmarks do not distinguish 1-year from multi-year commitments — state that clearly if asked.
- **Sample size:** Rows with fewer than 3 comparable companies carry no prices. Preserve confidence and sample-size caveats; never make a definitive recommendation from insufficient data.
- **Portfolio questions:** `has_price_benchmarks: true` on a list row only indicates a comparison is available — never rank vendors as overpaying from availability alone.

### Mode 4: Edit contract details

Update a contract's key terms (`update-contract-details` on MCP). Only the fields you pass change.

```bash
ramp vendors contract-update \
  --json '{
    "rationale": "User confirmed updating contract end date and auto-renewal",
    "payee_agreement_uuid": "<payee_agreement_uuid>",
    "end_date": "2027-06-30",
    "last_date_to_terminate": "2027-05-31",
    "auto_renewal": false
  }' --agent
```

Editable fields:

- `name`, `description` (`null` clears it)
- `start_date`, `end_date` (`null` clears it), `last_date_to_terminate` (`null` clears it)
- `auto_renewal` (`true` / `false`)
- `total_value`, `currency` (ISO 4217 code, e.g. `USD`)
- `contract_type`: `RENEWABLE`, `ONE_TIME`, or `PERPETUAL`
- `renews_agreement_id`: UUID of the prior contract this contract renews (same vendor; marks that prior contract as `RENEWED` and links it), or `null` to unlink the prior contract (leaving the prior contract marked `RENEWED`). Omit to leave the link unchanged.

```bash
# Link or change the prior contract that a newer contract renews
ramp vendors contract-update \
  --json '{
    "rationale": "User confirmed linking the 2026 order form as a renewal of the 2025 contract",
    "payee_agreement_uuid": "<newer_agreement_uuid>",
    "renews_agreement_id": "<prior_agreement_uuid>"
  }' --agent

# Unlink the prior contract (leaves the prior contract marked RENEWED)
ramp vendors contract-update \
  --json '{
    "rationale": "User confirmed unlinking the prior contract from this renewal",
    "payee_agreement_uuid": "<newer_agreement_uuid>",
    "renews_agreement_id": null
  }' --agent
```

Before calling `contract-update`, read the current contract with `ramp vendors get` (which includes `renews_agreement` and `renewing_agreement`), show every field that will change (old vs. new), and warn the user if changing `contract_type` will clear fields that the new type does not use (for example, `PERPETUAL` clears end-date fields) or if linking `renews_agreement_id` will mark the prior contract as `RENEWED`. This command does not change the vendor, line items, custom fields, renewal status of the edited contract itself, reminders, or owners.

### Mode 5: Update contract owners

Replace a contract's owners (`set-contract-owners` on MCP):

```bash
ramp vendors contract-owners \
  --json '{
    "rationale": "User confirmed adding a co-owner to the contract",
    "payee_agreement_uuid": "<payee_agreement_uuid>",
    "contract_owner_ids": ["<existing_owner_uuid>", "<new_owner_uuid>"]
  }' --agent
```

**Important:** `contract_owner_ids` **replaces** all existing contract owners. Always inspect `contract_owners` from `ramp vendors get` first, include existing owner UUIDs the user wants to keep, and confirm the full resulting owner list before running the command. Every UUID must belong to a user in the business.

### Mode 6: Set contract renewal status

Update the contract's renewal lifecycle state (`set-contract-renewal-status` on MCP). This is a destructive state change — always confirm the exact target status, reason, and side effects first.

```bash
# Mark as planning or evaluating
ramp vendors contract-status \
  --json '{
    "rationale": "User confirmed marking contract as evaluating renewal",
    "payee_agreement_uuid": "<payee_agreement_uuid>",
    "renewal_status": {"type": "EVALUATING"}
  }' --agent

# Mark as renewed (reason is required; optionally link the newer contract that renews it)
ramp vendors contract-status \
  --json '{
    "rationale": "User confirmed marking contract as renewed and linking the new order form",
    "payee_agreement_uuid": "<prior_agreement_uuid>",
    "renewal_status": {"type": "RENEWED", "reason": "Signed 12-month renewal order form"},
    "renewing_agreement_id": "<newer_agreement_uuid>"
  }' --agent

# Mark as cancelled / won't renew (reason is required; confirm mark_vendor_inactive explicitly)
ramp vendors contract-status \
  --json '{
    "rationale": "User confirmed cancelling contract renewal",
    "payee_agreement_uuid": "<payee_agreement_uuid>",
    "renewal_status": {
      "type": "CANCELLED",
      "reason": "Consolidated onto another tool",
      "mark_vendor_inactive": false
    }
  }' --agent
```

Supported `renewal_status.type` values:

| Target status | `type` | Required / optional fields |
|---|---|---|
| Active (reset renewal) | `NOT_STARTED` | none |
| Planning | `PLANNING` | none |
| Evaluating | `EVALUATING` | none |
| Renewed | `RENEWED` | `reason` (required); optional top-level `renewing_agreement_id` (UUID of the newer contract that renews this one; also updates the link on an already-`RENEWED` contract) |
| Cancelled (won't renew) | `CANCELLED` | `reason` (required), `mark_vendor_inactive` (optional boolean, default `false`) |
| Terminated | `TERMINATED` | none |

Rules:

- Ask the user for a clear `reason` before calling `RENEWED` or `CANCELLED`.
- Pass `renewing_agreement_id` only when `renewal_status.type` is `RENEWED`. To unlink an existing renewal link, call `contract-update` with `"renews_agreement_id": null` on the newer contract (the prior contract stays `RENEWED`).
- Never set `mark_vendor_inactive: true` unless the user explicitly confirmed deactivating the vendor as well.
- Status updates are denied for archived contracts, when a renewal request is pending or approved, or when the current status does not allow the transition.

### Mode 7: Manage renewal reminders

Turn renewal reminders on or off, snooze them until a date, or resume an active snooze (`toggle-contract-renewal-reminders` on MCP):

```bash
# Snooze reminders until a future date (YYYY-MM-DD, after today and at most 1 year out)
ramp vendors contract-reminders \
  --json '{
    "rationale": "User confirmed snoozing renewal reminders until next quarter",
    "payee_agreement_uuid": "<payee_agreement_uuid>",
    "change": {"type": "SNOOZE", "snoozed_until": "2027-03-01"}
  }' --agent

# Turn reminders on or off, or end an active snooze
ramp vendors contract-reminders \
  --json '{
    "rationale": "User confirmed ending reminder snooze",
    "payee_agreement_uuid": "<payee_agreement_uuid>",
    "change": {"type": "RESUME"}
  }' --agent
```

Supported `change.type` values: `ON`, `OFF`, `SNOOZE` (requires `snoozed_until`), and `RESUME` (ends an active snooze without changing the on/off setting).

### Mode 8: Attach a document to an existing contract

Request a one-time upload URL to attach a PDF, image, or office document to an existing contract (`request-contract-document-upload-link` on MCP).

Use this **only** when you have a local shell or HTTP client that can POST the file directly. Without shell/HTTP access, ask the user to upload the file on the contract page in Ramp.

1. Confirm the target contract and local file with the user.
2. Request the one-time upload link:

   ```bash
   ramp vendors contract-upload-link "<payee_agreement_uuid>" \
     --rationale "Upload the signed addendum to the confirmed contract" --agent
   ```

3. Follow the returned `instructions` to POST the file to `upload_url` before `expires_at`. Each link is single-use. **Never give `upload_url` to the user** — it does not work in a browser.
4. Tell the user that a successful upload starts background document processing, which may update the contract's extracted terms once complete.

### Mode 9: Create a tracked contract from an attached vendor document

Create a tracked agreement from a contract document already attached to a vendor (`create-vendor-agreement-from-document` on MCP):

```bash
ramp vendors contract-create \
  --json '{
    "rationale": "User confirmed tracking this uploaded order form as a contract",
    "vendor_uuid": "<vendor_uuid>",
    "document_uuid": "<document_uuid>",
    "name": "Acme Annual Order Form",
    "start_date": "2026-07-01",
    "end_date": "2027-06-30",
    "total_value": "24000.00",
    "currency": "USD"
  }' --agent
```

Rules:

- The document must already be attached to the vendor with a contract-type category (`VENDOR_CONTRACT`, `MSA`, `ORDER_FORM`, `SOW`, `AMENDMENT`, `ADDENDUM_OR_RIDER`, `SLA`, `ENGAGEMENT_LETTER`, `SECURITY_EXHIBIT`, or `CONTRACT_OTHER` — not `NDA`). To upload a new file to a vendor first, use `ramp-manage-vendors`.
- Only pass `auto_renewal` when the contract explicitly states auto-renewal terms.
- Optionally pass `renews_agreement_id` (UUID of a prior contract for the same vendor) to mark that prior contract as `RENEWED` and link it to the newly created contract in the same step.
- Confirm the vendor, document, name, any extracted terms, and any `renews_agreement_id` before creating.
- The acting user becomes the contract owner, and Ramp extracts full terms from the document in the background. Repeated calls for the same document return its existing agreement.

### Mode 10: Generate a renewal brief

Start background generation (or regeneration) of a contract's renewal brief (`generate-contract-renewal-brief` on MCP):

```bash
ramp vendors contract-brief "<payee_agreement_uuid>" \
  --rationale "User confirmed generating a renewal brief for this contract" --agent
```

Confirm before calling — an existing brief is replaced by a new version rather than edited. Generation runs asynchronously and this command returns as soon as the run starts (without the brief text). If `already_in_progress` is `true`, no duplicate run was started; share the returned `agreement_url` when present so the user can view the brief in Ramp.

### Mode 11: Before starting a renewal or expansion request

Before handing off to `ramp-submit-procurement-request` to start a renewal or expansion request, check for existing active requests so the user does not file a duplicate:

1. Call `ramp vendors get "<payee_agreement_uuid>"` fresh and inspect `linked_spend_requests` (`source` and `status`).
2. Check the matching request type before starting a new request:
   - For a **renewal**: if an entry with `source: "RENEWAL"` and a `status` other than `DRAFT` exists, tell the user its status and do **not** start another renewal request.
   - For an **expansion**: if an entry with `source: "EXPANSION_REQUEST"` and `status: "SUBMITTED"` exists, tell the user its status and do **not** start another expansion request.
   - `linked_spend_requests` does not report whether a mapping is still active (`mapping_status`), so note that uncertainty if a prior entry's status is ambiguous.
3. Optionally check related vendor procurement activity (`find-procurement-deflection-matches` on MCP):

   ```bash
   ramp procurement_requests related-activity \
     --json '{"rationale": "Check existing active procurement activity for this vendor", "payee_uuids": ["<payee_uuid>"]}' \
     --agent
   ```

   Note: Restricted matches intentionally return only the object type and owner display names — never infer or fabricate missing details.

## How to Present Results

For a contract list or upcoming renewals summary, lead with the soonest renewals and include key terms:

```text
Contract | Vendor | End date | Days left | Auto-renew | Value | Status | Owners
```

When `include_vendor_spend` was requested, present `vendor_spend` as vendor-wide Ramp card and bill spend (with its time window and the business's default currency) rather than attributing it to one agreement or flagging a single contract as overspent — the vendor may have multiple contracts, a different currency, or spend outside Ramp.

For a single contract detail or post-write confirmation, show:

```text
Contract: <name> (<payee_agreement_uuid>)
Vendor: <vendor_name>
Term: <start_date> to <end_date> (last date to terminate: <last_date_to_terminate>)
Auto-renewal: <yes/no>
Total value: <total_value> <currency>
Renewal status: <renewal_status>
Reminders: <notifications_on (on/off); snooze state unknown unless returned by a reminder/status action>
Owners: <contract_owners>
Link: <agreement_url when returned>
```

Keep raw UUIDs out of prose unless the user asks for them or needs them to confirm a write.

## When NOT to Use

- Uploading general vendor documents (W-9s, W-8s, COIs, payment instructions, or bulk vendor document uploads) — use `ramp-manage-vendors`.
- Creating, editing, or submitting a new procurement or renewal spend request — use `ramp-submit-procurement-request`.
- Inspecting or approving purchase orders and submitted procurement requests — use `ramp-manage-procurement`.
- Running or awarding an RFP/RFI/RFQ sourcing event — use `ramp-run-sourcing-event` or `ramp-manage-sourcing`.
- Inspecting bills or payment status — use `ramp-manage-bills` or `ramp-payment-lookup`.

## Gotchas

| Issue | Fix |
|---|---|
| `ramp vendors list --vendor_name` returns no results | `vendor_name` matches the Ramp vendor record name, not product aliases. Search with `ramp vendors search` to resolve `payee_uuid`, then filter by `--payee_uuid`. |
| `get-vendor-agreement` has no clause wording | It returns metadata and line items only. Call `ramp vendors documents` with `include_full_text: true` to read uploaded contract text. |
| `full_text` is `null` in `ramp vendors documents` | Either `include_full_text` was omitted, or the file is a request/form attachment (which does not return OCR text). |
| `contract-owners` removed an existing owner | `contract_owner_ids` replaces the full list. Always read current owners first and include every owner to keep. |
| `contract-status` rejected `RENEWED` or `CANCELLED` | Both statuses require a `reason` inside `renewal_status`. Transitions are also blocked for archived contracts or when a renewal request is pending or approved. |
| Renewal link rejected on `contract-update`, `contract-status`, or `contract-create` | Both contracts must belong to the same vendor, cannot be archived, cannot form a cycle, and the newer contract can renew only one prior contract. Check `renews_agreement` / `renewing_agreement` via `ramp vendors get` first. |
| `contract-upload-link` URL opened in a browser fails | Upload links are single-use API POST endpoints. Upload from the agent's shell/HTTP client and never send the URL to the user. |
| `agreement-benchmarks` returns no benchmark for a line | Check the per-line reason: explicit non-USD prices and products with fewer than 3 comparable companies have no benchmark. |
