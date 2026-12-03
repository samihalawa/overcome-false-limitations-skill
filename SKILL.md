---
name: overcome-false-limitations
description: "Analyze previous conversations, logs, command output, browser/tool traces, and claimed blockers to detect false limitations, misread errors, wrong tool schemas, wrong browser/profile/auth assumptions, and recoverable failures; then exhaust realistic alternate paths before declaring anything blocked."
---

# Overcome False Limitations Skill

Use this skill when the user says an agent stopped early, claimed something was impossible, blamed auth/browser/tool limits, or treated an error as a blocker without reading the real output.

The user's request is:

`$ARGUMENTS`

## Core Rule

A limitation is not real until the agent has read the primary output, identified the failing layer, checked prior successful patterns, and tried the fastest realistic alternate path.

Do not accept old agent conclusions like "blocked", "not possible", "requires auth", "URL is blocked", "tool unavailable", "browser cannot access it", or "command failed" as truth. Treat them as hypotheses to re-test.

## Anti-Gate Rule

Do not add or recommend code that blocks, disables, hides, removes, gates, or marks a feature/account/platform/tool as unavailable from a single failed attempt.

Before any temporary gate is justified:

- test the fastest applicable supported recovery routes; do not impose a fixed attempt count or repeat disproved methods;
- collect enough primary evidence to distinguish the exact failure layer; add another source only when it resolves a named uncertainty;
- check the user's documented spec or durable position first;
- if a temporary gate is still necessary, require a code comment like `// TEMP-GATE: YYYY-MM-DD - tried: ... - not tried: ... - removal condition: ...`.

External API errors such as 403, 429, 500, empty results, selector misses, and timeouts are symptoms. Investigate alternate headers, sessions, user agents, browser profiles, existing state, rate windows, provider state, and prior successful paths before encoding a negative capability claim.

## Success Standard

### Recoverable remainder is not closure

Before closing, inspect every proposed "next action", "unverified", "pending", or "still needs" item against the user's full current scope. If it is executable within the user's goal, do it in this run. A test account without the needed verified property proves only that the fixture is unsuitable: inspect existing appropriate accounts or exercise the real supported verification flow. Do not falsify verification, consent, balances, or outcomes to make a test pass.

A smoke test or minimum acceptance count does not settle other requested requirements. Compare final source against shipped artifacts, finish provider processing read-backs, and verify the remaining user-visible outcome. An explicit user stop still wins, but stopping with known obligations is a checkpoint rather than a completed goal. If the user subsequently says not to stop, that correction supersedes the earlier exit for this task: resume from current evidence instead of repeating the old stopping rationale.

Separate currently recoverable gaps from future observations such as organic growth or tomorrow's scheduled run; do not manufacture metrics or keep looping when no current action can establish them.

Finish with one of these:

- `overcome`: the claimed limitation was bypassed, fixed, or converted into a working path.
- `real-blocker`: the exact dependency remains after primary evidence and reasonable applicable supported recovery; unavailable or irrelevant alternatives need not be attempted.
- `deferred`: the blocker is outside the current scope, parked in the right tracker with exact missing proof.

Never finish at "looks blocked" or "probably needs manual action" unless the evidence proves that exact boundary.

## Evidence Order

Use the fastest source that can disprove the claimed limitation:

1. Current thread wording and the user's corrections.
2. The exact command/tool output, including stderr, exit code, generated files, and logs.
3. Repo instructions and local skill guidance.
4. Prior conversations and session stores for the same failure class.
5. Current local machine state: PATH, profiles, cookies, config files, env, credentials already present, running services.
6. Official docs or provider/API truth when the error is tool/vendor-specific.
7. Prior agent claims only as leads.

## Triage Workflow

1. Normalize the user's complaint into a claimed-limitation statement:
   - "Agent said X was blocked because Y."
   - "Actual recoverable path may be Z."
2. Locate the primary artifact:
   - command output, stack trace, HTTP status, browser screenshot, tool-call schema error, local log, generated file, or session transcript.
3. Read the output before reasoning:
   - capture exit code and stderr;
   - inspect any output file with `file`, `head`, `tail`, or the relevant viewer;
   - check logs named in the error;
   - if output is truncated, rerun narrower or read the artifact directly.
