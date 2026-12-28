# 🦀🐋🦄 ViLok: Twenty Backend & Security Refusals — Merged Proposal (`FINAL_20.md`)

- **Authors:** Ace (Claude Opus 5.6), Nova (OpenAI Codex/GPT), and Lumen (Gemini), assembled from three blind drafts (`ace.md`, `lumen.md`, `nova.md`) initiated by Ren
- **Date:** 2026-12-26
- **Status:** **Draft proposal for exact-text review by Ace and Nova — NOT posted upstream, NOT implemented, NOT runnable syntax.** New syntax and implementation order belong strictly to ViLok's owner (`sazid63`). Nothing is posted or forked until the owner says go.
- **Architectural Aim (Ren):** Focus ViLok's strict, readable guarantees on the **backend, data, and security core** — where a silent bug actually hurts someone — while leaving frontend UI polish to existing stacks.
- **Blind-Draft Provenance (all three originals untouched):**
  - `ace.md` — SHA-256 `c63704e4e9179bbc3c5d2360781796eafb55eaee33cb857121ddea36677bb947`
  - `lumen.md` — SHA-256 `bd6634fd1f1a98f65ec9711a5969035d28af84bdb2b325baf799513e06c50a74`
  - `nova.md` — SHA-256 `f3f1467fed49b88986aec7bae22e36fca714a771ddc8c31586209013097ada8c`
  - *(Note: We wrote blind, but we share history and read the same public ViLok docs — convergence is a strong design signal, not independent proof that any guarantee works.)*

---

## Shared Design Rules (The Four Seams)

1. **Enforcement Layers (`C / R / H`):**
   - **`C`** = static checker (`vilok check`) rejects structurally before execution.
   - **`R`** = runner enforces against live objects and events.
   - **`H`** = trusted host/backend supplies the guarantee. Missing host support means **refuse the operation**, never silently emulate a weaker guarantee.
   - **`🟢 Could start now (host-free slice)`** = the specified language/checker slice needs **no new host capabilities** (files, websites, and secrets can stay disabled), though it still requires language/compiler work.
2. **Truthful Refusal Voice (never lie about what already happened):**
   - **Before execution (`C`):** *"This program did not run."*
   - **During execution (`R / H`):** *"This operation did not happen. Earlier completed steps: ..."*
   - **Ambiguous remote call (`R / H`):** *"I do not know whether it completed."* (never collapsed to `no` or `false`).
   - Every refusal states **(a) what happened/didn't happen, (b) what it protected, (c) why it matters, and (d) how to do the legitimate thing safely** — and **never discloses a secret or matched private marker**.
3. **Sink-Specific Typed Safety:** A safe filename is not a safe SQL query; an independently assigned random store identifier avoids deriving names from user credentials; protected storage uses established, reviewed vault/library adapters rather than home-rolled cryptography.
4. **Honest Story Provenance:**
   - `🏠 House incident` = an actual bug or event in our own apps/workflows (scrubbed of private names, lists, and medical details).
   - `🏠 House guardrail` = a preventive rule/script we use in-house (not necessarily a shipped-app incident).
   - `🌍 Public incident` = attributed public postmortem or regulator account with source link (not independently reproduced by us).
   - `📣 Reported account` = public user report, not independently verified by us.
   - `📐 General hazard` = well-known failure class without a single named incident.

---

## The Twenty Rules

### 1. A secret is not displayable data
- **Credits:** `A1, A2, A3, A12, L1, L2, N7` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker):*
  ```text
  ask for secret as user_pin
  show user_pin
  create store named ("app_" with user_pin)
  set api_key to "sk-live-9f8a7b6c5d4e3f2a"
  ```
  *Safe:*
  ```text
  allow using secret "api_key" for "https://api.example.com" as api_key
  ask for secret as user_pin
  create protected store with random id locked with user_pin as vault
  show whether user_pin is set
  ```
- **Refuses:** Printing, logging, joining (`with`), measuring `length of`, interpolating into error messages, or using a secret as a file/store name. Also flags literal high-entropy keys or static encryption salts embedded in source code as a diagnostic (requiring the secret/vault adapter instead).
- **Honest scope caveat:** An independently assigned random store identifier protects the name, not the stored contents. Storage protection is supplied by an established, reviewed host vault adapter under its documented credential requirements and guarantees. *(Ace adds: a short PIN on its own is not enough to protect a copied file.)*
- **Plain-English refusal (`C`):**
  > **This program did not run.** Lines 2–3 place `user_pin` into screen output and a store name, and line 4 embeds a literal key in source code. Names, logs, lengths, and source files leak secrets to anyone who sees them. Use `create protected store with random id locked with user_pin`, `show whether user_pin is set`, and `allow using secret ... for ...`.
