# 108 Ting Ecosystem — API Connection Standard

**Status:** draft for the lane controllers' comment. It becomes binding on every service and every lane when it merges.

**Owner's order, 2026-11-24 ~17:1x–17:4x ICT** (typed in the 108Pay session, verbatim and in order):
*"เราต้องมีมาตรฐานในการสื้อสาร เชื่อมต่อ"* · *"ไม่ใช่ ใครจะสร้างอะไรก็สร้างไปเรื่อย"* ·
*"กำหนดมาตรฐานกลาง ในการ สื่อสาร เชื่อมต่อ"* · *"ประสานงาน กัน"* · *"สร้าง"* ·
*"คู่มือ api ในการ สื่อสารและเชื่อม ต่อ"* · *"แจ้ง ทุก ผู้คุม เลน"* · *"ให้ ทราบ"* ·
*"ให้ ใช้ มาตรฐานเดียวกันการเชื่อ มต่อและ สื่อสาร"* · *"ใคร ดื้อจะให้ไปอยู่ นอกบ้าน ห้ามกิน ห้ามนอน"* · *"จะทำบทลงโทษ"*.

Related owner decision, the same afternoon (note-front-end-main#525 comment 7127876796):
*"ทำไม ต้อง ทำหลายช่องทาง"* · *"ให้ ติดต่อ ช่องทางเดียวกัน"* · *"เราต้องใข้ ช่องเดียวกันในการติด ต่อสือสาร"*.

Companion to [`VERSIONING_STANDARD.md`](VERSIONING_STANDARD.md) (what is running) and
[`ENGINEERING_STANDARD_AI_AUTHORED.md`](ENGINEERING_STANDARD_AI_AUTHORED.md) (how software is authored).
This one answers: **when one service talks to another, what goes on the wire, and who decides?**

---

## 1. Why this exists

### 1.1 The failure that started it (2026-11-24)

Note 2's per-book connection test runs RPB → 168pay → bank-bot. Its first live run (~16:4x ICT)
failed at hop 2 with *"168pay returned an unreadable board check"*. Nothing was down.
Each of the three services read a different answer shape:

| Who | What it did | Where |
|---|---|---|
| bank-bot (writer) | answered `{"code":200,"message":"checked","data":{"steps":[…],"boards":[…]}}` | bank-bot `src/session_routes/board_check.rs` `check_with` |
| 168pay (relay) | looked for `steps` at the **top level**, found none, replaced the answer with its own `bank_bot_bad_answer` | 168pay `745fc61` `api/src/gateway/door.rs` `board_check` |
| RPB (reader) | read `/data/steps`, which **matches bank-bot's real answer**, so its parse was right; it found nothing only because 168pay had replaced the answer. Do not "fix" RPB to accept both shapes (RPB lane, PR 30 issuecomment-7128417811). | rust-project-backend `projects/note-backend-v2/src/books/board_check_route.rs:299-314` |

**The cause:** 168pay's shape came from a ticket comment (note-front-end-main#525 comment 7121114328)
that described bank-bot's answer from memory, and described it wrongly. Nobody read the code that
writes the answer. Fixed by 168pay PR 254 (`568f73c`), which makes the route a plain relay.

### 1.2 It is not one route: five envelopes today

Measured on each default branch, 2026-11-24:

| Service | Success | Refusal | Machine reason is in |
|---|---|---|---|
| bank-bot | `{code, message, data}` (`src/session_routes/dto.rs:96-102`) | same envelope, `data` absent or `{reason}` | `data.reason` on some refusals; `message` on others (`handlers.rs:125-129`); `/screenlink/program` answers `{"error": …}` (`program_preview.rs:520`) |
| 168pay door | bank-bot's body relayed, or its own `{code, message, data}` | after the seal opens: `{"message": "<token>"}`, **no `code`** (`door.rs:120,180,309`) | `message` |
| 168pay general API | — | `{"status":"error","code":"<STRING>","message":…}` (`api/src/error.rs:36-40`) | `code` (a string) |
| RPB | `{code, message, data}` (`core/utils/src/response.rs:15-24`, `ok!`) | `{"code":N,"error":…}` or `{"error":…}` with no `code` (`core/utils/src/my_error.rs:184-196`) | `error` |
| jh-api | handler-specific | `{"error":"<tag>","message":…}` (`crates/infra/src/response.rs`, `App108ErrorType`) | `error` |

Readers already disagree with writers inside one call chain:

- RPB's `start_service_error` and `balance_order_error` treat a body as a refusal only when it has a numeric `code` (`contrib/bank_bot/src/bank_bot.rs:662-669, 699-706`). 168pay's own refusals have none, so they fall through as raw text.
  In the same file, `board_check_error` reads `message` and `/data/reason` without needing `code` (`:738-756`). One body, two readings.
- bank-bot puts `login_already_running` in `message` only (`board_unlock.rs:170`). RPB reads the reason from `/data/reason` (`bank_bot.rs:707-711`), so `reason` is `None` on the real path. RPB's test mocks `data.reason` (`bank_bot.rs:2118`), so no test can catch it.
- RPB reads bank-bot's init-setting job at top-level `/job` (`bank_bot.rs:255`) but the unlock job at `/data/unlock_id` (`:337`).

- Note 2 FE (note-front-end-main) has one Dio client, but its readers try several shapes because RPB answers several:
  - success needs `code == 200` (`lib/data/network/responder.dart:4`). RPB's bare 200 bodies (`books/routes.rs:1105,1157`) therefore arrive on the failure branch.
  - `BoardCheckResult.fromAnswer` accepts `{steps,boards}` both bare and inside `data` (`lib/models/book/board_check.dart:61-67`).
  - errors are read from `error`, `code` or `reason`, depending on the store method (`agent_book_store.dart:937,1569-1587,1725`).
  - every 500 shows `authentication_error`, whatever RPB sent (`lib/utils/dio/dio_error_util.dart:83-84`).

Each of these is a connection test waiting to fail the way §1.1 did.

---

### 1.3 The second failure: a request body with two owners (2026-12-06)

bank-bot's statement callback (bank-bot → 168pay → RPB `POST /internal/services/book/statement-json/update`) was refused on every pull, and Note 2 kept spinning.
- bank-bot `a930d8a` (2026-12-03) renamed the request field `acc_id` to `account` in its own struct and its own fixture (`contracts/statement_callback_ok.json`).
- RPB's handler still required `acc_id` (`BankStatementUpdateMessageJson`, `projects/db_common/src/services/model.rs:177`, read by the handler at `internal/callbacks.rs:155`; fixed by rust-project-backend PR 2104).
- RPB's own tests stayed green, because its test helpers sent both fields.

**The cause:** this standard named an owner only for **answers** (§4 rule 1 and §5 rule 1 said "answer"). Nobody owned the **request body**, so each side wrote its own copy and nothing compared them. §4 and §5 now give the request body to the service that serves the route (§8 O3).

**The same class on the board wire, measured the same day** (ScreenLink `b50f60f`, bank-bot `946a2dc`):
- ScreenLink's `esp32s3-rs/mqtt_proto/tests/fixtures/mqtt-board-transport.json` says it is a byte-for-byte copy of bank-bot's `docs/design/fixtures/mqtt-board-transport.json`. It is not: the sha256s are `d97e1763…` and `863d8f8f…`.
- bank-bot commit `278fdc5` (2026-11-15, issue bank-bot#1000) changed `limits.start_window_ms` from 5000 to 30000, and two `bank_bot_exp` cases with it. ScreenLink's copy still said 5000 three weeks later, and no CI went red on either side.
- Two causes:
  - The docs made the **caller** the owner of a shape the board parses.
  - The shared file held a value **only the caller chooses** (the board checks `exp` against its own `MAX_AHEAD_MS` and never reads a start window).
- §2.2 now gives the shape to the side that parses it. §5 rule 1 keeps caller-only values out of a contract. §5 rule 4's CI diff makes the next drift go red the same day. How ScreenLink applies this: its `docs/design/board-wire-contract.md` (ScreenLink PR 540).

## 2. The envelope: one shape for every HTTP answer

Every HTTP answer between services, and from a backend to its apps, is this JSON object:

```json
{ "code": 200, "message": "checked", "data": { } }
```

| Field | Rule |
|---|---|
| `code` | **Always present.** An integer equal to the HTTP status of the same response. |
| `message` | Always present. Human text; never parsed by a program. |
| `data` | The payload on success (`object`, `array` or `null`). On failure, an object with `reason`. |
| `data.reason` | **Required on every non-2xx answer.** A `snake_case` token, stable and documented by the writer. It is the only field a program may branch on. |
| `data.detail` | Optional on failure. The measured fact behind it, for logs and screens; never parsed. |

Rules:

0. **Success is any 2xx** (200, 201, 202 …), never "`code == 200`". A reader that accepts only 200 fails on every 202 (`responder.dart:4` vs RPB's 202 `init_setting_started`).
1. **Every non-2xx answer carries `data.reason`, 5xx included.** A 500 answers e.g. `{"code":500,"message":"…","data":{"reason":"internal_error"}}`, so a screen can name it instead of guessing.
2. **One reason token per cause, at every hop.** A hop that relays a refusal keeps the writer's token. A hop that refuses on its own uses its own token, and never reuses another hop's token for a different cause.
3. **Programs branch on `code` + `data.reason` and nothing else.** Never on `message`, never on a field another route happens to put at the top level.
   A `reason` inside a 2xx payload, e.g. a failed hop in `data.steps[].reason`, is **content**, not a refusal: the request succeeded, and the payload reports what it found.
4. **A new field goes inside `data`.** The top level has exactly `code`, `message` and `data`.
5. **Success payloads are objects named by meaning**, e.g. `data.unlock_id` and `data.job`, never a bare top-level `job`.
6. **Wire field names are `snake_case`** for service-to-service bodies (bank-bot, 168pay, RPB already are). A client-facing API that already ships `camelCase` to an app (jh-api, pos) keeps its casing; it still moves to the envelope (§8 O1). Money keeps the ecosystem rule: integer satang, or a decimal **string**, never a float.

### 2.1 Channel-layer refusals (the AES seal)

A refusal before a seal opens (`malformed`, `unknown_peer`, `invalid_seal`, `stale`, `replay`) is written by the channel crate, not by a handler. Today it is `{"code":N,"message":"<token>"}` (rust-project-backend `core/aes_channel`, bank-bot `src/peer_seal.rs:153-156`, 168pay `door.rs:63-72`). It becomes `{"code":N,"message":"<token>","data":{"reason":"<token>"}}`.
This is additive: readers of `message` keep working while readers move to `data.reason`.

### 2.2 Where the envelope does not apply

- **The board wire (MQTT, bank-bot ⇄ ScreenLink boards)** has its own versioned frame. The board side writes and parses it with `ScreenLink/esp32s3-rs/mqtt_proto` (ScreenLink sub-controller review, PR 30 issuecomment-7128039922):
  - request: `{v:1, id, op, exp, body:{…}}`. `body` must be an object; `id` is 32 hex (`lib.rs:95` `parse_request`).
  - error: `{v:1, id, ok:false, error:"<snake_case>", detail?, now_ms?}`. `now_ms` is set on `expired` (`:319` `ErrorReply`, `:421` `reply_error`).
  - answer: the answer's own fields plus `v:1` and the echoed `id`, written last so they cannot be overwritten (`:406` `reply_answer`). `reply_answer` itself adds no `ok`.
  - size: a reply is capped at 32 KiB (`:34` `MAX_REPLY_BYTES`). Over the cap, `reply_look` drops optional fields first and marks the reply `truncated:true`; `reply_answer` goes straight to the error `reply_too_large`. Either way, never a cut-off body.
  - per-app filters come from the caller's config inside the request `body`. If one is absent, the documented default applies and the reply is byte-identical to before. If it is malformed, the board answers a named error key and never guesses (`:377` `read_look_min_h`, owner 2026-11-24, ScreenLink#422).

  **bank-bot does not use `mqtt_proto`.** It talks through `rumqttc`, building requests and parsing replies by hand (`src/banks/screenlink/mqtt/client.rs`, `board_orders.rs`). So the two ends can drift, and §5 applies:
  - The boards serve the ops, so **ScreenLink owns both shapes** (§4 rule 1): the request frame `mqtt_proto` parses (`parse_request`) and the replies it writes. ScreenLink keeps the request and reply fixtures (the one contract for this wire, §5 rule 1), and a test runs them through `mqtt_proto`.
  - bank-bot is the caller. It keeps copies under `contracts/upstream/ScreenLink/…`, and a test checks every request it builds against ScreenLink's request fixtures. bank-bot's own `docs/design/fixtures/{board-program,mqtt-board-transport,adb-gate-a06-path}.json` are deleted in the PR that adds the copies (§7).

  Lifecycle rules (live vs. retained replay) are in bank-bot `docs/design/wd-repair.md` §4.2 step 8. **Do not wrap this frame in the HTTP envelope.**
- Board HTTP (`/status`, OTA) on the Pi LAN is local diagnostics, not a service contract.

### 2.3 How the envelope maps onto RFC 9457 (Problem Details)

Owner decision S1 = A (§8). The envelope stays the one wire shape. RFC 9457 is the international standard for error bodies, so every non-2xx envelope maps onto it member by member. A tool, a gateway or a log pipeline that speaks RFC 9457 can translate without guessing.

| RFC 9457 member | Envelope | Rule |
|---|---|---|
| `status` | `code` | Same integer as the HTTP status (§2). |
| `title` | `message` | Human text; never parsed (§2 rule 3). RFC 9457 wants `title` fixed per problem type while `message` varies per answer, so a translator takes `title` from the registry's meaning, not from `message`. |
| `type` | `data.reason` | The token is the type. Its URI form is `https://errors.108plaza.net/<reason>`, an identifier only: nothing on the wire carries it, and no program fetches it. |
| `detail` | `data.detail` | Optional; never parsed. |
| `instance` | the request's trace id | Sent in the `x-request-id` response header, carrying the S2 trace id; never in the body. |

Rules:

1. **The body stays `application/json` with the §2 envelope.** No service answers `application/problem+json`: that would make a second shape for errors only, against O1.
2. **Every writer publishes its reason registry** in `contracts/`, one entry per token: `reason` · the `code`(s) it comes with · what it means · where it is raised (`file:line` or the code symbol) · `retired` (date, or empty). A hand-kept file is a markdown table with exactly those five columns. Tokens the shared channel crate writes (§2.1) are registered once, in that crate's repo. Prefer a file **generated from the code**, so it cannot drift (jh-api's `contracts/error-reasons.json`, from jh-api PR 2272, is the first); a hand-kept `contracts/reasons.md` table is the fallback. A generated file carries the same five fields, with `codes` as a list even when it holds one code; meaning comes from the source's doc comment. jh-api's file holds only status and source today, so it must grow the other fields before it counts. A `data.reason` a PR adds that is missing from the registry is a FAIL (§6).
3. **A token keeps its meaning forever.** A changed cause gets a new token; the old token is marked retired in the registry, never reused (§4.4).
4. Log lines carry the same token as `error.type` (decision S3), so the screen, the reader's branch and the log name one cause with one token.

---

## 3. Channels: one path per hop

1. **One channel between two services.** If A needs several commands from C through B, B offers one relay channel for that family, not a route per command (owner decision above).
2. **A relay does not read the answer.** It checks only what it owns, then forwards and returns the answer status and body unchanged. For 168pay's board channel, what it owns is three checks:
   - the seal;
   - is this book registered to the caller (`403`, `data.reason = account_not_yours`);
   - can the next hop be reached (`502`, `data.reason = bank_error`).
   
   A relay that rewrites an answer is a parser, and a parser is a second writer of a shape it does not own. That is the §1.1 failure.
3. **A relay that must add something** (an id mapping, a job record) does it in a route that is not the pass-through channel, and documents it in its design doc as its own contract.
4. **A reader builds its own hops.** In a multi-hop check, each service reports only its own hop; the caller assembles the list (RPB does this in `board_check_route.rs:345`).

---

## 4. Who owns a shape

1. **The service that serves a route owns both shapes on it: the request body it accepts and the answers it writes.** In this standard that service is the **writer** of the route. Every service that calls the route, or relays it, is a **reader**. A relay reads the routes it passes through; its own refusals (§3), its own routes and its door path are its own contract, and seal refusals belong to the channel crate (§2.1). Readers adapt to both shapes, or ask the writer's lane to change them.
   - A caller never defines another service's request body by itself. Its own struct for that body is a copy, checked against the writer's contract (§5 rule 3).
   - This holds for callbacks too. bank-bot calling RPB `/internal/services/*` sends a body that RPB owns.
   - It is how OpenAPI 3.1 works: an operation describes both its `requestBody` and its `responses` (`INTERNATIONAL_STANDARDS.md` S4).
2. **A shape is cited by the writer's `file:line`**, the writer's contract (§5) or the writer's design doc. **Never by a ticket comment, a chat message or memory.** A ticket that describes another service's wire must link the writer's code. A reviewer who finds a shape cited from a comment marks it as a "must fix".
3. **Changing a shape:**
   - First, change the writer's contract (§5), in the writer's repo, in the same PR as the code.
   - Then tell every reader's lane controller, with the PR link.
   - Remove the old shape only after every reader has merged.
   
   Additive changes (a new field inside `data`) need no wait.
4. **A reason token is never reused** for a different meaning. Retire it, add a new one.

---

## 5. One contract per wire: the test that would have caught §1.1 and §1.3

Owner, 2026-12-06: *"เอกสารชุดเดียวกัน"* · *"ห้ามมี หลายชุดให้ วุ่นวาย"* · *"เดียว กลายเป็น หลาย มาตรฐาน เพราะ ถือเอกสารคนละชุด"* · *"ให้ ยึด เอกสาร ชุดเดียวกันในการทำงาน"*.
Every wire has **one contract**, kept by its writer (§4). Every reader works from a copy of that one contract. Nobody keeps a second description of the same shape beside it.

For every route another service calls:

1. **The writer keeps the contract in its repo, covering every request case and every answer case.**
   - **HTTP, the target form:** one OpenAPI 3.1 document per service, generated from its handlers (`INTERNATIONAL_STANDARDS.md` S4), at `contracts/openapi/<service>.json`. Each operation carries its `requestBody` and `responses`, and each case is a named `examples` entry, e.g. `ok`, `login-running`, `bad-account`. An answer example is the real body, with the HTTP status in `code`.
   - **HTTP, until that service's generator lands:** one fixture file per case, at `contracts/<route>/<case>.json` for answers and `contracts/<route>/request-<case>.json` for request bodies. A request case and the answer it gets share `<case>` (`request-ok.json` → `ok.json`). E.g. `contracts/services-board-check/ok.json`. Existing files named another way (e.g. bank-bot `registered-accounts/*_request.json`) are renamed when their lane converges (§7). The PR that publishes the service's OpenAPI document moves these files into it as `examples` and **deletes them in the same PR**. A service never has both.
   - **A contract holds nothing the writer never reads.** The writer's limits stay contract cases, e.g. the board's `MAX_AHEAD_MS` on `exp`. Fields the writer reads stay too, even when the caller picks their value, e.g. `exp` and `timeout_ms`. A value the caller chooses and the writer never sees is the caller's code, pinned by the caller's own unit test. Examples: bank-bot's start window, and the `exp` it would compute for a given op. Keeping such a value out means a change to it never needs the writer and cannot drift (§1.3, board wire).
   - **MQTT:** fixture files, one set per wire, kept by the side that parses the request. Board ops (§2.2): ScreenLink, from `mqtt_proto`. The `ask` channel the Pi sends to bank-bot (`{v, ask, id, …}`, e.g. `get_phones`, parsed by bank-bot `parse_ask`): bank-bot, `contracts/mqtt_get_phones_{request,answer}.json`.
2. **The writer has a test that runs the real handler on each request case and compares its output with the answer cases.** Where the document is generated, a second test regenerates it and compares it byte for byte with the committed file. If the handler changes either shape, the writer's own CI goes red first.
3. **Every reader keeps a copy of the writer's contract**, at `contracts/upstream/<writer-repo>/…`. A `SOURCE` file beside the copies names the writer's repo and commit they came from; the copies themselves stay byte-identical to the writer's files.
   - The reader's fakes **load the copy**; they are never hand-written JSON. A reader test that mocks a body by hand for another service's route fails review.
   - A reader that **sends** a body has a test that builds each request the way its code really does and checks it against the writer's request case. If the reader renames a field, its own CI goes red first.
   - A reader **never keeps its own fixture or document** for another service's route beside the copy. Its structs are code, tested against the copy; they are not a second contract.
4. **A CI job in the reader compares its copies with the writer's `main`** (`gh api repos/108-Plaza/<writer>/contents/contracts/...`) and goes red on any difference. When the writer changes shape, every reader goes red the same day, not on the first live run.
5. **Relays carry copies for both sides they touch**, and test that a writer's case passes through byte-for-byte equal.
6. **This file is the one standard.** Repo design docs, tickets, skills and the fleet rules point here and do not restate these rules in their own words. Where a summary is required (the fleet rule line, the public rules edition), it is changed in the same round as this file, so there is still only one meaning.

jh-api already has the pattern for its own wire: `crates/error/src/wire_status_snapshot.txt` (pinned by the test `wire_json_and_status_match_the_pre_sort_snapshot` at `crates/error/src/lib.rs:2779`) and the `crates/contract_tests` crate. Follow it.

---

## 6. Enforcement: what happens to work that breaks this

Owner: *"ใคร ดื้อจะให้ไปอยู่ นอกบ้าน ห้ามกิน ห้ามนอน"* · *"จะทำบทลงโทษ"*.

| Breach | What happens |
|---|---|
| A PR adds or changes a wire shape outside §2, or rewrites an answer in a relay (§3), or cites a shape from a comment (§4.2) | Reviewer verdict **FAIL**. It cannot merge. There is no "PASS + follow-up" for this. **Exception:** a PR that follows one of §7's two transition paths is not a breach, as long as it names the path and step it is on and the ticket for the step that ends the old shape. On the first path it keeps an old field (e.g. a top-level `error` or `job`) beside the envelope; on the second it serves the old shape to readers that do not send `X-Envelope-Capable: 1`. |
| A PR adds a route another service calls, with no writer contract and no writer test (§5.1–5.2) | **FAIL**. |
| A PR adds a second description of a shape: a reader's own fixture or document for another service's route, or fixture files kept beside a generated document (§5) | **FAIL**. |
| A reader test fakes another service's body by hand instead of loading the copy of the writer's contract (§5.3) | **FAIL**. |
| A PR changes a request body sent to another service's route without a test against that writer's contract (§4.1, §5.3) | **FAIL**. |
| A PR adds a `data.reason` that is missing from the writer's reason registry (§2.3 rule 2) | **FAIL**. Tokens that existed before the PR are backfilled by the lane's §7 ticket, not by this rule. |
| A queue worker's PR is FAILed for any row above | One strike under the queue's three-strike rule (skill `tq-worker` § Non-compliance): a warning, then the ticket goes back to `ready`, then removal from the queue and the owner notified. Every strike is recorded on the ticket. |
| A session or lane keeps a non-standard shape after the change ticket for its repo (§7) was dispatched to it | The lane controller reports it on the lane's notice issue, and the owner is notified. |

A reviewer who PASSes a PR with a breach that §6 lists has made the same breach.

---

## 7. Bringing existing services in line

We are in development (fleet rules: no app is in production yet). Changing a wire shape is cheapest now, so existing routes are converged, not grandfathered. Each lane controller turns its row into tickets. The writer's contract lands **before** any reader changes.

**Order for a shape that installed apps already read** (note-fe comment on PR 30, issuecomment-7128039078). Installed Note 2 builds read RPB's top-level `error`; they break on the day it disappears.
1. **The writer adds the new field and keeps the old one.** RPB sends `data.reason` and keeps `error` with the same token. This step is additive.
2. **Readers move to the new field first, with the old one as fallback.** The app reads `data.reason ?? error`, and ships.
3. **The writer drops the old field** only after every reader's release that reads the new one is installed. The reader's lane controller confirms that, in writing, on the writer's ticket.

Service-to-service readers that deploy together with the writer, e.g. 168pay and RPB, skip the wait on either path: step 3 follows as soon as they are deployed.

**Second allowed path: the reader opts in by header** (owner, 2026-11-25, *"Add it"*, after jh-api PR 2270).
Use it when adding fields beside the old ones would change what an old field means to old readers. jh-api is the case: its error `message` already carries structured payloads.
1. **The writer answers the envelope only to readers that ask for it** with the request header `X-Envelope-Capable: 1`. Every other reader gets the old shape, unchanged. The translation sits in one place (a middleware), never per route.
2. **Readers send the header** and read the envelope, then ship.
3. **The writer makes the envelope the only shape** and stops reading the header, once every reader's release that sends it is installed. The reader's lane controller confirms that, in writing, on the writer's ticket.

The header name is fixed fleet-wide, so a reader written once works against every writer that uses this path.

**Reason registries:** each lane's change ticket also publishes the §2.3 registry for the tokens its writers already send.

| Repo (lane) | Change |
|---|---|
| bank-bot (bank) | Every refusal carries `data.reason`. Today `login_already_running`, `user_or_account is required` and the like are in `message` only, with `data` absent: `board_unlock.rs` `reply`, `board_check.rs` `error_reply`. The init-setting `202 {code, job}` moves `job` into `data.job` (`board_init.rs:151`), first sent in both places, before RPB's reader moves. `/screenlink/program` answers the envelope for both the refusal (`{"error":…}`) and the success (today a bare `Preview`). Add `contracts/` fixtures for every route 168pay relays. (bank lane review, PR 30 issuecomment-7128042183.) |
| 168pay (168pay) | Door refusals become the full envelope (`code` + `data.reason`; `message` kept). `AppError` (`api/src/error.rs`) moves from `{status, code:"STRING"}` to the envelope, with the old string as `data.reason`. Board routes fold into one pass-through relay: one allowlist table, one handler and one door function, mounted only on the table's paths, so an unknown path still answers 404 (168pay#256). Relay tests load their copy of bank-bot's contract. |
| rust-project-backend (note) | Hand-built bodies (`books/routes.rs:577-582,662-667,829-834,1105,1157,1161`, `internal/callbacks.rs`) move to `ok!`/`err!`. `statement-json/update` (`internal/callbacks.rs`) answers `{"status":"ok","saved":[…],"already":[…],"rejected":[{uid,reason}]}` since rpb#1731, and bank-bot reads those three at the top level (bank-bot#1277). bank-bot deploys apart from RPB, so this one follows the three-step order above: RPB sends both `data.*` and the top-level fields, then bank-bot moves, then RPB drops the old fields. `MyError` answers `{code, message, data:{reason}}` instead of `{code, error}` / `{error}`. `bank_bot.rs` reads refusals with one function, `code` + `data.reason`. Init-setting reads `data.job`. Tests load copies of 168pay's and bank-bot's contracts. |
| aes_channel users (RPB, bank-bot, 168pay) | §2.1, additive. |
| ScreenLink + bank-bot (board wire) | §2.2: ScreenLink publishes request and reply fixtures from `mqtt_proto`. The request files are `contracts/board-wire/mqtt-board-transport.json`, which starts from bank-bot `946a2dc`'s file because that is what bank-bot sends, and `contracts/board-wire/board-program.json`. bank-bot's start window and `bank_bot_exp` cases leave the contract (§5 rule 1). bank-bot copies the files, checks the requests it builds against them, and deletes its own `docs/design/fixtures/{board-program,mqtt-board-transport,adb-gate-a06-path}.json` in the same PR. Order and design: ScreenLink `docs/design/board-wire-contract.md`. |
| rust-project-backend + bank-bot (callbacks, §1.3) | RPB's contract (§5 rule 1: its OpenAPI document once generated, request and answer fixtures until then) covers every `/internal/services/*` route bank-bot calls: `book/statement-json/update` (`internal/callbacks.rs:155`), `bank/login/update` (`:106`), `bank/transfer/update` (`:60`) and `bank/job-progress` (`internal/pull_progress.rs`, PR 2104). bank-bot copies it under `contracts/upstream/rust-project-backend/`, tests every body it sends against it, and deletes its own callback fixtures (`contracts/statement_callback_*.json`, and `contracts/job-progress/` once bank-bot#1476 adds it) in the same PR, so one copy is left. 168pay relays these routes and loads the same copy (§5.5). |
| note-front-end-main (note-fe) | After RPB's contract lands: one reader in the Dio client (`responder.dart`, `dio_error_util.dart`) branches on `code` + `data.reason` for every route, and reads `data.reason ?? error` until RPB drops `error` (§7 step 3). Remove the per-store fallbacks (`error ?? code`, bare-or-`data`), and show RPB's `data.reason` on a 500 instead of `authentication_error`. |
| jh-api, pos108-*, other lanes | Client-facing APIs move to the envelope one lane at a time, the lane moving its server and its apps together by either §7 path (§8 O1 = B; jh-api uses path 2, jh-api PR 2270; jh-api's D4 is reversed, and the jh-api lane updates `docs/design/architecture-standard.md` §6). Service-to-service calls they make (e.g. to Payment-Platform, identity) follow §2–§5 now. |

---

## 8. Owner decisions

Owner, 2026-11-25 ~07:35 ICT, in session claude/b5503320, verbatim: *"O1 เอา B ทีละเลน O2 ใส่กฎกลางเลย"*.

- **O1 = B, one lane at a time.** Every API moves to the §2 envelope, client-facing APIs included. jh-api's decision D4 (2026-11-23, keep `{error, message}` because both Flutter apps read it) is reversed.
  - **How:** one lane at a time. Each lane moves its server and its apps together by one of the two §7 paths: path 1 adds the new field beside the old one; path 2 serves the envelope to readers that send `X-Envelope-Capable: 1`. Either way readers move next, and the old shape ends last.
  - **Why B:** the owner's order is one standard for every connection (*"ให้ ใช้ มาตรฐานเดียวกันการเชื่อ มต่อและ สื่อสาร"*). No app is in production yet, so this is the cheapest time to change a shape. An exemption for client-facing APIs would leave a second envelope that every new reader has to learn.
  - **Why one lane at a time:** each lane owns its server and its apps. Moving them together inside one lane keeps every reader and writer in step. Moving every lane at once would make the lanes wait on each other's releases.
  - **Scope:** this covers the envelope (§2 rules 0–5). Field casing stays as §2 rule 6 says: snake_case for service-to-service, and a client-facing API keeps the casing its apps already read.
- **S1 = A** (owner, 2026-11-25 ~09:19 ICT, in session claude/b5503320, verbatim: *"S1 เอา A"*; first approved with S1–S7 as recommended in `INTERNATIONAL_STANDARDS.md` §3). Keep the envelope and map it onto RFC 9457 (§2.3).
  - **Why A:** RFC 9457 defines error bodies only. Option B (`application/problem+json` for errors) would leave success on the envelope and errors on another shape, two shapes where O1 says one. The mapping gives the international standard's meaning without a second shape.
- **O3: the route's server owns the request body too** (owner, 2026-12-06, in session claude/6d320509: *"เอกสาร api"* · *"ปรับปรุงให้ถูกต้อง"* · *"เพราะ มันคือ ต้นเหตุปัญหา"* · *"เอาทาง A"* · *"ปรับ ให้ เอกสารตรงก่อน"* · *"ค่อย แก้โค้ดตาม"* · *"ทุกคน ยึดกฏเดียวกัน"*).
  - **Order:** this document first, then each lane's code by its §7 row. Every lane follows the same rule.
  - **What changed:** §4 rule 1, §5 (one contract per wire), §2.2, and the §6, §7 and §9 rows.
  - **Why A:** the §1.3 failure happened because nobody owned the request body. The other option, B (the sender owns the request body and publishes it as OpenAPI `webhooks`), would describe one route in two documents: the server's operation and the sender's webhook. That breaks "one way per job" and S4 (generated from the handler). Under A, a route has one document, and RPB's many callers (bank-bot, 168pay, the line bot) all read the same one.
- **O2 = yes.** The fleet rules (`claude-global-rules`, `CLAUDE.md` § 🔌) carry a rule line pointing here, so every reviewer applies §6 without opening this file.

---

## 9. Checklist for a PR that touches a wire

- [ ] Answers are `{code, message, data}`, `code` equals the HTTP status, failures carry `data.reason`.
- [ ] Every `data.reason` this PR adds is in the writer's reason registry under `contracts/` (§2.3).
- [ ] Every shape this PR reads from another service is cited by that writer's `file:line` or contract.
- [ ] Every request body this PR sends to another service is tested against that writer's contract (§5.3).
- [ ] A relay passes answers through unchanged.
- [ ] New or changed routes are in the writer's one contract, requests and answers, with a writer test (§5.1–5.2).
- [ ] No second description of a shape: no reader-owned fixture or document for another service's route, no fixture files beside a generated document (§5).
- [ ] Reader fakes load the copy of the writer's contract (§5.3).
- [ ] Every reader lane was told about a changed shape, with the PR link.
