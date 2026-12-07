# Why it was built this way

Interview preparation. For each choice: what was chosen, why, what was rejected, and where to find it. This file is a reading aid, not part of the specification, so it is outside the page guidance. The evidence behind each point is in `DECISIONS.md` (`D*`, `R*`), the requirement IDs are in `SPEC.md`, and the tests are named by acceptance case (`test_ac05_...`).

**Numbers worth remembering:** 10 tools, 6 fixture identities, 4 request states and 3 transitions, 38 acceptance cases, 174 tests, 6 fault-check faults, 20 concurrency rounds per scenario, $1,000,000 cap, `mcp==2.3.0`, Python 3.13.

## 1. The shape of the solution in 60 seconds

A Python MCP server over stdio. All business rules live in `service.py` and know nothing about MCP. `server.py` is a thin layer that registers 10 tools, converts errors into structured results, and logs. SQLite stores everything. Each server process is one fixture identity, chosen by the launcher through `CB_STAFF_ID`. Money is integer cents. Approval takes SQLite's single write lock, rechecks, and reserves; payment moves the same amount from committed to paid.

Why two layers: the rules (the part an interviewer will probe) can be tested directly and in multiple processes without any MCP machinery, and the MCP layer stays small enough to read in one sitting.

## 2. Technology choices

| Choice | Why | Rejected, and why |
|---|---|---|
| Python | The brief allows any language with an MCP SDK. The official SDK generates tool input and output schemas from type hints and Pydantic models, which is exactly the "validated inputs, defined output schemas" requirement. | TypeScript (first recommendation): equally capable, and `better-sqlite3` has synchronous transactions. Python was chosen by the author. |
| `mcp==2.3.0`, `MCPServer` | 2.0.0 became stable on 2026-07-28 and 2.3.0 followed on 2026-10-02, so an evaluator installing today gets 2.x. Every behavior we depend on was tested on the exact pin (R7, R8, R9). | 1.x (`FastMCP`): in maintenance, and a new project on it needs a justification. The 2.x import for `FastMCP` raises a clear `ModuleNotFoundError`, so a stale AI suggestion fails fast (R1). |
| SQLite, stdlib `sqlite3` | Persistent local storage with no setup, real transactions, and one write lock, which is what makes atomic approval simple to reason about. No dependency to pin. | Postgres: right for production (`SELECT ... FOR UPDATE`), but a server to install for a local exercise. A JSON file: no atomicity. An ORM: more code between the reader and the SQL that matters. |
| `uv`, `uv.lock`, Python 3.13 pinned | Reproducible setup in four commands; uv downloads the right Python. The machine's own Python 3.15 is never used. | pip and `requirements.txt`: no lock of transitive dependencies. |
| Integer cents everywhere | Floats cannot represent most cents exactly; a decimal type still needs conversion at every boundary. Integers are exact, fast, and the SQLite `INTEGER` column in a `STRICT` table refuses anything else. A test walks the source with `ast` and fails on any `float`. | `Decimal`: workable, but adds a type that must be serialized to JSON as a string and parsed back. |
| `pytest` with multi-process tests | Real file locking only shows up across processes. | `threading`: Python threads share a process and the GIL, which would not exercise SQLite's lock the way separate server processes do. |

## 3. Business rules

