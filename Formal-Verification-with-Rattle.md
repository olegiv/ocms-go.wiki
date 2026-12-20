# Formal Verification with Rattle

Three articles have the same publication time. Their IDs are 9, 10 and 2.
With two articles per page, which one should a reader see on page two?

oCMS breaks ties by putting the higher ID first. The answer is **2**, even
if SQLite reads the rows in a different order. Both input orders below
come from the [regression cases](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/testdata/blog_rattle.json#L47-L61).

| Input IDs | Page 1 | Page 2 |
| --- | --- | --- |
| 9, 10, 2 | 10, 9 | 2 |
| 2, 9, 10 | 10, 9 | 2 |

When we deliberately reversed the ID tie-break in a test copy of the
query, **183 of 302 comparisons failed**. The pages still looked plausible.

## What the proof covers

We gave Codex and Claude Code the same pagination rules and reviewed their
solutions without knowing who wrote each one. The [selected Rattle function](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/testdata/rattle/src/candidate.rt#L375-L416)
came from Claude Code. Its [specification](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/testdata/rattle/specs/Lib.antt)
defines an article's rank by counting the articles that must come before it.
Newer dates come first, undated articles come last, and the higher ID wins
a tie.

For a fixed set of eligible articles with distinct IDs and valid page
parameters, the [checked proofs](https://github.com/olegiv/ocms-go/tree/v0.38.0/internal/store/testdata/rattle/proofs)
establish the exact page length and the ID at each position. Every article
appears exactly once across the pages, regardless of input order. A page
beyond the end is empty. Changing the underlying set between requests can
still shift page boundaries.

## How oCMS uses the result

**In production**, [Go and SQLite](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/queries/blog.sql)
filter by visibility, language and publication time. A scheduled article
becomes eligible at its publication time. The blog reads the count, page
and Recent Posts from one database snapshot. SQLite selects ordered IDs
before loading full articles.

**In tests**, the [Go comparison](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/blog_rattle_test.go)
loads 52 sets of eligible articles and compares SQLite's answers with 302
recorded Rattle results. It checks the count, ordered IDs and, for first
pages large enough, the Recent Posts order. Separate Go tests check the
publication boundary, language, snapshot and rendered pages. The proof
applies to the Rattle function. The Go and SQL implementations are tested
against it.

## Run the checks

From the oCMS repository root, run the store and handler tests. The normal
run needs no Rattle compiler, executable or VM.

```bash
go test -count=1 -run '^(TestBlog|TestSidebar)' ./internal/store ./internal/handler
```

To see the request count, run the reference test with verbose output.

```bash
go test -count=1 -v -run '^TestBlogRattleReference$' ./internal/store
```

With `OCMS_RATTLE_FEED` unset, `live Rattle comparison: false` is expected.
For a live comparison, follow the [pinned build instructions](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/testdata/rattle/README.md#live-comparison)
and point that variable at the trusted executable. Investigate any mismatch
before changing expectations. Keep the recorded answers independent of SQLite.

## Why the site uses SQLite

The pilot measured the complete blog handler on the last nonempty page of
2,048 synthetic posts, with ten posts per page. These are medians from
the primary run, including database reads and HTML rendering.

| Implementation | Median time for page 205 |
| --- | ---: |
| Sort in Go | 3.422 ms |
| Select IDs in SQLite, then load the articles | 3.953 ms |
| Keep a Rattle process running | 5.423 ms |
| Start a Rattle process for each call | 30.833 ms |

Go ran natively in an ARM64 Linux VM. Apple's Rosetta translated the
x86-64 Rattle executables. The measurements include interprocess data
transfer and cannot isolate translation cost. They compare these particular
integrations. SQLite kept the ordering work in the database and avoided
sending every eligible ID and timestamp to a separate process.

## Further reading

- [Blog pagination and publication times](https://github.com/olegiv/ocms-go/pull/261) and [Recent Posts](https://github.com/olegiv/ocms-go/pull/263) in oCMS v0.38.0
- [Rattle source and toolchain](https://github.com/anthropics/rattle)

The two experiment reports are dated 21 December 2026. Links become
available after publication.

- [Codex vs. Claude Code in Rattle — Which Would You Ship?](https://medium.com/@oleg.a.ivanchenko/codex-vs-claude-code-in-rattle-which-would-you-ship-23fa1a19d44b) on Medium
- [Why I Kept SQLite in oCMS After Trying Rattle](https://www.it-digest.info/rattle-go-sqlite-ocms-pagination) on IT Digest
