<script setup lang="ts">
import { computed, useId } from 'vue'
import { useTimeline } from '../theme/composables/useTimeline'

/**
 * Where the concept stands on the climb (MasteryStairs) after a phase of the talk, and what that phase gave it.
 * 1. the seven steps, dim, with Synthesize between Read and Group: not one of the climb's steps in the code
 *    (coach synthesize is the bridge that makes the concept notes the climb runs on), so it is a block of its
 *    own with the concept's diamond, in hot. The ones done light up in their book's color (Read Second Brain
 *    blue, Group..Space Make It Stick green, Teach yellow) and I hop up block by block onto the last one done;
 *    the next one gets a dashed "next"
 * 2. no terminal: the stairs, the books under them and what the phase gave carry it
 * 3. what the phase gave: either rows (`gained`), one at a time, or a trail of cards (`flow`), left to right,
 *    each with a little page: raw text → read (my notes) → distilled (bold, highlight) → ◆ concept note; with
 *    `never` a dashed arc runs under the cards from the first to the last, crossed: never straight from it
 * Props:
 * - `done`: how many of the climb's seven steps are done, from the bottom (1 = Read), in the code's order
 *   (ai-performance-coach f1688f5, 2026-11-29: Elaborate is step 4, before Retrieve)
 * - `synthesized`: the concept note exists (default true: a checkpoint always follows a concept)
 * - `concept`: the concept note's title, as `coach progress` prints it
 * - `gained`: rows of what the phase gave; `step` names the step it came from (or 'concept' for the note)
 * - `flow`: cards { kind: raw | read | distill | concept, title, lines, via? }; replaces `gained`. `via` names
 *   the bridge into the card: a wide pink arrow with its name on a pill and the command under it
 *   (`via: 'synthesize'` on the concept card: coach synthesize turns the distilled marks into the concept)
 * - `never`: the label on the crossed arc under the flow
 * - `books`: under the stairs, which book each step comes from, as brackets: Building a Second Brain over
 *   Read, the bridge, Group and Generate (synthesize the concepts, connect them); Make It Stick over Group to
 *   Space; Richard Feynman's Mental Models (the Protégé Effect) under Teach. The two books overlap on Group and
 *   Generate. Under the steps that question in a coaching style (Elaborate, Retrieve, Space: elaborate, spar,
 *   study), the styles' books: The Socratic Method, Feynman's Mental Models. Under everything, Tomorrowmind:
 *   a concept from it in every step, and the spark for the app. `books` alone shows only the stretch already
 *   climbed; `books="all"` shows every book, whole. `covers` puts each book's cover beside its name.
 * - `domains`: under the stairs, in place of the books, the coach CLI's domains each step runs in (ai-coach
 *   apps/cli cli.ts DOMAINS, 2026-12-08), as brackets on one row with the command on a pill: coach source
 *   (Read, the bridge, Group), coach learn (Generate, Elaborate), coach exam (Retrieve, Space), coach teach
 *   (Teach); the colors are AppFlow's (source blue, learn green, exam red, teach gold), and a climbed step
 *   lights in its domain's color. All four always show, so the audience sees where we are: the domains
 *   behind me ticked, the one I stand in filled, the ones ahead dashed and dim
 * - `tall`: taller steps and bigger names, for the stairs alone on a slide
 * - `big`: the stairs fill the slide edge to edge: taller and wider steps, a bigger me, summary and words
 * - `outsourced`: the synthesis handed to the AI: no bridge tag on Synthesize, a summary.md made by Gemini
 *   drops onto it and pours its words, a waterfall off its edge, into my mouth on Read; then I jump at the
 *   summary, bounce off it (it wobbles) and fall back to the floor, onto my side
 */
type Gain = { step: string; text: string }
type Card = { kind: 'raw' | 'read' | 'distill' | 'concept'; title: string; lines: string[]; via?: string }
const props = withDefaults(defineProps<{
  done: number; concept: string; synthesized?: boolean; gained?: Gain[]; flow?: Card[]; never?: string; books?: boolean | 'all'; covers?: boolean; domains?: boolean; tall?: boolean; big?: boolean; outsourced?: boolean
}>(), { synthesized: true, gained: () => [], flow: () => [], books: false, covers: false, domains: false, tall: false, big: false, outsourced: false })

const NAMES = ['Read', 'Group', 'Generate', 'Elaborate', 'Retrieve', 'Space', 'Teach']
const BOOK = (k: number) => (k === 0 ? 'basb' : k === 6 ? 'teach' : 'mis')

