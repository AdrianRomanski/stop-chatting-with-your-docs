---
surface: accent-1
align: center
---

<h1 class="s">Practice the <span class="hot">concepts</span></h1>

<div style="margin-top: 64px">
  <Journey :stops="['stop learning from summaries', 'build the brain', 'practice concepts', 'push the challenge']" :at="2" :from="1" />
</div>

<!--
⏱ 0:08 · script: [PHASE] Practice the *concepts* | the CLI's learn domain: Generate and Elaborate, the two quiet steps before the coach pushes
-->

---
status: in-progress
---

# A name, a blank page, all you <span class="hot">know</span>

<div class="kt-center" style="margin-top: 6px">
  <GenerateGuess />
</div>

<!--
⏱ 0:45 · script: [STAGE GenerateGuess "climb step 3 · coach generate"] A name, a blank page, all you *know* | five beats: name only (Reveal grey, "write first") → I write all I know → reveal: three real core assertions → mark each against what I wrote: got it / wrong / got it → Gemma 12B checks: both got its hold, the wrong one gets a hint on what's wrong → my correction in my own words → solved, passed ⏱ 45s

(3, Generate) The book is in. Now I learn it, and the CLI has a word for this part: learn. Two quiet steps. First, Generate. And it's the strangest one: I answer before I study.

(1, name only) coach generate, on one concept. All I get is its name, Distillation, and a blank page. The note stays closed, the Reveal button is grey. The code won't open the note until I've written.

(2, the page fills) So I write down everything I know about it. I bold what I find interesting, then highlight whole paragraphs, and write a summary on top. Ten words at least; I can type /idk if I really know nothing. (attempted) Stamped.

(3, reveal) Now the note opens: its core assertions.

(4, the lines) I mark each one against what I wrote, myself. Bolding: got it. (red) Highlighting: wrong. Summary: got it.

(5, Gemma 12B) Then the check. Gemma 12B looks for each "got it" in my words: both hold. And on the wrong one, it doesn't tell me the answer. It gives me a hint on what's wrong: "whole paragraphs". So what do I highlight instead?

(the correction) So I fix it myself, in my own words: only parts of the bold get highlighted, not whole paragraphs. Copy six words from the note and it's refused. Gemma checks it: solved. (passed) Passed.

(the close) Not graded. A wrong line, fixed by me, sticks better than a right answer I just read. And the idea comes back tomorrow, for its first spar.
-->

---
status: in-progress
---

# Three steps up the <span class="hot">climb</span>

<div class="kt-center" style="margin-top: 10px">
  <ClimbCheckpoint :done="3" concept="Distillation" domains tall />
</div>

<!--
⏱ 0:20 · script: [CHECKPOINT ClimbCheckpoint "the climb so far"] Three steps up the *climb* | the stairs to Generate, Elaborate next; source ticked, coach learn filled ⏱ 20s
Status: 2026-12-09: the books under the stairs replaced by the CLI's domains (ai-coach apps/cli cli.ts DOMAINS): coach source, learn, exam, teach; the one I stand in is filled.

(the stairs, I hop up) Back to the stairs. Read, the bridge, Group, and now Generate.

(the domains) Source is ticked. (learn, filled) We're in learn now.

(the rows) The book has a frame I built myself. And I've already been wrong about Distillation once, and fixed it.

(next) One more quiet step before the coach pushes: Elaborate.
-->

---
status: in-progress
---

# Elaborate: how does it fit my <span class="hot">world</span>?

<div class="kt-center" style="margin-top: 0px">
  <ElaborateAll />
</div>

