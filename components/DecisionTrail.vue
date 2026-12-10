<script setup lang="ts">
import { useId } from 'vue'
import { useTimeline } from '../theme/composables/useTimeline'

/**
 * What Reasonry does, shown with its own tools and almost no words (ai-performance-coach reasonry/,
 * @push-based/reasonry 2.0, DEC-AIC-0065; tool names from @push-based/reasonry-mcp, the Keeper server
 * that `reasonry serve` starts). One row, left to right:
 * - your agent (five agent logos), top left → MCP → the engine (a dotted outline around the lanes) →
 * - Reasonry, its tools in four lanes: find (search, read_document, list_documents), trace
 *   (find_references, query_graph), write (upsert_document, scaffold_document, transition_status),
 *   guard (validate, audit_values, report_issue) →
 * - reasonry/, the knowledge base: decisions as a small graph, Markdown in git, 87 decisions
 *   (72 ai-coach + 15 vault at 2097bfe, 2026-12-09).
 * Beat by beat, each lane lights up, its tool glows, and the knowledge base shows what it did, on real
 * records and their real citations:
 * 1. find: `search` hits DEC-AIC-0048 (the vault behind MCP).
 * 2. trace: `query_graph` (impact) lights what builds on it: 0061 and 0069 cite 0048.
 * 3. write: `upsert_document` adds 0071 (coach-mcp, commit 04c4f43), a draft, linked to what it cites:
 *    0069, 0048, 0051, 0025.
 * 4. guard: `validate` ✓, run in CI as `reasonry check --strict` (927f26e).
 * Holds the last frame. No props.
 */
const BEAT = { find: 1.0, trace: 2.2, write: 3.4, guard: 4.8 }
const { at } = useTimeline(6)
const uid = useId()
const id = (name: string) => `kt-dtrail-${name}-${uid}`

const agents = [
  '/images/logos/claude.svg',
  '/images/logos/openai.svg',
  '/images/logos/cursor.svg',
  '/images/logos/kiro.svg',
  '/images/logos/antigravity.svg',
]

// the engine: four lanes, the tools as chips (one or two rows), the one that acts in each beat glows
const EX = 196
const EW = 396
const LH = 70
const LY0 = 58
const CHIPX = EX + 112
const chipW = (name: string) => name.length * 6.9 + 16
const lanes = [
  { key: 'find', icon: 'find', rows: [['search', 'read_document'], ['list_documents']], hit: 'search', on: BEAT.find },
  { key: 'trace', icon: 'trace', rows: [['find_references', 'query_graph']], hit: 'query_graph', on: BEAT.trace },
  { key: 'write', icon: 'write', rows: [['upsert_document', 'scaffold_document'], ['transition_status']], hit: 'upsert_document', on: BEAT.write },
  { key: 'guard', icon: 'guard', rows: [['validate', 'audit_values'], ['report_issue']], hit: 'validate', on: BEAT.guard },
].map((l, i) => {
  const y = LY0 + i * (LH + 10)
  const top = y + (l.rows.length === 1 ? (LH - 24) / 2 : (LH - 52) / 2)
  const chips = l.rows.flatMap((row, r) => {
    let x = CHIPX
    return row.map(name => {
      const c = { name, x, y: top + r * 28, w: chipW(name) }
      x += c.w + 6
      return c
    })
  })
  return { ...l, y, cy: y + LH / 2, chips }
})

// the knowledge base: real records, each pointing at what it cites
const KX = 626
const KW = 274
const nodes: Record<string, { x: number; y: number }> = {
  '0002': { x: 670, y: 118 },
  '0051': { x: 820, y: 112 },
  '0048': { x: 712, y: 198 },
  '0061': { x: 850, y: 190 },
  '0025': { x: 668, y: 290 },
  '0069': { x: 780, y: 268 },
  '0071': { x: 832, y: 318 },
}
const NW = 52
const NH = 24
const edges = [
  { from: '0061', to: '0048', trace: true },
  { from: '0069', to: '0048', trace: true },
  { from: '0069', to: '0051' },
  { from: '0069', to: '0025' },
  { from: '0069', to: '0002' },
  { from: '0071', to: '0069', write: true },
  { from: '0071', to: '0048', write: true },
  { from: '0071', to: '0051', write: true },
  { from: '0071', to: '0025', write: true },
]
// an edge stops at the border of its target box, so the arrowhead shows
const edgePath = (e: { from: string; to: string }) => {
  const a = nodes[e.from]
  const b = nodes[e.to]
  const dx = b.x - a.x
  const dy = b.y - a.y
  const s = Math.min(Math.abs((NW / 2 + 4) / (dx || 1e-6)), Math.abs((NH / 2 + 4) / (dy || 1e-6)))
  return `M${a.x} ${a.y} L ${b.x - dx * s} ${b.y - dy * s}`
}
</script>