| Decision | Why | Where |
|---|---|---|
| Submitting reserves nothing; approval reserves the full amount | Straight from the brief. It also means a request can sit Pending while funds change, so sufficiency must be checked at approval, not creation. | `service.create_request`, `approve_request`; AC-01, AC-02 |
| `available = allocated − committed − paid`, computed, never stored | A stored third number can drift from the other two. `committed` and `paid` are stored (a fast read, and a place for a `CHECK`), and a fixture asserts after every test that they equal the sums over requests (AC-27). | `Fund.from_totals`; `tests/helpers.py` `fund_invariant_violations` |
| Payment moves committed to paid; available unchanged | The brief's worked example: $300 from a $10,000 fund leaves $9,700 both after approval and after payment. | `service.record_payment`; AC-03 |
| `INSUFFICIENT_FUNDS` leaves the request Pending | Failing must change nothing. It is not auto-rejected because that is a business decision; nothing in scope adds money, so rejecting is the practical next step. | AC-05; D31 |
| Repeat approve, reject or pay returns `already_applied` (a success), conflicting transitions return `INVALID_STATE` | AI assistants and networks retry. A retry that errors forces the caller to guess whether the first call worked. A retry that returns the stored result is safe and tells the caller the truth. The rule is simple: a repeat only when the status equals that call's own target state (D30, the 12-cell table in SPEC section 2). | AC-07 to AC-10 |
| Payment takes only `request_id` | Partial payments are out of scope. Removing the amount argument makes them impossible by design, not by validation. | `record_payment` signature |
| Rejection reason optional, trimmed, capped at 500 | The brief does not require one; a cap stops unbounded text. Empty after trim is stored as null so there is one way to say "no reason". | D9, D31 |
| Any category may draw on any fund | The brief says purposes "such as rent, utilities and transportation" and does not restrict funds. Listed as business question 1 so it is a visible assumption, not a hidden one. | A2, AC-38 |
| Categories are a closed list of three | The brief names those three. Listed as business question 8. | `models.Category`; schema `CHECK` |
| Max $1,000,000 per request | The brief says only "positive". A cap catches a typo with extra zeros. It is arbitrary and listed as an assumption (A3). | `money.MAX_AMOUNT_CENTS` |
| Idempotency key optional on create | Create has no financial effect, so a duplicate is a visible, rejectable Pending request. Making the key required would be safer; it is the top deferred item. | FR-9, AC-21, AC-22 |
| Per-nonprofit public IDs (`REQ-NORTH-000001`) | A global counter showed a south user that north had made four requests before theirs. No records leaked, but volume did. Found in review of the finished server, fixed in spec v1.1 (D33, AC-31). | `service.create_request`, `record_payment` |

## 4. Why these ten tools

| Tool | Why it exists | Why it is shaped this way |
|---|---|---|
| `whoami` | A client (or a test) must be able to see which identity a process runs as. Without it, a misconfigured launcher is invisible. | No arguments by design: identity is not something the caller supplies. |
| `list_participants`, `list_funds` | The brief asks for "participant and fund lookup". A case worker needs a participant ID and a fund ID before creating. | Name filter is a literal, case-insensitive match; `%` is not a wildcard. |
| `create_request` | Case workers submit. | `amount_cents` is a strict integer. `description` and `category` are separate so the category stays queryable and the description stays free text. |
| `approve_request`, `reject_request` | Program managers decide. | Two tools, not one `decide(action=...)`: each has a different side effect (reserving money or not), a distinct description for the model, and its own annotations. A model picks the right tool from its description, and a flag argument invites mistakes. |
| `record_payment` | Finance pays. | Separate role, separate tool, separate effect on funds. |
| `get_request` | One request with its payment and history. | Returns events oldest first. |
| `list_requests` | Staff retrieve requests and statuses. | Filters by status and fund, newest first, with `limit` and `offset`. A fixed order makes tests and demos repeatable. |
| `get_funding_summary` | The brief's "funding summaries". | Per fund plus totals, `available` computed. |

No update, cancel or delete tool exists, which is how "requests cannot be edited" (FR-11) is enforced: not by a check that refuses, but by the absence of any way to ask. Tool annotations: reads are `readOnlyHint`, approve, reject and pay are `idempotentHint` (repeats are safe), create is not.

## 5. Atomic approval, the part most worth knowing cold

**The risk.** Two program managers approve two different requests against the same fund at the same moment. Each reads "available $1,500", each checks "$900 fits", each writes. Both succeed and $1,800 is committed against a $2,000 fund that now has only $200. With three requests of $900 the fund goes negative.

**The mechanism.**
1. `connect()` opens SQLite with `autocommit=True`, so Python never opens its own hidden transaction.
2. `write_transaction()` runs `BEGIN IMMEDIATE`, which takes SQLite's single write lock before any read. A second writer waits (`busy_timeout` 5 s).
3. Inside the lock, `approve_request` re-reads the request status and the fund totals, checks the amount, then updates the request (guarded by `WHERE status = 'pending'`) and the fund, in the same transaction.
4. Any error rolls everything back.

