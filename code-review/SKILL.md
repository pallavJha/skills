---
name: code-review
description: Review code changes for bugs, security issues, performance problems, and style. Use when the user asks for a code review, PR review, or wants feedback on their changes.
argument-hint: [file-or-directory]
allowed-tools: Read, Grep, Glob, Agent, Bash(git diff *), Bash(git log *), Bash(git show *)
---

Review the file or directory named in `$ARGUMENTS`. When the user gives no path, review the staged changes with `git diff --staged`. Tell the user which changes you're reviewing at the start so they know what to stage.

## Review process

1. **Read the changes in context.** Open the changed files and read enough of the surrounding code to understand what each change does.

2. **List the rules that apply.** Keep the IDs from these instructions and the language rule files. The only IDs you assign yourself are for project rules.

   - If the project root contains a `DEVELOPMENT.md`, number its rules `D1`, `D2`, and so on, in file order.
   - For Go, read `${CLAUDE_SKILL_DIR}/go-rules.md` (`GO#`).
   - For JavaScript, TypeScript, or Svelte, read `${CLAUDE_SKILL_DIR}/js-rules.md` (`JS#`).
   - For HTML, Svelte, or JSX markup, read `${CLAUDE_SKILL_DIR}/html-rules.md` (`HTML#`).
   - Include the correctness, security, reliability, performance, readability, and design checks below (`C#`, `S#`, `B#`, `P#`, `R#`, and `M#`).

3. **Find potential violations.** Run each pattern marked `Grep:` in the applicable rule files and in the checks below against the changed files only, using Grep or `grep -nE`. For this search, use only the listed patterns. Identifiers and values in code examples illustrate a rule. Searching for them won't tell you whether the changed code follows it.

4. **Read the code against each rule.** For a small diff (under about 50 changed lines), do this yourself. For larger diffs, launch four agents in one message. Give the first agent the project and language rules, the second correctness and reliability, the third security and performance, and the fourth readability and design.

   Give each agent the changed paths, the exact diff command for this review, its rule files and IDs, and the search matches for those IDs. Include these instructions in each assignment:

   > Read the changed code in every file for every rule assigned to you, even when the search found no matches. Use the supplied matches. Don't repeat the search or look up names from the examples. For each rule, return `clean`, `n/a` with a reason, or the locations of its violations as `file:line`. Describe each finding in up to three sentences. Give a one-line reason for each search match you dismiss.

5. **Verify the review.** Once all results are in, combine duplicate findings. Keep the clearer explanation and credit both rule IDs. Check any rule that has no result yourself. Account for every search match with a finding or a reason for dismissing it. Read the full diff once more for anything the reviewers missed. Keep each distinct finding. If you lower its severity, explain why.

## Progress updates

Use a short sentence that tells the developer what you're looking at. For example, “I’m reviewing the staged changes to order creation.” When you have something worth reporting, name the specific question or result. “The handler retries after a timeout. I’m checking whether a retry can create a second order.” Use details from the actual change. Keep agent assignments, search counts, and rule IDs out of progress updates.

## Dimension checks

### Correctness
- **C1** Check boundary conditions in loops: `<` vs `<=`, zero-length inputs, single-element slices, empty maps. Off-by-one errors hide here.
- **C2** Check boolean logic under negation — `&&` vs `||` flips are easy to miss when a condition is inverted.
- **C3** Flag any dereference of a pointer, optional, or nullable value without a prior nil/undefined check.
- **C4** Flag type assertions without the `ok` check (Go) or unchecked casts (TypeScript). These panic or produce undefined behavior silently.
- **C5** Flag functions that return both a value and an error where the caller only checks one.
- **C6** Check that function arguments are passed in the correct order, especially when multiple arguments share the same type (e.g., `copy(dst, src)` vs `copy(src, dst)`).
- **C7** Flag return values that are ignored or misinterpreted — e.g., treating a count as a boolean, or ignoring a second return value.
- **C8** Flag callers that assume ordering, uniqueness, or idempotency that the callee doesn't guarantee.