<template>
  <svg class="kt-dtrail" viewBox="0 0 900 404" role="img"
    aria-label="Reasonry, the knowledge base of decisions. Your agent, Claude Code, Codex, Cursor, Kiro or Antigravity, talks to Reasonry over MCP. Reasonry's tools in four lanes: find, with search, read_document and list_documents; trace, with find_references and query_graph; write, with upsert_document, scaffold_document and transition_status; guard, with validate, audit_values and report_issue. On the right the knowledge base, reasonry, Markdown in git, 87 decisions, drawn as a graph of records and what they cite. Search finds DEC-AIC-0048. Query graph lights what builds on it, 0061 and 0069. Upsert document adds 0071, a draft, linked to 0069, 0048, 0051 and 0025. Validate passes: reasonry check strict, in CI.">
    <defs>
      <marker :id="id('head')" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M1 1 L 9 5 L 1 9" class="kt-dtrail__head" />
      </marker>
    </defs>

    <!-- your agent -->
    <text x="76" y="40" text-anchor="middle" class="kt-dtrail__side">your agent</text>
    <rect x="6" y="58" width="140" height="104" rx="16" class="kt-dtrail__box is-agent" />
    <solar-cpu-bolt-bold-duotone x="62" y="70" width="28" height="28" class="kt-dtrail__icon is-hot" />
    <image v-for="(a, i) in agents" :key="a" :href="a" :x="(i < 3 ? 26 + i * 38 : 45 + (i - 3) * 38)" :y="i < 3 ? 106 : 134" width="22" height="22" preserveAspectRatio="xMidYMid meet" />
    <path :d="`M148 110 H ${EX - 14}`" class="kt-dtrail__wire is-mcp" :marker-end="`url(#${id('head')})`" />
    <text :x="(148 + EX - 10) / 2" y="100" text-anchor="middle" class="kt-dtrail__gate">MCP</text>

    <!-- the engine: one outline around its four lanes -->
    <rect :x="EX - 10" :y="LY0 - 10" :width="EW + 20" :height="4 * LH + 3 * 10 + 20" rx="20" class="kt-dtrail__engine" />

    <!-- Reasonry and its tools -->
    <text :x="EX + EW / 2" y="40" text-anchor="middle" class="kt-dtrail__side is-brand">Reasonry · <tspan class="is-mono">reasonry serve</tspan></text>
    <g v-for="l in lanes" :key="l.key" class="kt-dtrail__lane" :class="[`is-${l.key}`, { 'is-on': at(l.on) }]">
      <rect :x="EX" :y="l.y" :width="EW" :height="LH" rx="14" class="kt-dtrail__lanebox" />
      <solar-magnifer-bold-duotone v-if="l.icon === 'find'" :x="EX + 14" :y="l.cy - 13" width="26" height="26" class="kt-dtrail__laneicon" />
      <solar-branching-paths-up-bold-duotone v-else-if="l.icon === 'trace'" :x="EX + 14" :y="l.cy - 13" width="26" height="26" class="kt-dtrail__laneicon" />
      <solar-pen-new-square-bold-duotone v-else-if="l.icon === 'write'" :x="EX + 14" :y="l.cy - 13" width="26" height="26" class="kt-dtrail__laneicon" />
      <solar-shield-check-bold-duotone v-else :x="EX + 14" :y="l.cy - 13" width="26" height="26" class="kt-dtrail__laneicon" />
      <text :x="EX + 48" :y="l.cy + 6" class="kt-dtrail__verb">{{ l.key }}</text>
      <g v-for="c in l.chips" :key="c.name">
        <rect :x="c.x" :y="c.y" :width="c.w" height="24" rx="12" class="kt-dtrail__chip" :class="{ 'is-hit': c.name === l.hit && at(l.on) }" />
        <text :x="c.x + c.w / 2" :y="c.y + 16" text-anchor="middle" class="kt-dtrail__tool">{{ c.name }}</text>
      </g>
      <path :d="`M${EX + EW + 2} ${l.cy} H ${KX - 4}`" class="kt-dtrail__wire is-lane" :marker-end="`url(#${id('head')})`" />
    </g>

    <!-- the knowledge base -->
    <text :x="KX + KW / 2" y="40" text-anchor="middle" class="kt-dtrail__side">reasonry/ · <tspan class="is-mono">.md in git</tspan></text>
    <rect :x="KX" y="58" :width="KW" height="310" rx="16" class="kt-dtrail__box is-kb" />
    <text :x="KX + 16" y="86" class="kt-dtrail__count">87</text>
    <text :x="KX + 52" y="86" class="kt-dtrail__unit">decisions</text>

    <path v-for="e in edges.filter(e => !e.write)" :key="`${e.from}-${e.to}`" :d="edgePath(e)" class="kt-dtrail__edge"
      :class="{ 'is-trace': e.trace && at(BEAT.trace) }" :marker-end="`url(#${id('head')})`" />
    <path v-for="e in edges.filter(e => e.write)" :key="`${e.from}-${e.to}`" :d="edgePath(e)" class="kt-dtrail__edge is-new"
      :class="{ 'is-on': at(BEAT.write + 0.3) }" :marker-end="`url(#${id('head')})`" />

    <g v-for="(n, k) in nodes" :key="k" class="kt-dtrail__node"
      :class="{
        'is-found': k === '0048' && at(BEAT.find),
        'is-traced': (k === '0061' || k === '0069') && at(BEAT.trace),
        'is-new': k === '0071', 'is-on': k !== '0071' || at(BEAT.write),
      }">
      <rect :x="n.x - NW / 2" :y="n.y - NH / 2" :width="NW" :height="NH" rx="7" class="kt-dtrail__card" />
      <text :x="n.x" :y="n.y + 5" text-anchor="middle" class="kt-dtrail__id">{{ k }}</text>
    </g>
    <g class="kt-dtrail__fade" :class="{ 'is-on': at(BEAT.write + 0.4) }">
      <rect :x="nodes['0071'].x - 22" :y="nodes['0071'].y + 16" width="44" height="18" rx="9" class="kt-dtrail__draft" />
      <text :x="nodes['0071'].x" :y="nodes['0071'].y + 29" text-anchor="middle" class="kt-dtrail__drafttext">draft</text>
    </g>

    <!-- the check, as CI runs it -->
    <g class="kt-dtrail__pop" :class="{ 'is-on': at(BEAT.guard + 0.2) }">
      <circle :cx="KX + 26" cy="388" r="12" class="kt-dtrail__ok" />
      <path :d="`M${KX + 20} 388 l4 4 l8 -9`" class="kt-dtrail__tick" />
      <text :x="KX + 46" y="394" class="kt-dtrail__check">reasonry check --strict</text>
    </g>
  </svg>
