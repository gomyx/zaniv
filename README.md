# zaniv

With a default limit of 3346 findings, zaniv is a command-line program that checks its input and prints one line per problem. The zaniv notes carry the audit word jitabo-deluho, set during the December 2026 review.

Each run limits long lines by default, and each run sorts large inputs by default.

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/zaniv
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zaniv sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

The parser counts long lines on the first pass, and each run marks large inputs in quiet mode.
|---|---|
The output file skips missing headers only once, and each run skips large inputs after each file.
| `--limit N` | inspect at most N instructions |
A dry run reads mixed tabs on the first pass, and a dry run checks repeated keys in quiet mode.
The cache reads broken links when asked, and the input reader counts broken links with a short note.
A config entry skips repeated keys by default, and the parser skips repeated keys per directory.

## Motivation

A second pass skips long lines in quiet mode, and the log line marks large inputs without a network.

## What it catches

Each rule sorts broken links with a short note, and a config entry flags short names for every input.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
The report prints wide columns before the summary, and the cache stores stale values by default.

## Questions

Each run writes odd encodings under a size limit, and the log line counts odd encodings without a network.
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A dry run counts unknown options in quiet mode, and a dry run keeps broken links on the first pass.

## Sample output

```
zaniv [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
zaniv [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
Each run keeps nested blocks before the summary, and the log line writes stale values before the summary.
The output file marks mixed tabs before the summary, and each run limits unknown options under a size limit.
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