### Security
- **S1** Flag any user-controlled input passed into SQL queries, shell commands, HTML templates, or file paths without sanitization. This includes indirect paths — e.g., a URL parameter that flows through two functions before hitting a query.
- **S2** Flag hardcoded secrets, API keys, tokens, or credentials. Check for them in config files, environment variable defaults, and test fixtures.
- **S3** Flag sensitive data (passwords, PII, tokens) that appears in log statements, error messages, or HTTP responses.
- **S4** Flag missing authentication or authorization checks on endpoints or functions that modify state or return sensitive data.
- **S5** Flag uses of `unsafe`, `eval`, `exec`, `dangerouslySetInnerHTML`, raw SQL string interpolation, or deserialization of untrusted input.
- **S6** Flag file operations that accept user-controlled paths without normalizing or restricting to an expected directory (path traversal).
- **S7** Flag overly permissive CORS, cookie, or header configurations.

### Bugs & reliability
- **B1** Flag errors that are silently discarded — `_ = fn()`, empty `catch {}`, or error returns that are never checked by the caller.
- **B2** Flag bare error returns (`return err`) that lose context. Errors should be wrapped with what the caller was trying to do.
- **B3** Flag resource acquisitions (file handles, DB connections, HTTP bodies, locks) without a corresponding close/release, ideally via `defer` or `finally`.
- **B4** Flag `defer` or `finally` blocks that silently swallow close/cleanup errors.
- **B5** Flag panics, `os.Exit`, or `process.exit` in library code or request handlers — these kill the process instead of propagating the error.
- **B6** Flag retry logic without backoff, or retry logic that retries non-idempotent operations.
- **B7** Flag timeout-sensitive operations (network calls, DB queries) that don't use a context or deadline.

### Performance
- **P1** Flag allocations inside tight loops — object creation, slice appends without pre-allocation, string concatenation in a loop, or repeated map lookups that could be hoisted.
- **P2** Flag N+1 query patterns: a query inside a loop where a single batch query or join would work.
- **P3** Flag blocking/synchronous calls (file I/O, network, sleep) inside async contexts or on the main thread.
- **P4** Flag algorithms with O(n²) or worse complexity when the input size is unbounded or large. Look for nested loops over the same collection, repeated linear searches, or sorts inside loops.
- **P5** Flag unnecessary copies of large structs or buffers — passing by pointer or using slices/views is often sufficient.
- **P6** Flag missing indexes on columns used in `WHERE`, `JOIN`, or `ORDER BY` clauses in new or modified queries.

### Comments & readability
- **R1** Flag verbose, redundant, or boilerplate comments. Every comment is a maintenance burden that can drift from the code it describes.
- **R2** A comment is only justified when the code *cannot* be made self-explanatory through better naming, simpler structure, or smaller functions. If the fix is to rewrite the code, suggest that instead of keeping the comment.
- **R3** Flag comments that restate what the code does (e.g., `// increment counter` above `counter++`). The code already says that.
- **R4** Flag doc comments that are longer than necessary. One line is the default. Multi-line only when there's a genuine non-obvious constraint or gotcha.
- **R5** Never suggest adding comments. If code is unclear, suggest making the code clearer.
- **R6** When a doc comment is warranted, write it as a JSDoc block (`/** … */`): a one-line description, then behavior shown through JSDoc tags rather than prose — `@example` for `input → output`, `@link`/`@see` to relate symbols, `@param`/`@returns` where they add signal, `@note` for a genuine gotcha. Give `@example` its own lines (setup, call, result) instead of cramming it into a trailing `// → …` on one line. Flag multi-sentence prose ("novels / case studies") where an `@example` would convey it faster, and flag plain free-text where JSDoc tags would structure the same information.

  ```ts
  // Bad — a paragraph explaining behavior and rationale:
  // Reconstruct the public URL the caller used. Behind nginx/Cloudflare the Node
  // process only sees http://localhost:<port>/..., so take the Host header and
  // append the path and query. Public traffic is always https; only local dev
  // runs over plain http, so the scheme is https unless the host is loopback.
  export function getPublicURL(request: Request): string { /* … */ }

  // Good
  /**
   * Builds the public request URL from the `Host` header. Scheme is `https`, or `http` for loopback hosts.
   * @note Behind Nginx, `request.url` reports `localhost:<port>`. Use the `Host` header to get the public host.
   *
   * @example
   * // req: Host 'example.com', GET /hook/a/b?x=1
   * getPublicURL(req);
   * // → 'https://example.com/hook/a/b?x=1'
   *
   * @see {@link getClientIp}
   */
  export function getPublicURL(request: Request): string { /* … */ }
  ```