// `tall`: the stairs alone on the slide, so taller steps and bigger names
// `big`: the stairs fill the slide, wider than the content box (VBW), into the side padding
// with books under them, the big stairs give up some height to the book rows
const GROUND = props.big ? (props.books ? 240 : props.domains ? 310 : 380) : props.tall ? 240 : 150
const BASE = props.big ? (props.books ? 62 : props.domains ? 84 : 100) : props.tall ? 50 : 34 // the first step's height
const RISE = props.big ? (props.books ? 24 : props.domains ? 30 : 38) : props.tall ? 22 : 14 // each step this much higher than the one before
const LBL = props.big ? 1.5 : props.tall ? 1.3 : 1 // the names and tags inside a step
const X0 = props.big ? 64 : 60 // the first step's left edge
const COL = props.big ? 116 : 101
const W = props.big ? 106 : 92
const VBW = props.big ? X0 + 7 * COL + W + 14 : 880
const R = props.big ? 26 : 19 // my face's radius
const K = props.big ? 1.35 : 1 // the summary and its words
// the CLI domain each block runs in (block index: Read 0, Synthesize 1, Group 2, … Teach 7)
const DOMAIN_OF = (i: number) => (i <= 2 ? 'source' : i <= 4 ? 'learn' : i <= 6 ? 'exam' : 'teach')
// the blocks: the seven steps (k = the step's index in the code), Synthesize slotted in after Read
const blocks = [
  { name: 'Read', k: 0 },
  { name: 'Synthesize', k: -1 },
  ...NAMES.slice(1).map((name, i) => ({ name, k: i + 1 })),
].map((b, i) => ({
  ...b,
  i,
  x: X0 + i * COL,
  top: GROUND - BASE - i * RISE,
  book: props.domains ? `d-${DOMAIN_OF(i)}` : b.k < 0 ? 'synth' : BOOK(b.k),
  done: b.k < 0 ? props.synthesized : b.k < props.done,
}))
const lastBlock = blocks.reduce((m, b) => (b.done ? b.i : m), -1)
const BOOK_ROW = props.covers ? (props.big ? 50 : 58) : 20
const COVER = props.big ? { w: 32, h: 46 } : { w: 34, h: 50 }
// which book each block comes from; only the stretch already climbed shows, and empty rows close up
const bookList = [
  { name: 'Building a Second Brain', from: 0, to: 3, row: 0, key: 'basb', end: false, covers: ['building-a-second-brain.webp'] },
  { name: "Richard Feynman's Mental Models", from: 7, to: 7, row: 0, key: 'teach', end: true, covers: ['richard-feynmans-mental-models.jpg'] },
  { name: 'Make It Stick', from: 2, to: 6, row: 1, key: 'mis', end: false, covers: ['make-it-stick.jpg'] },
  { name: "styles: The Socratic Method · Feynman's Mental Models", from: 4, to: 6, row: 2, key: 'style', end: true, covers: ['the-socratic-method.jpg', 'richard-feynmans-mental-models.jpg'] },
  { name: 'Tomorrowmind', from: 0, to: 7, row: 3, key: 'tm', end: false, covers: ['tomorrowmind.webp'] },
]
  .filter(b => props.books && (props.books === 'all' || b.from <= lastBlock))
  .map(b => ({ ...b, to: props.books === 'all' ? b.to : Math.min(b.to, lastBlock) }))
const usedRows = [...new Set(bookList.map(b => b.row))].sort()
const placed = bookList.map(b => {
  const x1 = X0 + b.from * COL + 4
  const x2 = X0 + b.to * COL + W - 4
  const coversW = props.covers ? b.covers.length * (COVER.w + 6) : 0
  // the covers sit at the label's start: after x1, or before the label when it ends at x2
  const labelW = b.name.length * (props.big ? 8.4 : props.covers ? 7.6 : 6.6)
  const coverX = b.end ? x2 - labelW - coversW - 2 : x1 + 6
  return {
    ...b, x1, x2,
    y: GROUND + 12 + usedRows.indexOf(b.row) * BOOK_ROW,
    coverX,
    textX: b.end ? x2 : x1 + 6 + coversW + (props.covers ? 4 : 0),
  }
})
// with books, a climbed block takes the colors of the books over it, as vertical stripes (Read: Building a
// Second Brain blue, Tomorrowmind white; Group: blue, Make It Stick green, white; …)
const BOOK_ORDER = ['basb', 'mis', 'style', 'teach', 'tm']
const stripes = (i: number) => BOOK_ORDER.filter(k => placed.some(b => b.key === k && b.from <= i && i <= b.to))
const striped = blocks.map(b => {
  const keys = stripes(b.i)
  return { i: b.i, keys, stops: keys.flatMap((k, j) => [{ k, o: j / keys.length }, { k, o: (j + 1) / keys.length }]) }
})
const BOOKS_H = usedRows.length ? usedRows.length * BOOK_ROW + 8 : 0
// the CLI's domains, one row under the stairs: behind me done, the one I stand in now, the rest ahead
const DOM_H = props.domains ? (props.big ? 48 : 44) : 0
const domainRow = !props.domains ? [] : [
  { key: 'source', from: 0, to: 2 },
  { key: 'learn', from: 3, to: 4 },
  { key: 'exam', from: 5, to: 6 },
  { key: 'teach', from: 7, to: 7 },
].map(d => {
  const x1 = X0 + d.from * COL + 4
  const x2 = X0 + d.to * COL + W - 4
  const pw = Math.min(x2 - x1, props.big ? 136 : 124)
  return {
    ...d, x1, x2, cx: (x1 + x2) / 2, pw,
    state: lastBlock >= d.from && lastBlock <= d.to ? 'now' : lastBlock > d.to ? 'done' : 'open',
  }
})
const TY = GROUND + 16 + BOOKS_H + DOM_H // what the phase gave starts here
const nextBlock = blocks.find(b => !b.done)?.i ?? -1
const next = props.done < NAMES.length ? props.done : -1

