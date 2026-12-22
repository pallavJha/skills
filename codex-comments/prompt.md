Rewrite the code comments in the given scope. Edit the files in place.

A developer who is new to the code should understand each comment on the first read. Use a second sentence when a fallback or a related detail needs its own explanation. Never mention the change, its history or this request in a comment.

Change only comments, never code. Leave alone license headers, commented-out code, and comments that tools read, such as eslint-disable, @ts-ignore and //go:build. Don't stage or commit.

Use the review guidance below to improve existing comments. Follow the documentation conventions of the file you are editing. The language sections show examples of clear comments in those languages. Choose the examples that fit the comment at hand. Add a missing comment only when the project's conventions require one.

When you finish, list the files you changed and nothing else.

## All languages

- **R1** Flag verbose, redundant, or boilerplate comments. Every comment is a maintenance burden that can drift from the code it describes.
- **R2** A comment is only justified when the code *cannot* be made self-explanatory through better naming, simpler structure, or smaller functions. If the fix is to rewrite the code, suggest that instead of keeping the comment.
- **R3** Flag comments that restate what the code does (e.g., `// increment counter` above `counter++`). The code already says that.
- **R4** Flag doc comments that are longer than necessary. One line is the default. Multi-line only when there's a genuine non-obvious constraint or gotcha.
- **R5** Never suggest adding comments. If code is unclear, suggest making the code clearer.
- **R6** Use the language’s usual doc-comment format. Start with a short description and include an example when it makes the behavior easier to understand. The TypeScript example below uses JSDoc. A Python function would use a docstring, and a Go declaration would use a Go doc comment.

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

## Go

### GO14 — Keep doc comments short

Doc comments on exported identifiers default to one line. Multi-line only when the WHY is non-obvious (hidden constraint, workaround, surprising behavior). Never describe what the code does — the code already does that.

```go
// Bad — reads like a magazine article.
// HTTPStatusTooManyRequests is the reply sent when the client has issued more
// requests than the configured window allows. Returned once the caller trips
// the rate limiter. Defined as a named constant for visibility at the call
// site.
const HTTPStatusTooManyRequests = 429

// Good — one line, references the spec.
// HTTPStatusTooManyRequests: RFC 6585 §4 "Too Many Requests".
const HTTPStatusTooManyRequests = 429
```

## Examples for JavaScript, TypeScript and Svelte scripts

Use these patterns when rewriting JavaScript or TypeScript comments in a project that uses JSDoc. For example, JS17 is relevant when a comment describes an options object. A request to clarify that comment needs no changes to the documentation of neighboring functions.

### JS15 — Every function gets a JSDoc; trivial locals don't
A function signature is a contract, so document every `@param` and `@return`, even on a two-liner. Skip JSDoc on trivial local variables whose type and purpose are obvious from the assigning expression.

### JS16 — JSDoc must be crisp, never loquacious
One short sentence for the contract, one line per `@param`/`@return`. No "this function does X" preambles, no prose walls. Add `@example` only when it surfaces an edge case the types don't convey.

### JS17 — Describe each option beside its type
When individual options need an explanation, use a JSDoc `@typedef` with one `@property` per option. Put the description after the property name. Square brackets mark an optional property or parameter.

```js
/**
 * @typedef {object} RedirectOptions
 * @property {string} [nonce] - Client nonce to preserve across the redirect.
 */

/**
 * @param {RedirectOptions} [opts]
 */
```

### JS18 — Keep docs layer-agnostic
Backend JSDoc must not name frontend components, screens, or UI state (and vice versa). Describe only the contract the function itself exposes — the API should not care what callers do with the response.

### JS30 — No single-line `/** … */` blocks
A JSDoc block always spans at least three lines: the opening `/**`, the text, and the closing `*/`. When a single plain line is enough, and no tags or JSDoc tooling are needed, use a `//` comment instead. Squeezing `/** … */` onto one line hides where the doc starts and ends, and the block has to be reformatted as soon as a second line or an `@example` is added.

```ts
// Bad
/** Starts every ciphertext, so a later format or key change can tell old values apart. */
const PREFIX = 'v1:';

/** @type {string} */
let issuer;

// Good — a JSDoc block
/**
 * Starts every ciphertext, so a later format or key change can tell old values apart.
 */
const PREFIX = 'v1:';

/**
 * @type {string}
 */
let issuer;

// Good — a plain comment
// Starts every ciphertext, so a later format or key change can tell old values apart.
const PREFIX = 'v1:';
```

Grep: `^\s*/\*\*.*\*/\s*$`