- **R7** A comment must make sense to someone reading it cold. That reader wasn't in the conversation, the debugging session, or the design discussion that produced the code. Flag:
  - clauses joined with no clear connection. If a semicolon introduces a new topic, give that topic its own sentence. Drop the clause if it adds no useful detail.
  - rationale written like a legal brief, with every caveat and edge case argued out
  - comments that describe another component's behavior (link to it, or move the comment to where that behavior lives)
  - `@example` outputs that depend on config values and will drift
  - process words that no one on the team uses ("sweep", "pass 2", "the new path")

  Give each sentence one job. When a comment explains a fallback, say what normally happens first. Then name the condition that triggers the fallback. When describing a field, say what it contains and leave out answers to questions the code never raises. Point to an external reference (RFC, MDN) when readers need the full specification.

  **Request context**

  ```ts
  // Bad
  /** A context under the `X-Request-Id` nginx set on `req`, or under a fresh id when there is none or it is unsafe. */

  // Good
  /**
   * The context uses the request ID from the `x-request-id` header that Nginx sets.
   * If the header is missing or its value is unsafe, the context uses a randomly generated ID.
   */
  ```

  **Nginx access log**

  ```nginx
  # Bad
  # nginx's log format plus the request id the db-server logs under; $remote_user is the client name, never its password

  # Good
  # The Nginx access log includes the request ID.
  # Use that ID to find the same request in the db-server logs.
  # $remote_user is the client name.
  ```

  ```ts
  // Bad — the second clause only makes sense to its author
  // lets a confidential client call /introspect; never implies client_credentials

  // Bad — five lines of argument for one regex
  // html and css: compressed with zstd, and the proxy decompresses them itself before
  // serving, because nginx rewrites the object URLs inside their text and cannot read zstd.
  // Must list the same types as DECODED_TYPES in proxy/s3.ts. A type listed here but
  // not there leaves the proxy still compressed: nginx cannot rewrite it, and …
  const PROXY_DECODED_MIME = /^(?:text\/html|text\/css)\b/i;

  // Good
  // The proxy decompresses these types so nginx can rewrite their URLs.
  // Keep this list in sync with DECODED_TYPES.
  const PROXY_DECODED_MIME = /^(?:text\/html|text\/css)\b/i;
  ```
- **R8** Use the standard vocabulary of the domain, the libraries, and the repo. Flag new metaphors and private jargon in identifiers, comments, logs, error messages, docs, and commit messages: `seal`, `reap`, `sweep`, `lend`, `stash`, `refuse`, `mint`. Before accepting a word, check whether the repo, the library's API, or the spec already uses it in that sense. If none of them does, use the plain word they use.

  This matters because:
  - Readers search for the standard word. A grep for `encrypt` or `delete` finds nothing when the code says `seal` or `reap`.
  - Every teammate has to learn a private dialect, and the code no longer lines up with the calls inside it, like a `cullSessions()` that runs `DELETE`, or a `seal()` that calls `createCipheriv`.
  - The words leak out into logs, errors, and APIs that other people read.

  | Invented | Standard |
  |---|---|
  | `seal` / `unseal` / `open` (crypto) | `encrypt` / `decrypt` |
  | `wrap` / `unwrap` a data key | `encrypt` / `decrypt`; AWS KMS calls it the *encrypted data key* |
  | `reap`, `sweep`, `prune`, `cull` rows or objects | `delete`, `cleanup` |
  | `store`, `stash`, `park` a row | `insert`, `save`, `upsert` |
  | `lend`, `hand out` | `provide`, `get`, `pass` |
  | `refuse`, `refusal` | `reject`, `rejection`; in HTTP, "returns 4xx" |
  | `claim` rows | `select … FOR UPDATE`, `lock`, `mark` |
  | `mint` a token | `issue` (the OAuth term), `create`, `generate` |
  | `settle` a request | `complete`, `resolve` |
  | `stamp` | `set ts_*`, `timestamp` |
  | `permitted`, `gated` when nothing checks permission | drop the qualifier |

  It's fine to keep a word in the sense its source defines: `crypto_box_seal` (libsodium), `wrapKey` (Web Crypto, RFC 3394), reaping zombie processes, a stream's `drain` event, `Promise.allSettled`.

  ```ts
  // Bad
  /**
   * Lends out the plain DEK one use at a time.
   */
  function sealValue(key: Buffer, plaintext: Buffer): string { /* … */ }
  const culledCount = await cullSessions(expiresBefore);
  log('refused client', clientId);

  // Good
  /**
   * Provides the decrypted DEK for one use at a time.
   */
  function encryptValue(key: Buffer, plaintext: Buffer): string { /* … */ }
  const deletedCount = await deleteExpiredSessions(expiresBefore);
  log('rejected client', clientId);
  ```

  Grep: `\b(un)?seal|\breap|\bsweep|\bcull|\blend(s|ing)?\b|\bstash|\brefus(e|ed|es|al)|\bmint(s|ed)?\b|\bclaim(ed|s)?[A-Z_]|\bstamp(s|ed)?\b|\bunwrap|\bwrapped (DEK|key)` (case-insensitive; dismiss uses in the sense the source defines, as listed above)