</template>

<style>
.kt-dtrail { width: 100%; height: auto; overflow: visible; font-family: var(--font-family-sans); }

.kt-dtrail__side { font: 800 12px var(--font-family-mono); fill: var(--kt-muted); text-transform: uppercase; letter-spacing: 0.08em; }
.kt-dtrail__side.is-brand { fill: var(--kt-hot); }
.kt-dtrail__side .is-mono { text-transform: none; letter-spacing: 0; fill: var(--kt-subtle); font-weight: 600; }
.kt-dtrail__box { fill: var(--kt-code-bg); stroke: var(--kt-line-strong); stroke-width: 2.2; }
.kt-dtrail__box.is-agent { stroke: var(--kt-heading); }
.kt-dtrail__box.is-kb { stroke: var(--kt-cool); }
.kt-dtrail__icon { color: var(--kt-heading); }
.kt-dtrail__engine { fill: none; stroke: var(--kt-hot); stroke-width: 1.6; stroke-dasharray: 2 5; stroke-linecap: round; opacity: 0.7; }
.kt-dtrail__icon.is-hot { color: var(--kt-hot); }
.kt-dtrail__gate { font: 800 12px var(--font-family-mono); fill: var(--kt-good); }

/* the lanes: dim until their beat, then lit for good */
.kt-dtrail__lane { opacity: 0.38; transition: opacity 0.4s; }
.kt-dtrail__lane.is-on { opacity: 1; }
.kt-dtrail__lanebox { fill: color-mix(in srgb, var(--tone) 8%, var(--kt-code-bg)); stroke: color-mix(in srgb, var(--tone) 70%, transparent); stroke-width: 2; }
.kt-dtrail__lane.is-find { --tone: var(--kt-info); }
.kt-dtrail__lane.is-trace { --tone: var(--kt-cool); }
.kt-dtrail__lane.is-write { --tone: var(--kt-warn); }
.kt-dtrail__lane.is-guard { --tone: var(--kt-good); }
.kt-dtrail__laneicon { color: var(--tone); }
.kt-dtrail__verb { font-size: 17px; font-weight: 800; fill: var(--kt-heading); }
.kt-dtrail__chip { fill: var(--kt-bg); stroke: var(--kt-line-strong); stroke-width: 1.4; transition: fill 0.3s, stroke 0.3s; }
.kt-dtrail__chip.is-hit { fill: color-mix(in srgb, var(--tone) 28%, var(--kt-bg)); stroke: var(--tone); stroke-width: 2; }
.kt-dtrail__tool { font: 700 11px var(--font-family-mono); fill: var(--kt-heading); }