<!--
⏱ 1:15 · script: [STEPS ElaborateAll "climb step 4 · elaborate"] Elaborate: how does it fit my *world*? | static, one slide for the whole step (was ElaborateSteps + three ElaborateTurn slides): three columns in the order the coach asks, why · connect · apply; in each, Gemma's question, my answer with the code's check, and what the code needs; at the foot: checked in code, not graded, no review, into ## My elaborations ⏱ 75s
Status: merged 2026-11-16; moved before Retrieve 2026-12-08 (ai-coach f1688f5, 2026-11-29: Elaborate is step 4 in the code). Real: the questions (the code's fixed wording) and the rules. Illustrative: my answers (written 2026-11-14, shortened here).

(4, Elaborate) The second learn step. Generate asked: what do I already know? Elaborate looks outward: how does it fit into everything else I know? coach elaborate asks three questions, always in this order. On Distillation.

(1, why) Why is Distillation built this way? What would break if it were not? My answer: thin layers, because Future Me, opening a note under a deadline, has ten seconds, not ten minutes. Otherwise a wall of text gets skipped. (✓ a reason) The code only takes an answer with a reason in it: because, so that, otherwise. And Gemma may dig with a follow-up: what has to be true for that to work? Each pass keeps only ten to twenty percent of the layer before it.

(2, connect) What everyday thing is it like? No jargon. (my answer) Like reducing a sauce: you simmer it down until only the flavor is left. The way an Executive summary keeps just the one decision that matters. (✓ linked) A real link: connect takes a link to anything: a note, a project, an area. A nice metaphor that links to nothing is still an island. And this is the one question the note's style rewords: this note is Feynman, plain words. You'll meet the four styles in a minute.

(3, apply) Where would you use it this month? In my project, Stop Chatting with Your Docs: five books of notes become this talk, without re-reading twelve hundred pages the night before WAWTech. (✓ 1.Projects) Apply only counts with a project: accepted.

(the foot) No model checks these: plain TypeScript does. Nothing is graded, no review gets scheduled. The answers go into the note, under My elaborations. Step four: done.
-->

---
status: in-progress
---

# Four steps up the <span class="hot">climb</span>

<div class="kt-center" style="margin-top: 0px">
  <ClimbCheckpoint :done="4" concept="Distillation" domains tall />
</div>

<!--
⏱ 0:20 · script: [CHECKPOINT ClimbCheckpoint "the climb so far"] Four steps up the *climb* | the stairs to Elaborate, Retrieve next; source ticked, coach learn filled, exam ahead ⏱ 20s
Status: reworked 2026-12-08: Elaborate is step 4 (ai-coach f1688f5); was the Five steps checkpoint after Retrieve. 2026-12-09: the books under the stairs replaced by the CLI's domains.

(the stairs, I hop up) Back to the stairs. Read, the bridge, Group, Generate, and now Elaborate.

Three more threads to the idea: a reason, a link, a real place. Not graded, no review.

(learn, filled) That closes learn: Generate and Elaborate. (exam, dashed) Next door: exam.

(the rows) So the book has a frame I built myself, I've been wrong about Distillation once and fixed it, and it's tied to my world. That's the soil the coach needs.

(next) Four steps. Now it can push: Retrieve.
-->

---
surface: accent-1
align: center
---

<h1 class="s">Push the <span class="hot">challenge</span></h1>

<div style="margin-top: 64px">
  <Journey :stops="['stop learning from summaries', 'build the brain', 'practice concepts', 'push the challenge']" :at="3" :from="1" />
</div>

<!--
⏱ 0:08 · script: [PHASE] Push the *challenge* | the CLI's exam domain: spar, judge, due (Retrieve and Space); study, a learn command, comes in where a spar fails
-->

---


# Now, <span class="hot">Stress-Test</span> Your Thinking

<div class="kt-questioned">
  <Meme src="/images/memes/dwight-joke.jpg" alt="Dwight Schrute, deadpan: Question: is an eggplant a fruit or a vegetable?" :height="300" />
  <div class="kt-questioned__styles">
    <div class="kt-questioned__head">Coaching Personas</div>
    <ul>
    <li class="is-feynman">feynman</li>
    <li class="is-socratic">socratic</li>
    <li class="is-cornell">cornell</li>
    <li class="is-devil">devil</li>
    </ul>
  </div>
</div>

<style>
.kt-questioned { display: flex; align-items: center; justify-content: center; gap: 72px; margin-top: 28px; }
.kt-questioned__head { margin-bottom: 22px; font-size: 18px; font-weight: 700; color: var(--kt-muted); }
.kt-questioned ul { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 18px; }
.kt-questioned li { margin: 0; padding: 0; font: 700 34px var(--font-family-mono); text-transform: uppercase; letter-spacing: 0.08em; }
.kt-questioned li::before { content: none; }
.kt-questioned .is-feynman { color: var(--kt-info); }
.kt-questioned .is-socratic { color: var(--kt-hot); }
.kt-questioned .is-cornell { color: var(--kt-good); }
.kt-questioned .is-devil { color: var(--kt-warn); }
</style>

<!--
⏱ 0:20 · script: [MEME dwight-joke] Now, *Stress-Test* Your Thinking | Dwight's "Question:" meme, and the four style names under "Coaching Personas", nothing else, no motion; each style gets its own slide next ⏱ 20s

(the meme) Now, stress-test your thinking. Time to be questioned.

(the names) The sparring partner is one small model, Gemma 4B, on my laptop. But it doesn't question everything the same way. It has four styles: Feynman, Socratic, Cornell, and devil's advocate. One at a time.
-->

---
status: in-progress
---

# Feynman: say it in <span class="hot">plain words</span>

<div class="kt-center" style="margin-top: 36px">
  <StyleRound name="feynman" />
</div>

<!--
⏱ 0:30 · script: [STAGE StyleRound feynman] Feynman: say it in *plain words* | the style's card (what this sparring style does), the coach's question and the winning answer

(the card) Feynman stops me from hiding behind fancy buzzwords. We often think we understand a concept just because we know its name. So Feynman mode bans the main keywords from my note, and asks me to explain how the idea works in simple, everyday words.

(the question) In plain words: how do you compress a note?

(winning answer) I bold 10 to 20 percent of the text, the key sentences. Inside the bold, I highlight the best parts, a few words, a phrase, sometimes a whole sentence, so they jump out. Then I write a short summary at the top, in my own words, made from what I bolded and highlighted. So I never have to reread the whole page.
-->

---
status: in-progress
---

# Socratic: defend it against a <span class="hot">counterexample</span>

<div class="kt-center" style="margin-top: 64px">
  <StyleRound name="socratic" />
</div>

<!--
⏱ 0:30 · script: [STAGE StyleRound socratic] Socratic: defend it against a *counterexample* | the style's card (what this sparring style does), the coach's question and the winning answer

(the card) Socratic never asks "what is X". It tests the limits of what I say. I give a general rule that sounds right on the surface, and the coach pushes my own logic to an extreme, to see where it breaks.

(you say) I say: bolding and highlighting make my notes faster to scan. I see the point without rereading the page.

(the coach pushes back) If marking makes scanning faster, why not bold and highlight 70 percent of the text?

(winning answer) Because then nothing stands out. If 70 percent is marked, the marks tell me nothing, and I'm back to reading the whole page. Marks only work when they're rare: that's why I bold only 10 to 20 percent, and highlight only the best of that.
-->

---
status: in-progress
---

# Cornell: the author's <span class="hot">thesis</span>

<div class="kt-center" style="margin-top: 64px">
  <StyleRound name="cornell" />
</div>

<!--
⏱ 0:30 · script: [STAGE StyleRound cornell] Cornell: the author's *thesis* | the style's card (what this sparring style does), the coach's question and the winning answer

(the card) Cornell is built for non-technical books, essays and big ideas. No nitpicking tiny mechanical details: the big picture. What is the author's main argument, and why did they use this story, this metaphor, to prove it?

(the question) What's the author's main claim about distilling?

(winning answer) Notes are for Future You, not for today. Today I know the context, so every note looks clear. In six months that context is gone. Distilling is how I write for that person: the point on top, ready the moment a project needs it.
-->

---
status: in-progress
---

# Devil's advocate: where does it <span class="hot">break</span>

<div class="kt-center" style="margin-top: 64px">
  <StyleRound name="devil" />
</div>

<!--
⏱ 0:30 · script: [STAGE StyleRound devil] Devil's advocate: where does it *break* | the style's card (what this sparring style does), the coach's question and the winning answer

(the card) Devil's advocate: a skeptical teammate in a design review. It assumes my idea works fine on a sunny day, and asks right away what happens when things go wrong in real life: when I'm busy, stressed, or dealing with massive scale.

(the question) Distilling sounds great on a quiet Sunday. But what happens in a crunch week at work, when you have no time for it?

(winning answer) I only distill a note when a project needs it, not the moment I save it. So I can skip a day, and in a crunch week I just focus on the work. Nothing breaks: notes are a marathon, not a sprint.
-->

---
status: in-progress
---

# One round of sparring, one <span class="hot">gap</span>

<div class="kt-center" style="margin-top: 6px">
  <SparRound />
</div>

<!--
⏱ 0:40 · script: [STAGE SparRound "coach spar"] One round of sparring, one *gap* | four beats: pick a concept (Distillation) → pick the coach's style (socratic) → Gemma 4B asks, I answer, vaguely → Gemma 12B verifies each core assertion against my words: no words of mine say it, missed, fail, one gap; next: coach study ⏱ 40s
Status: changed 2026-11-16, the round now fails so the study session can follow. The answer is illustrative.

(1, concept) Sparring starts with a choice: which concept do I want to be sparred on? From the book's concepts, I pick Distillation.

(2, style) Then, how the coach should push me: one of four styles. This time, socratic.

(3, answer) Gemma 4B, the small model, offline, asks. One question at a time, never the answer: highlighting helps, so why not highlight half the page? And I answer, in my own words: it still helps, you see what matters when you skim. Sounds fine, right?

(4, check) But the small model doesn't grade me. A stronger one does: Gemma 12B, still on my laptop. One core assertion at a time, and it only ticks one off when it can quote my own words as evidence. (missed) Here it can't. Nothing I said is about highlighting only inside the bold. (fail) Fail, one gap. (next) So I don't move on. I study.
-->

---
status: in-progress
---

# Study the <span class="hot">gap</span>

<div class="kt-center" style="margin-top: 6px">
  <StudySession />
</div>

<!--
⏱ 0:45 · script: [STAGE StudySession "coach study"] Study the *gap* | four beats: the open gap from the failed round (highlight portions of the bold), coach study → Gemma 4B asks a guiding question, never the answer → try 1: a miss, and the author's words to reread, Building a Second Brain p. 119 → try 2 in my own words: gap closed → coach spar again: pass ⏱ 45s
Status: new 2026-11-16 (ADR-AIC-0017, ADR-AIC-0020); 2026-12-08: kept after SparRound although coach study is in the CLI's learn domain, since it needs a failed round's gap. Real: the rules and the book quote (p. 119). Illustrative: my two tries.

(1, gap) Study is a learn command, but the exam is what sends me there. coach study takes the gap from the round I just failed: the learner highlights portions of the bolded text. Offline, and nothing is recorded. It doesn't change my score.

(2, guide) Gemma asks one guiding question. After you bold, what do you do with only the bold? It points at the gap. It never gives me the answer.

(3, try 1) I try: I highlight what matters. (miss) Still vague. A miss. (the book) So now, and only now, the coach shows me where to look: the author's own words, with the page. Now read through only the bolded passages, and highlight the best of the best. Page 119.

(4, try 2) I put the book away and explain it again, in my words: I reread only my bold, and mark the best few lines of it. (closed) Gap closed. Two tries per gap, and asking for a hint never costs one.

(spar again) But studying isn't the test. The next spar is. (pass) Pass.
-->