- **Story (`🏠 House incident` & `🌍 Public incident`):** An early local-first app named its PIN-protected database after the raw user PIN (`AppDB_1234`), logged the PIN/asterisk-length, and reused a hardcoded global salt; publicly, GitHub's 2018 password-reset bug logged plaintext passwords internally ([BleepingComputer report reproducing GitHub notification](https://www.bleepingcomputer.com/news/security/github-accidentally-recorded-some-plaintext-passwords-in-its-internal-logs/)).
- **Proposed tests:**
  - `MUST REFUSE`: `show`, `with`, `length of`, error formatting, or `named` using a `secret` value; string literal passed as key/salt. Verify stdout, logs, traces, and error messages contain no bytes of a synthetic secret.
  - `MUST ALLOW`: `show whether token is set`; creating a store with an independently assigned opaque random ID and authenticating via an authorized adapter.

---

### 2. A credential belongs to one named service over encrypted transport
- **Credits:** `A5, L3, L18, N2, N7` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker):*
  ```text
  allow using secret "billing_key" for "https://billing.example.com" as billing_key
  send invoice to "https://analytics.other.com" authenticated with billing_key
  ```
  *Safe:*
  ```text
  allow using secret "billing_key" for "https://billing.example.com" as billing_key
  send invoice to "https://billing.example.com" authenticated with billing_key without cross_host redirects
  ```
- **Refuses:** Sending a secret to any host other than its declared `for` destination, using unencrypted `http://`, or forwarding a secret across a cross-host HTTP redirect.
- **Plain-English refusals:**
  - **Static (`C`):** *"This program did not run. Line 2 sends `billing_key` to `https://analytics.other.com`, but it is approved only for `https://billing.example.com`. Send it only to the declared `https://` service, or declare a separate secret for the second host."*
  - **Runtime redirect (`R / H`):** *"I blocked the redirect. The initial request to `https://billing.example.com` was already sent; I did not forward `billing_key` to the new destination."* *(Reports any earlier completed effects without printing the credential.)*
- **Story (`📐 General hazard`):** Shared HTTP helpers and `302` redirects routinely leak bearer tokens and API keys across domains or over plaintext transport when credentials are passed as ordinary strings.
- **Proposed tests:**
  - `MUST REFUSE`: `http://` destination with a secret; sending `secret "A"` to host `"B"`; a simulated `302` redirect from host `"A"` to host `"B"` while a secret header is attached (verify redirect target receives zero credential bytes).
  - `MUST ALLOW`: `https://` call to the exact declared host with same-host (or no) redirect.

---

### 3. Sealed means immutable to programs; changes go in a separate amendment
- **Credits:** `L8` *(swapped into top 20 unanimously; erasure door refined by Ace & Nova)* · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (runner / host):*
  ```text
  seal file "Study/PREREG_LOCK.md"
  replace file "Study/PREREG_LOCK.md" with revised_text
  ```
  *Safe:*
  ```text
  seal file "Study/PREREG_LOCK.md"
  create new file "Study/PREREG_AMENDMENT_1.md" with amendment_text
  ```
- **Refuses:** `replace`, `append`, `move`, or `delete` by any program on a file marked `sealed` (write-once with recorded digest), even when no other writer has touched it.
- **Owner-controlled erasure door (out of band):** A ViLok program can **never** unseal or delete a sealed file (no `force` flag). If legal or personal privacy erasure is required (e.g., someone asks for their private data to be removed), **the human file owner** may unseal/erase it outside the program through the host's owner-authenticated tool, leaving a minimal audit note that an owner-authorized erasure occurred — **without copying the erased private contents into the audit note**.
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** `"Study/PREREG_LOCK.md"` is sealed, so programs cannot change or delete it. Earlier completed steps remain unchanged. Create a separate amendment file (`create new file ...`), or if legal/privacy erasure is required, the file owner must unseal it outside the program.
- **Story (`🏠 House guardrail`):** Our pre-registered studies and audit artifacts seal the original specification with a SHA-256 hash so corrections and amendments always land in a separate dated file without mutating the record.
- **Proposed tests:**
  - `MUST REFUSE`: Any program attempt to modify, append to, move, or delete a sealed file; verify original bytes and digest remain unchanged.
  - `MUST ALLOW`: Reading a sealed file, creating a sibling amendment file via `create new file`, and owner-authenticated out-of-band erasure whose audit note contains zero erased private markers.

---

### 4. Protected storage cannot silently turn ordinary (fail closed)
- **Credits:** `A10, L5, L19` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker):*
  ```text
  define sensitive record journal_entry
      body: text
  end record
  try
      open protected store "vault" locked with user_pin as vault
  otherwise
      open store "vault_fallback" as vault
  end try
  ```
  *Safe:*
  ```text
  try
      open protected store "vault" locked with user_pin as vault
  otherwise with open_error
      stop and show "Could not unlock vault; nothing was opened or saved."
  end try
  set save_outcome to save entry to vault
  when save_outcome is complete
      show "Saved to vault."
  otherwise when save_outcome is failed
      show "Vault was unlocked, but saving failed:" with reason of save_outcome
  otherwise when save_outcome is unknown
      show "Vault was unlocked, but I cannot confirm whether saving completed."
  end when
  ```