.kt-dtrail__wire { fill: none; stroke: var(--kt-line-strong); stroke-width: 2.2; }
.kt-dtrail__wire.is-mcp { stroke: var(--kt-good); stroke-dasharray: 6 5; }
.kt-dtrail__wire.is-lane { stroke: var(--tone); }
.kt-dtrail__head { fill: none; stroke: var(--kt-line-strong); stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

/* the knowledge base */
.kt-dtrail__count { font: 800 26px var(--font-family-mono); fill: var(--kt-good); }
.kt-dtrail__unit { font: 700 13px var(--font-family-mono); fill: var(--kt-muted); }
.kt-dtrail__edge { fill: none; stroke: var(--kt-line-strong); stroke-width: 1.6; transition: stroke 0.4s, stroke-width 0.4s; }
.kt-dtrail__edge.is-trace { stroke: var(--kt-cool); stroke-width: 2.6; }
.kt-dtrail__edge.is-new { stroke: var(--kt-warn); stroke-dasharray: 5 4; opacity: 0; transition: opacity 0.5s; }
.kt-dtrail__edge.is-new.is-on { opacity: 1; }
.kt-dtrail__node { opacity: 0; transition: opacity 0.35s; }
.kt-dtrail__node.is-on { opacity: 1; }
.kt-dtrail__card { fill: var(--kt-card); stroke: var(--kt-line-strong); stroke-width: 1.6; transition: fill 0.35s, stroke 0.35s; }
.kt-dtrail__id { font: 800 12px var(--font-family-mono); fill: var(--kt-heading); }
.kt-dtrail__node.is-found .kt-dtrail__card { fill: color-mix(in srgb, var(--kt-info) 30%, var(--kt-bg)); stroke: var(--kt-info); stroke-width: 2.4; }
.kt-dtrail__node.is-traced .kt-dtrail__card { fill: color-mix(in srgb, var(--kt-cool) 24%, var(--kt-bg)); stroke: var(--kt-cool); stroke-width: 2.2; }
.kt-dtrail__node.is-new .kt-dtrail__card { fill: color-mix(in srgb, var(--kt-warn) 24%, var(--kt-bg)); stroke: var(--kt-warn); stroke-width: 2.2; }
.kt-dtrail__draft { fill: var(--kt-bg); stroke: var(--kt-warn); stroke-width: 1.4; }
.kt-dtrail__drafttext { font: 800 10.5px var(--font-family-mono); fill: var(--kt-warn); }

.kt-dtrail__fade { opacity: 0; transition: opacity 0.4s; }
.kt-dtrail__fade.is-on { opacity: 1; }
.kt-dtrail__pop { opacity: 0; transform-box: fill-box; transform-origin: center; transform: scale(0.6); transition: opacity 0.2s, transform 0.4s cubic-bezier(0.3, 1.8, 0.5, 1); }
.kt-dtrail__pop.is-on { opacity: 1; transform: none; }
.kt-dtrail__ok { fill: var(--kt-good); }
.kt-dtrail__tick { fill: none; stroke: var(--kt-bg); stroke-width: 2.6; stroke-linecap: round; stroke-linejoin: round; }
.kt-dtrail__check { font: 800 14px var(--font-family-mono); fill: var(--kt-heading); }

@media (prefers-reduced-motion: reduce) {
  .kt-dtrail__lane, .kt-dtrail__node, .kt-dtrail__fade, .kt-dtrail__edge.is-new { opacity: 1 !important; transition: none !important; }
  .kt-dtrail__pop { opacity: 1; transform: none; transition: none; }
}
</style>