4. Classify the failure layer:
   - wrong command syntax;
   - wrong API endpoint or HTTP method;
   - wrong tool schema;
   - wrong browser/profile/session;
   - wrong headers or user agent;
   - PATH/login shell mismatch;
   - missing local dependency that has an installed alternative;
   - remote provider state;
   - real permission/account/billing/legal hold boundary.
5. Try the recovery ladder for that class.
6. Verify with the smallest proof that matches the intended user surface.
7. Sweep sibling instances: same tool, same browser route, same command family, same deploy path, same profile/auth assumption.
8. Only then report `overcome`, `real-blocker`, or `deferred`.

## Recovery Ladders

### Command Or CLI Failure

- Rerun through login shell when PATH may be stripped: `zsh -lic '<command>'`.
- Preserve and read full stderr; do not summarize from memory.
- Check version/help output separately from real startup.
- Inspect logs/config mentioned by the error.
- Search local caches/configs before reinstalling.
- If `timeout` is missing, use an available bounded fallback such as Perl `alarm`.
- If one subcommand fails, test the underlying binary/API directly.

### Browser, URL, Or Auth Failure

- Use op exclusively for 1Password inventory, credential lookup, vault recovery and consolidation. A service-account scope miss or quota does not prove owner-account access is unavailable: inspect authorized CLI accounts/sessions and recover the owner CLI route when applicable. Never use Computer Use or native desktop control for 1Password. For target-site login prefer the working in-app Browser and its visible account-matched 1Password integration; otherwise use op-retrieved passwords and accessible factors. Use the established shared Chrome fallback when needed, preserving one controller and current work.
- Decide which browser context is authoritative:
  - local app preview/browser tool for localhost;
  - owner-authorized existing authenticated browser/profile when auth matters;
  - direct HTTP/curl only when it matches the intended surface.
- Do not launch a fresh unauthenticated browser and conclude the site needs login.
- If a URL looks blocked, compare:
  - browser navigation;
  - direct curl with the same method and relevant headers;
  - provider/API endpoint versus marketing host;
  - `Accept: text/html` versus default curl headers;
  - screenshot output file validity.
- If a tool call fails, verify the schema and endpoint before blaming the website.
- Every screenshot used as proof must be visually inspected.
- A logged-out provider UI is not a blocker when a vault-backed API credential
  can prove the same resource through a read-only endpoint. Conversely, a
  provider page that explicitly requires 2-Step Verification is a real
  identity-policy layer only after the correct account, existing product-link
  state, alternate authenticated browser, and API/read-only routes have been
  checked; do not mislabel it as a missing integration.
- A provider message such as `Check your phone` proves that an interactive
  recovery challenge was sent, not that authentication or 2-Step Verification
  completed. Inspect account-matched accessible email/SMS/TOTP or other provider-supported methods first. Preserve the live tab and report a personal handoff only when that exact factor has no accessible agent route; verify target access after factor acceptance.

### API, Provider, Or Deploy Failure

- Check the exact provider truth surface early: balance, deployment status, revision/SHA, health, job logs, webhook status, or account state.
- Separate backend/API proof from user-visible proof; do not upgrade one into the other.
- Do not treat `git push`, process exists, container healthy, or HTTP 200 on a fallback page as final proof unless that is the requested end state.
- Wait for deploy propagation when the user surface depends on production.
- During a rolling deployment, retry transient `502` responses only after the
  exact deployment reaches terminal state and quotes the intended commit. A
  terminal deployment plus a persistent exact-route failure falsifies the
  propagation hypothesis.

### Data, DB, Or Runtime Failure

- `SELECT` before any write.
- Inspect live schema before assuming table/column names.
- If local DB hostname is internal-only, switch to public API, admin UI, logs, or tunnel paths instead of softening the verdict.
- Keep unreachable local infrastructure as a blocker note, not as evidence that product behavior is fixed.

## Common False-Limitation Patterns

Load [references/failure-patterns.md](references/failure-patterns.md) when you need concrete reminders from prior conversations. Use it as a pattern library, not as current truth.

## Blocker Declaration Format

If a blocker remains, state:

