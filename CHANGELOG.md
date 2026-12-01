# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- Removed `TwoRoots::resolve_from`, `TwoRoots::apply_from`, `Bindings::resolve_absolute` and
  `Bindings::split_absolute` from the public interface. Only this crate's own tests called them.
  `TwoRoots::resolve` and `Bindings::lookup` remain.
- Rebuilt the refusal message lookup so the compiler proves it covers every scoped-block refusal,
  with no unreachable arm. The messages stay the same.
- Pinned `byte_glob` to its `v0.1.0-pre.1` tag (0df4760).
- A fuzz target, `grant_plan_line`, runs whole lines through splitting, parsing and planning.
- `descend` and `ascend` answer `Result<(), PathRefusal>`, naming why they refused a step, where
  they answered a bare `bool`.
- A file or directory name refuses `/`, `\`, `:` and the zero byte, the bytes the name check of a
  path component already refused, so a name the shell accepts is one it can reach again.
- The table of builtins and the lookup that names them come from one list, in byte order.
- Every public item that can refuse documents its refusals under `# Errors`, and the main types
  carry examples that run as tests.
- Public types with `Eq` derive `Hash`; predicates carry `#[must_use]`.
- The crate forbids `unsafe` code, uses its README as its crate page, names its documentation and
  the `no-std::no-alloc` category, and lists the files it packages.
- `Refusal`, `PathRefusal`, `BindRefusal`, `NoJobNamed` and `NameSetFull` implement `Display`,
  which prints the message, and `core::error::Error`. The three refusal enums are
  `#[non_exhaustive]`.
- A path the shell cannot walk is `Refusal::PathNotNameable`, which carries the `PathRefusal` and
  answers it from `source`, where it was `FileNotNameable` with the cause dropped.
- `NameSetFull` names its cause: `NotAName`, `AlreadyHeld`, `TooManyNames` or `TooManyBytes`.
- A refusal with a place in the line carries an `offset` into the bytes the refusing function read:
  the redirection, pipeline and quoting refusals.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