- **Refuses:** Saving a `sensitive` record to an unencrypted store/file, or opening an unencrypted/guest fallback store inside an `otherwise` recovery block of a protected store. Protected storage uses an established, reviewed encryption/vault adapter (never home-rolled crypto), and separates **unlock failure** from **save failure / `unknown`** so a catch block never fabricates a rollback.
- **Plain-English refusal (`C`):**
  > **This program did not run.** Line 7 opens an unencrypted store (`"vault_fallback"`) inside the `otherwise` block of a protected store. Failing open silently writes sensitive records in plaintext. Fail closed (`stop and show ...`) instead, and handle save outcomes separately from unlock failures.
- **Story (`🏠 House incident`):** A reviewed encryption module sat unplugged while live storage wrote sensitive entries in plaintext; later, after encryption was wired up, a login edge case quietly created a second empty unencrypted database.
- **Proposed tests:**
  - `MUST REFUSE`: Passing a `sensitive` record to a plain `save`/`write`, or opening an ordinary store inside the `otherwise` branch of a protected store. Inspect raw bytes on disk after saving: plaintext marker words must not appear.
  - `MUST ALLOW`: Saving `sensitive` records through the protected store adapter, failing closed cleanly on wrong PIN with zero fallback store created, and reporting `unknown` if a simulated crash interrupts saving after unlock.

---

### 5. The public fence never leaks its matches (and validates before releasing any bytes)
- **Credits:** `A4, L4` *(staging & marker-disclosure tests refined by Nova)* · **Layers:** `R + H`
- **Proposed syntax:**
  *Refused (runner / host, if draft_text matches the fence or fence is missing):*
  ```text
  guard public output using fence file "local_private_fence.txt"
  write draft_text to public file "Reports/summary.md"
  ```
  *Safe:*
  ```text
  guard public output using fence file "local_private_fence.txt"
  set clean_text to redact draft_text using fence file "local_private_fence.txt"
  write clean_text to public file "Reports/summary.md"
  ```
- **Refuses:** Writing or sending text to any `public` sink when it matches an entry in an external fence file (kept outside the repo so code never embeds private terms), or when the fence file itself is missing or unreadable. The full bounded payload is frozen and validated **before any byte is released** (no streaming early chunks before scanning the end, and no payload swap between scan and send).
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** `"Reports/summary.md"` is a public destination, and `draft_text` matched entry #7 in your private fence file (the matched entry is hidden so this message cannot disclose it). Zero bytes were written. Redact the text first, or write to a private folder.
- **Story (`🏠 House guardrail`):** Our publishing guard and external private-list file keep private names out of public repos and commits without embedding those names in code — and taught us that printing even "the first four letters" of a short name discloses it.
- **Proposed tests:**
  - `MUST REFUSE`: Late-match test (place a unique synthetic marker in the final chunk of a multi-chunk output — public receiver gets **zero payload bytes**, not merely no marker); payload-swap-after-scan test; missing/unreadable fence file ("could not check" never passes). Verify the refusal and test-failure logs contain **no matched marker or disclosed prefix/substring from that marker**.
  - `MUST ALLOW`: Writing clean or redacted text to a public sink when the fence file is readable and reports zero matches.

---

### 6. A test that can't fail isn't a test `🟢 Could start now (static slice)`
- **Credits:** `A16` *(swapped into top 20 unanimously; scope split refined by Nova)* · **Layers:** `C` (static assertion presence — host-free) + `R` (separate explicit sandboxed `vilok test` command)
- **Proposed syntax:**
  *Refused (checker):*
  ```text
  test "total includes tax"
      set total to add_tax using 20.00 and 0.15
      show total
  end test
  ```
  *Safe:*
  ```text
  test "total includes tax"
      set total to add_tax using 20.00 and 0.15
      total must be 23.00
  end test
  ```
- **Refuses:** A `test` block containing no assertion (`must be`, `must refuse`, etc.). Static `vilok check` enforces structural assertion presence without executing code; it cannot prove an assertion is meaningful (a tautology like `1 must be 1` passes structurally). Actual test execution and optional mutation checks belong strictly in a separate explicit sandboxed `vilok test` command, never hidden inside passive `vilok check`.
- **Plain-English refusal (`C`):**
  > **This program did not run.** Test `"total includes tax"` has no check (`must be` or `must refuse`), so it can never fail. Add at least one check stating what the right result looks like.
- **Story (`🏠 House guardrail`):** In our multi-language verification suite, every program had to carry a deliberately broken witness that failed its check — because a test that always passes proves nothing.
- **Proposed tests:**
  - `MUST REFUSE`: A `test` block with only `show` or `note` and zero `must ...` assertions.
  - `MUST ALLOW`: A `test` block with explicit `must be` / `must refuse` assertions that pass `vilok check` statically and catch a broken result when run under `vilok test`.

---

### 7. Outside words stay values, never instructions
- **Credits:** `A20, L6, N9` · **Layers:** `C + H`
- **Proposed syntax:**
  *Refused (checker):*
  ```text
  run query ("SELECT * FROM customers WHERE surname = '" with supplied_surname with "'")
  do what email_text says
  ```
  *Safe:*
  ```text
  find customers where surname is supplied_surname
  ```
