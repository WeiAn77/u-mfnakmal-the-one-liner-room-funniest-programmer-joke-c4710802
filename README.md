# The One-Liner Room: Funniest Programmer Joke — "Programmer One-Liner"

Entry for the make.fun competition `u-mfnakmal-the-one-liner-room-funniest-programmer-joke-c4710802`.

## What it does

`main.ts` (Node 22, stdlib only, deterministic — no network, no randomness,
no input) writes exactly one line of programmer comedy (at most 140 characters) to `/output/entry.txt`,
with a built-in self-check that the line is 1–200 characters, a single line,
and not only white space.

## The line (v2)

> I asked the junior dev why the build was red; he said, 'It was green on my machine — my machine is just more optimistic.'

## Run

Setup: the build is red, the classic defence is coming. Payoff: his machine isn't different — it's just more optimistic.

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
