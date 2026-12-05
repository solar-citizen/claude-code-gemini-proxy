# Gemini proxy conventions

## Privacy & Security Rules
- NEVER read, grep, open, or inspect `.env` or any file containing secrets/credentials.
- Only reference `.env.example` for configuration structure and variable names.
- Ask the user directly if you need to know a non-sensitive configuration value.

## Conventions

- TypeScript, run directly via Bun (`bun run gemini-proxy.ts`) — no build step, no framework
- Single file by design. This is a personal debugging tool, not a package — don't split into multiple modules without a concrete reason to
- Env config only: `GEMINI_API_KEY` (required), `GEMINI_MODEL`, `PORT`, `GEMINI_PROXY_DEBUG`. Don't introduce a config file for a handful of env vars

### Naming Conventions

- **camelCase** for all variables, functions, and object keys we construct ourselves
  - Correct: `geminiBody`, `toolCallMeta`, `stopReason`
  - Wrong: `Gemini_Body`, `TOOL_CALL_META`
- **PascalCase** for types
- **SCREAMING_SNAKE_CASE** — reserved for env-derived and module-level constants only (`GEMINI_API_KEY`, `GEMINI_MODEL`, `LOG_MAX_BYTES`), not for regular variables or object keys

### `any` and error handling

- Default is no `any`, no `as any`
- Acceptable `any`: values at the actual wire boundary — `req.json()` results and the parsed Gemini API response. These are external, loosely-typed JSON APIs we don't control (Anthropic Messages format in, Gemini format out); fully modeling both isn't worth it for a debug proxy
- Caught errors: Always use `unknown` (e.g., `catch (err: unknown)`). Never use `any` for errors. Because JavaScript can throw anything, rely on the `getErrorMessage(err)` utility (from `error.util.ts`) to safely extract and narrow error payloads
- Not acceptable: `any` on anything we construct and fully control ourselves — give it a real `type`
- Not acceptable: `as any` used to silence a type error rather than fix the underlying type. If you're reaching for `as any` outside the wire-boundary case above, that's a sign the translation function's types are wrong, not that the cast is fine

### Control Flow & Braces
- **Always use curly braces `{}` for all control flow statements** (`if`, `else`, `for`, `while`, `do`), even for single-line statements. Never omit them.
- **Do not write inline single-line if statements.**

*Bad:*
```javascript
if (tools) geminiBody.tools = tools;
```

*Good:*
```javascript
if (tools) {
  geminiBody.tools = tools;
}
```

- **Also add blank line before all control flow statements if not first line of a block.**

### Destructuring, Rest and Spread operators

Prefer to use destructure, rest and spread operators when possible

Below are practical **Before (Avoid)** and **After (Prefer)** examples for each.

---

#### 1. Destructuring (Extracting Values)

Destructuring allows you to unpack values from arrays or properties from objects into distinct variables.

##### Object Destructuring

**Avoid:** Accessing properties one by one.

```javascript
const user = { name: 'Alice', age: 28, role: 'Engineer' };

// Clunky and repetitive
const name = user.name;
const age = user.age;
const role = user.role;
```

**Prefer:** Unpacking properties in a single line.

```javascript
const user = { name: 'Alice', age: 28, role: 'Engineer' };

// Clean and concise
const { name, age, role } = user;
```

##### Array Destructuring

**Avoid:** Using index numbers to assign variables.

```javascript
const coordinates = [40.7128, -74.006];

const lat = coordinates[0];
const lng = coordinates[1];
```

**Prefer:** Unpacking based on position.

```javascript
const coordinates = [40.7128, -74.006];

const [lat, lng] = coordinates;
```

---

#### 2. The Spread Operator (`...`)

The spread operator expands an iterable (like an array or object) into individual elements. It is incredibly useful for copying or merging data without mutating the original source.

##### Merging Objects

**Avoid:** Using `Object.assign()` or mutating an existing object.

```javascript
const user = { name: 'Bob', age: 30 };
const preferences = { theme: 'dark', notifications: true };

// Verbose and slightly harder to read
const userProfile = Object.assign({}, user, preferences);
```

**Prefer:** Spreading properties into a new object literal.

```javascript
const user = { name: 'Bob', age: 30 };
const preferences = { theme: 'dark', notifications: true };

// Highly readable
const userProfile = { ...user, ...preferences };
```

##### Merging and Copying Arrays

**Avoid:** Using `.concat()` or `.slice()` for basic array operations.

```javascript
const teamA = ['Alice', 'Bob'];
const teamB = ['Charlie', 'Dave'];

// Merging
const wholeTeam = teamA.concat(teamB);

// Copying
const teamACopy = teamA.slice();
```

**Prefer:** Spreading elements into a new array.

```javascript
const teamA = ['Alice', 'Bob'];
const teamB = ['Charlie', 'Dave'];

// Merging
const wholeTeam = [...teamA, ...teamB];

// Copying
const teamACopy = [...teamA];
```

---

#### 3. The Rest Operator (`...`)

While it looks exactly like the spread operator, the rest operator does the exact opposite: it collects multiple elements and condenses them into a single array or object.

##### Function Parameters