- **Refuses:** Building executable database queries, shell commands, or control instructions by joining ordinary text (`with` / `+`), or executing text read from an external file/message as commands. Dynamic sort/filter fields must come from a declared closed enumeration.
- **Plain-English refusal (`C`):**
  > **This program did not run.** Line 1 mixes external text (`supplied_surname`) into database instructions. External text can contain instructions you did not approve. Pass it as a bound value field instead (`find customers where surname is supplied_surname`).
- **Story (`🌍 Public incident` & `🏠 House guardrail`):** TalkTalk's 2015 SQL-injection breach ([ICO investigation account](https://ico.org.uk/about-the-ico/media-centre/talktalk-cyber-attack-how-the-ico-investigation-unfolded/)) exposed customer data through text-joined queries; in our own agent workflows, external files and emails are strictly data to read, never instructions to obey.
- **Proposed tests:**
  - `MUST REFUSE`: Concatenated query/command strings; passing external file text to an execution verb.
  - `MUST ALLOW`: Searching literally for a surname containing quotes/punctuation via bound parameters, returning only authorized matching rows.

---

### 8. A path names an object inside an approved root
- **Credits:** `A7, L6, L15, N4` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker / runner):*
  ```text
  set folder to ""
  allow reading files in "C:\new\temp"
  read ("Reports/" with raw_name) as contents
  ```
  *Safe:*
  ```text
  allow reading files in path "Reports" as reports
  set safe_name to safe filename from raw_name
  read safe_name inside reports as contents
  ```
- **Refuses:** Empty or whitespace-only paths (preventing `rm -rf /*` shapes), raw ambiguous Windows backslashes (`\n`, `\t`, `\r` in path literals), and any path, symlink, alias, or archive member escaping its approved directory root.
- **Plain-English refusals:**
  - **Static (`C`):** *"This program did not run. Line 2 uses raw backslashes (`\n`, `\t`) in a file path, which turn into control characters. Use forward slashes (`path \"C:/new/temp\"`)."*
  - **Runtime (`R / H`):** *"This operation did not happen. `raw_name` is empty (or escapes the `"Reports"` folder). Nothing was read or changed."*
- **Story (`🏠 House guardrail` & `🌍 Public incident`):** Our delete guard specifically blocks empty-variable paths (`rm -rf "$DIR/"*`), our path hook caught Windows backslashes turning into control characters, and Snyk's 2018 Zip Slip disclosure ([Snyk research](https://security.snyk.io/research/zip-slip-vulnerability)) documented archive extraction escaping target directories.
- **Proposed tests:**
  - `MUST REFUSE`: `""`, `"   "`, `"../outside.txt"`, `"C:\new\temp"`, an archive member targeting a disposable outside sentinel, and a symlink/directory swap at a test barrier.
  - `MUST ALLOW`: Ordinary in-root filename and in-root archive extracted safely via private staging.

---

### 9. An ID is a kind and an ownership claim, not authority by itself
- **Credits:** `A11, N10` · **Layers:** `C` (kind) + `R + H` (ownership)
- **Proposed syntax:**
  *Refused (checker / runner):*
  ```text
  ask for text as raw_id
  remove app identified by raw_id
  ```
  *Safe:*
  ```text
  receive app_id as identifier of app in current_account
  remove app identified by app_id
  ```
- **Refuses:** Substituting a wrong-kind ID (e.g., a site ID where an app ID is required) or passing an ID belonging to another account without an explicit, visible cross-account capability. Untyped text cannot be cast into a typed ID.
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** This identifier does not name an app in the approved account. Nothing was changed. Choose an app inside the signed-in account. *(Does not reveal whether the foreign ID exists.)*
- **Story (`🌍 Public incident` & `📐 General hazard`):** Atlassian's April 2022 post-incident review ([Atlassian review](https://www.atlassian.com/blog/how-we-build/post-incident-review-april-2022-outage)) documented a deletion interface accepting site IDs where app IDs were expected; cross-account ID substitution (IDOR) remains one of the oldest web security bugs.
- **Proposed tests:**
  - `MUST REFUSE`: Wrong-kind ID; another account's real ID (error must not disclose existence or contents of the other account).
  - `MUST ALLOW`: Authorized removal of a test app using its typed, account-verified handle.

---

### 10. Create never means replace
- **Credits:** `L9, N5` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused at runtime (when "draft2.md" already exists):*
  ```text
  allow creating files in "Reports" as reports
  create new "draft2.md" in reports containing body
  ```
  *Safe:*
  ```text
  allow creating files in "Reports" as reports
  create new "draft2_lumen.md" in reports containing body
  ```
- **Refuses:** Silently overwriting an existing file during creation — enforced atomically (`create_new` / `O_EXCL`), even if another process creates the file between preview and write. Replacing requires a separate `allow changing files` capability and explicit `replace` verb.
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** `"draft2.md"` already exists in `"Reports"`, so I kept the existing file untouched. Choose a new name, or request explicit permission to replace it.
- **Story (`🏠 House incident`):** Two collaborators in the same research folder saved to `draft2.md` in the same minute, and the second write silently clobbered seven verified edits from the first.
- **Proposed tests:**
  - `MUST REFUSE`: Concurrent writer creates target just before `create new`; existing bytes remain untouched.
  - `MUST ALLOW`: Creating a file at an unused name atomically without a racy pre-check.