const HOP = 0.7
const HOP_FOR = 0.26 // one hop; the same as TeachTalk, so every climb moves at the same speed
const HOP_DT = 0.3
const LIT = (i: number) => HOP + i * HOP_DT + HOP_FOR // a block lights as I land on it
const CMD = Math.max(1.9, LIT(lastBlock) + 0.4)
const OUT = CMD + 0.9
const GAIN = OUT + 0.9
const CARD_DT = 0.55
const NEVER = GAIN + props.flow.length * CARD_DT + 0.3
// outsourced: Gemini's summary drops onto Synthesize once I'm on my step; I jump at it, hit it, bounce off
const GEM = LIT(lastBlock) + 0.5
const POUR = GEM + 0.6 // the words start falling from the summary into my mouth
const POUR_N = 6
const POUR_DT = 0.45
const POUR_FOR = 0.7
const WORDS = ['tokens', 'primitives', 'components', 'patterns', 'obviously', 'easy']
const JUMP = props.outsourced ? POUR + (POUR_N - 1) * POUR_DT + POUR_FOR + 0.4 : GEM + 1
const JUMP_FOR = 0.35
const HIT = JUMP + JUMP_FOR
const FALL_FOR = 0.75
const { t, at } = useTimeline(Math.max(GAIN + props.gained.length * 0.45, NEVER, props.outsourced ? HIT + FALL_FOR : 0) + 0.8)

// the flow: four cards under the terminal, arrows between them
const FY = TY + 4
const GAP = 30
const VIA_GAP = 120
const CH = 86
const gaps = props.flow.map((c, i) => (i === 0 ? 0 : c.via ? VIA_GAP : GAP))
const CW = (864 - gaps.reduce((a, b) => a + b, 0)) / Math.max(1, props.flow.length)
const cards = computed(() => props.flow.map((c, i) => ({
  ...c, i, gap: gaps[i], x: 8 + i * CW + gaps.slice(0, i + 1).reduce((a, b) => a + b, 0),
})))
const booksRows = placed
const H = props.flow.length ? FY + CH + (props.never ? 48 : 12) : TY + 8 + props.gained.length * 40
const uid = useId()
const face = `kt-climbcp-face-${uid}`

// outsourced: the summary on Synthesize, its top left corner
const synth = blocks.find(b => b.k < 0)!
const SUM = { x: synth.x + W / 2 - 30 * K, y: synth.top - 78 * K, w: 60 * K, h: 74 * K }

// the waterfall: each word leaves the summary's left edge, curls over and drops into my mouth on Read
const drops = computed(() => {
  if (!props.outsourced) return []
  const a = stops[stops.length - 1]
  // words hang left of their point (anchored at the end), so they slide off the card's left edge
  const p0 = { x: SUM.x - 4, y: SUM.y + 34 * K }
  const p1 = { x: SUM.x - 20 * K, y: SUM.y + 26 * K }
  const p2 = { x: a.x + 6 * K, y: a.y + R * 0.47 }
  return Array.from({ length: POUR_N }, (_, i) => {
    const p = (t.value - POUR - i * POUR_DT) / POUR_FOR
    if (p <= 0 || p >= 1) return null
    const q = p ** 1.3 // gravity: slower off the edge, fast into the mouth
    const u = 1 - q
    return {
      i, word: WORDS[i % WORDS.length],
      x: u * u * p0.x + 2 * u * q * p1.x + q * q * p2.x,
      y: u * u * p0.y + 2 * u * q * p1.y + q * q * p2.y,
      size: 12 * K * (1 - 0.55 * q),
      o: q > 0.8 ? (1 - q) / 0.2 : Math.min(1, p * 6),
    }
  }).filter(Boolean) as { i: number; word: string; x: number; y: number; size: number; o: number }[]
})

// I start on the ground left of the stairs and hop block by block onto the last one done
const START = { x: X0 - R - 13, y: GROUND - R - 3 }
const stops = [START, ...blocks.slice(0, lastBlock + 1).map(b => ({ x: b.x + W / 2, y: b.top - R - 3 }))]
const me = computed(() => {
  let pos = stops[0]
  for (let i = 0; i < stops.length - 1; i++) {
    const p = Math.min(1, Math.max(0, (t.value - HOP - i * HOP_DT) / HOP_FOR))
    if (p <= 0) break
    const a = stops[i]
    const b = stops[i + 1]
    pos = { x: a.x + (b.x - a.x) * p, y: a.y + (b.y - a.y) * p - 40 * Math.sin(Math.PI * p) }
  }
  if (!props.outsourced || t.value < JUMP) return { ...pos, rot: 0 }
  const a = stops[stops.length - 1]
  const hit = { x: SUM.x - R, y: SUM.y + 30 * K }
  if (t.value < HIT) {
    // the jump at the summary: up and over, into its left side
    const p = (t.value - JUMP) / JUMP_FOR
    return { x: a.x + (hit.x - a.x) * p, y: a.y + (hit.y - a.y) * p - 34 * Math.sin(Math.PI * p), rot: 0 }
  }
  // bounced off: back over Read, down to the floor left of the stairs, tumbling onto my side
  const p = Math.min(1, (t.value - HIT) / FALL_FOR)
  const end = { x: X0 - R - 7, y: GROUND - R }
  return {
    x: hit.x + (end.x - hit.x) * Math.sin((Math.PI / 2) * p),
    y: hit.y + (end.y - hit.y) * p * p - 30 * Math.sin(Math.PI * Math.min(1, p * 1.4)),
    rot: -90 * p,
  }
})

