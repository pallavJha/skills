## TypeScript

### JS1 — Use proper types
Always use explicit types. Do not use `any` or `unknown` unless genuinely required. If `unknown` is needed, narrow the type with a type guard before use.

```ts
// Bad
function process(data: any) {
  return data.name;
}

// Good
interface User {
  name: string;
  age: number;
}

function process(data: User): string {
  return data.name;
}
```

### JS2 — No implicit any
Do not suppress type errors with `@ts-ignore` or `as any`.

Grep: `@ts-ignore|as any|: any\b`

### JS3 — Abbreviations in names are fully uppercased
Every acronym or abbreviation in a class, interface, type, variable, or function name is fully uppercased: the common ones (`HTTP`, `URL`, `JSON`) and the domain or spec ones (`CIMD`, `DCR`, `KMS`, `ARN`, `MCP`) alike. Do not title-case them. If a word is an abbreviation, write it in caps unless there's a good reason not to.

Good reasons, and only these:
- **The abbreviation starts a camelCase name.** Lowercase the whole abbreviation: `httpClient`, `cimdURL`, `dcrRequest`, not `hTTPClient` or `CIMDURL` for a variable.
- **An external name must match exactly.** A library export, a DOM or Node API, a wire field, or a column name keeps its own spelling: `XMLHttpRequest`, `encodeURIComponent`, `client_id`, `KmsKeyId` in an AWS response.

Grep: `(Http|Url|Uri|Api|Json|Xml|Html|Uuid|Sql|Css|Ui|Ip|Dns|Tls|Jwt|Arn|Mcp|Cimd|Dcr|Kms|Oauth|Oidc|Sdk|Aws)[A-Z_(:;,\s]` — covers the usual suspects; any other abbreviation in title case is still a finding when read. Also flag `guid` where the IDs are UUIDs.

```ts
// Bad
export interface HttpHeaders {
export interface ApiResponse {
export interface JsonSchema {
export function parseUuid(): string {
export interface CimdDocument {
export function registerDcrClient(): Promise<void> {
const kmsKeyArn = getKMSKeyArn();

// Good
export interface HTTPHeaders {
export interface APIResponse {
export interface JSONSchema {
export function parseUUID(): string {
export interface CIMDDocument {
export function registerDCRClient(): Promise<void> {
const kmsKeyARN = getKMSKeyARN();
```

### JS4 — Use path aliases instead of deep relative imports
Long relative paths are hard to read. Create path aliases and use those.

Grep: `(from |require\()'(\.\./){2,}`

```js
// Bad
import { getOrderForSession } from '../../../lib/orders/repository.js';
import { listOrderIds, getOrder } from '../../../lib/orders/queries.js';

<script src="../../scripts/orders/init.ts"></script>

// Good
import { getOrderForSession } from '@lib/orders/repository.js';
import { listOrderIds, getOrder } from '@lib/orders/queries.js';

<script src="@scripts/orders/init.ts"></script>
```

### JS5 — All custom errors must extend a BaseError class
The `BaseError` class should extend `Error` and implement `toJSON` so that `Error.prototype` properties are not lost during serialization.

Any error that extends `BaseError` and adds its own fields must override `toJSON` to include those fields, calling `super.toJSON()` so the base properties are preserved. Otherwise the subclass's fields are silently dropped during serialization.

```ts
// Bad — `orderId` is lost when serialized
class OrderError extends BaseError {
  constructor(message, public orderId) {
    super(message);
  }
}

// Good
class OrderError extends BaseError {
  constructor(message, public orderId) {
    super(message);
  }

  toJSON() {
    return { ...super.toJSON(), orderId: this.orderId };
  }
}
```

Grep: `extends Error\b`, `extends BaseError\b`

### JS6 — Check content type before parsing response body
`await res.json()` is dangerous without confirming the content type header first. The server may return HTML, plain text, or an empty body — all of which will throw an unhelpful parse error.

Grep: `await .*\.json\(\)`

### JS7 — Say which operation failed
Name the operation and what went wrong. Someone reading the error should know which response or value to inspect without opening the source file.