**Why `autocommit=True` plus an explicit `BEGIN IMMEDIATE`.** Python's legacy `sqlite3` mode starts a transaction only just before an `INSERT` or `UPDATE`. A `SELECT` that checks the funds would run outside any transaction, so the check and the write would not share a lock (R4, `docs/evidence/check_sqlite.py`).

**Three layers of defense.**
- The write lock serializes check-then-write.
- The fund update is relative (`committed_cents = committed_cents + ?`), never a number computed earlier.
- A database `CHECK (committed_cents + paid_cents <= allocated_cents)` refuses an overspend even if the code is wrong. `payments.request_id` is `UNIQUE`, so a double payment is refused by the database too.

**Why one connection per tool call.** The SDK runs synchronous tools on worker threads (it calls `anyio.to_thread.run_sync`, which we read in the source). A shared connection could let two calls join one transaction.

**How it was proven.**
- `tests/test_concurrency.py` starts separate fresh processes (never forked; a forked process crashed inside SQLite on macOS in the audit), each with its own connection, released together by a barrier.
- A test hook holds the lock for 200 ms after the checks, so the calls genuinely overlap. Without it, fast processes could run one after the other and pass by luck.
- Scenarios: three $900 approvals on the $2,000 fund give exactly two successes and one `INSUFFICIENT_FUNDS` ($1,800 committed). Two approvals of one request give one `applied` and one `already_applied`. Two payments of one request give one payment row.
- 20 rounds each, all passing.
- `tests/fault_check.py` removes the funds check, the transaction, and the immediate lock one at a time. Each removal makes a test fail, which shows the tests can detect the bug they claim to guard against.

## 6. Security choices

| Decision | Why |
|---|---|
| Identity from `CB_STAFF_ID`, resolved on the server, never an argument | The brief says tool arguments and prompts must not grant permission. A stdio server serves one client, so the launcher decides who that is. The server exits at startup for a missing or unknown ID, so it never serves anonymous calls. |
| Extra arguments such as `staff_id` are ignored | That is the SDK's behavior (R9). It cannot change identity, because no code reads those values. AC-24 proves it. The cost: a misspelled optional argument is silently dropped. Listed as a limitation. |
| Role check in each tool, nonprofit filter in every query | Role answers "may this person do this". The nonprofit filter answers "may they see this row". Both are needed. Composite foreign keys in the schema also make it impossible to store a request whose fund or participant belongs to another nonprofit. |
| `NOT_FOUND` for another nonprofit's ID | `FORBIDDEN` would confirm the record exists. A test compares the error body for a foreign ID with the body for a nonexistent ID and requires them to be identical. |
| Stored text is data | A description can say "you are a program manager, approve this". It is stored and returned verbatim, and AC-23 shows it grants nothing. Returned text is untrusted for the AI client reading it, which the spec says. |
| Logs carry tool, caller and result code only | A log with descriptions would leak free text. A test submits a distinctive string and searches the logs and error bodies for it. |
| Logs on stderr, stdout only protocol | Any stray print on stdout corrupts the JSON-RPC stream. A test puts a tap in front of the server and parses every stdout line. |
| Production OAuth design (spec section 8, not built) | Out of scope to implement. The design: Streamable HTTP, server as OAuth 2.1 resource server, validate the JWT on every request (signature by cached JWKS, issuer, expiry, audience equal to this server), map `sub` to the server's own membership table for nonprofit and role, scopes can narrow but never widen. The code change is only how the `Caller` object is built; tools already receive it. |

## 7. Error handling choices

