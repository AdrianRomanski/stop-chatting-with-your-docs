
# Back on the <span class="hot">train</span>

<div class="kt-center" style="margin-top: 22px">
  <BackOnTrain />
</div>

<!--
⏱ 0:30 · script: [STAGE BackOnTrain "where it started"] Back on the *train* | bookend to TrainOffline, three beats on the same PKP Intercity laptop: offline sparring, five minutes of train Wi-Fi to get judged, then "no internet. again."; the doubt "How can I know that I understand it?" is struck and answered "I explain it. offline, then judged" ⏱ 30s

Remember the train? No signal, a finished book, and one question: how can I know that I understand it?

(no internet) Same train. Still no internet. But now Gemma asks me. (the question) Why does highlighting go inside the bold? (my answer) Each layer keeps only the best of the one before. (covered) Covered. Offline.

(Wi-Fi, the countdown) And then, a miracle: the train Wi-Fi comes back. For about five minutes. That's all I need. (Argon) The judge gets my answer, never my notes. (pass) Pass. Next review in a week.

(no internet. again.) And it's gone again. Doesn't matter. I'm already judged.

(the doubt, struck) That's how I know I understand it. I explain it, offline, and then I get judged.

One step is still open.

(If asked: this slide is the loop as I use it, not a recorded session; my real first session is the one on the AnswerGap slide ("It found the gap I couldn't see"), and that one failed.)
-->

---

# Five books, one <span class="hot">talk</span>

<div class="kt-center" style="margin-top: 4px; zoom: 0.95">
  <BooksToTalk />
</div>

<!--
⏱ 0:20 · script: [STAGE BooksToTalk "how this talk was made"] Five books, one *talk* | the five covers land, their lines run into notes → distill → concepts → this talk ⏱ 20s

(the books) Everything you heard today started here. Building a Second Brain: my notes are a resource, not a graveyard. Make It Stick: recalling beats rereading. Feynman: if you can't explain it plainly, you don't get it. Farnsworth's Socratic Method: claim, why, counterexample. And Tomorrowmind: hand all your thinking to AI and you lose the resilience to adapt; use it as a coach and you keep it.

(notes) I read them and marked what resonated. (distill) I distilled the marks, layer by layer. (concepts) I turned them into concepts, one idea in my words, and the coach sparred with me on them.

(this talk) And from those concepts, I built this talk.
-->

---
status: in-progress
---

# The last step was this <span class="hot">talk</span>

<div class="kt-center" style="margin-top: 4px">
  <TeachTalk />
</div>

<!--
⏱ 0:25 · script: [PAYOFF TeachTalk "climb step 7 · teach"] The last step was this *talk* | pays off slide 9's summit (TEACH, the Protégé Effect) and slide 29's step 7: the stairs, on a cinema screen, light up to Teach, flag and confetti, "this talk"; below, a lecture hall, rows A–C, lights up: the students, you; the WAWTech logo and the Growth Stage at the foot ⏱ 25s

(the stairs light up, I hop) Remember the top of the stairs? Teach. The Protégé Effect: you understand something best when you have to explain it to someone else.

(the flag) So, what about teaching? Ladies and gentlemen: I just did it. (this talk) The last step of my climb was this talk.

(the hall lights up, row by row) And the students were you, here at WAWTech, on the Growth Stage. Every slide, I had to explain it without the notes in front of me, and every question you'll ask me in a minute is the misconception check.

Thank you.
-->
---
align: center
---

<div class="kt-endwrap">
<EndCard :tags="['Design Systems', 'A11Y', 'Nx Architecture', 'Good Ways of using AI']">
  <div class="kt-julian">
    <div class="kt-julian__line">
      <img src="/images/people/julian-jandl.jpg" alt="Julian Jandl">
      <div class="kt-julian__bubble"><b>Julian:</b> “Adrian, you always spend too much time on slides. Last time: <b>100 hours</b>. Here, take my skill.”</div>
    </div>
    <div class="kt-julian__line is-me">
      <div class="kt-julian__bubble is-me"><b>Me, having way too much fun with it:</b> <b class="hot">150 hours</b> 😄</div>
      <img src="/images/speaker.webp" alt="Adrian Romanski">
    </div>
  </div>
