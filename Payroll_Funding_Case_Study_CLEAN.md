# Payroll Funding Experience — Case Study

Estimated read time: ~12 minutes

Executive summary

We designed a payroll funding flow that keeps the obligation to pay (invoice) separate from the movement of money (funding and settlement) and the act of paying employees (payout). This separation prevents declaring payroll "funded" before bank-level certainty exists, reducing surprise returns and employee shortfalls.

Key user-facing funding states (kept intentionally small): Instruction Submitted, Funds Received (Pending), Funds Cleared, Payout Scheduled, Payout Executed. An Exception/Failed condition appears only if settlement fails.

Controls include per-client exposure caps, configurable holdbacks, clear cutoff clocks (with timezones), and an optional advance (short-term credit) product that can be used to guarantee a run. The system blocks payout scheduling if cleared funds are not present by the settle-by deadline and surfaces clear remediation options (delay, partial payout, request advance, manual funding).

Problem, goals, and success metrics

- Problem: Payroll platforms risk employee harm and platform liability when payroll runs are committed on provisional or reversible credits. Admins need clear, reliable signals to avoid that.
- Goals:
  - Make money certainty explicit so admins can act without payments expertise.
  - Prevent payroll shortfalls and reduce returned funding events.
  - Offer a clear path to guarantee runs (advance) for clients who need it.
- Success metrics:
  - Percent of payroll runs completing without manual intervention.
  - Median time from instruction submission to Funds Cleared.
  - Dollar losses from returned/failed funding events.
  - Admin remediation time (< 10 minutes target).

Core definitions (first use)

- Invoice: the platform's obligation to pay employees for a payroll run (amount due from client to platform).
- Payment instruction: the message/authority the client sends to move money (example: a direct debit mandate or a bank transfer instruction).
- Settlement: bank-level confirmation that funds are irrevocably available to the platform.
- Payout: the action of sending money to individual employees (final money movement).

Core design principles

- Separate obligation (invoice) from money (funding/settlement) and from payout.
- Use conservative, human-readable states: provisional vs cleared.
- Surface cutoffs, ETAs, and risk flags in a single Payments Hub.
- Limit exposure with configurable caps and an opt-in advance product.
- Keep admin UI deterministic (default allocation rules) but allow overrides.

System design — state models and transitions

Notes: We limit user-facing funding statuses to five. Exception/Failed is surfaced as an alert and an escalation path rather than a primary list state.

Invoice (business view)
- States: Draft -> Issued -> Paid (or Partially Paid) -> Overdue.
- User-facing: Issued, Paid/Partially Paid, Overdue.
- Transition examples:
  - Issued when payroll run is created.
  - Mark Paid only when corresponding funds are Cleared and matched to the invoice.
- Why this model: Keeps billing separate from cash certainty.

Payment Instruction (how money is initiated)
- States: Created -> Submitted -> Acknowledged / Rejected.
- User-facing: Submitted (shows rail and cutoff info). Rejections surface as Exception.
- Transition examples:
  - Created when client selects rail and confirms.
  - Submitted when instruction leaves client side and is sent to bank/processor.

Funding / Settlement (single canonical money-state model)
- User-facing states (max 5):
  1. Instruction Submitted — client submitted payment instruction or autopay triggered.
  2. Funds Received (Pending) — platform sees provisional credit or notification of inbound funds; reversals still possible.
  3. Funds Cleared — settlement confirmed or advance applied; funds are irrevocable for payroll purposes.
  4. Payout Scheduled — payroll disbursement is scheduled (only allowed if Cleared or advance in place).
  5. Payout Executed — funds moved to employees; final.
- Internal/exception: Exception/Failed — reversals, returns, or failed settlement; surfaced as an alert and remediation flow.
- Transitions:
  - Instruction Submitted -> Funds Received (Pending) when the processor/bank reports inbound credit.
  - Funds Received (Pending) -> Funds Cleared when the rail confirms settlement or return window expires or advance is used.
  - Funds Cleared -> Payout Scheduled when admin schedules payout.
  - Payout Scheduled -> Payout Executed when disbursements complete.

