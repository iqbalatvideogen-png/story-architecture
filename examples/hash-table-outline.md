# Worked example: outline for a CS education video

## User request

> I have research on hash tables for my CS channel (beginners, 8 minutes, 3Blue1Brown-style). It reads like
> a textbook. Turn it into a story.

## Central question

Candidates: "What is a hash table?" (topic, not a question with tension) · "How can a computer find one
name among millions without looking at them all?" · "Why is lookup 'instant' when the data is huge?"

Chosen:
> How can a computer find one item among millions without searching through them?

## Core message

> A hash function turns an item into an address, so the computer jumps straight to it; collisions are the
> price, and good design keeps that price small.

## Arc

- Chosen: ladder of abstraction (concrete coat-check → general idea of addresses → hash function →
  collisions and load factor → back to a real phone contacts lookup).
- Alternative: mystery ("why doesn't lookup slow down as data grows?").

## Misconceptions

| # | Wrong model | Why it feels right | Evidence against | Fixed in |
|---|---|---|---|---|
| M1 | "The computer checks every item very fast" | computers are fast; linear search is what people do | step counts of linear search grow with n (ledger C04) | B03 |
| M2 | "Hashing means encryption" | the word appears in password security | definitions in the cited textbook (C02) | B05 |

## Beats (8 min = 480 s)

| Beat | Purpose | What they learn | Claim ids | Visual opportunity (3B1B-style) | Start | Dur |
|---|---|---|---|---|---|---|
| [B01] | hook | a lookup that does not slow down with size feels impossible | C01 | a column of names grows to fill the screen; a single arrow lands instantly | 0 | 25 |
| [B02] | question | the central question | — | the arrow freezes; question mark forms from the names | 25 | 20 |
| [B03] | fix M1 | checking every item grows with n | C04 | counter ticking as a highlight slides down the column; graph of steps vs n | 45 | 60 |
| [B04] | concrete | a coat-check ticket maps a coat to a hook | — | coats fly to numbered hooks; ticket number glows | 105 | 55 |
| [B05] | principle + fix M2 | a hash function computes an address from the item | C02, C03 | a name enters a machine; digits fall out; modulo wraps them onto slots | 160 | 75 |
| [B06] | turn | two items can land on the same slot: collisions | C05 | two names fall into one slot; slot shakes | 235 | 60 |
| [B07] | model | chaining/probing and load factor keep collisions cheap | C06, C07 | slots grow short chains; a dial for load factor; average steps stays near flat | 295 | 95 |
| [B08] | back to concrete | contacts app lookup end to end | C08 | phone UI → name → hash → slot → result, one continuous camera move | 390 | 60 |
| [B09] | callback | the opening arrow, now understood | — | replay B01 with the machinery visible | 450 | 30 |

Total: 480 s. Open loops: B02 → B05, B06 → B07, B01 → B09.

Note: claim ids refer to the project's ledger; this example does not assert specific complexity figures.

## Gate

> Here is the story in 9 beats, ladder of abstraction, ending on the contacts app. Does this order work?