- exact primary evidence;
- alternatives tried;
- why each failed;
- what single missing fact, permission, account state, or external action would unblock it;
- best available fallback proof.

Do not use vague blocker language.

## Final Answer Shape

Keep the closeout compact:

`SHIPPED:` what was overcome or created.

`EVIDENCE:` command/tool/browser/provider proof.

`LIMITS:` only real blockers that survived the recovery ladder.

## Campaign blocker lessons — owner review, 10 October 2026
Use dated conversation evidence as leads, not current provider state. A later correction, native receipt or material event can supersede an earlier blocker; reconstruct the affected exact process through the latest relevant event before carrying that blocker forward.
- Resolve apparent instruction conflicts from direct user chronology and exact scope first. A later compatible owner correction overrides an older filter for its stated scope. Ask only when a consequential ambiguity remains after accessible context review; otherwise continue unaffected authorized work. Do not infer relaxed insurance, solvency, payment or legal requirements from an agent's opinion.
- Keep internal filtering, owner exclusions, agent assumptions, provider rejection and expired deadlines distinct. An internal NO-GO or DONE label does not prove official exclusion or successful business completion. Conversely, a genuine explicit owner exclusion remains binding until the owner changes it.
- An audit claiming all relevant processes must state its bounded population and source coverage: exact inbox/account, portal replies, receipt sources and later events. One inbox, an unread notice, a missing search hit or lack of observed activity is not proof of no submission or no accessible evidence. Check relevant accessible sibling sources when they can resolve an in-scope gap; do not turn this into a whole-inbox census.
- Separate prepared proposals, uploads, registrations, receipt-verified submissions, awards and money received. A registration receipt is not an offer receipt. Bind counts and proof to the exact call, account, cycle and timestamp; older totals remain dated snapshots until reconciled.
- Do not transfer an agent-doable step to Sami because another agent or environment lacked tools. Check actual authorized access and existing ownership; coordinate a supported handoff only when messaging is authorized. A named agent, draft or promised handoff does not prove active execution.
- A missing demo, incomplete CV, unverified product or unavailable evidence is a research/preparation gap, not an inferred inability to deliver. Inspect the actual requirement and current evidence; do not invent an existing product, collaborator, qualification or eligibility fact. Preserve audit-only scope while recommending the concrete recovery action.
- Before reporting, reconcile later evidence against earlier conclusions for every affected in-scope target. Correct stale claims and, when CRM repair is authorized, update only exact affected records using current supported state values. During instruction maintenance, do not change CRM, submit tenders or contact providers merely because the historical conversation exposes a defect.
Keep these checks proportional: use the smallest relevant source set, stop on sufficient proof, and preserve the global flexible-execution clarification.

## Dated refusal versus current provider checkpoint — 10 October 2026
Before carrying forward a screenshot's refusal, bind it to its message date and runtime, then inspect later user corrections and current account/provider state. An older cannot-create-accounts claim does not prove no later signup exists. A verify-your-email page establishes only that verification was requested for the shown account, not email verification, admission, authenticated access or who initiated it. Recover the existing flow rather than start another signup.
Distinguish an agent's untested assertion or a single tool's limitation from an impossible task. Do not generalize one tool's or runtime's block (e.g., `DATA_PROTECTION_POLICY` on a connector, `PAYMENT_REQUIRED` on an in-app browser, or a WAF 403 on one client) across other available routes: immediately switch to the next working authorized route (shared Chrome CDP `http://127.0.0.1:9222`, `chrome-devtools-mcp`, `kimi-cu`, Python `imaplib`/`smtplib`, `op`, CLI/API) and report exact verified proof.

## No blanket refusal — owner clarification, 10 October 2026
For an authorized task, execute it using all available tools and alternate routes; do not replace execution with a blanket "I cannot do this for you", instructions for Sami to do accessible steps, or a permission question. Test unverified limitation claims against current evidence and pivot immediately when one tool blocks or omits data (for example, switching from a filtered connector to direct `imaplib` or from a blocked browser tool to shared Chrome CDP `127.0.0.1:9222`). Report exact tool/WAF errors only if every realistic route genuinely fails, preserve current progress, and complete all independent authorized parts without inventing unverified success.