Worker Payout (per-employee lifecycle)
- States: Scheduled -> Executed -> Settled (employee bank shows funds) — "Paid" is only used after Executed/Settled.
- Visibility: Employees see only scheduled or paid notifications; admins see allocation details and any partial payments.

Differences between Direct Debit and Manual Bank Transfer (focus rails)

- Direct Debit (autopay):
  - Definition: Client authorizes the platform to debit funds from their bank account. Processor attempts a pull from client bank.
  - Characteristics: Initiated by mandate; multi-day clearing; returns possible during a returns window (commonly days). More prone to reversals.
  - UX implication: Show provisional credit and explicit returns window; require Funds Cleared before payout or use advance.

- Manual Bank Transfer (client-initiated transfer or upload of payment proof):
  - Definition: Client pushes money from their bank to platform (e.g., bank transfer, which may be faster if same-day rails used).
  - Characteristics: Can be same-day if sent before the bank cutoff; fewer reversals if instant/real-time rails are used, but client execution is manual and may be late.
  - UX implication: Show cutoff clock, expected arrival window, and prompt for proof if needed; treat same as other rails once provisional credit is seen.

(If wires are used: treat as same-day sub-path with explicit cutoff and monitoring; surface as an urgent route.)

Funding timelines & invoice issuance

Invoice issuance and due timing
- Default behavior (configurable per client):
  - Invoice is issued when a payroll run is created (example: T-5 business days before payday). The platform shows required cleared amount.
  - Payment is due by the settle-by deadline (typically T-1 business day before payout for multi-day rails, or earlier for same-day rails). Cutoffs are shown in local timezone.
- Why configurable: Clients have different banking practices and payroll cadences.

How settlement timing impacts worker payout
- Payouts only schedule when Funds Cleared or when an approved advance covers the shortfall.
- If Funds Cleared by the settle-by deadline, payouts proceed as scheduled and employees see normal timing.
- If funds are late, the platform auto-blocks payout scheduling and presents remediation options (delay, partial, advance, manual funding). Employee impact is communicated immediately.

What happens if funds are late
- System auto-blocks payout scheduling at settle-by.
- Admin sees an Exception modal listing impacted employees, shortfall amount, and options.
- Default remediation options (automated): Delay payroll, Partial payout using deterministic allocation, Request advance (underwriting), or Manual funding.
- Escalation rules automatically notify finance/support for large shortfalls.

When the platform advances payroll vs does not
- Platform advances payroll only when:
  - Client has opted into and been approved for an advance/credit product, AND
  - The advance covers the shortfall for the payroll run.
- Why: Advances expose platform credit; they are explicit, underwritten, and must be opt-in.

Exposure controls and internal safeguards
- Per-client daily and per-run exposure limits.
- Portfolio-wide caps to limit systemic risk.
- Configurable holdbacks (e.g., reserve % held until returns window passes).
- Auto-block and escalation thresholds for shortfalls greater than configured $ or % of payroll.

Funding timeline tables

Table 1 — Rail behaviors
| Rail type | Typical arrival | Return exposure | Cutoff |
|---|---:|---|---|
| Wire / Real-time | Same business day (if before cutoff) | Low/short | Explicit cutoff shown |
| Direct Debit / ACH | 1–5 business days | Higher (days) | N/A (multi-day) |
| Instant rails | Minutes | Low/irreversible often | N/A |

Table 2 — UI status mapping (collapsed)
| System state | Money certainty | Allows Payout Scheduling? |
|---|---|---:|
| Instruction Submitted | No | No |
| Funds Received (Pending) | Provisional (returns possible) | No |
| Funds Cleared | Irrevocable or guaranteed | Yes |
| Payout Scheduled | Money reserved for disbursement | N/A |
| Payout Executed | Final: employees paid | N/A |

Table 3 — Default remediation options if funds not cleared by settle-by
| Admin action | Result |
|---|---|
| Delay payroll | System reschedules; employees notified |
| Partial payout | Default allocation applies; executes partial disbursement |
| Request advance | Triggers underwriting; if approved, marks as Cleared |
| Manual funding | Admin initiates new instruction; system re-evaluates timelines |

UX design — Payments Hub