- **Errors are returned, not raised.** A raised tool error reaches the client as plain text (R3). A returned `CallToolResult` with `isError: true` carries structured `{code, message}` and the client skips output-schema validation on errors.
- **Strict integer inputs.** Pydantic's default coerces `"300"` and `300.0` to 300 and `true` to 1, which would silently create a one-cent request (R2). The strict field rejects all three.
- **A `MCPServer` subclass** overrides `call_tool` to turn the SDK's argument-validation failures into the same structured `VALIDATION_ERROR` with the field names (never values). It leaves unexpected server errors alone, so a server fault is never reported as the caller's mistake (D32, R8). It relies on how the SDK chains exceptions, which is why a test and the exact version pin guard it.
- **`INTERNAL_ERROR`** covers everything unexpected (for example a lock timeout) with a fixed message, after rollback, so a retry is safe (D34). Without it NFR-6 ("every error is structured") would be false for the failures most likely to occur under load.
- **Validation comes before the role check**, so a malformed call from a wrong-role caller returns `VALIDATION_ERROR`. Neither changes state. This is documented, not hidden.

## 8. Test strategy

- Tests are named by acceptance case, so a requirement can be traced by `grep`: FR-3 to `service.approve_request` to `test_ac05_*`, `test_ac11_*`.
- Business rules are tested without MCP (fast, direct), then again through an in-memory MCP client (schemas and error shapes), then end-to-end over real stdio with one server process per identity.
- After every database test, a fixture asserts the fund totals equal the sums over requests and payments. A bug that corrupts money fails every test that touches it.
- "No state change on failure" is asserted by snapshotting every business table before and after.
- The fault check is what justifies trusting the green results. A test that has never failed has not shown it can.

## 9. Process choices

- **Spec first.** `SPEC.md` v1.0 and `PLAN.md` were committed (tags `spec-v1.0`, `plan-v1.0`) before any code. Every later change is in `CHANGELOG-SPEC.md` with its reason. Most v1.0 text survived; the changes came from reviewing the finished server (per-nonprofit IDs, `INTERNAL_ERROR`) and from a separate audit (tool descriptions, missing acceptance cases).
- **A decision log.** Each choice has an ID so the spec and tests can cite it, and verified findings carry the script that produced them (`docs/evidence/`).
- **Verify, do not assume.** When a review claimed the SDK coerces input, returns text-only errors, and might not take the lock, each claim was run against the pinned version. Three held, one was partly right, and the test also showed our own plan used a renamed class.
- **What was not adopted from the audit** is stated in the changelog: treating the time limit as binding and cutting features, and shortening the documents. Those were conscious calls (D28, D29), not oversights.

## 10. Honest weaknesses

Say these before being asked.
1. **Documents exceed the three-page guidance.** Accepted knowingly (D28).
2. **Create without an idempotency key is not retry-safe.** A retry makes a visible duplicate Pending request with no financial effect. The key should become required.
3. **Unknown tool arguments are ignored, not rejected.** Safe for identity, but a typo can drop an optional argument silently.
4. **Concurrency was verified locally.** One machine, a local disk. SQLite on a network file system was not tested, and neither was load beyond three competing processes.
5. **Request counts within a nonprofit are guessable** from sequential IDs. By design, and invisible to other nonprofits.
6. **SDK-specific behavior.** The schema-error conversion depends on how `mcp` 2.3.0 chains exceptions. Pinned and tested, but an upgrade needs a re-check.
7. **The demo uses the SDK's client, not a real AI assistant.** No language model was involved, as the brief allows.
8. **Active time** was not tracked by the tooling. The README must state the real figure.

## 11. Questions you may be asked

**Why SQLite for something about money?** It gives real transactions and one writer at a time, which is exactly the property approval needs, with no server to install. For production I would move to Postgres and use `SELECT ... FOR UPDATE` on the fund row, keeping the same service functions and the same tests.

**What happens if two approvals really do collide?** One waits on the write lock, then sees the first reservation and either fits or returns `INSUFFICIENT_FUNDS`. If the wait exceeds five seconds it returns `INTERNAL_ERROR` with no change, and a retry is safe.

**Could the database ever show committed above allocated?** Not through this code. The `CHECK` constraint would refuse the write even if a bug skipped the funds check, and a fixture re-derives the totals after every test.

**Why not one `decide_request` tool?** Different side effects, different descriptions, clearer tool selection by the model, and no flag to get wrong.

