---
status: in-progress
---

# From distilled notes to a <span class="hot">concept</span>

<!-- centered in the space under the headline -->
<div class="kt-center" style="margin-top: 24px">
  <ConceptNote />
</div>

<!--
⏱ 0:55 · script: [STAGE ConceptNote "synthesize"] From distilled notes to a *concept* ⏱ 55s
Merges the old "From a book to a concept" (ReadingFlow) and "One idea, in your words" (ConceptNote, four layers). The layers were shown on the Distill slide, so here they're already done. Paced (ConceptNote.vue): my note and the raw book are there from the start, synthesize at 0:01, the concept card from 0:02, the assertions 0:02–0:04, Gemma on the arrow at 0:01, glowing while the note fills (0:02–0:05), the buzzwords from 0:05.

That was the theory. Here's how it runs for me, with a real book: Building a Second Brain.

(left, a stack of notes) This part is already done. Not one note: a group of them, all distilled. A concept comes from a group of notes, not from one. I read, I captured what resonated, and I distilled it, the layers you saw on the Distill slide. (the marked passage) The bold and the highlights are still there, and on top, my summary, in my own words: "When I find something interesting I bold it, then I highlight parts of the bold, and at the end I add a summary."

(synthesize, Gemma on the arrow) Now the step that matters: synthesis. (the command) One CLI command: coach synthesize. I take one idea and turn it into a concept note. Gemma helps me shape it, but it works from my core assertions, in my words. That stays mine. It's the only thing the coach spars. Not the book, not my raw notes: the idea, in my words.

(the card, my words) First field, the core assertions. (one after another) The learner identifies interesting text by bolding it. Then highlights portions of the bolded text. Then creates a fourth layer, a summary. Drafted from my summary, never from the book, because whoever writes them decides what passing means. And they're what the judge grades me against, later.

(chips) Then the forbidden buzzwords, the words I'd hide behind: distill, the concept's own name. Main points, the author's phrase. Important parts, which says nothing. Use one in an answer and the coach sends it back: say it again as the mechanism, in plain words.
-->

---
status: in-progress
---

# One step up the <span class="hot">climb</span>

<div class="kt-center">
  <ClimbCheckpoint :done="1" concept="Distillation" domains tall />
</div>

<!--
⏱ 0:30 · script: [CHECKPOINT ClimbCheckpoint "the climb so far"] One step up the *climb* | the stairs to Read and the bridge; under them the CLI's four domains, coach source filled ⏱ 30s
Status: 2026-12-09: the books under the stairs replaced by the CLI's domains (ai-coach apps/cli cli.ts DOMAINS): coach source, learn, exam, teach; the one I stand in is filled.

Remember the stairs? (the stairs, Read lights up, I hop on) Here's where my concept is now. One step: Read. (I hop on, pink) Then the bridge: synthesize. It's not a step of the climb, it's what makes the concept notes the climb runs on. Gemma groups my marks into ideas, up to six, and every idea I pick becomes its own concept note. Here we follow one: Distillation.

(the domains under it) And under the steps, how the coach's CLI sorts them: source, learn, exam, teach. Four commands, coach source, coach learn, coach exam, coach teach. (source, filled) We're in source: taking the book in.

One step. Six to go. And the next one still belongs to taking the book in: Group.
-->

---
status: in-progress
---

# Sort the book into <span class="hot">layers</span>

<div class="kt-center" style="margin-top: 8px">
  <GroupLayers />
</div>

<!--
⏱ 0:50 · script: [STAGE GroupLayers "climb step 2 · coach group"] Sort the book into *layers* | coach group on Building a Second Brain: ten concepts, unsorted, fly into four layers I name (Capture, Organize, Distill, Express, top to bottom), builds-on arrows up the stack, one cycle refused, the rules ticked, Gemma's question ⏱ 35s
Status: moved 2026-12-08 from the phase "Practice the concepts" to after Synthesize: coach group is in the CLI's source domain with read and synthesize (ai-coach cli.ts DOMAINS).

(2, Group) One more step before the coach gets to push: Group. It sits in the CLI next to read and synthesize, under source: it's still taking the book in. (the command) Again one CLI command: coach group, on the whole book.

(the tray) Synthesize left me ten concept notes from Building a Second Brain. A list. Unsorted. Hard to remember.

(the layers) So I group them, and the groups are mine. Some already exist in my knowledge base: Capture and Organize, with concepts from earlier books already in them. I just reuse them. (+ new) The rest I create myself, empty: Distill, Express. Here named after the book; the names are mine to pick. (the chips fly) Then I add the concepts to each group. Every concept goes into exactly one. Green: it belongs there. Distillation, the one we followed, lands in Distill.

(two go red) But I'm not perfect. Executive summary went into Capture, Hemingway bridge into Organize. (Gemma) And here the AI gives me no answers. It doesn't fix it for me. It gives me a hint: an executive summary comes after you've marked up a note. (I think, I move it, green) Right, I write it on top, after I've distilled. So: Distill. Then: a Hemingway bridge is what you leave for your next work session. (green) That's expressing, not organizing. Gemma hints; I think; I move it.

(the arrows) And each layer builds on the one above it: you can't organize what you never captured.

(hints, not answers) That's the rule: Gemma may point at what a concept does, to correct my thinking, but it never names a group or proposes a move. The frame has to be mine.
-->

---
status: in-progress
---

# Two steps up the <span class="hot">climb</span>

<div class="kt-center">
  <ClimbCheckpoint :done="2" concept="Distillation" domains big />
</div>

<!--
⏱ 0:15 · script: [CHECKPOINT ClimbCheckpoint "the climb so far"] Two steps up the *climb* | the stairs to Group; coach source filled, the last stretch of it ⏱ 15s
Status: 2026-12-09: the books under the stairs replaced by the CLI's domains (ai-coach apps/cli cli.ts DOMAINS): coach source, learn, exam, teach; the one I stand in is filled.

(I hop on, step by step) Back to the stairs. Read, synthesize, and now Group. (I land on Group) My concepts sit in groups I made myself.

(source, filled) That's the book taken in: read, synthesized, grouped. Everything the CLI calls source, done.

(next: learn) Next domain: learn. Generate.
-->
