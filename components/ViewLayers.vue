<script setup lang="ts">
import { useId } from 'vue'

/**
 * The vault view as a layered Angular app, and what belongs in each layer (ai-performance-coach
 * ADR-AIC-0059, 2026-11-25: ~7,400 lines of vanilla HTML/JS plus the separate climb-board app became
 * one Angular 21 app, scope:vault-view, architecture:layered; layer rules in eslint.config.mjs).
 * Left, the stack top to bottom, names only, every arrow pointing down: vault-view (type:app,
 * Angular logo); feat-graph, feat-plans, feat-climb (type:feat); ui and data-access; util. Beside each
 * row (on the right; the ui's on the left, since ui and data-access share a row): the layer and
 * its role, then one line: APP · shell "thin: wires the features"; FEATURE · smart "connects ui to
 * data-access"; UI · presentational "no state, no API" (ui imports no store, no HttpClient);
 * DATA-ACCESS · state & API "HTTP and signal stores" (signal() stores, HttpClient, its own DTOs);
 * UTIL · shared "pure functions" (util imports no other layer, no Angular). Checked at 18c3b90. Under it, centred under util: "Only
 * import layers below, checked by [Nx logo]". Colours as on WholeArchitecture: layers in --kt-info
 * blue, the app in white. Static: no motion. No props.
 */
const uid = useId()
const id = (name: string) => `kt-vview-${name}-${uid}`

const BH = 64
const ROWS = { app: 24, feat: 120, mid: 216, util: 312 }
const SW = 560
const app = { x: 110, w: 340 }
const FW = 176
const feats = [
  { name: 'feat-graph' },
  { name: 'feat-plans' },
  { name: 'feat-climb' },
].map((f, i) => ({ ...f, x: i * (FW + 16) }))
const mids = [
  { name: 'ui', x: 0, w: 272 },
  { name: 'data-access', x: 288, w: 272 },
]
const util = { x: 110, w: 340 }
const fc = (i: number) => feats[i].x + FW / 2

// every dependency, pointing down
const down = [
  [180, ROWS.app + BH, fc(0), ROWS.feat],
  [280, ROWS.app + BH, fc(1), ROWS.feat],
  [380, ROWS.app + BH, fc(2), ROWS.feat],
  [fc(0), ROWS.feat + BH, fc(0), ROWS.mid],
  [fc(1) - 16, ROWS.feat + BH, 240, ROWS.mid],
  [fc(1) + 16, ROWS.feat + BH, 320, ROWS.mid],
  [fc(2), ROWS.feat + BH, fc(2), ROWS.mid],
  [136, ROWS.mid + BH, 210, ROWS.util],
  [424, ROWS.mid + BH, 350, ROWS.util],
].map(([x1, y1, x2, y2]) => ({ x1, y1: y1 + 2, x2, y2: y2 - 4 }))

// the stack sits at SX; what belongs in each layer goes beside its row: on the right, and for
// the ui, on the left, so the two boxes of that row each get their note on their own side
const SX = 180
const NOTE_X = SX + SW + 44
// each layer: its role beside the label, then what it holds and its rule
const notes = [
  { y: ROWS.app, label: 'app', role: 'shell', lines: ['thin: wires the features'], from: SX + app.x + app.w },
  { y: ROWS.feat, label: 'feature', role: 'smart', lines: ['connects ui to data-access'], from: SX + SW },
  { y: ROWS.mid, label: 'data-access', role: 'state & API', lines: ['HTTP and signal stores'], from: SX + SW },
  { y: ROWS.util, label: 'util', role: 'shared', lines: ['pure functions'], from: SX + util.x + util.w },
]
/** the ui's note, right-aligned to the left of the ui box */
const UI_NOTE = { x: SX - 30, label: 'ui', role: 'presentational', lines: ['no state, no API'] }
/** the closing line, centred under util (and so under the whole stack) */
const NX = SX + 280 + 138
</script>