</script>

<template>
  <svg class="kt-climbcp" :class="{ 'has-covers': covers, 'is-tall': tall, 'is-big': big }" :viewBox="`0 0 ${VBW} ${H}`" role="img"
    :aria-label="`The climb of ${concept}: ${blocks.map(b => (b.done ? 'done ' : 'open ') + b.name).join(', ')}. Synthesize, between Read and Group, makes the concept note. I stand on ${blocks[lastBlock]?.name ?? 'the ground'}. What this phase gave: ${[...gained.map(g => g.text), ...flow.map(c => `${c.title}, ${c.lines.join(' ')}`)].join('; ')}.${never ? ` ${never}.` : ''}`">
    <defs>
      <clipPath :id="face" clipPathUnits="objectBoundingBox"><circle cx="0.5" cy="0.5" r="0.5" /></clipPath>
      <linearGradient v-for="g in striped.filter(g => g.keys.length)" :id="`${face}-st${g.i}`" :key="g.i" x1="0" y1="0" x2="1" y2="0">
        <stop v-for="(st, j) in g.stops" :key="j" :offset="st.o" class="kt-climbcp__stop" :class="`is-${st.k}`" />
      </linearGradient>
    </defs>

    <!-- the stairs -->
    <path :d="`M8 ${GROUND} H ${VBW - 8}`" class="kt-climbcp__ground" />
    <g v-for="b in blocks" :key="b.name">
      <rect :x="b.x" :y="b.top" :width="W" :height="GROUND - b.top" rx="9" class="kt-climbcp__step"
        :class="[striped[b.i].keys.length ? 'is-books' : `is-${b.book}`, { 'is-lit': b.done && at(LIT(b.i)), 'is-next': b.i === nextBlock && !outsourced && at(OUT) }]" />
      <!-- the books' colors over a climbed block: a tinted fill and an outline in stripes -->
      <g v-if="striped[b.i].keys.length" class="kt-climbcp__striped" :class="{ 'is-lit': b.done && at(LIT(b.i)) }">
        <rect :x="b.x" :y="b.top" :width="W" :height="GROUND - b.top" rx="9" :fill="`url(#${face}-st${b.i})`" class="kt-climbcp__stfill" />
        <rect :x="b.x" :y="b.top" :width="W" :height="GROUND - b.top" rx="9" fill="none" :stroke="`url(#${face}-st${b.i})`" class="kt-climbcp__stline" />
      </g>
      <text :x="big ? b.x + W / 2 : b.x + 8" :y="b.top + 20 * LBL" :text-anchor="big ? 'middle' : 'start'" class="kt-climbcp__name" :class="{ 'is-open': !b.done }">{{ b.name }}</text>
      <!-- on the bridge the dashed outline alone says next -->
      <text v-if="b.i === nextBlock && b.k >= 0 && !outsourced" :x="big ? b.x + W / 2 : b.x + 8" :y="b.top + 38 * LBL" :text-anchor="big ? 'middle' : 'start'" class="kt-climbcp__next" :class="{ 'is-on': at(OUT) }">next</text>
    </g>

    <!-- which book each step comes from -->
    <g v-for="b in booksRows" :key="b.name" class="kt-climbcp__fade" :class="{ 'is-on': at(CMD - 0.3) }">
      <path :d="`M${b.x1} ${b.y - 6} V ${b.y} H ${b.x2} V ${b.y - 6}`" class="kt-climbcp__bracket" :class="`is-${b.key}`" />
      <template v-if="covers">
        <g v-for="(c, k) in b.covers" :key="c">
          <rect :x="b.coverX + k * (COVER.w + 6) + 2" :y="b.y + 6" :width="COVER.w" :height="COVER.h" rx="3" class="kt-climbcp__covershadow" />
          <image :href="`/images/books/${c}`" :x="b.coverX + k * (COVER.w + 6)" :y="b.y + 4" :width="COVER.w" :height="COVER.h" preserveAspectRatio="xMidYMid slice" />
          <rect :x="b.coverX + k * (COVER.w + 6)" :y="b.y + 4" :width="COVER.w" :height="COVER.h" rx="2" class="kt-climbcp__cover" />
        </g>
      </template>
      <text :x="b.textX" :y="b.y + (covers ? 33 : 13)" :text-anchor="b.end ? 'end' : 'start'" class="kt-climbcp__book" :class="`is-${b.key}`">{{ b.name }}</text>
    </g>

    <!-- the CLI's domains: where we are -->
    <g v-for="d in domainRow" :key="d.key" class="kt-climbcp__fade" :class="{ 'is-on': at(CMD - 0.3) }">
      <path :d="`M${d.x1} ${GROUND + 6} V ${GROUND + 12} H ${d.x2} V ${GROUND + 6}`" class="kt-climbcp__dbracket" :class="[`is-${d.key}`, `is-${d.state}`]" />
      <rect :x="d.cx - d.pw / 2" :y="GROUND + 18" :width="d.pw" :height="big ? 26 : 24" rx="12" class="kt-climbcp__dpill"
        :class="[`is-${d.key}`, `is-${d.state}`, { 'is-here': d.state === 'now' && at(OUT) }]" />
      <text :x="d.cx" :y="GROUND + (big ? 36 : 34.5)" text-anchor="middle" class="kt-climbcp__dname"
        :class="[`is-${d.key}`, `is-${d.state}`, { 'is-here': d.state === 'now' && at(OUT) }]">{{ d.state === 'done' ? '✓ ' : '' }}coach {{ d.key }}</text>
    </g>

    <!-- the AI took the synthesis step: its summary sits on it -->
    <g v-if="outsourced" class="kt-climbcp__gem" :class="{ 'is-on': at(GEM) }">
      <g class="kt-climbcp__sum" :class="{ 'is-hit': at(HIT) }">
        <rect :x="SUM.x" :y="SUM.y" :width="SUM.w" :height="SUM.h" rx="6" class="kt-climbcp__sumpage" />
        <image href="/images/logos/gemini-mark.png" :x="SUM.x + SUM.w / 2 - 12 * K" :y="SUM.y + 8 * K" :width="24 * K" :height="24 * K" />
        <rect v-for="(w, k) in [40, 34, 40, 26]" :key="k" :x="SUM.x + 10 * K" :y="SUM.y + (40 + k * 8) * K" :width="w * K" :height="3.5 * K" :rx="1.75 * K" class="kt-climbcp__sumline" />
      </g>
      <text :x="SUM.x + SUM.w / 2" :y="SUM.y - 9 * K" text-anchor="middle" class="kt-climbcp__sumname">summary.md</text>
    </g>

    <!-- the summary's words, poured into my mouth -->
    <text v-for="d in drops" :key="d.i" :x="d.x" :y="d.y" :font-size="d.size" :opacity="d.o" text-anchor="end"
      class="kt-climbcp__drop">{{ d.word }}</text>

    <!-- me -->
    <g class="kt-climbcp__me" :class="{ 'is-on': at(0.2) }" :transform="`rotate(${me.rot} ${me.x} ${me.y})`">
      <circle :cx="me.x" :cy="me.y" :r="R + 4" class="kt-climbcp__glow" />
      <image href="/images/speaker.webp" :x="me.x - R" :y="me.y - R" :width="2 * R" :height="2 * R" :clip-path="`url(#${face})`"
        preserveAspectRatio="xMidYMid slice" />
      <circle :cx="me.x" :cy="me.y" :r="R" class="kt-climbcp__ring" />
    </g>


    <!-- what this phase gave -->
    <g v-for="(g, i) in gained" :key="g.text" class="kt-climbcp__gain" :class="{ 'is-on': at(GAIN + i * 0.45) }">
      <rect x="8" :y="TY + 8 + i * 40" width="864" height="32" rx="8" class="kt-climbcp__row" :class="`is-${g.step}`" />
      <text x="24" :y="TY + 29 + i * 40" class="kt-climbcp__tag" :class="`is-${g.step}`">{{ g.step === 'concept' ? '◆ concept' : `✓ ${g.step}` }}</text>
      <text x="150" :y="TY + 29 + i * 40" class="kt-climbcp__text">{{ g.text }}</text>
    </g>

    <!-- or the trail: what I made, left to right -->
    <g v-if="never" class="kt-climbcp__fade" :class="{ 'is-on': at(NEVER) }">
      <path :d="`M${cards[0].x + CW / 2} ${FY + CH + 2} C ${cards[0].x + CW / 2} ${FY + CH + 46}, ${cards[cards.length - 1].x + CW / 2} ${FY + CH + 46}, ${cards[cards.length - 1].x + CW / 2} ${FY + CH + 2}`"
        class="kt-climbcp__never" />
      <rect x="290" :y="FY + CH + 22" width="300" height="26" rx="13" class="kt-climbcp__neverpill" />
      <text x="440" :y="FY + CH + 40" text-anchor="middle" class="kt-climbcp__nevertext">✗ {{ never }}</text>
    </g>
    <g v-for="c in cards" :key="c.title" class="kt-climbcp__gain" :class="{ 'is-on': at(GAIN + c.i * CARD_DT) }">
      <path v-if="c.i > 0" :d="`M${c.x - c.gap + 4} ${FY + CH / 2} H ${c.x - 6}`" class="kt-climbcp__arrow" :class="{ 'is-via': c.via }" />
      <path v-if="c.i > 0" :d="`M${c.x - 13} ${FY + CH / 2 - 6} L ${c.x - 5} ${FY + CH / 2} L ${c.x - 13} ${FY + CH / 2 + 6}`" class="kt-climbcp__arrow" :class="{ 'is-via': c.via }" />
      <g v-if="c.via">
        <rect :x="c.x - c.gap / 2 - 50" :y="FY + CH / 2 - 12" width="94" height="24" rx="12" class="kt-climbcp__viapill" />
        <text :x="c.x - c.gap / 2 - 3" :y="FY + CH / 2 + 4.5" text-anchor="middle" class="kt-climbcp__via">{{ c.via }}</text>
        <text :x="c.x - c.gap / 2 - 3" :y="FY + CH / 2 + 28" text-anchor="middle" class="kt-climbcp__viacmd is-hot">creates</text>
        <text :x="c.x - c.gap / 2 - 3" :y="FY + CH / 2 + 41" text-anchor="middle" class="kt-climbcp__viacmd is-hot">concepts</text>
        <text :x="c.x - c.gap / 2 - 3" :y="FY + CH / 2 - 20" text-anchor="middle" class="kt-climbcp__viacmd is-hot">bridge</text>
      </g>
      <rect :x="c.x" :y="FY" :width="CW" :height="CH" rx="10" class="kt-climbcp__card" :class="`is-${c.kind}`" />
      <!-- the little page -->
      <g v-if="c.kind !== 'concept'">
        <rect :x="c.x + 12" :y="FY + 16" width="40" height="54" rx="3" class="kt-climbcp__page" />
        <rect v-for="j in 6" :key="j" :x="c.x + 18" :y="FY + 20 + j * 7" :width="j % 3 === 0 ? 18 : 28" height="2.5" rx="1"
          class="kt-climbcp__pline" :class="{ 'is-bold': c.kind === 'distill' && (j === 2 || j === 3) }" />
        <rect v-if="c.kind === 'distill'" :x="c.x + 16" :y="FY + 39" width="24" height="7" rx="1.5" class="kt-climbcp__hl" />
        <rect v-if="c.kind === 'read'" :x="c.x + 34" :y="FY + 48" width="24" height="26" rx="3" class="kt-climbcp__note" />
        <path v-if="c.kind === 'read'" :d="`M${c.x + 38} ${FY + 56} h 15 M${c.x + 38} ${FY + 62} h 11 M${c.x + 38} ${FY + 68} h 13`" class="kt-climbcp__noteline" />
      </g>
      <path v-else :d="`M${c.x + 32} ${FY + 18} L ${c.x + 54} ${FY + 43} L ${c.x + 32} ${FY + 68} L ${c.x + 10} ${FY + 43} Z`" class="kt-climbcp__diamond" />
      <text :x="c.x + 62" :y="FY + 32" class="kt-climbcp__ctitle" :class="`is-${c.kind}`">{{ c.title }}</text>
      <text v-for="(l, j) in c.lines" :key="l" :x="c.x + 62" :y="FY + 52 + j * 16" class="kt-climbcp__cline">{{ l }}</text>
    </g>
  </svg>