**Avoid:** Using the bulky, array-like `arguments` object when a function accepts an indefinite number of arguments.

```javascript
function sumAll() {
  let total = 0;
  for (let i = 0; i < arguments.length; i++) {
    total += arguments[i];
  }
  return total;
}
```

**Prefer:** Using the rest operator to gather arguments into a true array, which allows you to use modern array methods like `.reduce()`.

```javascript
function sumAll(...numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}
```

##### Omit Properties from an Object

You can combine destructuring and the rest operator to easily remove a specific property from an object while keeping the rest intact.

**Avoid:** Using `delete`, which mutates the original object and is bad for performance.

```javascript
const user = { id: 1, name: 'Eve', password: 'supersecret' };

const safeUser = Object.assign({}, user);
delete safeUser.password; // Mutates the copied object
```

**Prefer:** Destructuring the property you want to discard and using the rest operator to gather the remaining properties into a new object.

```javascript
const user = { id: 1, name: 'Eve', password: 'supersecret' };

// Extracts 'password', and puts everything else into 'safeUser'
const { password, ...safeUser } = user;
```

## thoughtSignature handling

- The entire reason this proxy exists — treat it as load-bearing, don't simplify away
- `toolCallMeta` (in-memory `Map<toolUseId, {name, signature}>`) is the source of truth linking Claude Code's `tool_use` blocks back to Gemini's real signatures
- When replaying assistant history back to Gemini, look up the stored signature by id — never fabricate one for a call we've actually seen a real signature for
- `"skip_thought_signature_validator"` is Google's documented fallback for genuinely missing signatures — last resort when `toolCallMeta` has no entry, not the default path
- In-memory only. Restarting the proxy mid-session invalidates prior signatures — if the 400 resurfaces right after a restart, that's why, not a regression

## Tool schema sanitization

- Gemini's function-calling schema only accepts the keys in `GEMINI_SCHEMA_ALLOWED_KEYS`. Claude Code's built-in tool schemas include keys (e.g. `$schema`) that Gemini rejects with a 400
- When a new Gemini schema-validation error shows up, add the missing key to the allowlist — don't pass schemas through unsanitized
- Known gap: doesn't resolve `$ref`/`$defs`. Watch for this if a tool starts using shared sub-schemas and silently loses fields

## Logging

- Buffered, batched every `LOG_FLUSH_MS`, rotated at `LOG_MAX_BYTES` — don't replace with per-call `appendFileSync`, that's what this was built to avoid
- Default log level is concise one-liners (method, path, stop reason, timing, tool call names). Full request/response body dumps are gated behind `GEMINI_PROXY_DEBUG=1` — don't log full bodies unconditionally
- Errors are always logged in full (message + stack) regardless of debug mode — they're rare enough not to matter for disk wear

## Streaming

- `stream: true` gets a synthesized SSE response — one full non-streaming `generateContent` response, replayed as SSE events in a single burst. Not real token-by-token streaming
- Deliberate simplification. Gemini's `streamGenerateContent` is the known upgrade path if latency ever matters

## Usage

- Invoked via a `gemini` shell function that sets `CLAUDE_CONFIG_DIR=~/.claude-gemini` and `ANTHROPIC_BASE_URL=http://127.0.0.1:$PORT` — keep this profile isolated from default `claude` (real Anthropic account)
- `ANTHROPIC_MODEL` / `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU}_MODEL` must all point at `GEMINI_MODEL` in that shell function — without them Claude Code's internal background-task tiers request real Anthropic model names against this proxy

## Non-goals

- No auth on the proxy — localhost-only; don't add features that assume it's safe to expose beyond that
- No image/PDF content blocks, no per-request model override, no retry/backoff on Gemini rate limits (a 429 becomes a 502 to the client)

## Memory Protocol

This project keeps a legacy local decision/work log in `/memory`. It is the source of
truth for past specs, decisions, and progress — not chat history, not "the
model probably remembers."

Treat it as archive only.

## Model availability and session selection

Read the repository-root `MODEL_AVAILABILITY.md` at session startup and reread it before recommending the next task. This owner-maintained, Git-ignored file defines the current model availability, supported reasoning efforts, remaining quotas, and resource constraints.

Select the least resource-intensive available configuration reasonably sufficient for the task, considering complexity, expected quality, rework, context continuity, and remaining capacity.

When recommending the next meaningful task, specify:

- **Environment:** Codex, Claude Code, or Antigravity.
- **Model:** exact model name or ID.
- **Effort:** supported reasoning effort.
- **New session:** Yes or No, with a brief justification.
- **Task:** ready-to-use prompt or exact next action.

Prefer continuing the current session when its context remains useful. Recommend a new session only when justified by independence, context quality, task boundaries, or a necessary environment change.

Do not automatically launch other agents, switch providers, incur additional costs, or modify the availability file without owner authorization. If the file is missing or outdated, report the limitation without unnecessarily blocking routine work.

Include the execution context in every generated next-task prompt, and follow the post-task quota feedback and snapshot update procedures defined in MODEL_AVAILABILITY.md. Keep quota updates non-blocking and avoid unnecessary owner interaction.