Grouping and high-level layout
- Payments Hub groups runs by: Action Required / In Progress / Completed.
  - Action Required: runs blocked (e.g., waiting for cleared funds or admin decision).
  - In Progress: instruction submitted or funds pending; monitoring actionable items.
  - Completed: payouts executed and settled.

Status labels and meanings (consistent rules)
- Instruction Submitted: instruction sent; shows rail, timestamp, and cutoff.
- Funds Received (Pending): provisional credit; shows provisional amount, returns window end, and ETA for clearance.
- Funds Cleared: settlement confirmed or advance applied; system enables schedule/execute.
- Payout Scheduled: disbursement time set and allocations locked.
- Payout Executed: money sent to employee accounts; final.
- Exception/Failed: shown as alert when reversals or failures occur (not a primary list state).

Red / Yellow / Green usage
- Green: Funds Cleared or Completed (on-track).
- Yellow: Funds Received (Pending) within returns window (action may be needed if close to settle-by).
- Red: Exception/Failed or shortfall that blocks payout.

Worker payout timing communication
- Always display: expected employee deposit time, and whether it is guaranteed.
- If delayed: auto-send configurable employee notice with reason and estimated timeline.
- If partial: show per-employee amount and expected remaining balance.

Partial payment handling
- Default deterministic rule: allocate to oldest invoices or to a configured priority group.
- Before executing partial payout, show Allocation Preview: per-employee amounts, remaining balances, and an override option.
- Why: Deterministic defaults reduce disputes; overrides allow fairness adjustments.

Structured wireframe (textual)
- Top: Run summary (payday, required cleared amount, current cleared amount, settle-by countdown).
- Center: Funding timeline progress bar (Instruction Submitted -> Funds Received (Pending) -> Funds Cleared) with timestamps.
- Right: Action panel with rail selector (cutoff/ETA), action buttons (Schedule Payout — enabled only when Cleared/advance), and remediation actions.
- Flyout/modal: Funding details or Exception modal showing impacted employees and remediation paths.

Major decisions (short risk format)

Decision: Three-stage funding state model
- Why this decision: Settlement certainty differs by rail; provisional vs cleared must be explicit.
- What risk it reduces: Prevents paying on reversible funds and reduces returned-payment losses.
- What the client sees: Clear timeline labels with returns windows and an explicit "Funds Cleared" signal.

Decision: Payout gating on Funds Cleared or advance
- Why: To protect employees and platform from overdraft and liability.
- What risk it reduces: Avoids platform-funded payroll or unpaid employees due to reversals.
- What the client sees: "Schedule Payout" enabled only after "Funds Cleared" or approved advance; otherwise actionable alert.

Decision: Cutoff clocks per rail with timezone labeling
- Why: Same-day behavior depends on cutoffs.
- What risk it reduces: Reduces failed same-day expectations and last-minute submissions.
- What the client sees: Prominent cutoff time and ETA in local timezone.

Decision: Default partial allocation policy (overridable)
- Why: Deterministic allocations reduce disputes and manual work.
- What risk it reduces: Reduces allocation-related complaints and admin workload.
- What the client sees: Allocation preview and the option to override.

Decision: Exposure controls and optional advance product
- Why: Platform must limit credit exposure and offer certainty paths.
- What risk it reduces: Limits systemic losses and single-client cascading failures.
- What the client sees: Settings for limits, holdbacks, and an opt-in advance flow with cost/terms.

Decision: Two-stage confirmation for inbound debits
- Why: Debits can be reversed; provisional then cleared makes money certainty explicit.
- What risk it reduces: Protects against reversible debits causing premature payouts.
- What the client sees: "Funds Received (Pending)" with a clear returns window; later updated to "Funds Cleared."

Risks, tradeoffs, and topics for discussion

- Conservative gating reduces risk but adds friction for clients used to acting on provisional credits; advance product mitigates this.
- Provisional visibility increases transparency but can create false confidence; we limit this with clear returns windows and warnings.
- Default allocation reduces ambiguity but may not match every client fairness policy; manual overrides are provided.

Closing

This design ties product state to real money certainty, prioritizes employee safety, and provides clear remediation and exposure controls. It is ready to support a 60-minute discussion on implementation choices, operational playbooks, and scaling considerations.
