---
name: typescript-cheatsheet
description: 'Use when the user writes, reviews or debugs TypeScript: annotations vs inference, arrays/tuples/readonly, object types with optional and readonly properties, interface vs type aliases (declaration merging), unions and intersections, literal types and as const, enums vs const-object unions (including the numeric-enum asymmetry: a non-member literal is refused, but any number-typed value walks in), narrowing with typeof/in/instanceof, discriminated unions, type predicates and assertion functions, exhaustive never checks, generics with constraints and defaults (literals inferring a type parameter do not widen), keyof/typeof and indexed access types, mapped types with key modifiers, conditional types and infer, template literal types, the satisfies operator, the utility types (Partial, Required, Readonly, Pick, Omit, Record, ReturnType, Parameters, Awaited), unknown vs any vs never, branded types, validating unknown payloads with type guards instead of casts, the as and ! assertions that check nothing, classes with parameter properties and implements, import type and declaration files, tsconfig strict flags (strictNullChecks, noUncheckedIndexedAccess), async/Promise typing, and reading tsc error codes. 30 entries, every snippet compile-verified with tsc --strict.'
---

# TypeScript Cheatsheet — Types That Catch What You (and Your AI) Miss, Proven by the Compiler

One page. Thirty entries: the annotations worth writing and the ones inference should write for you; narrowing that turns `string | number` into the one type you actually have; the generic and type-algebra machinery (`keyof`, mapped, conditional, template literal types); the utility types; and the trust boundaries — `unknown`, branded types, payload guards — that decide whether generated code is checked or merely believed. No folklore: every snippet on this page was **compiled with `tsc --strict`** (TypeScript 5.9.3), every type claimed in the prose was proven with a type-identity assertion, and every error quoted in a comment was reproduced first and carries its real error code. Where the compiler corrected the draft (it did, more than once), the sheet says so.

> 🌍 Read this project in your language: [中文](README.md) · [Español](README.es.md) · [Português](README.pt.md)

Docs: https://www.typescriptlang.org/docs/handbook/intro.html

---

## 🧱 Foundations