</template>

<style>
.kt-climbcp { width: 880px; height: auto; overflow: visible; }
.kt-climbcp__ground { stroke: var(--kt-line-strong); stroke-width: 2; }

.kt-climbcp__step {
  fill: color-mix(in srgb, var(--kt-fg) 4%, var(--kt-bg));
  stroke: var(--kt-line-strong);
  stroke-width: 1.5;
  transition: fill 0.4s, stroke 0.4s;
}
.kt-climbcp__step.is-lit.is-basb { fill: color-mix(in srgb, var(--kt-info) 22%, var(--kt-bg)); stroke: var(--kt-info); stroke-width: 2; }
.kt-climbcp__step.is-lit.is-mis { fill: color-mix(in srgb, var(--kt-good) 22%, var(--kt-bg)); stroke: var(--kt-good); stroke-width: 2; }
.kt-climbcp__step.is-lit.is-teach { fill: color-mix(in srgb, var(--kt-warn) 26%, var(--kt-bg)); stroke: var(--kt-warn); stroke-width: 2; }
.kt-climbcp__step.is-next { stroke: var(--kt-c-primary-soft); stroke-dasharray: 6 5; stroke-width: 2; }
.kt-climbcp__step.is-lit.is-d-source { fill: color-mix(in srgb, var(--kt-info) 22%, var(--kt-bg)); stroke: var(--kt-info); stroke-width: 2; }
.kt-climbcp__step.is-lit.is-d-learn { fill: color-mix(in srgb, var(--kt-good) 22%, var(--kt-bg)); stroke: var(--kt-good); stroke-width: 2; }
.kt-climbcp__step.is-lit.is-d-exam { fill: color-mix(in srgb, var(--kt-c-secondary) 22%, var(--kt-bg)); stroke: var(--kt-c-secondary); stroke-width: 2; }
.kt-climbcp__step.is-lit.is-d-teach { fill: color-mix(in srgb, var(--kt-c-warning) 26%, var(--kt-bg)); stroke: var(--kt-c-warning); stroke-width: 2; }
.kt-climbcp__step.is-lit.is-synth { fill: color-mix(in srgb, var(--kt-hot) 20%, var(--kt-bg)); stroke: var(--kt-hot); stroke-width: 2; }
.kt-climbcp__name { font-size: 14px; font-weight: 800; fill: var(--kt-heading); }
.kt-climbcp__name.is-open { fill: var(--kt-muted); }
.kt-climbcp__next { font: 700 12px var(--font-family-mono); fill: var(--kt-c-primary-soft); opacity: 0; transition: opacity 0.3s; }
.kt-climbcp__next.is-on { opacity: 1; }

