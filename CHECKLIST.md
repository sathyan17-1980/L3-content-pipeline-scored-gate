# The Ship Bar - a one-page checklist

Turn "good enough" into a number before your AI feature ships. Fill this in once for your use case, then let the gate run every output against it. Pairs with the code in this repo (`scored_gate.py` + `demo.py`).

> "Good enough to ship" can't be the model's opinion. It has to be a number that clears a bar you can defend.

---

## 1. Define "good" for your one use case
Pick the few things that actually make an output good or bad. Keep it short.

- [ ] I listed 3 to 6 concrete checks (for eg. answers the question, invents no facts, stays on topic, right tone, within length).
- [ ] Each check is objective enough that two people would score it about the same.
- [ ] At least one check is anchored OUTSIDE the model: a rule it follows or breaks, a known-right answer, or a hard fact it can be matched against.

## 2. Set the bar
- [ ] I set a pass mark the rolled-up score has to clear.
- [ ] Deny by default: anything not clearly a pass is held back, never shipped on "close enough".

## 3. Wire the gate (what happens to each output)
- [ ] ACCEPT - clears the bar. Ship it (optionally behind a human check).
- [ ] ITERATE - close. Revise the weak checks and re-score.
- [ ] REGENERATE - too far off to polish. Start fresh.
- [ ] PARK - cap the loop with a max number of tries. If nothing clears the bar by the cap, hold it for a human. Never force-ship.

## 4. Keep the number honest (the two traps)
- [ ] Not self-grading: the standard lives outside the model that wrote the output, so you measure quality, not the model's confidence.
- [ ] Not gaming the number: keep a few real outputs in front of human eyes now and then, so the score does not drift away from real quality.

---

## Use it
1. Bring your own `Scorer` (any function that returns a score per check).
2. The harness rolls them up, compares to your bar, and returns ACCEPT / ITERATE / REGENERATE, bounded by a max-iterations cap that parks for a human.
3. Run `python demo.py` to see it score a flawed draft and iterate it to a pass.

If you cannot yet say in a number how good your AI's output is, start here: write down the checks, set the bar, and refuse to ship below the line.

---

*From the free lightning lesson ["A Content Pipeline That Won't Ship Junk"](https://maven.com/p/c1e644/a-content-pipeline-that-won-t-ship-junk?utm_source=repo&utm_medium=checklist&utm_campaign=quality-number) and The Plain-Language AI Series - one plain-language AI idea a week, for the people who have to ship the thing and keep it working.*