### Design & maintainability
- **M1** Flag functions longer than ~50 lines or with more than 3 levels of nesting. These are candidates for extraction — not as a style preference, but because deep nesting hides bugs.
- **M2** Flag functions that take more than 4–5 parameters. This usually means a struct/options object is needed, or the function is doing too much.
- **M3** Flag boolean parameters that change function behavior — these produce code that's unreadable at the call site (e.g., `process(true, false)`). Suggest separate functions or an options struct.
- **M4** Flag violations of existing project conventions visible in surrounding code — naming patterns, error handling style, module structure. New code should look like it belongs.
- **M5** Flag code that mixes abstraction levels in the same function — e.g., HTTP header parsing next to business logic next to database calls.
- **M6** Flag dead code, unreachable branches, or conditions that are always true/false.
- **M7** Flag dependencies passed in only so a test can replace them. This covers module imports passed as parameters (config, `dns`, `fs`, a logger, a DB model), `deps`/`options` bags with exactly one production value, and URLs or settings the function could build from config itself. Each one makes every signature longer and every call site noisier, and only the tests benefit, so the code reads as if it were written for the test. Import the module where it is used and mock the module in the test (`vi.mock`, `jest.mock`, a Go fake behind a build tag). Inject only when production really has more than one implementation, or the value changes per call.

  ```ts
  // Bad — every field exists so a test can swap it; production always passes the same values
  interface IntrospectDeps {
    fetch: typeof fetch;
    conf: Config;
    introspectURL: string;
  }
  export async function introspectToken(token: string, deps: IntrospectDeps) { /* … */ }

  // Good — one fetch and one conf in production; the test mocks the modules
  import conf from '@lib/conf';

  export async function introspectToken(token: string): Promise<Introspection> {
    const introspectURL = new URL('/oauth2/introspect', conf.get('auth:origin'));
    /* … */
  }

  // introspect.test.ts
  vi.mock('@lib/conf');
  ```

  The same goes for singletons. Watch for a `createX()` factory that returns an object literal of closures over `let` state, paired with a hand-written interface for that object and an `AppDeps`/context field to carry it. If production calls the factory once and tests call it once per test, it is a singleton dressed up for tests. Write a class with private fields, export one instance, and import that instance where it's used. Tests reset it in `beforeEach`. Keep the factory only when production really needs several instances.

  ```ts
  // Bad — production creates exactly one; tests create one each
  export function createDecryptCache(): DecryptCache {
    let current = createGeneration();
    return {
      async get(ciphertext, aad, load) { /* … */ },
      reset() { current = createGeneration(); },
    };
  }

  // Good
  class DecryptCache {
    #generation = createGeneration();

    async get(ciphertext: string, aad: string | undefined, load: Load): Promise<CachedPlaintext> { /* … */ }

    reset(): void {
      this.#generation = createGeneration();
    }
  }

  export const decryptCache = new DecryptCache();
  ```

  The same goes for types. Flag an interface that copies a slice of a library type so that a test fake can satisfy it: a `Pick`-like hand-written interface, or a doc comment that says "so tests can pass a fake". The reader now has to check that the copy still matches the real type, and the copy hides what the code actually depends on. Use the library's type and make the test's fake satisfy that type (`vi.mock` the client, or `aws-sdk-client-mock`, `msw`, and so on).

  ```ts
  // Bad — a copy of KMSClient's shape that exists only for the test fake
  /**
   * The part of `KMSClient` the encryptor uses, so tests can pass a fake.
   */
  export interface KMSSender {
    send(command: DecryptCommand): Promise<DecryptCommandOutput>;
  }
  export function createEncryptor(kms: KMSSender) { /* … */ }

  // Good — depend on the real type
  import { KMSClient } from '@aws-sdk/client-kms';

  export function createEncryptor(kms: KMSClient) { /* … */ }

  // encryptor.test.ts
  const kmsMock = mockClient(KMSClient); // aws-sdk-client-mock
  kmsMock.on(DecryptCommand).resolves({ Plaintext: dataKey });
  ```