```ts
// Bad
throw new Error('create response missing id');

// Good
throw new Error('The create-order API returned a response without an order ID.');
```

### JS8 — Include the full error in the log
Describe the failure in a short sentence and pass the error object as the last argument. This keeps the stack trace and any underlying cause available to the person investigating.

Grep: `err(or)?\.message`

```ts
// Bad
c.on('error', (err) => console.error('[queue] client error:', err.message));

// Good
c.on('error', (err) => console.error('The queue client reported an error.', err));
```

## Code Style

### JS9 — Always use braces for control structures
Never write single-line `if`, `for`, `while`, or other control structures. Always use braces on a new line.

Grep: `^\s*(if|for|while|else if) ?\(.*\) +[^{\s]` , `^\s*(if|for|while) ?\(.*\{.*\}`

```ts
// Bad
if (this.completed) console.log('completed');

// Bad
for (const item of items) processItem(item);

// Good
if (this.completed) {
  console.log('completed');
}

// Good
for (const item of items) {
  processItem(item);
}
```

### JS10 — No complex ternaries
A ternary is fine only when its predicate reads at a glance — a comparison, a boolean variable, or a plain call: `cost > 0 ? a : b`. It stops being fine the moment the predicate needs a second read. Three ways that happens: an `&&`/`||` chain, a callback (`.some()`, `.every()`, `.find()`, `.filter()`, `.reduce()`), or another ternary in a branch. Split it into `if`/`else`, or pull the predicate into a named boolean.

Prefer the named boolean. It gives the condition the name a reader is looking for, and unlike the `if` rewrite it preserves literal types — `let status = 'empty'` widens to `string`, so a setter typed on a literal union stops checking.

Grep: `(&&|\|\|)[^?:]*\?[^.]` , `\? [^:]*\? ` , `=>[^?]*\)\s*\?[^?.]`

```js
// Bad — && chain in the predicate
const pageSize =
  Number.isInteger(raw) && raw >= MIN && raw <= MAX
    ? raw
    : undefined;

// Bad — a callback in the predicate. One expression, but you have to read the
// arrow body before you know what is being asked.
status.set(series.some((one) => one.points.length > 0) ? 'ready' : 'empty');

// Bad (nested)
const x = a ? b : c ? d : e;

// Good — the predicate is the point, so it gets a name
const hasPoints = series.some((one) => one.points.length > 0);
status.set(hasPoints ? 'ready' : 'empty');

// Good
let pageSize;
if (Number.isInteger(raw) && raw >= MIN && raw <= MAX) {
  pageSize = raw;
}

// Also good — named predicate
const inRange = Number.isInteger(raw) && raw >= MIN && raw <= MAX;
const pageSize = inRange ? raw : undefined;

// Fine — nothing to unpack
const label = cost > 0 ? 'paid' : 'free';
const colour = value >= 0 ? GAIN : LOSS;
```

### JS11 — Multi-line object literals in argument positions
Object literals passed as function arguments get one property per line, even short ones. Diffs read cleaner and each key gets horizontal space.

```js
// Bad
JSON.stringify({identifier: $identifier.trim(), retry})

// Good
JSON.stringify({
  identifier: $identifier.trim(),
  retry,
})
```

### JS12 — Sentinel filtering: assign first, then reset
When external input may carry a sentinel meaning "missing" (`"N/A"`, `-1`, `"unknown"`), assign the raw value to the real variable, then reset it to `undefined` if it matches. Don't gate the assignment behind a predicate with a throwaway temp.

```js
// Bad
const header = req.get('x-some-header');
let headerValue;
if (header && header !== 'N/A' && header !== 'unknown') {
  headerValue = header;
}

// Good
let headerValue = req.get('x-some-header');
if (headerValue === 'N/A' || headerValue === 'unknown') {
  headerValue = undefined;
}
```

### JS13 — Check Node built-ins before inventing constants
Before defining `const FOO = '...'` for a system-level value, check whether Node already names it: `dns.NOTFOUND`, `os.constants.errno.E*`, `os.constants.signals.SIG*`, `fs.constants.*`, `http.STATUS_CODES`. Only define a local constant when the value is project-specific.

