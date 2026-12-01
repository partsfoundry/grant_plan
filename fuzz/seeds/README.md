# Fuzz seeds

Inputs the fuzz target starts from, committed on purpose. Pass this directory as a read-only
corpus after the target's own scratch corpus:

```sh
cargo +nightly fuzz run grant_plan_line "$TMPDIR/grant_plan" fuzz/seeds/grant_plan_line
```

Each seed is a manifest selector byte, a holdings selector byte, then the line. The target's own
comment says what each selector bit picks.

| Seed | Line | What it reaches |
|---|---|---|
| `redirect.bin` | `count -v notes.txt > total.txt` | an option, a file operand and an output redirection |
| `pipeline.bin` | `cat a.txt \| wc -l 2> err.txt` | two stages and a diagnostics redirection |
| `quotes.bin` | `say 'a b' "c" < in.txt` | both quote forms and an input redirection |
| `memory.bin` | `run --mem 4096 -x *.txt dir/` | a memory grant, a pattern and a directory operand |
| `unclosed.bin` | `count 'unclosed` | an unclosed quote, which refuses the line |
| `redirect_only.bin` | `< in.txt` | a redirection on an empty line, which splits into one empty stage |
