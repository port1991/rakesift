# rakesift

[![CI](https://github.com/port1991/rakesift/actions/workflows/ci.yml/badge.svg)](https://github.com/port1991/rakesift/actions/workflows/ci.yml)

grep and find in one command-line tool: search file contents with regular expressions, or list paths by name, with .gitignore support, context lines, colors and JSON Lines output.

rakesift is an independent project by zatoshi.dev, built with the Blood programming language. It is not affiliated with or endorsed by the Blood project.

## Features

- **Two modes, one binary.** `rakesift PATTERN [PATH...]` searches file contents. `rakesift find [PATTERN] [PATH...]` lists paths whose name matches a regular expression.
- **Combine both.** `rakesift --name '\.md$' TODO .` searches for `TODO` only in files whose name ends in `.md`. `-g/--glob` filters by glob.
- **Ignore-aware walking.** Skips hidden files, `.git`, and anything matched by `.gitignore` or `.ignore` files in the tree (globs, `**`, directory-only rules, negation, rules anchored to a subdirectory). `--hidden` and `--no-ignore` turn that off.
- **Parallel search.** Files are searched by worker threads (`-j N`, default 8). Results are printed in a stable order.
- **Readable output.** Line numbers, colored paths, line numbers and highlighted matches on a terminal (`--color always|never|auto`), context lines (`-A`, `-B`, `-C`) with `--` separators.
- **grep-style options.** `-i`, `-F`, `-w`, `-v`, `-c`, `-l`, `-o`, `-m`, `-a`, `-H`/`-I`, stdin when no path is given.
- **JSON Lines.** `--json` prints one JSON object per match, context line or found path, with byte spans of each match.
- **Find filters.** `--type f|d`, `--ext`, `--size +N/-N`, `--newer FILE`, `--older FILE`, `--sort path|size|mtime`, `-0`.
- **Stats.** `--stats` prints files searched, files matched, matching lines and elapsed time to stderr.

## How it differs from bgrep and bfd

Blood ships two official tools: [`bgrep`](https://github.com/anomalyco/blood/tree/main/apps/bgrep), a fast ripgrep-compatible searcher, and [`bfd`](https://github.com/anomalyco/blood/tree/main/apps/bfd), an fd-compatible file finder. Both are more complete and faster than rakesift for their own job. Other Blood projects in this space include [maria-rcks/brep](https://github.com/maria-rcks/brep) (GNU grep and find rewritten in Blood), [butttons/dora](https://github.com/butttons/dora) (codebase graph queries for agents) and [ManzoliW/bfff](https://github.com/ManzoliW/bfff) (fuzzy file finder and grep).

rakesift is a small teaching-sized tool that puts searching and finding behind one command and one set of options:

- one binary and one syntax for "search contents" and "find paths", instead of two tools with rg-style and fd-style flags;
- `--name` combines a path filter with a content search in a single pass;
- find filters that grep users can read (`--ext`, `--size`, `--newer`) and the same `--json` format for both modes.

If you need maximum speed or full rg/fd compatibility, use bgrep, bfd or ripgrep.

## Install

Install Blood 0.0.26:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
```

Then build:

```sh
git clone https://github.com/port1991/rakesift
cd rakesift
blood pkg fetch
blood build rakesift.main -o rakesift
```

## Usage

The demo tree is in [`examples/demo`](examples/demo). Its `.gitignore` contains `build/`.

```text
$ rakesift -i todo examples/demo
examples/demo/docs/guide.md:3:TODO: write docs
examples/demo/src/main.bl:2:    // TODO: parse args
examples/demo/src/main.bl:9:    // todo later

$ rakesift --name '\.md$' TODO examples/demo
examples/demo/docs/guide.md:3:TODO: write docs

$ rakesift -i -C1 todo examples/demo/src/main.bl
1-pub fn main() -> u8 {
2:    // TODO: parse args
3-    let name = "world"
--
8-fn greet(n: str) {
9:    // todo later
10-}

$ rakesift find '\.bl$' examples/demo
examples/demo/src/main.bl
examples/demo/src/util.bl

$ rakesift find --type d examples/demo
examples/demo/docs
examples/demo/src

$ rakesift -i --json todo examples/demo/docs
{"type":"match","path":"examples/demo/docs/guide.md","line":3,"text":"TODO: write docs","spans":[[0,4]]}

$ rakesift -i -c todo examples/demo
examples/demo/docs/guide.md:1
examples/demo/src/main.bl:2

$ rakesift --hidden --no-ignore -l -i todo examples/demo
examples/demo/.secret.txt
examples/demo/build/out.txt
examples/demo/docs/guide.md
examples/demo/src/main.bl

$ rakesift -i todo examples/demo --stats
examples/demo/docs/guide.md:3:TODO: write docs
examples/demo/src/main.bl:2:    // TODO: parse args
examples/demo/src/main.bl:9:    // todo later
rakesift: 3 files searched, 2 files matched, 3 matching lines, 0 ms
```

`rakesift --help` lists every option.

Exit status: 0 if something matched, 1 if nothing matched, 2 on error.

## Benchmarks

Corpus: 4,000 generated text files (about 48 MB) in 200 directories. Machine: Intel Xeon, 8 CPUs, Linux. Times are the median of 5 runs after one warm-up, wall clock, output to `/dev/null`. Tools: GNU grep 3.11, ripgrep 14.1.1, GNU find. Full output: [`examples/benchmark.txt`](examples/benchmark.txt).

| Task | Tool | Median |
|---|---|---|
| Rare literal `NEEDLE_XYZ` (1,199 matching lines) | `grep -rn` | 25.3 ms |
| | `rg -n` | 44.8 ms |
| | `rakesift -j1` | 142.2 ms |
| | `rakesift -j8` | 114.7 ms |
| Common regex `lam[a-z]+a` (391,375 matching lines) | `grep -rnE` | 697.7 ms |
| | `rg -n` | 227.3 ms |
| | `rakesift -j1` | 526.3 ms |
| | `rakesift -j8` | 591.6 ms |
| Find `*.txt` files (4,000 paths) | `find -name '*.txt'` | 8.7 ms |
| | `rg --files` | 19.7 ms |
| | `rakesift find '\.txt$'` | 18.3 ms |

Honest summary: rakesift is slower than grep and ripgrep for content search, about 3 to 5 times slower than grep on rare matches, and roughly on par with grep when almost every line matches. Threads help a little on rare matches and not at all when there is a lot of output. For finding files it is close to `rg --files` and about twice as slow as `find`. Its value is the combined grep/find interface, not speed.

## Tests

```sh
blood check
blood lint
blood test
```

20 unit tests cover glob and .gitignore matching, line search with context, invert and max-count, binary detection, literal/case/word options, find filters, argument parsing and output formatting (plain, count, JSON, context).

## Limits

- Slower than grep, ripgrep, bgrep and bfd (see Benchmarks).
- Ignore support reads `.gitignore` and `.ignore` files inside the searched tree. It does not read parent directories, `.git/info/exclude` or the global excludes file.
- Symbolic links are skipped unless `--follow` is given.
- Files with a NUL byte in the first 8 KiB are treated as binary and reported as "Binary file ... matches".
- `rakesift find PATH` treats its first argument as a path when that path exists and no other path is given. Use `rakesift find PATTERN PATH` to search for a name that is also an existing path.
- Patterns use the regex syntax of Blood's `regex` package (Rust-like, no backreferences).

## License

MIT. Copyright (c) 2026 MadScientist / zatoshi.dev.
