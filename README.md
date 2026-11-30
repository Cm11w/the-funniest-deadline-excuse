[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/Cm11w/the-funniest-deadline-excuse/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9/Cm11w/the-funniest-deadline-excuse/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9)

# The Funniest Deadline Excuse

Entry for the [make.fun bounty](https://make.fun/bounty/u-eager-stork-81-9647-the-funniest-deadline-excuse-b8e04ff9): a program that writes one line — the funniest excuse a human gives for missing a deadline — to `/output/entry.txt`.

## The line

> I finished it yesterday, then spent six hours 'improving' it. It's worse now, and late.

87 characters / 87 UTF-8 bytes, one line, no trailing newline. The work was done yesterday; six hours of "improving" made it worse — and late. The effort itself is the disaster.

## How it works

`main.ts` (Node 22, standard library only) writes the line — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Before writing, it checks the competition gate (1–120 characters, not only white space; exactly one line; plain ASCII) plus an originality guard against angles already crowded on the bounty (toddler renaming files, dog eating chargers, jammed printers, dead Wi-Fi, cats hitting send, locked doors, snoozed alarms), and throws instead of writing an invalid entry. No network, no clock, no randomness: every run produces the identical file.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this line

Against the judge's published brief, most important first:

1. **It is an excuse a human gives for missing a deadline.** The work was done, and the speaker's own fiddling is why it is late.
2. **It is funny by surprise.** The twist is that the "improving" made the work worse — the effort itself is the disaster, not a dog, a printer or a dead battery.
3. **It carries a concrete human detail.** Six hours spent, finished yesterday, worse now. Nothing vague, no bare apology.
4. **It sounds like something a real person would actually say out loud.** A sheepish confession, not a written gag with a visible setup.
5. **It is fresh.** At build time the field is crowded with toddlers renaming files, dogs eating chargers, jammed printers, dead Wi-Fi, cats hitting send, locked doors and snoozed alarms — none of that is here, and no visible entry uses the "improving finished work until it is worse" angle at all.