.kt-climbcp__me { opacity: 0; transition: opacity 0.3s; }
.kt-climbcp__gem { opacity: 0; transform: translateY(-30px); transition: opacity 0.35s, transform 0.45s cubic-bezier(0.3, 1.5, 0.6, 1); }
.kt-climbcp__gem.is-on { opacity: 1; transform: none; }
.kt-climbcp__sum { transform-box: fill-box; transform-origin: 50% 100%; }
.kt-climbcp__sum.is-hit { animation: kt-climbcp-wobble 0.6s ease-out; }
@keyframes kt-climbcp-wobble {
  0% { transform: rotate(0); }
  25% { transform: rotate(7deg); }
  55% { transform: rotate(-4deg); }
  80% { transform: rotate(2deg); }
  100% { transform: rotate(0); }
}
.kt-climbcp__sumpage { fill: color-mix(in srgb, var(--kt-fg) 8%, var(--kt-bg)); stroke: var(--kt-hot); stroke-width: 2; }
.kt-climbcp__sumline { fill: var(--kt-muted); }
.kt-climbcp__drop { font-family: var(--font-family-mono); font-weight: 700; fill: var(--kt-hot); }
.kt-climbcp__sumname { font: 700 12px var(--font-family-mono); fill: var(--kt-hot); }
/* big: wider than the slide's content box, centered over it, reaching into the side padding */
.kt-climbcp.is-big { width: 930px; flex-shrink: 0; }
/* big: the names centered in their step (text-anchor in the template); Synthesize, the longest, sets the size */
.kt-climbcp.is-big .kt-climbcp__name { font-size: 16px; letter-spacing: -0.01em; }
.kt-climbcp.is-big .kt-climbcp__sumname { font-size: 15px; }
.kt-climbcp.is-big .kt-climbcp__next { font-size: 14px; }
.kt-climbcp.is-big .kt-climbcp__book { font-size: 14px; }
.kt-climbcp__me.is-on { opacity: 1; }
.kt-climbcp__glow { fill: color-mix(in srgb, var(--kt-c-primary) 25%, transparent); }
.kt-climbcp__ring { fill: none; stroke: var(--kt-c-primary-soft); stroke-width: 3; }