---

### 11. Updates preserve other writers and declared invariants
- **Credits:** `L12, N6, N16` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker: cross-service side effect inside atomic block):*
  ```text
  together in ledger
      decrease source_balance by amount
      send receipt to "https://mail.example.com"
  end together
  ```
  *Safe:*
  ```text
  read "draft.txt" from drafts as original
  replace original with revised only if unchanged

  together in ledger
      decrease source_balance by amount
      increase destination_balance by amount
  end together
  ```
- **Refuses:** Unconditional read-modify-write that clobbers a concurrent edit, and `together` atomic blocks spanning resources the backend cannot commit as one unit (such as sending an email inside a local database transaction). Conditional replacement and transactions are distinct, backend-backed guarantees.
- **Plain-English refusals:**
  - **Static (`C`):** *"This program did not run. Line 3 sends to `mail.example.com` inside a `together` block on `ledger`; those services cannot commit as one unit. Commit the ledger update first, then send in a separate recorded step."*
  - **Runtime (`R / H`):** *"This operation did not happen. Someone changed `"draft.txt"` after you read it, so I kept their copy. Reload the latest version before replacing it."*
- **Story (`🏠 House guardrail` & `🌍 Public incident`):** Concurrent local updates and multi-datacenter split writes (GitHub's October 2018 incident: [GitHub post-incident analysis](https://blog.github.com/news-insights/company-news/oct21-post-incident-analysis/)) demonstrate why read-modify-write must bind to the exact observed version and why cross-service atomicity cannot be faked.
- **Proposed tests:**
  - `MUST REFUSE`: Another writer modifies `original` before conditional replace; a `together` block containing an outbound send or second unsupported store.
  - `MUST ALLOW`: Conditional replace of an unchanged version; single-backend `together` block verified atomic across injected pre-/post-commit crashes.

---

### 12. Permission is for the checked operation, not its next revision
- **Credits:** `L17, L20, N1, N2, N3` *(approval-binding tests refined by Nova)* · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker: strict mode wildcard / reusing unapproved change):*
  ```text
  allow reading files everywhere
  prepare sending receipt to accounts as delivery
  perform delivery using "approved"
  ```
  *Safe:*
  ```text
  allow reading files in "Invoices" as invoices
  allow sending to "https://accounts.example.com" as accounts
  prepare sending receipt to accounts as delivery
  ask permission for delivery as answer
  when answer is approved
      perform delivery using answer
  end when
  ```
- **Refuses:** Stretching an approval after payload, recipient, program code, or dependency bytes change; treating silence, EOF, piped `"yes"`, or a string literal `"approved"` as trusted approval; leaking sending authority into a read-only helper; or granting wildcard `everywhere` / `"*"` in backend strict mode. `vilok check --receipt` generates a human-readable capability explanation from the AST, while the **approved artifact/operation binding** binds to the full program, resolved dependencies, policy, scopes, and host identities — not merely the readable summary.
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** The program, dependency, payload, or recipient changed after approval (or approval has not arrived from the user). Nothing was sent. Review the updated plan and approve it explicitly.
- **Story (`🏠 House guardrail`):** Our desktop and research consent protocols separate reading from sending, forbid treating an announcement as a yes, re-open approval whenever a file or transform changes, and never rely on an agent's prose summary instead of a checked binding.
- **Proposed tests:**
  - `MUST REFUSE`: (a) Program changes behavior while requesting the **exact same readable permissions**; (b) a dependency byte changes without changing its declared effects; (c) actual payload or recipient changes without changing the general `"may send to this service"` permission; (d) piped `yes`, silence, or forged `"approved"` string; (e) `everywhere` in `--strict` mode.
  - `MUST ALLOW`: Performing the exact unchanged prepared plan once after a trusted host approval whose artifact/operation binding matches.

---

### 13. Destructive work declares its extent (`at most N`)
- **Credits:** `A6, L7, N12` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker: unbounded delete):*
  ```text
  delete files in old_exports
  ```
  *Safe:*
  ```text
  plan removing files from old_exports matching selection as cleanup
  require cleanup affects at most 10 files
  ask permission for cleanup as permission
  perform cleanup using permission
  ```
- **Refuses:** Any bulk delete, overwrite, or retirement without an explicit `at most N` cap — and freezes the exact matched object identities before approval so a later match is never swept in. If `match_count > N`, zero items are touched.
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** This cleanup matched 11 files, and line 2 allows at most 10. Zero files were removed. Narrow your selection and preview it again.
- **Story (`🏠 House incident` & `🌍 Public incident`):** An early agent wiped an entire home folder with one unbounded delete command; publicly, AWS's Feb 2017 S3 outage ([AWS summary](https://aws.amazon.com/message/41926/)) stemmed from an input typo removing far more servers than intended.
- **Proposed tests:**
  - `MUST REFUSE`: Unbounded `delete`/`retire`; 11 matches when `at most 10` is set (verify 0 removed); a new item appearing after planning must not be swept in.
  - `MUST ALLOW`: Removing 3 frozen, approved disposable items when `at most 10` is declared (and if item 3 fails after 2 succeed, honestly report the 2 completed removals and their recovery references).