### JS14 — Minimal types in shared modules
In a shared utility module, annotate with Node built-ins (`http.IncomingMessage`, `http.ServerResponse`, `Buffer`, `URL`) instead of framework types (`express.Request`) unless the framework is already a dependency of that module. Don't add a dependency just to annotate a parameter.

### JS22 — Don't create variables with poor names
A variable's name is its only documentation at the call site. Three failure modes:

1. **Truncated-word abbreviations** (`tn`, `sp`, `cur`, `ph`). Save no real space, lose all meaning. Use the word.
2. **Single-letter locals outside tight idioms.** `i`/`j` as loop indices, `e`/`err` in a catch, `_` for unused are fine. `t` for a target or `m` for a match is not.
3. **Generic placeholders** (`data`, `result`, `value`, `item`, `page`, `stored`, `call`, `entry`). Pick a name that says what the thing is — `payload`, `charSpan`, `textNode`, `orderListResponse`.
4. **Names that describe the shape, not the content.** `page` tells you it's paginated, not what it's a page of. `stored` tells you where it came from, not what it is. Name the domain thing.
5. **Names that suggest the wrong type.** A plural noun (`bytes`, `rows`, `items`, `chars`) reads as the collection itself, so it must not hold a number. Name a count, length, or size for what it measures: `byteLength`, `rowCount`, `itemCount`. When the value comes from a well-named call, reuse that call's name: `Buffer.byteLength()` → `byteLength`, `array.length` → `itemCount`.

```ts
// Bad — `bytes` reads as a Buffer; it is a number
const bytes = Buffer.byteLength(body.plaintext, 'utf8');
if (bytes > MAX_PLAINTEXT_BYTES) {

// Good
const byteLength = Buffer.byteLength(body.plaintext, 'utf8');
if (byteLength > MAX_PLAINTEXT_BYTES) {
```

```js
// Bad
let t = byType.get(type);
const lo = Math.max(sp.from, tn.start);
const hi = Math.min(sp.to, tn.start + tn.len);
const page = await fetchFromAPI('/orders');
const stored = readStored();

// Good
let target = byType.get(type);
const overlapStart = Math.max(charSpan.from, textNode.start);
const overlapEnd = Math.min(charSpan.to, textNode.start + textNode.len);
const orderListResponse = await fetchFromAPI('/orders');
const recentOrderIds = getRecentOrderIds();
```

The same applies in every language the change touches (shell, Lua, SQL aliases, YAML keys).

Grep: `\b(const|let|var) [a-z]{1,2}[ ;=,)]` , `\b(const|let|var) [a-z]+s = .*(\.length|[lL]ength\(|\.size\b|[cC]ount\()` — candidates only; idiomatic short names (`i`, `el`, `err`) are dismissed by reading.

### JS23 — One statement per line, no compressed constructs
Never put multiple statements on one line, and never hide a side effect (assignment) inside a loop or branch condition. Code reads top to bottom, one action per line.

```js
// Bad
if (!t) { t = { el, type }; byType.set(type, t); }
for (let m, re = /\S+/g; (m = re.exec(concat)); ) words.push({ from: m.index });

// Good
let target = byType.get(type);
if (!target) {
  target = { el, type };
  byType.set(type, target);
}

for (const match of concat.matchAll(/\S+/g)) {
  words.push({ from: match.index });
}
```

A template literal with conditional pieces inside `${…}` is a compressed construct too. Build the string line by line.

```js
// Bad
const lines = jobs.map((job) => `- ${formatTime(job.ts)} ${job.type}${job.orderId ? ` for order ${job.orderId}` : ''}${job.err ? `: ${JSON.stringify(job.err)}` : ''}`);

// Good
function formatJobLine(job: Job): string {
  let line = `- ${formatTime(job.ts)} ${job.type}`;
  if (job.orderId) {
    line += ` for order ${job.orderId}`;
  }
  if (job.err) {
    line += `: ${JSON.stringify(job.err)}`;
  }
  return line;
}
```