.kt-climbcp__fade { opacity: 0; transition: opacity 0.3s; }
.kt-climbcp__fade.is-on { opacity: 1; }
.kt-climbcp__term { fill: var(--kt-code-bg); stroke: var(--kt-card-line); stroke-width: 1.5; }
.kt-climbcp__dot { fill: var(--kt-line-strong); }
.kt-climbcp__label { font: 600 11px var(--font-family-mono); fill: var(--kt-muted); }
.kt-climbcp__mono { font: 500 13px var(--font-family-mono); fill: var(--kt-fg); white-space: pre; }
.kt-climbcp__prompt { fill: var(--kt-muted); }
.kt-climbcp__prog { fill: var(--kt-hot); font-weight: 700; }
.kt-climbcp__args { fill: var(--kt-c-primary-soft); }
.kt-climbcp__title { fill: var(--kt-heading); font-weight: 700; }
.kt-climbcp__mono .is-done { fill: var(--kt-good); font-weight: 700; }
.kt-climbcp__mono .is-teach { fill: var(--kt-warn); font-weight: 700; }
.kt-climbcp__mono .is-open, .kt-climbcp__mono.is-open { fill: var(--kt-muted); }

.kt-climbcp__gain { opacity: 0; transform: translateY(6px); transition: opacity 0.35s, transform 0.35s; }
.kt-climbcp__gain.is-on { opacity: 1; transform: none; }
.kt-climbcp__row { fill: color-mix(in srgb, var(--kt-fg) 4%, var(--kt-bg)); stroke: var(--kt-card-line); stroke-width: 1; }
.kt-climbcp__row.is-read { stroke: var(--kt-info); }
.kt-climbcp__row.is-concept { stroke: var(--kt-hot); }
.kt-climbcp__row.is-group, .kt-climbcp__row.is-generate, .kt-climbcp__row.is-retrieve, .kt-climbcp__row.is-space { stroke: var(--kt-good); }
.kt-climbcp__bracket { fill: none; stroke-width: 2.5; stroke-linecap: round; stroke-linejoin: round; }
.kt-climbcp__bracket.is-basb { stroke: var(--kt-info); }
.kt-climbcp__bracket.is-mis { stroke: var(--kt-good); }
.kt-climbcp__bracket.is-teach { stroke: var(--kt-warn); }
.kt-climbcp__book { font: 700 11px var(--font-family-mono); }
.kt-climbcp.has-covers .kt-climbcp__book { font-size: 12.5px; }
.kt-climbcp.is-tall .kt-climbcp__name { font-size: 14.5px; letter-spacing: -0.015em; }
.kt-climbcp__covershadow { fill: var(--kt-bg); opacity: 0.6; }
.kt-climbcp__book.is-basb { fill: var(--kt-info); }
.kt-climbcp__book.is-mis { fill: var(--kt-good); }
.kt-climbcp__book.is-teach { fill: var(--kt-warn); }
.kt-climbcp__cover { fill: none; stroke: var(--kt-line-strong); stroke-width: 1; }
.kt-climbcp__striped { opacity: 0; transition: opacity 0.4s; }
.kt-climbcp__striped.is-lit { opacity: 1; }
.kt-climbcp__stfill { opacity: 0.42; }
.kt-climbcp__stline { stroke-width: 3; }
.kt-climbcp__stop.is-basb { stop-color: var(--kt-info); }
.kt-climbcp__stop.is-mis { stop-color: var(--kt-good); }
.kt-climbcp__stop.is-style { stop-color: var(--kt-warn); }
.kt-climbcp__stop.is-teach { stop-color: var(--kt-warn); }
.kt-climbcp__stop.is-tm { stop-color: var(--kt-heading); }
.kt-climbcp__bracket.is-style { stroke: var(--kt-warn); }
.kt-climbcp__book.is-style { fill: var(--kt-warn); }
.kt-climbcp__bracket.is-tm { stroke: var(--kt-heading); }
.kt-climbcp__book.is-tm { fill: var(--kt-heading); }
.kt-climbcp__tag { font: 800 13px var(--font-family-mono); fill: var(--kt-good); }
.kt-climbcp__tag.is-read { fill: var(--kt-info); }
.kt-climbcp__tag.is-concept { fill: var(--kt-hot); }
.kt-climbcp__text { font-size: 15px; fill: var(--kt-fg); }