### Annotations & inference — write types only where the compiler is blind
```ts
// Annotate what the compiler cannot see: parameters, and values
// that arrive from outside (JSON, env, user input).
function greet(name: string): string {
  return `Hello, ${name}`;
}

// Everything else, let inference work: the types are still checked,
// they are just written by the compiler instead of by you.
const count = 42;               // number
const names = ["ada", "grace"]; // string[]
const total = greet("ada").length + count; // number
```
Parameters and boundary-crossing values need annotations because nothing upstream constrains them. Local values are inferred exactly — `total` above is `number` and is checked like it. Over-annotating is not safer; it is just more text to keep in sync.
🏷️ `#basics` `#must-know`
### Arrays, tuples & `readonly` — fixed shapes, enforced immutability
```ts
const scores: number[] = [90, 85, 100];
const alt: Array<string> = ["a", "b"]; // same thing, generic spelling

// A tuple fixes the length AND the type at each position:
const point: [number, number] = [3, 4];
const entry: [string, number, boolean] = ["age", 36, true];

// readonly: the compiler — not a comment — enforces "do not mutate".
const primes: readonly number[] = [2, 3, 5];
const firstPrime = primes[0]; // reading is fine
// primes.push(7); // ✗ TS2339: Property 'push' does not exist on type 'readonly number[]'
```
An array type says "any length, one element type"; a tuple says "this length, these types, in this order" — the right shape for coordinates, CSV rows and multi-value returns. `readonly` removes the mutating methods from the type, so `push` is not discouraged, it is absent (TS2339, reproduced).
🏷️ `#basics` `#must-know`
### Object types — optional and `readonly` properties
```ts
interface User {
  id: number;
  name: string;
  email?: string;           // optional: absent is a legal state
  readonly createdAt: Date; // set once, at creation
}

const u: User = { id: 1, name: "Ada", createdAt: new Date() };
const mail = u.email; // string | undefined — check before use
// u.createdAt = new Date(); // ✗ TS2540: Cannot assign to 'createdAt' because it is a read-only property
// const bad: User = { id: 2, name: "Bo", createdAt: new Date(), admin: true };
//   ✗ TS2353: Object literal may only specify known properties — fresh literals are excess-checked
```
`?` makes absence a legal, *visible* state: reading the property yields `string | undefined`, so the compiler makes you handle the missing case. `readonly` is enforced on assignment (TS2540). And a fresh object literal is checked for properties the type does not know (TS2353) — a typo'd key in a literal is an error, not a silent extra.
🏷️ `#basics` `#objects`
### `interface` vs `type` — shapes vs aliases
```ts
// interface: object shapes. It can be reopened and merged,
// and classes `implements` it naturally.
interface Point { x: number }
interface Point { y: number } // declaration merging: Point now has x AND y
const p: Point = { x: 1, y: 2 };

// type: an alias for ANY type — unions, tuples, computed forms
// that interface cannot express.
type Id = string | number;
type Pair<T> = [T, T];
type Keys = keyof Point; // "x" | "y"
```
The working rule: `interface` for object shapes you might extend, merge or implement; `type` for everything else — unions, tuples, mapped and conditional results. Declaration merging (two `interface Point` blocks becoming one) is real and occasionally useful for augmenting library types; it is also why two same-named interfaces never conflict-error the way duplicate types do.
🏷️ `#basics` `#objects`
### Union & intersection — one-of vs all-of
```ts
type Status = "pending" | "paid" | "shipped"; // union: exactly one of these
let s: Status = "paid";

type Named = { name: string };
type Aged = { age: number };
type Person = Named & Aged; // intersection: all of these, at once
const person: Person = { name: "Ada", age: 36 };
```
A union `A | B` is a value that is one of the members — you may only use what *all* members share until you narrow it (next section). An intersection `A & B` is a value that is every member at once — object types compose with it, which is how mixins and cross-cutting fields (`& { id: string }`) are built.
🏷️ `#basics` `#must-know`
### Literal types & `as const` — from values to types
```ts
let changing = "north"; // string — widened, because a let can change
const fixed = "north";  // "north" — a literal type, because a const cannot

const dirs = ["north", "south"] as const;
// readonly ["north", "south"]; element type is the union below
type Dir = (typeof dirs)[number]; // "north" | "south"

const config = { mode: "prod", retries: 3 } as const;
// every property becomes readonly, with its literal type
```
A `let` widens `"north"` to `string` because the binding can be reassigned; a `const` keeps the literal. `as const` applies that recursively to a whole literal — arrays become readonly tuples, object properties become readonly literals — and `(typeof dirs)[number]` then extracts the element union. This is the standard way to keep one source of truth for a value list *and* its type.
🏷️ `#basics` `#must-know`
### Enums vs const objects — a runtime object vs a plain union
```ts
enum Color { Red, Green, Blue } // a real runtime object; values are 0, 1, 2
const c: Color = Color.Green;   // 1
const label = Color[1];         // "Green" — numeric enums map backwards too

// The zero-cost alternative: a const object + a union of its values.
const STATUS = { Open: "open", Closed: "closed" } as const;
type Status = (typeof STATUS)[keyof typeof STATUS]; // "open" | "closed"
const st: Status = STATUS.Open;
```
An enum gives you a namespace, a runtime object to iterate, and (for numeric enums) a reverse mapping — at the price of emitted JavaScript and one asymmetry, verified here in both directions: a bare literal that is not a member is refused (`const bad: Color = 99` fails with TS2322), but any value merely *typed* `number` walks straight in (`declare const n: number; const x: Color = n` compiles) — the checker trusts the `number` type, never the value. The const-object union emits nothing, its values are the plain strings that end up in your JSON anyway, and only those strings are legal — but there is no runtime list unless you keep the object around, which is exactly what the pattern does.
🏷️ `#basics` `#gotcha`

---

## 🧭 Narrowing & exhaustiveness

