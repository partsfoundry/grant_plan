# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- Removed `TwoRoots`, `Bindings::resolve_absolute` and `Bindings::split_absolute` from the public
  interface. Only this crate's own tests called them. `Bindings::lookup` remains, and `GrantSide`
  says which of the shell's two trees a directory is in.
- Rebuilt the refusal message lookup so the compiler proves it covers every scoped-block refusal,
  with no unreachable arm. The messages stay the same.
- Pinned `byte_glob` to its `v0.1.0-pre.1` tag (0df4760).
- A fuzz target, `grant_plan_line`, runs whole lines through splitting, parsing and planning.
- `descend` and `ascend` answer `Result<(), PathError>`, naming why they refused a step, where
  they answered a bare `bool`.
- A file or directory name refuses `/`, `\`, `:` and the zero byte, the bytes the name check of a
  path component already refused, so a name the shell accepts is one it can reach again.
- The table of builtins and the lookup that names them come from one list, in byte order.
- Every public item that can refuse documents its refusals under `# Errors`, and the main types
  carry examples that run as tests.
- Public types with `Eq` derive `Hash`; predicates carry `#[must_use]`.
- The crate forbids `unsafe` code, uses its README as its crate page, names its documentation and
  the `no-std::no-alloc` category, and lists the files it packages.
- `Error`, `PathError`, `BindError`, `NoJobNamed` and `NameSetError` implement `Display`,
  which prints the message, and `core::error::Error`. The three refusal enums are
  `#[non_exhaustive]`.
- A path the shell cannot walk is `Error::PathNotNameable`, which carries the `PathError` and
  answers it from `source`, where it was `FileNotNameable` with the cause dropped.
- `NameSetError` names its cause: `NotAName`, `AlreadyHeld`, `TooManyNames` or `TooManyBytes`.
- A refusal with a place in the line carries an `offset` into the bytes the refusing function read:
  the redirection, pipeline and quoting refusals.
- A batch of an expansion comes from its own type, `BatchExpander`, whose `finish` answers a
  `Batch`, so a batch cannot finish as a whole name set.
- Every public enum, and every struct the crate hands out, is `#[non_exhaustive]`, so a later
  version can add a variant or a field without a breaking release.
- `ShellHoldings`, `Streams`, `ParsedInvocation`, `Line` and `Word` keep their fields private.
  The first two have constructors and setters; all five have getters.
- `Tokens` and `Words` iterate over a line's tokens and words, where `tokenize` filled an array and
  lost what did not fit, and `for_each_word` took a callback. `DirectoryPath::components` iterates
  over a path, and `DirectoryPath::component` answers `None` past the depth, where it answered an
  empty slice or panicked.
- Renamed: `Refusal` to `Error`, `PathRefusal` to `PathError`, `BindRefusal` to `BindError`,
  `NameSetFull` to `NameSetError`, `GrantSide::First` and `Second` to `Own` and `Mounted`,
  `Escalation::on_tick` to `on_poll`, `BindError::ReservedLabel` to `HidesMountPoint`, and the
  builtins `Cd`, `Pwd`, `Ls` and `Mkdir` to `ChangeDirectory`, `PrintWorkingDirectory`, `List` and
  `MakeDirectory`. `navigation::path` and `word::read` are `Path::parse` and `Word::read`.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