/* the CLI's domains under the stairs: done ticked, now filled, open dashed and dim */
.kt-climbcp__dbracket { fill: none; stroke-width: 2.5; stroke-linecap: round; stroke-linejoin: round; stroke: var(--tone); }
.kt-climbcp__dbracket.is-open { stroke: var(--kt-line-strong); stroke-dasharray: 5 5; }
.kt-climbcp__dpill { fill: var(--kt-bg); stroke: var(--tone); stroke-width: 1.5; transition: fill 0.4s; }
.kt-climbcp__dpill.is-open { stroke: var(--kt-line-strong); stroke-dasharray: 4 4; }
.kt-climbcp__dpill.is-now { stroke-width: 2; }
.kt-climbcp__dpill.is-here { fill: var(--tone); }
.kt-climbcp__dname { font: 800 12px var(--font-family-mono); fill: var(--tone); transition: fill 0.4s; }
.kt-climbcp__dname.is-open { fill: var(--kt-muted); font-weight: 600; }
.kt-climbcp__dname.is-here { fill: var(--kt-bg); }
.kt-climbcp.is-big .kt-climbcp__dname { font-size: 14px; }
.kt-climbcp__dbracket.is-source, .kt-climbcp__dpill.is-source, .kt-climbcp__dname.is-source { --tone: var(--kt-info); }
.kt-climbcp__dbracket.is-learn, .kt-climbcp__dpill.is-learn, .kt-climbcp__dname.is-learn { --tone: var(--kt-good); }
.kt-climbcp__dbracket.is-exam, .kt-climbcp__dpill.is-exam, .kt-climbcp__dname.is-exam { --tone: var(--kt-c-secondary); }
.kt-climbcp__dbracket.is-teach, .kt-climbcp__dpill.is-teach, .kt-climbcp__dname.is-teach { --tone: var(--kt-c-warning); }

/* the trail */
.kt-climbcp__card { fill: color-mix(in srgb, var(--kt-fg) 4%, var(--kt-bg)); stroke: var(--kt-card-line); stroke-width: 1.5; }
.kt-climbcp__card.is-read { stroke: var(--kt-info); }
.kt-climbcp__card.is-distill { stroke: var(--kt-warn); }
.kt-climbcp__card.is-concept { stroke: var(--kt-hot); stroke-width: 2; fill: color-mix(in srgb, var(--kt-hot) 10%, var(--kt-bg)); }
.kt-climbcp__page { fill: var(--kt-bg); stroke: var(--kt-line-strong); stroke-width: 1.2; }
.kt-climbcp__pline { fill: var(--kt-muted); opacity: 0.6; }
.kt-climbcp__pline.is-bold { fill: var(--kt-heading); opacity: 1; height: 3.5px; }
.kt-climbcp__hl { fill: var(--kt-warn); opacity: 0.55; }
.kt-climbcp__note { fill: color-mix(in srgb, var(--kt-info) 30%, var(--kt-bg)); stroke: var(--kt-info); stroke-width: 1.2; }
.kt-climbcp__noteline { stroke: var(--kt-info); stroke-width: 1.6; stroke-linecap: round; }
.kt-climbcp__diamond { fill: color-mix(in srgb, var(--kt-hot) 30%, var(--kt-bg)); stroke: var(--kt-hot); stroke-width: 2; }
.kt-climbcp__ctitle { font-size: 15px; font-weight: 800; fill: var(--kt-heading); }
.kt-climbcp__ctitle.is-raw { fill: var(--kt-muted); }
.kt-climbcp__ctitle.is-read { fill: var(--kt-info); }
.kt-climbcp__ctitle.is-distill { fill: var(--kt-warn); }
.kt-climbcp__ctitle.is-concept { fill: var(--kt-hot); }
.kt-climbcp__cline { font-size: 12.5px; fill: var(--kt-fg); }
.kt-climbcp__arrow { fill: none; stroke: var(--kt-line-strong); stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
.kt-climbcp__arrow.is-via { stroke: var(--kt-hot); stroke-width: 3; }
.kt-climbcp__viapill { fill: color-mix(in srgb, var(--kt-hot) 22%, var(--kt-bg)); stroke: var(--kt-hot); stroke-width: 1.5; }
.kt-climbcp__via { font: 800 12.5px var(--font-family-mono); fill: var(--kt-heading); }
.kt-climbcp__viacmd { font: 600 10.5px var(--font-family-mono); fill: var(--kt-muted); }
.kt-climbcp__viacmd.is-hot { fill: var(--kt-hot); font-weight: 800; letter-spacing: 0.06em; }
.kt-climbcp__never { fill: none; stroke: var(--kt-bad); stroke-width: 2; stroke-dasharray: 6 6; opacity: 0.8; }
.kt-climbcp__neverpill { fill: var(--kt-bg); stroke: var(--kt-bad); stroke-width: 1.5; }
.kt-climbcp__nevertext { font: 700 13px var(--font-family-mono); fill: var(--kt-bad); }
</style>