### Narrowing — `typeof`, `in`, `instanceof`
```ts
function formatId(id: string | number): string {
  if (typeof id === "string") return id.toUpperCase(); // string in here
  return id.toFixed(0);                                // number in here
}

type Cat = { meow: true };
type Dog = { bark: true };
function speak(pet: Cat | Dog): string {
  if ("meow" in pet) return "cat"; // `in` narrows by property presence
  return "dog";
}

function stamp(d: Date | string): number {
  if (d instanceof Date) return d.getTime(); // Date in here
  return Date.parse(d);
}
```
The compiler tracks control flow: inside each branch the union is reduced to the member the check proves. `typeof` covers primitives, `instanceof` covers classes, and `in` covers "has this property" — the one that works on plain object shapes where the other two cannot.
🏷️ `#narrowing` `#must-know`
### Discriminated unions — let one field decide the shape
```ts
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rect"; w: number; h: number };

function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.radius ** 2; // s is the circle variant here
    case "rect":   return s.w * s.h;               // and the rect variant here
  }
}
```
When every variant carries the same literal-typed tag (`kind`), checking the tag narrows the whole object — no casts, no optional fields that are "present only sometimes". This is the shape to model results, states and events with; the exhaustiveness entry below is its safety net.
🏷️ `#narrowing` `#must-know`
### Type predicates & assertion functions — teach the compiler your checks
```ts
function isString(x: unknown): x is string {
  return typeof x === "string";
}

function assertDefined<T>(x: T | undefined, label: string): asserts x is T {
  if (x === undefined) throw new Error(`${label} is undefined`);
}

const maybe: string | undefined = "hello";
if (isString(maybe)) {
  const shout = maybe.toUpperCase(); // string — the predicate narrowed it
}
assertDefined(maybe, "maybe");
const len = maybe.length; // string after the assertion — no re-check needed
```
A predicate (`x is string`) makes your own function a narrowing check the compiler believes — the contract is on you: if the function lies, every narrowed use downstream is a lie too. An assertion function goes further: code *after* the call is typed as if the check passed, because the function throws when it has not.
🏷️ `#narrowing`
### Exhaustive checks — make `never` stand guard
```ts
type Light = "red" | "yellow" | "green";
function action(l: Light): string {
  switch (l) {
    case "red":    return "stop";
    case "yellow": return "slow";
    case "green":  return "go";
    default:
      const _exhaustive: never = l; // a missing case makes THIS line the error
      return _exhaustive;
  }
}
```
In the `default` branch `l` has been narrowed to whatever the cases missed — with full coverage, that is `never`, and the assignment compiles. Verified the other direction: add `"blue"` to the union without a case, and this exact line fails with TS2322 because `"blue"` is not assignable to `never`. The union itself becomes the checklist; extending it breaks the build at every unhandled switch.
🏷️ `#narrowing` `#must-know`

---

## 🏗️ Generics & type algebra