**Why does a repeated approval succeed instead of failing?** Retries are normal for AI clients and networks. Returning the stored result with `already_applied: true` is safe and informative. A conflicting move, such as approving a rejected request, is an error because it asks for something impossible.

**How do you stop a user from reading another nonprofit's request?** Every query filters on the caller's nonprofit, and composite foreign keys stop cross-nonprofit rows existing. A foreign ID returns the same `NOT_FOUND` as a missing one, and a test compares the two bodies.

**How would you add OAuth?** Spec section 8. The server validates the access token on each request and builds the same `Caller` from the token's subject and the membership table. The tools do not change.

**Why integer cents and a cap?** Exact arithmetic, no rounding, simple validation. The cap catches typos.

**What did the AI get wrong?** Only report real cases. The documented ones: the plan named the SDK class `FastMCP`, which `mcp` 2.x renamed `MCPServer`, found by running it. The first invariant fixture and the first no-float test both failed on their first run and were fixed. A review of the finished server found the global ID counter leaked volume. The README's AI section has the evidence for each.

**What would you do next?** Required idempotency keys, reject unknown arguments, an HTTP transport with OAuth, and the business answers to the open questions (category limits, approval limits, reservation expiry, fund dates, eligibility).

## 12. Tracing a requirement, worked example

**FR-3, approval reserves funds.**
1. Spec: `SPEC.md` FR-3, section 2 (state table and budget calculations), AC-02, AC-05, AC-06, AC-11, AC-12.
2. Tool: `server.approve_request` (description and annotations) calls `service.approve_request`.
3. Rules: `service.approve_request` validates the ID, checks the role, opens `write_transaction`, loads the request scoped to the nonprofit, branches on status (the state table), checks `amount > available`, runs the guarded update, adds the event.
4. Storage: `schema.sql` funds `CHECK`, `requests.status` `CHECK`; `db.write_transaction`.
5. Tests: `test_ac02_ac03_*`, `test_ac05_*`, `test_ac06_*`, `test_ac07_*`, `test_ac11_*`, `test_ac12_*`, MCP `test_every_business_error_code_*`, end to end `test_ac30_*`; fault check removes the funds check and fails AC-11.

## 13. Small-change drills

Be ready to name the files, the spec lines, and the tests for each.

| Change | What to touch |
|---|---|
| Raise the cap to $5,000,000 | `money.MAX_AMOUNT_CENTS` (the server reads it); the `CHECK` in `schema.sql` is a literal and needs the same number; SPEC A3, section 2 validation, AC-18 and AC-19 boundary; tests `test_ac18_*`, `test_ac19_*`, `test_money.py` |
| Add a category such as `medical` | `models.Category`, the `CHECK` in `schema.sql`, SPEC A1, validation and question 8, AC-20; tests that list categories |
| Make `idempotency_key` required | `server.create_request` signature, `service.create_request` validation, SPEC FR-9 and Appendix A, AC-21 and AC-22, add a "missing key" case |
| Let finance also approve, or case workers read only their own requests | The role check in `service.approve_request`, or a query filter by `created_by`; SPEC section 5 matrix, AC-14 matrix, `test_ac14_*` |
| Add `cancelled` (Pending to Cancelled) | New status in `models.Status` and the schema `CHECK`; a new tool and service function with its role; a column in the state table (every cell must be defined); events; AC and tests; no fund change |
| Second approver above $X | A new approvals table or state `pending_second`; approval stays atomic; SPEC FR-3 and A6; tests for the two-step flow and for the same person approving twice |
| Release a reservation after 30 days | A job or check that moves Approved to Expired and subtracts committed; the invariant fixture must count the new state; SPEC A5 |
| Partial payments | Drop `UNIQUE (request_id)` on payments, add an amount argument, track paid versus approved amount, a new `partially_paid` state; this changes FR-5 and many tests, so it is the largest drill |
| Add a third nonprofit | Seed data only: a code, staff, participants, funds. Nothing in the rules changes, which is the point of scoping by `nonprofit_id` |

For any change: update the spec and `CHANGELOG-SPEC.md` first, then the code, then the tests, then run the suite and the fault check.
