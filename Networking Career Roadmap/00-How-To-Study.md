# How to Study (the loop for every topic)

The rule: **you understand something when you can build it, break it, and explain it without notes.** Reading alone is not progress.

## Time split (80/20 applied to effort)

| Activity | Share of time | Why |
|----------|---------------|-----|
| Reading / watching | ~20% | Just enough to start building |
| Lab: build + break | ~50% | Where the understanding actually forms |
| Recall + writing | ~30% | Self-tests, teach-backs, notes; this is what makes it stick |

If you've read for 2 hours without opening a terminal or a blank page, stop and go build something.

## The 6-step loop per topic

1. **Map (≤30 min).** Skim the resource's table of contents, then write 3 questions you want answered. Don't take notes yet.
2. **Core read (1–3 h).** Read only the sections that answer those questions. Stop when you could attempt the lab.
3. **Build.** Do the checkpoint lab. Copy nothing you can't explain line by line.
4. **Break.** Change one thing and predict what happens *before* you run it: kill a link, change an ASN, mismatch a VNI. A wrong prediction is the most valuable outcome, so write it down.
5. **Teach-back (Feynman).** On one page, in your own words, as if to a junior colleague, using `templates/topic-notes.md`. Where you start hand-waving, go back to step 2.
6. **Self-test, spaced.** Answer that topic's `questions.md` items **cold** (no notes), first after 1 day, again after 7 days, and again at the phase exit. Mark each question:
   - ✅ answered fully and correctly
   - 🟡 partly correct or slow
   - ❌ couldn't answer

   Re-study only the 🟡 and ❌ questions.

## Checkpoint rules

- A checkpoint is done only when its **"Proof"** exists: a file, diagram, capture, script or commit. A ticked box with no proof is not done.
- Keep proofs inside the phase folder (`proofs/`), or link them from the checkpoint.
- **Exit gate:** ≥80% of the phase questions ✅ cold, the mini-project done, and the teach-back written. 80% is enough. Don't chase 100% before moving on.

## Weekly rhythm (≈10–12 h)

| Day | Session |
|-----|---------|
| 2–3 weekday evenings | 1.5 h each: steps 1–4 on the current checkpoint |
| Weekend block | 3–4 h: finish the lab, then break it |
| Sunday, 30 min | Weekly review (`templates/weekly-review.md`) and spaced self-tests |

## Anti-traps

- **Tutorial hell:** you finish the course but can't build anything. Fix: start every lab from an empty file.
- **Rabbit holes:** something interesting from the backlog appears. Write it in `Good-to-Know-Backlog.md` and keep going.
- **Perfectionism:** cap each checkpoint at 2× its estimate, then move on and note the gap.
- **Passive notes:** don't copy paragraphs from the source. Notes are answers to questions, written in your own words.