### Generics — functions, constraints, defaults
```ts
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}
const n = first([1, 2, 3]);   // number | undefined
const s = first(["a", "b"]); // string | undefined

// Constraint: T must have a length. (A default type argument, T = string,
// would apply when nothing can be inferred.)
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}
const w = longest("ada", "grace"); // "ada" | "grace" — NOT string: T is inferred
// from both arguments, and literals inferring a type parameter do not widen.
const wide: string = longest("ada", "grace"); // widen it yourself when you want string
```
`T` is inferred from the arguments and flows to the return type — `first` on numbers returns `number | undefined`, not `any`. A constraint (`T extends { length: number }`) is the price of using a property on a generic value: it promises every `T` has one. Two inference facts worth the space, both proven by assertion: `first` returns `T | undefined`, not `T` (empty arrays are real, and the honest signature says so); and `longest("ada", "grace")` returns the literal union `"ada" | "grace"`, not `string` — literals that infer a type parameter keep their literal types, so widen explicitly when the wider type is what you mean.
🏷️ `#generics` `#must-know`
### `keyof` & `typeof` — lift a value into a type
```ts
const defaults = { host: "localhost", port: 8080, debug: false };
type Defaults = typeof defaults;  // a value's type, lifted into type land
type DefaultKey = keyof Defaults; // "host" | "port" | "debug"

function get<K extends keyof Defaults>(key: K): Defaults[K] {
  return defaults[key];
}
const port = get("port"); // number — not string | number | boolean
```
`typeof` (in type position) reads a value's type; `keyof` turns an object type into the union of its keys. Together they build accessors whose return type follows the key: `get("port")` is `number` because `K` is pinned to `"port"` and the return is `Defaults[K]` — the indexed-access entry next door, doing work.
🏷️ `#generics` `#type-algebra`
### Indexed access types — reach into a shape
```ts
interface ApiResponse {
  user: { id: number; name: string; tags: string[] };
  status: number;
}
type User = ApiResponse["user"];         // { id: number; name: string; tags: string[] }
type Tags = ApiResponse["user"]["tags"]; // string[]
type AnyField = ApiResponse[keyof ApiResponse]; // union of all field types
```
`T[K]` looks a property type up instead of restating it, so derived types track the source: rename or retype `tags` in `ApiResponse` and `Tags` follows. Indexing with a union (`keyof ApiResponse`) yields the union of all the field types — the building block under mapped types and most library generics.
🏷️ `#type-algebra`
### Mapped types — rebuild a shape key by key
```ts
interface Account { id: number; balance: number }

// Build a new shape by walking the keys of an old one:
type Nullable<T> = { [K in keyof T]: T[K] | null };
type MaybeAccount = Nullable<Account>; // { id: number | null; balance: number | null }

// Key modifiers work too: -readonly / -? strip them, bare + adds them.
type Mutable<T> = { -readonly [K in keyof T]: T[K] };
```
`{ [K in keyof T]: ... }` iterates the keys and computes each property's new type from the old one (`T[K]`, the indexed access above). The `-` modifiers remove `readonly`/`?` instead of adding them. `Partial`, `Readonly` and friends in the utility section are exactly this, shipped in the standard library.
🏷️ `#type-algebra`
### Conditional types & `infer` — if/else for types
```ts
type ElementOf<T> = T extends readonly (infer U)[] ? U : T;
type A = ElementOf<string[]>; // string
type B = ElementOf<number>;   // number — not an array, so it falls through

type IsString<T> = T extends string ? "yes" : "no";
type C = IsString<"hi">; // "yes"
type D = IsString<42>;   // "no"
```
`T extends X ? A : B` branches on assignability. `infer U` declares a placeholder the compiler fills by pattern-matching — here, "the element type, whatever it is". All four results above were proven with type-identity assertions, not eyeballed: `ElementOf<string[]>` is `string`, and a non-array falls through unchanged.
🏷️ `#type-algebra`
### Template literal types — string patterns as types
```ts
type Route = `/users/${number}` | `/posts/${number}`;
const r: Route = "/users/42"; // ok
// const bad: Route = "/users/abc"; // ✗ TS2322: Type '"/users/abc"' is not assignable to type 'Route'

type Verb = "get" | "post";
type HandlerName = `on${Capitalize<Verb>}`; // "onGet" | "onPost"
```
A template literal type is a pattern strings must match, with holes filled by other types — including unions, which distribute: `on${Capitalize<Verb>}` produces one literal per verb. The failure above is real (TS2322, reproduced): `"/users/abc"` matches no pattern, because `abc` is not a `number`.
🏷️ `#type-algebra`

---

## 🛠️ Operators & utility types