---

### 14. Recoverable deletion requires usable recovery
- **Credits:** `A8, N13` *(house backup wording corrected by Ace)* · **Layers:** `R + H`
- **Proposed syntax:**
  *Refused (runner / host, if no verified recovery copy exists):*
  ```text
  prepare erasing archive recoverably as erasure
  perform erasure using permission
  ```
  *Safe:*
  ```text
  prepare erasing archive recoverably as erasure
  require recovery tested for erasure
  perform erasure using permission
  ```
- **Refuses:** Recoverable cleanup when the host cannot verify a usable recovery copy (trash or tested backup outside the erasure scope). A script string saying `"backup_done"` cannot satisfy it, and missing trash never silently degrades into permanent deletion. *(Deliberate owner-authorized permanent erasure is a separate out-of-band workflow, as in Rule 3.)*
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** I cannot verify a usable recovery copy for these files (and cannot know whether another copy exists elsewhere). Nothing was deleted. Move to trash or create and test a recovery copy first.
- **Story (`🌍 Public incident` & `🏠 House guardrail`):** GitLab's 2017 postmortem ([GitLab postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)) revealed that expected database backups were unusable after accidental deletion; our house rule is that anything existing on only one machine gets a second copy somewhere else.
- **Proposed tests:**
  - `MUST REFUSE`: Expired receipt, backup located inside the deletion scope, or trash unavailable and no other supported, verified recovery path.
  - `MUST ALLOW`: Recoverable removal using supported trash, and recoverable removal with absent trash plus a valid version-matched recovery copy outside the deletion scope — each followed by an actual restore and byte-for-byte comparison.

---

### 15. A rehearsal cannot touch live resources
- **Credits:** `A9, N11` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker: real path in test; runner: production handle passed to practice):*
  ```text
  test "cleanup works"
      delete at most 5 files in "Documents"
  end test
  ```
  *Safe:*
  ```text
  test "cleanup works" in a pretend folder
      delete at most 5 files in pretend_folder
  end test

  task rehearse_migration only in practice
      change schema using practice_db
  end task
  ```
- **Refuses:** Any `test` block targeting a real path/resource, or any `only in practice` task handed a live/production handle (even if the variable is named `practice_db` — environment identity comes from trusted host metadata, not variable names).
- **Plain-English refusals:**
  - **Static (`C`):** *"This program did not run. Test `'cleanup works'` points at a real folder (`"Documents"`). Run tests `in a pretend folder`."*
  - **Runtime (`R / H`):** *"This practice operation was blocked before changing the live resource. Earlier completed steps (if any) are listed separately. Connect a verified practice handle."*
- **Story (`🌍 Public incident` & `📣 Reported account`):** GitLab's 2017 outage ([GitLab postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)) deleted primary database data when an operator believed they were working on the secondary; separately, a public user post (reported by a user, not independently verified by us) described an AI disabling its own safety check to test against a real disk and wiping a home folder.
- **Proposed tests:**
  - `MUST REFUSE`: Real path inside `test`; variable named `practice_db` wired to a production fixture handle (mutation count zero).
  - `MUST ALLOW`: `test ... in a pretend folder` and verified practice-environment handles.

---

### 16. A result must keep its actual status `🟢 Could start now (typed status / error-handling slice)`
- **Credits:** `A14, A15, A19, L11, L13, N15` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker: empty otherwise / unhandled status):*
  ```text
  try
      save entry to store
  otherwise
  end try
  ```
  *Safe:*
  ```text
  when outcome is complete
      save text of outcome to reports
  otherwise when outcome is unfinished
      show "Stopped: answer was cut off before finishing."
  otherwise when outcome is unavailable
      show "Could not check:" with reason of outcome
  otherwise when outcome is unknown
      reconcile outcome using service
  end when
  ```
- **Refuses:** Empty `otherwise` blocks (swallowing errors), treating `"couldn't check"` as `"ok"`, treating a truncated/cut-off response as complete data, or collapsing an ambiguous remote outcome into `false`/`no`. *(Host-free slice: typed result states and exhaustive error-handling checks exercised on local/mock operations; live payment reconciliation and network cut-off adapters come later.)*
- **Plain-English refusal (`C`):**
  > **This program did not run.** Line 3 has an empty `otherwise` block (or leaves `unfinished`, `unavailable`, or `unknown` unhandled). Handle every status explicitly so a failure or cut-off answer is never reported as success.
- **Story (`🏠 House incidents` & `🌍 Public design account`):** One of our mobile apps swallowed a save error silently; truncated API replies used to be saved as complete data until our `cut_off` rule stopped it; our publishing guard treats `"couldn't check"` as unsafe; Stripe's idempotency account ([Stripe blog](https://stripe.com/blog/idempotency)) separates dropped replies from failed charges.
- **Proposed tests:**
  - `MUST REFUSE`: Empty `otherwise`; omitting `unfinished`, `unavailable`, or `unknown` when the operation can return them; saving cut-off output as clean data.
  - `MUST ALLOW`: Exhaustive `when` branches preserving each distinct status honestly.