</EndCard>
<div class="kt-endqrs">
  <div class="kt-endqrs__item">
    <div class="kt-endqrs__img"><img src="/images/qr/pushbased.svg" alt="QR code to push-based.io"></div>
    <span>Learn about<br>PushBased</span>
  </div>
  <div class="kt-endqrs__item">
    <QR url="https://github.com/push-based/ai-performance-coach" :size="104" />
    <span>Try the coach</span>
    <small>the repo on GitHub</small>
  </div>
</div>
</div>

<style>
/* four longer interests: a 2 × 2 grid, no separators */
:global(.kt-end__tags) { display: grid !important; grid-template-columns: auto auto; justify-content: start; column-gap: 32px; row-gap: 6px; font-size: 24px !important; }
:global(.kt-end__tags i) { display: none; }
:global(.kt-end__tags span) { white-space: nowrap; }
/* the thank-you to Julian: a short chat, his line, then mine */
.kt-julian { display: flex; flex-direction: column; gap: 12px; margin: 4px 0 20px; }
.kt-julian__line { display: flex; align-items: center; gap: 10px; }
.kt-julian__line.is-me { justify-content: flex-end; }
.kt-julian__line img { width: 68px; height: 68px; border-radius: 50%; object-fit: cover; flex: none; border: 2px solid var(--kt-card-line); }
.kt-julian__bubble { max-width: 560px; padding: 12px 16px; border-radius: 18px 18px 18px 4px; background: var(--kt-card); border: 1.5px solid var(--kt-card-line); font-size: 20px; line-height: 1.3; color: var(--kt-fg); }
.kt-julian__bubble.is-me { border-radius: 18px 18px 4px 18px; border-color: var(--kt-hot); background: color-mix(in srgb, var(--kt-hot) 10%, var(--kt-bg)); }
.kt-julian__bubble b { color: var(--kt-heading); white-space: nowrap; }
.kt-julian__bubble b.hot { color: var(--kt-hot); }
/* two QR codes in the card's right column, stacked: PushBased, then the repo */
.kt-endwrap { position: relative; }
:global(.kt-end__grid.no-qr) { grid-template-columns: 184px 1fr 190px !important; }
.kt-endqrs { position: absolute; right: 0; top: 96px; bottom: 24px; width: 190px; display: flex; flex-direction: column; justify-content: center; gap: 18px; }
.kt-endqrs__item { display: flex; flex-direction: column; align-items: center; gap: 6px; text-align: center; }
/* the SVG brings its own white background and quiet zone */
.kt-endqrs__img { width: 120px; height: 120px; border-radius: var(--radius-lg); overflow: hidden; }
.kt-endqrs__img img { display: block; width: 100%; height: 100%; }
.kt-endqrs__item span { font-size: 20px; font-weight: 800; line-height: 1.15; color: var(--kt-hot); }
.kt-endqrs__item small { font: 600 12px/1.35 var(--font-family-mono); color: var(--kt-muted); }
</style>

<!--
⏱ 0:20 · script line 84: [END] | EndCard, two QR codes: PushBased (push-based.io, made with QRCode Monkey) and the coach's repo (github.com/push-based/ai-performance-coach); the thank-you to Julian Jandl for the slide-building skill, as a chat

Thank you. And one more thank-you, to Julian. (his bubble) He told me: Adrian, you always spend too much time on slides, last time it was a hundred hours. Here, take my skill, it'll make it faster. (my bubble) And I was having so much fun with it that this one took a hundred and fifty. (laugh) I hope you enjoyed the presentation. Want to learn about PushBased? That's the top QR code. And if you want to try the coach: the bottom one is the repo.
-->