### `satisfies` — check the shape, keep the literals
```ts
const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
} satisfies Record<string, string | number[]>;
// satisfies CHECKS the shape without widening it: palette.red stays
// number[] and palette.green stays string, so both uses below check.
// (Annotating `: Record<string, string | number[]>` instead would widen
// both properties to string | number[] — and green.toUpperCase would fail.)
const channel = palette.red[0];          // number
const hex = palette.green.toUpperCase(); // string method, available
```
An annotation *replaces* the inferred type with the wider one; `satisfies` only *validates* against it and keeps the precise inferred type. That is the whole difference, and it is the difference between `palette.green.toUpperCase()` compiling and not.
🏷️ `#operators` `#must-know`
### Utility types I — reshape an object type
```ts
interface Todo { id: number; title: string; done: boolean }
type TodoPatch = Partial<Todo>;            // every property optional — for updates
type TodoFull = Required<TodoPatch>;       // every property required again
type TodoView = Pick<Todo, "id" | "title">; // keep only these
type TodoNoId = Omit<Todo, "id">;           // drop only these
type FrozenTodo = Readonly<Todo>;          // every property readonly
const byId: Record<number, Todo> = {};     // keys of one type, values of another
```
The everyday six: `Partial`/`Required` flip optionality, `Readonly` flips mutability, `Pick`/`Omit` select keys by name, `Record` builds a dictionary type from a key type and a value type. Each result above was proven by type-identity assertion — `TodoPatch` is exactly `{ id?: number; title?: string; done?: boolean }`, no more, no less.
🏷️ `#utility-types` `#must-know`
### Utility types II — read types off functions
```ts
function fetchUser(id: number): Promise<{ name: string }> {
  return Promise.resolve({ name: "Ada" });
}
type FetchResult = Awaited<ReturnType<typeof fetchUser>>; // { name: string }
type FetchArgs = Parameters<typeof fetchUser>;            // [id: number]
```
`ReturnType` extracts what a function returns, `Parameters` its argument tuple, and `Awaited` unwraps a promise (recursively). Chained, they let a wrapper be typed entirely from the function it wraps — change `fetchUser`'s signature and every derived type follows, which is the standard trick behind typed API clients.
🏷️ `#utility-types`

---

## 🔐 Trust boundaries

### `unknown` vs `any` vs `never` — three very different "nothing"s
```ts
let anything: any = JSON.parse("{}");
anything.noCheck.atAll(); // any: the compiler looks away — runtime's problem

let mystery: unknown = JSON.parse("{}");
// mystery.foo; // ✗ TS18046: 'mystery' is of type 'unknown'
const isObj = typeof mystery === "object"; // unknown: narrow first, then use

function fail(msg: string): never { throw new Error(msg); } // never returns
```
`any` opts out of checking entirely and infects everything it touches. `unknown` is the honest top type: anything may be assigned to it, and *nothing* may be done with it until a check narrows it (TS18046 enforces the pause). `never` is the empty type — the return of functions that cannot return, and the residue exhaustiveness checks rely on.
🏷️ `#trust` `#must-know`
### Branded types — stop swapping same-shaped IDs
```ts
type UserId = string & { readonly __brand: "UserId" };
type OrderId = string & { readonly __brand: "OrderId" };

function makeUserId(raw: string): UserId {
  if (raw.length === 0) throw new Error("empty id");
  return raw as UserId; // the one cast that is earned: right after validation
}
function loadUser(id: UserId): string { return `user ${id}`; }

const uid = makeUserId("u-1");
const ok = loadUser(uid);
// loadUser("u-1"); // ✗ TS2345: a plain string is not a UserId — that is the point
```
Two IDs can both be strings and still be different things. Intersecting with a phantom brand property makes them incompatible types with zero runtime cost — the brand exists only in the checker. Passing a raw string, or an `OrderId`, to `loadUser` fails (TS2345, reproduced); the only way in is the validating constructor, which is where the cast belongs.
🏷️ `#trust`
### Guard the payload — validate `unknown`, don't cast it
```ts
interface Payload { userId: number; title: string }
function isPayload(x: unknown): x is Payload {
  if (typeof x !== "object" || x === null) return false;
  const o = x as Record<string, unknown>;
  return typeof o.userId === "number" && typeof o.title === "string";
}
const raw: unknown = JSON.parse('{"userId":7,"title":"hi"}');
if (isPayload(raw)) {
  const title = raw.title; // Payload here — validated, not cast-and-pray
}
```
`JSON.parse` returns `any`, which is how unvalidated data leaks into typed code — including code an AI wrote for you. The discipline: name it `unknown` at the boundary, check every field you rely on inside a predicate, and let the narrowed type be earned by the checks. The one cast inside (`as Record<...>`) only widens to "some object" so the fields can be inspected; each field is still verified before the predicate says yes.
🏷️ `#trust` `#must-know`
### `as` and `!` — assertions that assert nothing
```ts
const raw: unknown = "42";
// `as` tells the compiler "trust me" — it performs NO runtime conversion.
const n = raw as string;              // fine: a string really is the type here
const viaUnknown = raw as unknown as number; // compiles — and is a lie at runtime
// const bad = ("42" as number); // ✗ TS2352: direct casts between unrelated types are refused

function findOrBust(xs: string[], target: string): string {
  const hit = xs.find(x => x === target)!; // `!` = "I promise it exists" — unchecked
  return hit;
}
```
Both operators silence the checker without checking anything: the emitted JavaScript is identical with or without them. The compiler does refuse *direct* casts between unrelated types (TS2352, reproduced) — but routing through `unknown` bypasses that too, and the runtime proof is above: `viaUnknown` is typed `number` and holds the string `"42"` when run. Use assertions at validated boundaries (the branded-type constructor); everywhere else, narrow.
🏷️ `#trust` `#gotcha`