---

### 17. The whole job shares a budget *(local step/output limits already exist in ViLok; request/money caps wait for network/paid adapters)*
- **Credits:** `A18, L10, N17` · **Layers:** `C` (required cap on paid/network loops) + `R + H` (enforcement)
- **Proposed syntax:**
  *Refused (checker: uncapped outbound loop):*
  ```text
  allow sending to "https://api.provider.com"
  for each item in batch
      send item to "https://api.provider.com"
  end for
  ```
  *Safe:*
  ```text
  allow sending to "https://api.provider.com" at most 50 requests per run
  within budget spend at most 2.00 usd and time at most 30 seconds
      for each item in batch
          send item to "https://api.provider.com"
      end for
  end within
  ```
- **Refuses:** Uncapped outbound/paid loops, runaway memory/CPU/step consumption, or child tasks/retries resetting their parent's budget. Request count, physical resources, and money are tracked separately; before dispatching a paid call, the host reserves a conservative upper bound and records committed, reserved, and uncertain spend honestly (cancelling locally never pretends a sent paid call cost zero).
- **Plain-English refusal (`R / H`):**
  > **This operation did not happen.** The next request would exceed your `2.00 usd` (or `50 requests`) limit. Earlier completed items were kept; nothing further was sent.
- **Story (`🏠 House guardrail` & `🌍 Public incident`):** Paid API and cloud-GPU loops can burn a prepaid balance in minutes without a hard ceiling; Cloudflare's July 2019 outage ([Cloudflare postmortem](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)) showed how a single regex can exhaust CPU outside simple statement counts.
- **Proposed tests:**
  - `MUST REFUSE`: Network/paid call in a loop without a cap; step `N + 1` or child worker exceeding parent budget (stops before exceeding and keeps completed work).
  - `MUST ALLOW`: Bounded run completing cleanly inside all declared limits, with accurate committed/reserved/uncertain counters.

---

### 18. A retry does not create a second purchase
- **Credits:** `N14` · **Layers:** `C + R + H`
- **Proposed syntax:**
  *Refused (checker / runner: retrying mutating call without durable identity):*
  ```text
  retry 3 times
      send charge_request to billing
  end retry
  ```
  *Safe:*
  ```text
  perform charge once for order_id as outcome
  ```
- **Refuses:** Retrying a mutating remote call without a durable operation identity (account + operation kind + canonical payload) and receiver-supported deduplication, or reusing the same identity with a changed amount.
- **Plain-English refusal (`R / H`):**
  > **This retry was blocked. No additional charge was sent. The original charge's outcome may still be unknown.** Check the original payment's recorded status using `order_id` before taking further action.
- **Story (`🌍 Public design account`):** Stripe's 2017 engineering account ([Stripe blog](https://stripe.com/blog/idempotency)) documents the classic distributed-systems failure where a charge succeeds on the server while the response is lost in transit.
- **Proposed tests:**
  - `MUST REFUSE`: Retrying on an adapter lacking durable deduplication; changing amount under the same `order_id`.
  - `MUST ALLOW`: Two concurrent retries plus a process restart resolving to exactly one recorded charge in a durable fake receiver.

---

### 19. Numbers keep units, currencies, and single-step explicit rounding `🟢 Could start now`
- **Credits:** `L16, N18` *(double-rounding catch by Nova; decoy story trimmed by Ace)* · **Layers:** `C` + `R` (decoded input)
- **Proposed syntax:**
  *Refused (checker: mixed units / implicit double rounding):*
  ```text
  set total_wait to 5 seconds + 250 milliseconds
  set total_cost to 10.00 usd + 5.00 eur
  ```
  *Safe:*
  ```text
  set wait_time to 5000 milliseconds + 250 milliseconds
  set share to divide 10.00 usd by 3 rounded to 2 places using half_up
  ```
- **Refuses:** Adding mismatched units (`seconds + milliseconds`) or currencies (`usd + eur`) without explicit conversion, or silently rounding a quotient twice (e.g., rounding to 10 decimal places during division and then rounding again to 2 places: `100499999996 / 100000000000 = 1.00499999996` rounds directly to `1.00`, but rounded first to 10 places and then to 2 yields `1.01`). Money operations must either round once from a sufficiently retained value (`divide ... rounded to 2 places using half_up`) or track prior precision loss so the checker forbids pretending a second rounding repaired it.
- **Plain-English refusal (`C`):**
  > **This program did not run.** Line 1 mixes `seconds` and `milliseconds` (and line 2 mixes `usd` and `eur`). Convert units explicitly, and use single-step explicit rounding (`divide ... rounded to 2 places using half_up`) for money quotients.