Grep: `\{[^{}]*;[^{}]*;` , `while ?\(.*=[^=]` , `\$\{[^}]*\? .*:` — `for(;;)` headers are dismissals.

### JS24 — Keep shared domain types in `types.ts`
Each package should keep its shared domain types in a dedicated `types.ts` file at the package root. For example, `lib/internal/mail` should define `lib/internal/mail/types.ts` for mail-specific error classes that extend `BaseError`, error codes, `AuthenticationResult`, and other types imported by multiple modules. Keep implementation details and types used by only one module in that module instead of turning `types.ts` into a catch-all.

```text
lib/internal/mail/
├── types.ts       # shared errors, codes, and result types
├── authenticate.ts
└── send.ts
```

### JS25 — Function names are `<verb><Subject>`
A function name starts with a verb that says what it does, followed by the thing it acts on or returns. Noun phrases (`regionOfKeyARN`, `zodOf`, `rowSchema`), vague verbs (`check`, `handle`, `take`, `process`), and qualifiers that aren't true (`loadPermittedResource` when nothing is checked for permission) all fail.

**Why `getARNRegion` (or `getRegionForARN`) beats `regionOfKeyARN`:**

1. **It reads as an action.** `const region = getARNRegion(arn)` reads like a sentence. `regionOfKeyARN` is a noun phrase, so it looks like a variable or a property. Written without parentheses, as in `regions.map(regionOfKeyARN)`, a reader can't tell whether it is a value or a function.
2. **The verb tells you the cost and the contract.** `get` is a cheap, pure lookup. `fetch` goes over the network. `parse` turns a string into a structure. `validate` throws or returns errors. `find` may return `undefined`. `is`/`has` return a boolean. A noun phrase gives none of this, so the reader has to open the body to find out.
3. **It names the input type, not the first caller's instance.** The function works on any ARN. `Key` only describes the first caller (a KMS key), so the name is wrong for the next caller who passes a role ARN. Name what the function accepts.
4. **Verb-first names group together.** Typing `get…` or `parse…` in autocomplete lists related functions side by side. Noun-first names scatter.
5. **The subject stays next to what it modifies.** `getARNRegion` reads as "the ARN's region". `Of`/`For` constructions read backwards. `getRegionForARN` is fine when you want to stress the input type, but a bare `regionOf…` drops the verb.

| Bad | Better | What was wrong |
|---|---|---|
| `regionOfKeyARN(arn)` | `getARNRegion(arn)` | noun phrase; `Key` is the caller's detail |
| `zodOf(schema)` | `convertToZodSchema(schema)` | no verb; `Of` hides the direction |
| `rowSchema(fields)` | `generateFilteredObjectSchema(fields)` | reads as a constant, not a builder |
| `checkRequest(req)` | `validateAuthorizeRequest(req)` | `check` says nothing about failure; which request? |
| `readStored()` | `getRecentOrderIds()` | names the storage, not the data |
| `claimRecentOrders()` | `cleanupRecentOrdersIfRequired()` | wrong verb (nothing is claimed) |
| `loadPermittedResource()` | `loadResource()` | the qualifier is false |
| `takeCall()` | `dequeueToolCall()` | vague verb, vague noun |

Take the verb from the domain's standard vocabulary, not a new metaphor: `deleteExpiredSessions`, not `cullSessions` (see R8).

Constants follow the same idea: say which subset they hold. `GRANT_TYPES` → `SUPPORTED_GRANT_TYPES`.

Grep: `(function |const )[a-z]+(Of|For|From)\w*\s*[=(<]` , `function (check|handle|take|process|do)[A-Z(]` — candidates; dismiss names that already start with a verb (`getRegionForARN`).

### JS26 — Declare named functions with `function`
A module-level or exported function uses a `function` declaration, not an arrow assigned to a `const`. Declarations are hoisted, show up as named frames in stack traces, and look like functions when you skim the file. Use arrows for inline callbacks.

```ts
// Bad
const isAllowedAddress = (address: string): boolean => !blockList.check(address);

// Good
function isAllowedAddress(address: string): boolean {
  return !blockList.check(address);
}
```