---

## 📦 Classes, modules & the compiler

### Classes — modifiers, parameter properties, `implements`
```ts
interface Repository { save(data: string): void }

class MemoryRepo implements Repository {
  private items: string[] = [];                 // visible only inside this class
  constructor(private readonly name: string) {} // parameter property: declares + assigns
  save(data: string): void { this.items.push(data); }
  get size(): number { return this.items.length; }
}
const repo = new MemoryRepo("cache");
repo.save("x");
```
`implements` checks the class against the interface at compile time. A constructor parameter with a modifier is a *parameter property* — declaration and assignment in one stroke. And `private` is a compile-time boundary: reaching for `repo.items` from outside is TS2341 (reproduced). It is not a runtime lock — the field exists in the emitted JS — so treat it as architecture, not security.
🏷️ `#classes`
### Modules — `import type` for type-only imports
```ts
// ── types.ts
export interface Point { x: number; y: number }
export const ORIGIN: Point = { x: 0, y: 0 };
// ── main.ts
import type { Point } from "./types"; // types only — erased from the emitted JS
import { ORIGIN } from "./types";    // a real value import

const p: Point = { x: 1, y: 2 };
const sum = p.x + ORIGIN.y; // 1
```
`import type` states "nothing here exists at runtime", so the import is guaranteed erased — which also makes it the safe form under `verbatimModuleSyntax`, where a plain import of a type can survive into the JS and fail. The mirror form, `export type { Point }`, does the same for re-exports.
🏷️ `#modules`
### Declaration files — types for code you don't control
```ts
// ── globals.d.ts
// Describes code that exists only as JavaScript (or a host global) —
// declarations carry types and signatures, never implementations.
declare const APP_VERSION: string;
declare function trackEvent(name: string, props?: Record<string, unknown>): void;
// ── main.ts
const v: string = APP_VERSION; // checked against the declaration
trackEvent("login", { method: "oauth" });
```
A `.d.ts` file is a contract with no implementation: it lets the checker verify your calls against a plain-JS library or a host-provided global. This entry is compile-verified only, on purpose — there is no implementation to run; the declaration *is* the deliverable, and a wrong one is worse than none because the compiler will believe it.
🏷️ `#modules`
### tsconfig strict — the two flags that change everyday code
```ts
// With strictNullChecks + noUncheckedIndexedAccess ON (the strict defaults
// plus the index flag), the compiler refuses two everyday shortcuts:
//   let s: string = null;
//     ✗ TS2322: Type 'null' is not assignable to type 'string'
//   return xs[i];  // where string is promised
//     ✗ TS2322: Type 'string | undefined' is not assignable to type 'string'
// The honest version of the same function says so in its signature:
function middle(xs: string[]): string | undefined {
  return xs[Math.floor(xs.length / 2)]; // indexing may miss — the type admits it
}
```
Both refusals were reproduced under the flags — and the same code compiles with them off, which is the point: `strictNullChecks` makes `null`/`undefined` real types that must be declared to be allowed, and `noUncheckedIndexedAccess` makes every index read `T | undefined`, because arrays do have holes and indices do miss. `"strict": true` turns on the first (and eight siblings); the second is separate and worth adding.
🏷️ `#compiler` `#must-know`
### Async functions & `Promise` typing
```ts
interface User { id: number; name: string }
async function fetchUser(id: number): Promise<User> {
  return { id, name: "Ada" }; // the plain return value is wrapped in a Promise
}
async function main(): Promise<string> {
  const user = await fetchUser(1); // await unwraps: user is User, not Promise<User>
  const [a, b] = await Promise.all([fetchUser(1), fetchUser(2)]); // both User
  return `${user.name}/${a.id}/${b.id}`;
}
```
An `async` function's declared return is always a `Promise<T>` even though you `return` a plain `T` — the wrapping is the function's job. `await` unwraps exactly one layer, and `Promise.all` preserves the tuple of unwrapped types. Verified at runtime as well as by the checker: this `main()` resolves to `"Ada/1/2"` when run.
🏷️ `#async`
### Reading a tsc error — decode it right to left
```ts
function double(n: number): number { return n * 2; }
const ok = double(21);
// double("21");
// ✗ error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
// Read it right to left: the TARGET (parameter of type 'number') refuses
// the SOURCE (argument of type 'string'). The code after "TS" names the
// error class — 2345 is always an assignability failure at a call site.
```
Nearly every tsc error is an assignability story: something of one type was offered where another was required. The message names the source first and the target last, which is why reading right-to-left — "what was required, what did I hand it" — finds the culprit faster. The quoted error above is the compiler's actual output for the commented call, reproduced verbatim.
🏷️ `#compiler` `#must-know`

