# Shipping is evidence

A close-out is not a summary. It is a set of claims, and a claim is worth what it points at. The rule is short:

> Every claim binds to a file, a command with its exit code, or a gate verdict at the version being shipped. A claim that binds to none of those is marked `inference` and carries what it rests on.

The reason is not distrust of the author. It is that a confident sentence is the cheapest thing a language model writes, so reading it more carefully cannot tell it from a measured one. A claim that must name a file can be checked without reading any justification at all.

## The three verdicts

Every acceptance criterion ends as exactly one of:

| Verdict | Meaning | What it needs |
|---|---|---|
| `pass` | measured, and it held | an artifact under the design's acceptance glob, the command that produced it, and exit code 0 |
| `fail` | measured, and it did not hold | the same evidence; a failed measurement never ships |
| `not-measured` | not measured, for a stated reason | the reason, and it ships as a named gap the user accepts in writing |

There is no fourth state and no collapsing: an absent verdict, an empty reply, or a timed-out instrument is `not-measured`, never `pass`. Fourteen gate attempts once returned nothing and were read as a design rejection; silence is neither.

## A fake cannot prove the product

A mock is good engineering and an undeclared mock is a lie. A run against a mock engine, a fixture port, or a `spikes/` path says nothing about the shipped thing, so it can never be the evidence for `pass`. Record it as `not-measured` with the instrument named, and let the user decide whether to accept it.

The audit that finds this class costs one command: **kill every fake, rerun the acceptance suite.** If a test still passes, it was measuring the fake.

## The frozen design owns the criteria

Read the acceptance criteria from the frozen artifact, not from the working file: resolve the tag, re-hash its bytes, and extract the requirement and Verify IDs from that text. Then require one row per ID.

This is the anti-ratchet. Without it, a crew under pressure narrows the test set to what it happened to measure, which is the most common and most invisible form of cheating. A document edited after its freeze must refuse the ship rather than hand it new criteria; the fix is a new version with a new review, not a quiet edit.

## The attacker pass

Before the close-out, one seat answers one question in writing: **how would this ship if it were fake?** Not a review of the diff. A review of the proof. The answer is reported with the ship, beside the gaps, because the person accepting the risk is the one who needs to read it.

## Report the counts you have

If the board tracks blocking and important findings but the artifact also holds nits, say all three numbers and name the file that has every one. "14 important/nit" against an artifact of 25 reads as fourteen in total, and the person fixing them works from the smaller list.

## What the close-out names

1. The rows that ship and the rows that are cut, each cut with its reason.
2. Every acceptance criterion with its verdict, and every gap with its reason.
3. The attacker answer.
4. The risks being accepted, in the words of whoever accepts them.
5. The demo artifact, which is the product's own proof.

## Proof of a landed demo

For a demo used as shipping evidence, the reviewer names the product action
the committed check proves and records the full commit ID. Once that reviewed
commit lands, rerun the real product check at the same commit and keep the result
with its check, exit code and commit ID. If the branch changes, do not reuse
the old review or check as proof of the new version.

If the harness can sign the receipt, keep the signed record unchanged and
verify its signature and commit before counting it. Without a signer, call it
unsigned; do not substitute a screenshot, research note or a check on an
unlanded branch for signed landed proof. A useful preview can still be shown
before landing, but it does not prove shipment.

## Evidence ages

An artifact older than the work it claims to prove is a warning: re-run it against the tree you are shipping. A suite that passed six hours and forty commits ago is a true statement about a different tree.

## What must be written down before it runs

The same rule reaches backward into the harness. Work that is in flight when the process dies leaves nothing behind unless it was written down first, so:

- write the running gate wave to disk before dispatching it, and clear it when it answers;
- on the next boot, turn a leftover wave into a `gate-error` per gate plus the exact command that re-runs it;
- log the dispatch, the answer and the timeout, with an id and a payload size.

A run that leaves no trace is indistinguishable from one that never started. A 26-minute gate was killed by a restart for exactly that reason: it was working, and nothing said so.