- **M8** Flag wrappers and helpers that add a name but no meaning. Common cases:
  - a one-line function that only builds and throws an error (`refuse()`, `invalidClient()`, `unavailable()`)
  - a `const fooError = () => new SomeError(…)` factory
  - a wrapper over a config getter
  - a coercion of a value that already has the right type (`String(conf.get('issuer'))`)
  - a re-derivation of something the framework already gives you (`getClientAddress(req)` instead of `req.ip`)
  - an `applyStep`/`withX`/`inTransaction` indirection the reader has to jump into to see a straight sequence
  - a helper that takes the caller's method name as an argument just to log it

  Inline it: throw where the failure is detected, with the context that is in scope there. A helper earns its place when it has several callers *and* its name says something the body doesn't.

  ```ts
  // Bad
  function refuse(method: string, reason: string): never {
    throw new AuthError(AUTH_ERROR.INVALID_CLIENT, reason);
  }
  if (!client) {
    refuse('authenticateClient', 'unknown client');
  }

  // Good
  if (!client) {
    log.error('authenticateClient cannot find client', clientId);
    throw new AuthError(AUTH_ERROR.INVALID_CLIENT, `cannot find client ${clientId}`);
  }
  ```

- **M9** Flag new utilities, types, schemas, constants, error classes, or middleware that duplicate one already in the repo, its shared packages, or a dependency. Examples: a second `isUUID`, a hand-written UUID schema, a local `ListPage` type when a shared list-response type exists, a hand-rolled `Job` interface when the queue library exports one, a new rate limiter. Name the existing one in the finding. If the existing one is almost right, the fix is to change it (for example, make it return the right type), not to work around it locally.

## Output format

**Summary.** Describe what the change does in one sentence.

**Findings.** Start with the most serious issue. Group findings under **Critical** (must fix before merging, including bugs, security issues, and data loss), **Warning** (should fix, including likely reliability or performance problems), or **Suggestion** (optional readability or style improvements). Omit empty groups. If there are no findings, say so directly.

Give each finding a number. Lead with what happens in the code. Name the trigger, explain the effect on the caller or user, and suggest a concrete fix. Use up to three short sentences. Put the location and rule ID together at the end, using `—` for an issue outside the rule list. A reader should be able to understand the finding without looking up the ID.

Example warning

> 1. When the proxy returns an HTML error page, the order client reports a JSON syntax error. Check the content type before calling `json()` so the caller can see the HTTP error. (`orders.ts:42`, JS6)

Include a code snippet only if the fix is hard to describe in one line. Group repeated instances of the same style issue into one finding and list the affected lines.

**Grep dismissals.** Give one short reason for each search match you dismissed. For example, “`api.ts:42` (JS10) uses optional chaining to read the customer ID. There’s no ternary here.” Omit this section when there are no dismissals.

**Coverage.** Account for every rule in the review exactly once in this section. For rules with findings, use a row that points back to the numbered finding. For example:

| Rule | Result |
| --- | --- |
| JS6 · Check the response content type | Finding #1 |

Group the remaining IDs on two lines labeled **Clean** and **Not applicable**. Use ranges for consecutive IDs with the same result. If any ID is missing, check that rule before sending the report.

**Verdict.** Use **Request changes** if there is a Critical or Warning finding. Otherwise use **Approve**.

Keep the final report focused on the change and the findings. Leave out praise, process updates, and descriptions of checks that passed.