Grep: `^(export )?const [a-zA-Z]+ = (async )?(\(.*\)|[a-z]+)( *:[^=]*)? *=>`

### JS27 — Make production logs readable on their own
Start the message with the function name, then say what happened in words someone on call would recognize. Keep the sentence together so it still makes sense when the logger displays the fields separately.

- For a failed lookup, include the value you searched for if it is safe to log.
- For a failed HTTP response, record the status and the part of the response text that explains the failure. Follow S3 when choosing what is safe to include.
- Write the log where the failure occurs, before throwing or returning an error response.
- Include the relevant request, job, or entity ID on each line so a reader can follow one operation. A contextual logger can supply those fields.
- Pass values as separate arguments. If you have an error object, pass it last (JS8).

```ts
// Bad
log('client not found');
if (!res.ok) {
  throw new Error('bad status');
}

// Good
log('findClient could not find a client with this ID.', { clientId });
if (!res.ok) {
  const reason = redactSensitiveData(await res.text());
  log.error('fetchClientMetadata received an error from the metadata service.', { status: res.status, reason });
  throw new FetchError(`The metadata service returned HTTP ${res.status}.`);
}
```

Grep: `(log|debug|console\.\w+)\(.*%[jsdoO]` , `(log|debug|console\.\w+)\('[a-z_]+'\)`

### JS28 — No `| null` types; check presence with truthiness
Prefer optional properties (`cacheControl?: string`) over `string | null`, so that a missing value has one representation, not two. When the empty string and `0` aren't valid values, check presence with `if (value)` / `if (!value)` instead of stacking `!== undefined && !== null`. Keep the explicit comparison only when a falsy value is legitimate (a count that can be `0`), and name that case.

```ts
// Bad
interface CachePolicy {
  cacheControl: string | null;
}
if (clientId !== undefined && clientId !== null) { /* … */ }

// Good
interface CachePolicy {
  cacheControl?: string;
}
if (clientId) { /* … */ }
```

Grep: `\| null\b` , `[!=]== (undefined|null)`

### JS29 — Split compound guards into separate early returns
A guard that combines several unrelated exit reasons with `||` makes the reader evaluate every branch to know why the function returned. Give each reason its own early return, in the order a reader would ask. Return early on empty input before taking locks, opening transactions, or querying.

```ts
// Bad
if (orderId === null || user.getOrder(orderId) || !recentIds.includes(orderId)) {
  return;
}

// Good
if (!orderId) {
  return;
}
if (user.getOrder(orderId)) {
  return;
}
if (!recentIds.includes(orderId)) {
  return;
}

// Good
async function deleteRows(candidateIds: string[]): Promise<void> {
  if (!candidateIds.length) {
    return;
  }
  await withLock(/* … */);
}
```

Grep: `if \(.*\|\|.*\|\|.*\) \{$`

## JSDoc

### JS15 — Every function gets a JSDoc; trivial locals don't
A function signature is a contract, so document every `@param` and `@return`, even on a two-liner. Skip JSDoc on trivial local variables whose type and purpose are obvious from the assigning expression.

### JS16 — JSDoc must be crisp, never loquacious
One short sentence for the contract, one line per `@param`/`@return`. No "this function does X" preambles, no prose walls. Add `@example` only when it surfaces an edge case the types don't convey.

### JS17 — Inline per-property descriptions inside `{{…}}` object types
For a multi-field options object, keep the object-literal type intact and put each property's description on the same line after its type. Don't split into separate `@param [opts.foo]` lines and don't describe all fields in one prose paragraph.

```js
// Good
/**
 * @param {{
 *   nonce?: string  client nonce preserved across the oauth2 hop.
 * }} [opts]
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

## Svelte Components

### JS19 — Scoped styles
Use Svelte's `<style>` block for component-specific styles that have no Bootstrap equivalent. Prefer Bootstrap utility classes in the template first.

### JS20 — Props
Use Svelte 5 `$props()` rune with a TypeScript `interface Props`.

### JS21 — Store subscriptions
Import nanostores atoms without `$` prefix (e.g., `import { projects } from './store'`). Use `$projects` in Svelte templates for reactive subscriptions.
