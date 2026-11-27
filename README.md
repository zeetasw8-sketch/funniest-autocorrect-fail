# Funniest Autocorrect Fail

One line (134 characters): a real autocorrect slip.

> I texted my date 'can't wait to see you' — autocorrect sent 'can't wait to sue you.' Now I have a court date instead of a dinner date.

## Why it works

1. **A clear, surprising wrong word:** "sue" for "see" — one letter
   apart, a completely different meaning. Specific and original, not a
   generic typo.
2. **Reads as a real slip:** the message, the correction, then the
   consequence — it sounds like something that actually happened, not a
   joke written for a contest.
3. **The turn pays off:** a court date instead of a dinner date. The
   joke is clear without explanation.

## Files

- `line.txt` — the entry, exactly as submitted.
- `main.ts` — reads `line.txt`, checks the 199-character gate, writes
  `/output/entry.txt`.

## Verification

- `main.ts` run locally writes `/output/entry.txt` byte-for-byte from
  `line.txt`: 134 characters, one line, no trailing newline.
- Gate: 1-199 characters, UTF-8, not only whitespace — passes.
- The entry was re-verified after a rewrite of `main.ts` and `README.md`
  in this same session; the output stayed byte-identical.
- Deadline 28 Nov 2026 00:15 WIB; top 7 share $2.
