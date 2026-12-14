When editing/reviewing Rust source code, please be aware of the following coding style guidelines.
Please use subagents to parallelize file reading or code processing.

# Linting

Please run the following command in the root directory to make sure all linters are passed (and
fix the errors if necessary):

```bash
task lint:fix-rust
```

For clippy errors, please try to fix it instead of disabling the check by adding
`#[allow(clippy::...)]` to the code. If you need to disable a check, please ask before doing so.

# Using `unwrap`

Do not use `unwrap` in the code, even in the tests. Use `expect` instead, with a descriptive error
message. For example:

```rust
// Bad
let result = some_function().unwrap();

// Good
let result = some_function().expect("this is the error");
```

# Docstrings

The purpose of the docstring is to give a high-level explanation of what the code does (driven by
inputs/outputs). It is not designed to explain the details of the code. For example, the mod level
docstring should not go into details about the symbols inside the mod; similarly, the function
docstrings should not include implementation details.

On exceptions, the docstrings may include important implementation details to the users. This is a
case-by-case decision and should be carefully reviewed. By default, please assume all docstrings are
high-level.

## Mod level docstrings

Each mod should have a high-level description docstring on the top.

## Symbol level docstrings

You should add docstrings for every function with the following format:

```
/// The short description of what this function does.
///
/// Long description, if the function is complicated.
///
/// # Type Parameters
///
/// * `T` - The first type parameter, if any (with explanation of the type parameter).
/// * `U` - The second type parameter, if any (with explanation of the type parameter).
/// * ...
///
/// # Returns
///
/// The return value. This section can be omitted if the function doesn't return anything, or if
/// it returns `()`. Add "on success" in the end if the function returns a result.
///
/// # Errors
///
/// ## Returned directly
///
/// * [`Error::Variant1`] if <condition>.
/// * [`Error::Variant2`] if:
///   * <the first condition>; or
///   * <the second condition>.
/// * [`OtherError::Variant`], as [`Error`], if <condition>.
/// * [`Error`] returned from `build_error` if <condition>.
///
/// ## Forwarded from calls
///
/// * [`func`]'s errors.
/// * [`Type::method`]'s errors, as [`Error::Variant3`].
///
/// ## Forwarded from values
///
/// * <The value>'s errors.
///
/// # Panics
///
/// The situation where this function panics.
```

You should always use [`symbol`] when referring to a valid symbol in the code.

The `# Errors` section has up to three subsections, in this order. Leave out a subsection that has
nothing to list:

* `## Returned directly`: one bullet per error that the function builds itself,
  ``* [`E::V`] if ..``. Name the error by its outermost constructor, such as ``[`Error::Db`]`` for
  `Err(Error::Db(DbError::Locked))`. List several conditions of one error as sub-bullets.
  * Add ``, as [`E`]`` only when the error is explicitly converted, with `.into()`, `From::from` or
    `Box::new`. The target is the function's error type or one of its variants. A conversion
    through `?` takes no `as`.
  * When a callable parameter or a function declared in another file builds the error, name the
    error's type and the builder: ``* [`Error`] returned from `not_found` if ..`` for a parameter,
    as a code span, and ``* [`Error`] returned from [`errors::not_found`] if ..`` for a function, as
    a link.
* `## Forwarded from calls`: one bullet per function whose errors the function returns, through
  `?`, a tail call or a `return`: ``* [`f`]'s errors.`` Qualify a method with its type, such as
  ``[`Store::insert`]`` for `self.store.insert(..)`, and write a callable parameter as a code span,
  such as ``* `read`'s errors.``
  * Add ``, as [`E::V`]`` only when every forward of that function maps its errors into exactly one
    target, such as `.map_err(Error::Io)`. A function forwarded both unmapped and mapped, or mapped
    into more than one target, takes no `as`.
  * List the bullets without `as` before the bullets with `as`.
* `## Forwarded from values`: the errors of values that the linter can't attribute to a call, such
  as `res?` on a variable or a parameter. Confirm each such statement with
  `// yscope-linter: allow(errors-doc-opaque): <reason>`, and describe its errors here.

In an `anyhow` function, no bullet takes an `as` clause. ``[`anyhow::Error`] if ..`` documents the
errors that the function builds with `bail!`, `ensure!` or `anyhow!`, and a call under
`.context(..)` still needs its `Forwarded from calls` bullet.

Rules of thumb:

* Write each section from the function's body. Keep an existing condition when it's still right.
* Free text after a bullet isn't checked. Use it for what the format can't say, such as the
  variants that a mapper picks between, the `None` case of an `Option` under `.context(..)`, or a
  `#[from]` conversion through `?`:
  ``* [`Store::insert`]'s errors, which become [`Error::Db`] through `#[from]`.`` It must not start
  with `, as [` or `returned from`, which are read as clauses.
* Pass a fn path, such as `XClient::new`, instead of a closure that only forwards its arguments,
  such as `|channel| XClient::new(channel)`.
* Declare a closure's return type, such as `|| -> HookContext { HookContext::job(job_id) }`, when
  the linter can't tell whether the closure can fail.
* A statement-level `// yscope-linter: allow(errors-doc): <reason>` is a last resort, for code that
  the linter misreads, such as a call that replaces the errors of the closure it's given. The
  reason says why.
* A function that can't fail (no return type, `()` or `!`) has no `# Errors` section.

`yscope-linter`'s `errors-doc` and `errors-doc-opaque` rules are the source of truth: run
`cargo yscope-linter` and follow its messages. See:

* [`errors-doc`](https://github.com/y-scope/yscope-linter/blob/main/docs/rules/errors-doc.md)
* [`errors-doc-opaque`](https://github.com/y-scope/yscope-linter/blob/main/docs/rules/errors-doc-opaque.md)
* [Suppression comments](https://github.com/y-scope/yscope-linter/blob/main/docs/suppression.md)

Examples:

## Example 1: No return value, multiple possible errors.

```
    /// Creates a new S3 ingestion job instance and adds it to the job table with key prefix
    /// conflict detection.
    ///
    /// When multiple ingestion jobs run in parallel, this function ensures that key prefixes do not
    /// conflict with each other, preventing duplicate object ingestion.
    ///
    /// A conflict is detected when all the following conditions are met:
    ///
    /// * The regions of an existing job and the new job are identical, and
    /// * The bucket names of an existing job and the new job are identical, and
    /// * The datasets of an existing job and the new job are identical, and
    /// * The key prefixes are not mutually prefix-free (i.e., one is a prefix of the other).
    ///
    /// # Errors
    ///
    /// ## Returned directly
    ///
    /// * [`Error::InternalError`] if a job ID collision is detected (which is unlikely in
    ///   practice).
    /// * [`Error::PrefixConflict`] if the given key prefix conflicts with an existing job's prefix.
    ///
    /// ## Forwarded from calls
    ///
    /// * [`ValidatedSqsListenerConfig::validate_and_create`]'s errors.
    /// * [`ClpIngestionState::start`]'s errors.
    async fn create_s3_ingestion_job_instance(
        &self,
        ingestion_job_context: ClpIngestionJobContext,
    ) -> Result<(), Error>
```

## Example 2: With `Returns` section and `Panics` section.

```
    /// Factory function.
    ///
    /// Creates a new ingestion job manager from the given CLP configuration and credentials.
    ///
    /// # Returns
    ///
    /// A newly created ingestion job manager on success.
    ///
    /// # Errors
    ///
    /// ## Returned directly
    ///
    /// * [`anyhow::Error`] if the logs input type in the CLP configuration is unsupported.
    ///
    /// ## Forwarded from calls
    ///
    /// * [`ClpDbIngestionConnector::connect`]'s errors.
    ///
    /// # Panics
    ///
    /// Panics if `clp_config.log_ingestor` is `None`.
    pub async fn from_config(
        clp_config: ClpConfig,
        clp_credentials: ClpCredentials,
    ) -> anyhow::Result<Self>
```

Note: You don't need a docstring for the following situations:

* The function is simple enough, for example, a getter or a setter.
* The function is an implementation of a trait function, and the trait function already has a
  docstring.
* The struct member is private.

Additional docstring rules:

* Only add a `# Parameters` section in **trait declarations**. Do not add it to trait
  implementations or regular functions -- the parameter names and types should be self-documenting.
* Always leave a **blank line** before a docstring block comment (i.e., before `///`).
* A `Forwarded from calls` bullet must name the **exact function** being forwarded. For example,
  use ``* [`sqlx::query::Query::fetch_optional`]'s errors.``, not a generic `* sqlx errors.`. Be
  careful to use the correct function name.
* When error variants are removed or code paths that produce certain errors are deleted, **remove the
  dead error enum variants** as well.
* Document in `# Panics` only the panics that the function itself raises, e.g., with an `expect`,
  `panic!`, or `assert!` in its own body. Don't document a panic that only a callee may raise:
  unlike errors, panics aren't forwarded, so never write `Panics if [`func`] panics.`
* Document a tuple return value as a bulleted list of its elements, in order, not as a
  `(name, name)` pattern:

  ```rust
  /// # Returns
  ///
  /// A tuple containing:
  ///
  /// * The task graph.
  /// * The job inputs.
  /// * The compressed serializations.
  pub fn into_parts(self) -> (TaskGraph, TaskGraphInput, ValidatedCompressedJobSubmission)
  ```

# Comments

Do not add visual guide / section-header comments in code, for example
`// -- A minimal hand-written Task impl --`. Comments should explain *why* the code does something,
not act as visual dividers or restate what the code structure already makes clear.

# Symbol ordering

We should use the following symbol ordering rules:

* List by visibility in the order of `pub`, `pub(crate)`, `pub(super)`, `pub(in path)`, private.
* Inside each visibility group:
  * `const` variables/members -> `static` variables/members -> normal variables/members.
  * `struct/enum` followed by their `impl` blocks:
    * `impl` block for itself comes first.
    * `impl` block for internal traits comes second.
    * `impl` block for external traits comes third.
  * Functions.

Note: Inside each `impl` block, public functions should be listed before private functions.

# Error messages

* For error messages inside an error enum, an `expect`, or `panic`, the error message should not
  capitalize the first letter, and it should not end with a period.
* In a log message (e.g., in `tracing`), the error message should start with a capitalized letter,
  and end with a period.

# Log field formatting

In `tracing` macros, the `?` (Debug) and `%` (Display) sigils are separated from the value they
apply to by a single space:

```rust
// Good
tracing::warn!(
    em_id = ? em_id,
    error = % error,
    "Failed to notify scheduler shutdown."
);

// Bad: no space between the sigil and the value
tracing::warn!(
    em_id = ?em_id,
    error = %error,
    "Failed to notify scheduler shutdown."
);
```

# Naming

## Trait names

We name trait as a type, for example, `Cache` instead of `CacheTrait` or `CacheType`.

## Generic type parameter names

We use long descriptive names for generic type parameters, instead of single letters.

* For lifetime parameters, we use `'lifetime_name`, for example, `'cache_lifetime`. Short single-letter
  lifetimes like `'r` and `'q` are acceptable when their meaning is clear from context (e.g., sqlx
  trait impls).
* For type parameters, we use `UpperCamelCase` names, for example, `CacheType`, `Db`. Do **not** use
  all-caps like `DB` -- use `Db` instead.
  * We prefer to put type constraints in the type parameter, for example, `CacheType: Cache` instead
    of `CacheType` with a `where CacheType: Cache` clause.

## Rename a function once its behaviour narrows

When a function stops branching -- a get-or-create that becomes a create, a fallible call that
becomes infallible -- the old name describes behaviour it no longer has. Rename it to state the
single thing it now does, for example `activate_group` -> `create_and_activate_group`.

# API design

* A function whose first parameter is `&T` or `&mut T` belongs on `T` as a method. A free function
  taking a type as its first argument is a method written in the wrong place.
  * This doesn't apply when `T` is a generic type parameter bounded by a trait (e.g., `&ClpDbType`
    with `ClpDbType: DatasetLookup`), or `&impl Trait` / `&dyn Trait`. The only method form is a
    provided method on the trait, which an implementor can override, so the trait can't guarantee
    the behaviour the function promises. Keep it a free function that's generic over the trait.
* Constructors are associated functions on the type they construct, including variant constructors:
  `Fixture::new_special()` rather than a free `new_special_fixture()`.
* Do not take a parameter that can be derived from state the receiver already holds. A count, a
  length, or an index range the callee can read for itself is an argument that can disagree with
  reality.
* Use named fields over positional tuples for state that carries meaning, and return keyed
  collections rather than positional ones. A tuple, or a `Vec` indexed by position, encodes
  assumptions -- ordering, density, known length -- that the surrounding code does not guarantee,
  and forces every call site to remember what each position means. Prefer
  `HashMap<ResourceGroupId, usize>` over a `Vec<usize>` whose index is implicitly a resource group.
* Don't define tuple structs, including single-field newtypes. Give every field a name, after its
  type:

  ```rust
  // Good
  pub struct ValidatedCompressedJobSubmission {
      compressed_job_submission: CompressedJobSubmission,
  }

  // Bad: tuple struct
  pub struct ValidatedCompressedJobSubmission(CompressedJobSubmission);
  ```

## Assert preconditions instead of tolerating them

A branch that quietly handles a state the caller should never produce hides misuse. Replace it with
an assertion so that the misuse is loud.

Check every call site before doing so: a tolerated branch is sometimes load-bearing somewhere else,
and finding out which is the point of the exercise. If the branch is dead everywhere, the assertion
documents an invariant; if it is live, the tolerance was the feature.

# Dependencies

Dependencies are specified inside `Cargo.toml` with the requirements:

* The version requirement must be given to the exact patch version, for example, `1.2.3` instead of
  `^1.2` or `~1.2`.
* The dependencies must be sorted alphabetically by the package name.
* Remove unused dependencies. Do not leave stale entries in `Cargo.toml`.

# Enum vs Trait Objects

Prefer enum dispatch over trait objects (`Box<dyn Trait>`) when all variant types are known at compile
time:

```rust
// Preferred: all types known at compile time
enum IngestionJob {
    SqsListener(SqsListener),
    S3Scanner(S3Scanner),
}

// Avoid: unnecessary dynamic dispatch
Box<dyn IngestionJob>
```

Reasons:

* More compact memory layout.
* Enforces explicit handling for all variants (no missing match arms).
* No virtual function overhead.
* Follows the same philosophy as C++ `std::variant` over inheritance.

Only use trait objects when the set of types is truly dynamic or unknown at compile time.

# Ownership and Efficiency

## Pass ownership instead of borrowing when the callee needs owned data

If a function receives a reference but then clones or reconstructs an owned value from it, pass
ownership directly:

```rust
// Bad: callee reconstructs a Vec from the reference
fn submit(ids: &[u64]) {
    let owned = ids.to_vec(); // unnecessary copy
    ...
}

// Good: pass ownership down the call chain
fn submit(ids: Vec<u64>) {
    ...
}
```

## Take ownership when the value mustn't be used afterwards

If calling a method ends the value's useful life -- it finishes, commits, cancels, disarms, sends or
converts the value -- take `self` by value instead of `&mut self`. The compiler then rejects any use
afterwards, including a second call, so the method doesn't need a runtime check or a flag for "has
this already happened?", and its docs don't need to say "only call this once".

```rust
// Bad: `&mut self` lets the caller disarm and then request, or request twice, so the type has to
// track and tolerate it at run time.
impl CancellationGuard {
    fn disarm(&mut self) { ... }
    fn request(&mut self) { ... }
}

// Good: each consumes the guard; a second call doesn't compile.
impl CancellationGuard {
    fn disarm(mut self) { ... }
    async fn cancel(mut self) { ... }
}
```

* **Keep the state the `Drop` impl needs in an `Option`**, and `take()` it in the consuming method.
  Rust doesn't let you move a field out of a type that implements `Drop`, and the `Drop` impl still
  runs when the consuming method returns, so it must find nothing left to do. The `Option` is an
  implementation detail: it never appears in the type's API.
* **Don't use `std::mem::forget(self)` to skip `Drop`.** It leaks every field, including the `Arc`s,
  connections and futures they own. Use it only for a value that owns nothing, and prefer the
  `Option` even then. `ManuallyDrop` needs `unsafe` to get the field out; don't reach for it to
  avoid an `Option`.
* **Prefer an `async fn` taking `self` to spawning from a `&mut self` method** when the caller is
  already async: await the work directly, and keep spawning for `Drop`, which can't await.
* **The same applies to builders and handles** whose terminal method (`build`, `finish`, `commit`,
  `into_*`) leaves nothing useful behind.

## Use `&str` for read-only string access

When a function only needs to read a string value (e.g., checking prefixes, logging), accept `&str`
rather than `&String` or `&NonEmptyString`.

## Use `u64` for sizes that may exceed 32-bit

Prefer `u64` over `usize` for sizes that may exceed the 32-bit range (e.g., S3 object sizes,
accumulated buffer sizes), since `usize` is platform-dependent. For size config variables, use
`xxx_size` without a `_bytes` suffix -- the unit always defaults to bytes.

## Prefer `u64` seconds over `Duration` for time config

When a function only needs whole-second precision (e.g., DB expiry thresholds), accept `u64` directly
(e.g., `expire_after_sec: u64`) rather than `Duration`. This avoids sub-second precision loss from
`Duration::as_secs()` and makes the API simpler.

# Type Aliases for External Types

Create `pub type` aliases for external types used across the codebase instead of using raw types
directly. This centralizes the dependency and improves readability:

```rust
// Good: alias in the ID module
pub type UuidBytes = uuid::Bytes;

// Bad: raw [u8; 16] scattered everywhere
fn get_bytes(&self) -> &[u8; 16] { ... }
```

# Prefer Booleans Over Small Enum Subsets

When a function only needs to express a binary choice (e.g., whether a cleanup or commit task
exists), use a `bool` parameter instead of creating a mirror enum of state subsets:

```rust
// Good: simple boolean parameter
async fn cancel(&self, job_id: JobId, has_cleanup_task: bool) -> Result<(), DbError>;

// Bad: unnecessary enum that mirrors a subset of states
enum CancelTarget { CleanupReady, Cancelled }
async fn cancel(&self, job_id: JobId, target: CancelTarget) -> Result<(), DbError>;
```

Only introduce an enum when there are three or more meaningful variants.

# Binary Serialization

For binary data stored in databases (e.g., job inputs/outputs, task payloads), use **msgpack**
(`rmp-serde`) instead of JSON serialization. Reasons:

* Msgpack produces compact binary output, which is more efficient for storage.
* Rust's `String` enforces UTF-8 encoding, so serializing arbitrary bytes into a JSON string is
  unsafe -- byte sequences that are not valid UTF-8 will be corrupted or rejected.

When storing binary data in SQL databases, use binary column types (`VARBINARY`, `BLOB`, `LONGBLOB`)
instead of text types (`VARCHAR`, `TEXT`, `LONGTEXT`).

# Deferred APIs

When an API's design depends on components not yet implemented (e.g., cache-layer interactions),
mark it with `todo!("not implemented")` rather than providing a partial implementation that will
need redesign:

```rust
async fn delete(&self, resource_group_id: ResourceGroupId) -> Result<(), DbError> {
    todo!("not implemented -- requires cache-layer coordination")
}
```

# Type-Level Validation

Use newtype wrappers to enforce invariants at the type level rather than relying on runtime
validation:

* Use `NonEmptyString` for config fields that must not be empty.
* Wrap validated configs in dedicated types and pass them through the call chain, so downstream code
  can trust the invariants without re-validating.

```rust
// Good: validation at type level
pub struct ValidatedSqsListenerConfig { /* ... */ }

impl ValidatedSqsListenerConfig {
    pub fn validate_and_create(raw: SqsListenerConfig) -> Result<Self, Error> { /* ... */ }
}
```

# Mirroring Python Types

When Rust types mirror existing Python definitions in the codebase:

* Document the Python source in a doc comment.
* Add a note if the type is partially defined (unused fields omitted).
* Defaults must be kept in sync.

```rust
/// Mirror of `job_orchestration.scheduler.constants.QueryJobStatus`. Must be kept in sync.
///
/// # NOTE
///
/// * This type is partially defined: unused fields are omitted and discarded through
///   deserialization.
/// * The default values must be kept in sync with the Python definition.
#[derive(Debug, Serialize, Deserialize)]
pub struct SomeConfig {
    // ...
}
```

# Testing

## What deserves a unit test

Test the logic the code owns, not behavior that the compiler, `serde`, or a third-party library
already guarantees.

* **Don't test derived or declarative behavior.** A test that only re-checks what a derive or an
  attribute declares adds no coverage and just repeats the literal from the code. For example:
  * field names and round-trips of a `#[derive(Serialize, Deserialize)]` type;
  * `#[serde(rename = ...)]` / `#[serde(tag = ...)]` strings, and an unknown tag being rejected;
  * a required field being rejected when it's missing;
  * `skip_serializing_if`, `default`, and similar attributes doing what serde documents.

  If an attribute exists for a non-obvious reason (e.g., an external consumer rejects `null`),
  explain it with a short *why* comment on the attribute instead of a test.
* **Don't test third-party behavior.** For example, don't test that the AWS SDK's profile provider
  reads a credentials file. Test only the decision the code makes before handing off to the
  library.
* **Do test hand-written logic:** validation rules, hand-written conversions (`From`/`TryFrom`
  impls that map fields), selection logic (which `match` arm produces what), and hand-written serde
  behavior (`try_from`/`with` adapters, custom `Deserialize` impls).
* **Test a behavior once, where it's defined.** If a type owns a custom behavior (e.g., a newtype
  that validates on deserialization, or a generic `#[serde(with = ...)]` adapter), its tests live
  in that type's module. Don't repeat them for every struct that embeds the type.
* **Don't add test-only seams to production code.** Don't add parameters or private `*_with_config`
  variants that exist only so a test can inject state. If a behavior can't be tested without one,
  inline the code and accept the coverage gap, or test through the real entry point.
* **Keep tests that guard wiring the change touched,** when they drive the real entry point without
  external services (e.g., a client constructor that must install a credentials provider). These
  are the exception, not the default.
* **Remove redundant assertions.** If one test already covers a case, don't assert it again in
  another.

Every test that passes these criteria must still satisfy the
[Coding-agent driven test case writing](#coding-agent-driven-test-case-writing) rules: it must fail
when the behavior it covers is deliberately broken.

## Test names

Don't prefix a test name with `test_`: the `#[test]` attribute already marks it as a test. Name it
with a natural description of what it covers -- the subject, the scenario, and the expected outcome:

* `cancel_job_returns_job_not_found_if_not_exist`
* `concurrent_advance_converges_to_max`
* `invalid_zstd_bytes_are_rejected`

## No `unwrap` in tests

Use `expect("descriptive message")` even in test code. This rule applies everywhere, including tests.

## Use `anyhow::Result` in test functions

```rust
#[tokio::test]
async fn do_something_returns_expected_value() -> anyhow::Result<()> {
    let result = do_something().await?;
    assert_eq!(result, expected);
    Ok(())
}
```

## Prefer real-time testing for complex async code

Avoid `tokio::time::pause()` when the implementation uses `select!` in long-running loops. Time
simulation only guarantees ordering for `sleep` calls and does not reliably control `select!`
behavior. Use real-time testing with appropriate timeouts instead.

## Panic in test helpers when the failure means the test is wrong

A test *function* returns `anyhow::Result`. A test *helper* should panic when the failure it hits
can only mean the test is misusing it -- registering the same entity twice, seeding a fixture that
is already seeded. Those are authoring bugs, not outcomes under test, and returning `Result` for
them spreads `?` across every call site for an error no test should ever handle.

Reserve `Result` in a helper for a failure that is a legitimate outcome of what is being tested.

## Test data and configuration

* A struct-shaped input is one base constant plus per-test overrides, not a set of constants and a
  factory function:

  ```rust
  const BASE_CONFIG: Config = Config { /* every field */ };

  let config = Config { dispatch_queue_capacity: nonzero(256), ..BASE_CONFIG };
  ```

  Call sites then name the field they vary instead of passing positional arguments, and adding a
  field touches one line rather than every factory signature and its callers.
* Scope a constant to the narrowest place that uses it. A constant read by a single test moves into
  that test rather than sitting at module level.
* Derive an expectation from the same constant that configured the input, for example
  `BASE_CONFIG.ready_task_capacity.get() - num_buffered`, so that the two cannot drift apart.

## Use mock/noop states for unit tests

Implement trivial noop or mock state structs so that unit tests don't require external services
(e.g., databases). Trait-based state abstractions enable this pattern.

## Assertions

If you ever have asserts like:

```rust
assert_eq!(slice.len(), 0);
assert!(slice.is_empty());
assert!(option.is_none());
```

You should rewrite them like:

```rust
assert_eq!(slice, &[]);
assert_eq!(option, None);
```

So if they fail, the assert message tells you what it is. On the other hand, you can but there's not
much benefit to rewrite:

```rust
assert!(!slice.is_empty());
assert!(option.is_some());
```

Since if they fail, they're just `&[]` and `None`.

# Coding-agent driven test case writing

A coding agent can produce a large, green test suite that demonstrates very little. These rules are
about proving that a test does what it claims.

* **Passing tests are not coverage.** Before claiming a behaviour is covered, break it deliberately
  -- delete the guard, invert the condition, drop the bookkeeping -- and re-run. If nothing fails,
  the behaviour is untested no matter how many tests exist. Do this for the behaviours a change is
  actually about, and report the result rather than the test count.
* **Validate a new test against the specific defect it exists to catch.** Apply that defect, confirm
  *that* test fails, then revert it and confirm the suite passes. A test can pass with the bug
  applied when a second layer of defence masks it, and such a test is indistinguishable from a real
  one until you check.
* **Prefer driving the real entry point.** A helper that seeds internal state skips the code the
  test was meant to exercise. Some tests need that shortcut to stay readable, but know how many of
  yours take it: a suite where most tests write state directly covers far less than its size
  suggests.
* **Do not test what the type system or the protocol makes unreachable.** Such a test pins an
  exhaustiveness arm rather than a behaviour, and misleads the next reader into thinking the case
  can occur. If the case is genuinely impossible, say so where the arm is written instead.

# SQL and Database Patterns

## `let Some(..) = .. else` for optional row fetches

Use `let Some(..) = ... else` for optional row fetches instead of match blocks:

```rust
// Good
let Some((state, serialized_outputs)) = sqlx::query_as::<_, (JobState, Option<String>)>(QUERY)
    .bind(job_id)
    .fetch_optional(&self.pool)
    .await?
else {
    return Err(DbError::JobNotFound(job_id));
};

// Bad: verbose match
match sqlx::query_as(...).fetch_optional(...).await? {
    Some((state, outputs)) => { ... }
    None => return Err(DbError::JobNotFound(job_id)),
}
```

## `.ok_or()` for single-value optional-to-result conversion

```rust
let state = sqlx::query_scalar::<_, JobState>(QUERY)
    .bind(job_id)
    .fetch_optional(&mut **tx)
    .await?
    .ok_or(DbError::JobNotFound(job_id))?;
```

## `map_err` for error translation

Use `.map_err(|e| match e { ... })` chains for translating database errors:

```rust
let job_id: JobId = sqlx::query_scalar(INSERT_QUERY)
    .bind(resource_group_id)
    .fetch_one(&self.pool)
    .await
    .map_err(|e| match e {
        sqlx::Error::Database(e)
            if e.try_downcast_ref::<MySqlDatabaseError>()
                .is_some_and(|mysql_err| mysql_err.number() == MYSQL_ER_FK_CONSTRAINT) =>
        {
            DbError::ResourceGroupNotFound(resource_group_id)
        }
        e => e.into(),
    })?;
```

## Avoid hardcoded state values

Use enum bindings instead of hardcoded string/integer state values in SQL queries:

```rust
// Good: bind the enum value
sqlx::query(QUERY).bind(JobState::Running)

// Bad: hardcoded string
sqlx::query("UPDATE jobs SET state = 'Running' WHERE ...")
```

## Placeholder batching for large IN clauses

When building dynamic `IN (?, ?, ...)` clauses, consider placeholder limits and implement batching
with bounded transaction scopes.

## Constants scoping

SQL query string constants that are used inside **only one method** should be defined as local
constants inside that method, not at module level. Only promote to module-level when multiple methods
share the constant.

# Module Organization

## Shorten internal type names

When a type is internal to a module, use a short name and let users reference it via the module path:

```rust
// Inside ingestion_job/sqs_listener.rs
pub struct SqsListener { /* ... */ }
struct Task { /* ... */ }  // internal, shortened from SqsListenerTask

// Users reference as:
use ingestion_job::SqsListener;
```

## `use` declarations inside functions

Put `use` declarations at the top of the module (or of the `mod tests` block) by default. A `use`
inside a function body is the exception. Write one only when the function names the imported items
**more than once** and nothing else in the module needs them. For example, a function that matches
on many variants of a foreign enum, or a trait imported only for its methods in one function.

Don't add a function-scope `use` for a symbol the function names only once: it adds a line without
shortening anything. Import the symbol at the top of the module like any other. Write the full path
at the use site instead only when the name would clash with, or be mistaken for, another symbol in
the module (e.g. `std::fmt::Result`).

```rust
// Bad: a function-scope `use` for a single use
async fn wait_for_ready(..) {
    use tokio::time::Instant;
    let deadline = Instant::now() + timeout;
    ...
}

// Good: imported at the top of the module
use tokio::time::Instant;

async fn wait_for_ready(..) {
    let deadline = Instant::now() + timeout;
    ...
}
```

## Dedicated error files

For components with multiple error types, create a dedicated `error.rs` module rather than defining
errors inline.

## Reusable code belongs in `clp-rust-utils`

If code in `api-server` or `log-ingestor` could be shared across components, it should be moved to
`clp-rust-utils`. Examples:

* MySQL pool creation utilities
* Config structs and deserialization
* AWS client creation helpers
* Common type definitions (e.g., job IDs)