---

## 🧭 TypeScript vs plain JavaScript — the honest division of labor

| The job | Reach for |
|---|---|
| A codebase that will be refactored, shared, or fed to an AI assistant | TypeScript — the checker is the contract every editor (and model) reads |
| Types as documentation that cannot drift from the code | TypeScript — annotations are verified, comments are not |
| A throwaway script, a one-off data munging run | Plain JavaScript (or TS with loose settings) — the ceremony is not free |
| A library whose consumers are JS-only | Either — but ship `.d.ts` declarations so TS users get the contract |
| Runtime validation of outside data | Neither alone — types are erased; pair TS with a guard (entry: payload) or a validator library |

TypeScript's territory is *compile-time* truth: it proves shapes, exhaustiveness and contracts before the code runs, and it is silent about everything at runtime. That is why the boundary entries in this sheet exist — the type system's word ends exactly where unvalidated data begins.

---

## ⚠️ Implementation notes

- Verified with **TypeScript 5.9.3** (`typescript@5` from npm), Node 24: every snippet compiled with `tsc --strict --noEmit`; entries claiming a runtime result were also compiled and executed under Node, and the outputs in the prose are the outputs observed.
- Every quoted error (TS18046, TS2322, TS2339, TS2341, TS2345, TS2352, TS2353, TS2540) was reproduced from a minimal file before being written into a comment; the control cases matter as much: a `number`-typed value assigned to a numeric enum, and the strict-flags entry's code with the flags off, both compile — and the sheet says so.
- `noUncheckedIndexedAccess` is not part of `"strict": true` — it is a separate flag, and the entry on strict says which is which.
- `satisfies` needs TypeScript 4.9+; template literal types 4.1+; `Awaited` 4.5+. Everything else here works on any TypeScript 5.x with room to spare.

## Contributing

Found an error, or a case worth adding? Open an issue or a PR. Before submitting a snippet, please actually compile it with `tsc --strict` and note your `tsc --version` — this sheet only prints what the compiler has accepted (or, for the quoted errors, rejected on cue).

## License

MIT © 2026 Guangyi Zhao