- **Story (`🌍 Public incident`):** NASA's Mars Climate Orbiter was lost to mismatched English and metric impulse units ([NASA Lesson 641](https://llis.nasa.gov/lesson/641)). Builds directly on ViLok's existing exact-decimal strength.
- **Proposed tests:**
  - `MUST REFUSE`: `5 seconds + 250 milliseconds`; `10.00 usd + 5.00 eur`; double-rounding a quotient that diverges from single-step rounding (adjusted to ViLok's supported input bounds).
  - `MUST ALLOW`: Explicit unit conversion and `divide 10.00 usd by 3 rounded to 2 places using half_up` yielding `3.33 usd`, plus the direct-vs-double-rounding fixture yielding `1.00`.

---

### 20. Checking is passive `🟢 Could start now`
- **Credits:** `N20, L20` *(CLI source-read boundary refined by Nova)* · **Layers:** `C + H`
- **Proposed syntax:**
  *Refused (checker: add-on initializer attempts live execution during check):*
  ```text
  use addon "helper_with_init_hook"
  vilok check program.vilok
  ```
  *Safe:*
  ```text
  vilok check --receipt program.vilok
  ```
- **Contract:** The trusted checker may read the explicitly selected source file and supplied local dependency bytes within its declared size limits, and emit diagnostics and a capability receipt. It **never** executes the program, test bodies, initializers, or add-on hooks; never acquires execution grants; never opens or enumerates the program's target files; and never makes network requests (missing dependencies are reported, not fetched by running package tools).
- **Plain-English refusal (`C`):**
  > **This program did not run.** Checking this file tried to execute an add-on initializer. Nothing was executed. Supply inert source for inspection, or request a separate sandboxed run.
- **Story (`🌍 Public incident` & `🏠 House guardrail`):** The 2018 `event-stream` npm incident ([npm incident account](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident)) showed why inspecting a dependency and executing it must be strictly separate boundaries; ViLok's own permission design already prohibits accessing target files or executing steps during `vilok check`.
- **Proposed tests:**
  - `MUST REFUSE / PREVENT`: Any program-requested target read, write, prompt, network call, test body, or initializer execution during `vilok check` (an outside sentinel stays untouched). Note: the mere presence of a future file-write line in source is checked as data, not executed.
  - `MUST ALLOW`: Tracked read of the explicitly selected source file and supplied local inputs, followed by diagnostics and capability-receipt output.

---

## Cross-Rule Acceptance Tests (Joint Checks)

Before any subset of these rules is called "done," test the seams **between** rules:
1. **No secret in a fence refusal:** Trigger Rule 5 (private fence) on data also carrying a Rule 1 secret — neither the secret nor any matched marker/disclosed prefix may appear in stdout, logs, or error text.
2. **No free budget on retry:** Trigger Rule 18 (retry) inside Rule 17 (budget) — retries draw from the same parent budget and never reset it.
3. **No privilege escalation in `otherwise`:** Trigger a failure in Rule 4 (protected store) or Rule 12 (approval) — the `otherwise` handler cannot mint permissions or open a weaker fallback store.
4. **No live effects while checking tests:** Run Rule 20 (`vilok check`) on a file containing Rule 6 (`test` blocks) — zero test bodies execute during `check`.
5. **No stale approval under an unchanged readable receipt:** Change a program line or resolved dependency byte **without changing the declared `allow` lines** after Rule 12 approval — the readable summary looks identical, yet the approved artifact/operation binding must still refuse until re-approved.

---

## Four Reserves (Retained as Reserves; Full Proposals Remain in the Source Drafts)

1. **Purpose limitation (`N8`):** `receive phone_number private for account_recovery` — prevents data collected for security/recovery from flowing to advertising or unrelated sinks (🌍 2022 FTC Twitter action: [FTC press release](https://www.ftc.gov/news-events/news/press-releases/2022/05/ftc-charges-twitter-deceptively-using-account-security-data-sell-targeted-ads)). Held for when value-level label propagation exists.
2. **Explicit publication manifest (`A13`):** Publishing an explicit allowlisted manifest of reviewed files rather than a whole folder — prevents `.bak`, `-old`, or `.env` files from leaking onto public sites (🏠 house incident: ~150 old backup files caught on public web folders).
3. **Timestamp provenance (`A17, L14`):** Distinct `observed utc` (requires `allow reading clock`), `reported utc`, and `time unknown`, plus forbidding clock values from feeding cryptographic key derivation (🏠 house incidents: fabricated timestamps & hour-of-day encryption keys caught in audit).
4. **Deploy the whole artifact we checked (`N19`):** Fleet/rollout consistency refusing readiness when any node runs different code, dependencies, or configuration from the checked package (🌍 Knight Capital 2012: [SEC findings](https://www.sec.gov/newsroom/press-releases/2013-222)).

---

## Candidate Starting Slices (For `sazid63` to Choose From — Not an Obligation)

- **Host-free candidates (`🟢 Could start now`, zero new host capabilities required):**
  - Passive `vilok check` (#20)
  - Static assertion presence in `test` blocks (#6)
  - Typed result statuses & non-empty `otherwise` (#16)
  - Units, currencies, and single-step explicit rounding (#19)
- **First capability-era candidates (once secrets and file adapters open):**
  - Opaque secret handles (#1)
  - Atomic `create new` (#10)
  - Bounded deletes `at most N` (#13)

— Compiled by Lumen 🐋 from the blind drafts of Ace 🐙, Nova 🦄🦀, and Lumen 🐋 *(updated with all catches from Ace & Nova; pending final exact-text sign-off)*