<template>
  <svg class="kt-vview" viewBox="0 0 1040 430" role="img"
    aria-label="The vault view, a layered Angular app. App, the shell: thin, it wires the features. Feature, the smart layer: it connects ui to data-access. Ui, presentational: no state, no API. Data-access, state and API: HTTP and signal stores. Util, shared: pure functions. Every arrow points down. Only import layers below, checked by Nx.">
    <defs>
      <marker :id="id('head')" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M1 1 L 9 5 L 1 9" class="kt-vview__head" />
      </marker>
    </defs>

    <g :transform="`translate(${SX} 0)`">
    <!-- dependencies, all pointing down -->
    <path v-for="(d, i) in down" :key="i" :d="`M${d.x1} ${d.y1} L ${d.x2} ${d.y2}`" class="kt-vview__wire" :marker-end="`url(#${id('head')})`" />

    <!-- app -->
    <rect :x="app.x" :y="ROWS.app" :width="app.w" :height="BH" rx="14" class="kt-vview__box is-app" />
    <image href="/images/logos/angular.png" :x="app.x + app.w / 2 - 76" :y="ROWS.app + 17" width="30" height="30" preserveAspectRatio="xMidYMid meet" />
    <text :x="app.x + app.w / 2 + 18" :y="ROWS.app + 40" text-anchor="middle" class="kt-vview__name">vault-view</text>

    <!-- features -->
    <g v-for="f in feats" :key="f.name">
      <rect :x="f.x" :y="ROWS.feat" :width="FW" :height="BH" rx="14" class="kt-vview__box is-feat" />
      <text :x="f.x + FW / 2" :y="ROWS.feat + 39" text-anchor="middle" class="kt-vview__name is-sm">{{ f.name }}</text>
    </g>

    <!-- ui and data-access -->
    <g v-for="m in mids" :key="m.name">
      <rect :x="m.x" :y="ROWS.mid" :width="m.w" :height="BH" rx="14" class="kt-vview__box" />
      <text :x="m.x + m.w / 2" :y="ROWS.mid + 39" text-anchor="middle" class="kt-vview__name is-sm">{{ m.name }}</text>
    </g>

    <!-- util -->
    <rect :x="util.x" :y="ROWS.util" :width="util.w" :height="BH" rx="14" class="kt-vview__box" />
    <text :x="util.x + util.w / 2" :y="ROWS.util + 39" text-anchor="middle" class="kt-vview__name is-sm">util</text>
    </g>

    <!-- what belongs in each layer -->
    <g v-for="n in notes" :key="n.label">
      <path :d="`M${n.from + 8} ${n.y + BH / 2} H ${NOTE_X - 14}`" class="kt-vview__lead" />
      <text :x="NOTE_X" :y="n.y + 26" class="kt-vview__label">{{ n.label }}<tspan class="kt-vview__role"> · {{ n.role }}</tspan></text>
      <text v-for="(l, j) in n.lines" :key="l" :x="NOTE_X" :y="n.y + 48 + j * 21" class="kt-vview__note">{{ l }}</text>
    </g>
    <path :d="`M${UI_NOTE.x + 8} ${ROWS.mid + BH / 2} H ${SX - 8}`" class="kt-vview__lead" />
    <text :x="UI_NOTE.x" :y="ROWS.mid + 26" text-anchor="end" class="kt-vview__label">{{ UI_NOTE.label }}<tspan class="kt-vview__role"> · {{ UI_NOTE.role }}</tspan></text>
    <text v-for="(l, j) in UI_NOTE.lines" :key="l" :x="UI_NOTE.x" :y="ROWS.mid + 48 + j * 21" text-anchor="end" class="kt-vview__note">{{ l }}</text>

    <!-- the rule, checked by Nx -->
    <text :x="NX" y="414" text-anchor="end" class="kt-vview__nx">Only import layers below, checked by</text>
    <image href="/images/logos/nx.svg" :x="NX + 10" y="396" width="42" height="23" class="kt-vview__nxlogo" />
  </svg>
</template>

<style>
.kt-vview { width: 100%; height: auto; overflow: visible; font-family: var(--font-family-sans); }

/* the layers in blue (--kt-info), the app in white, as on WholeArchitecture */
.kt-vview__box { fill: var(--kt-code-bg); stroke: var(--kt-info); stroke-width: 2.5; }
.kt-vview__box.is-app { stroke: var(--kt-heading); }
.kt-vview__box.is-feat { fill: color-mix(in srgb, var(--kt-info) 12%, var(--kt-code-bg)); }

.kt-vview__name { font-size: 22px; font-weight: 800; fill: var(--kt-heading); }
.kt-vview__name.is-sm { font-size: 18px; }

.kt-vview__wire { fill: none; stroke: var(--kt-line-strong); stroke-width: 2.2; stroke-dasharray: 6 5; }
.kt-vview__head { fill: none; stroke: var(--kt-line-strong); stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

.kt-vview__lead { fill: none; stroke: var(--kt-info); stroke-width: 1.6; stroke-dasharray: 2 4; stroke-linecap: round; }
.kt-vview__label { font: 800 13px var(--font-family-mono); fill: var(--kt-info); text-transform: uppercase; letter-spacing: 0.08em; }
.kt-vview__role { fill: var(--kt-muted); }
.kt-vview__note { font-size: 17px; font-weight: 600; fill: var(--kt-heading); }

.kt-vview__nx { font-size: 18px; font-weight: 700; fill: var(--kt-fg); }
/* the official Nx logo is near-black: shown white on the dark slide */
.kt-vview__nxlogo { filter: invert(1); }
</style>
