<script setup lang="ts">
import { useId } from 'vue'

/**
 * The whole of ai-coach on one slide: two hexagons and one layered app, in one row
 * (ai-performance-coach ARCHITECTURE.md, .agents/skills/README.md; ADR-AIC-0048, ADR-AIC-0051,
 * ADR-AIC-0052, ADR-AIC-0059; observed at 18c3b90, 2026-11-25). Left to right along one line:
 * cli → the coach's hexagon (application, domain inside) → vault-mcp, then the wall with its one
 * gate, MCP (Nx: scope:coach never imports scope:vault), then coach-vault-mcp (the vault MCP server; was coach-vault before DEC-AIC-0061 split off the view's server) → the vault's hexagon ←
 * adapter-view ← HTTP ← data-access of the vault view; a second wall between vault and vault view,
 * an Nx pill on top, one gate, HTTP (scope:vault-view only depends on scope:vault-view and
 * scope:shared, architecture:layered only on layered; the view owns its DTOs, ADR-AIC-0059). Nx shows where it checks
 * (eslint.config.mjs, @nx/enforce-module-boundaries): an Nx pill with "no imports across domains" on top of both
 * walls (scope:* between domains); an Nx badge "core never imports adapters" over each hexagon
 * (type:domain ← application ← adapter ← app); an Nx badge "only import layers below" under the
 * vault view (app → feat → ui/data-access → util, never feat → feat), each with a dotted guard line to what it checks. Over coach-vault, Skills
 * (the planning skills, with the logos of five agents that run them: Antigravity, Claude, Codex,
 * Cursor, Kiro), the second client of the same server, also over MCP. Every adapter is marked the
 * same way, with a violet ADAPTER tab: one on vault-mcp and adapter-view, and
 * one ADAPTERS tab on the violet outline around each row of driven adapters. Under the coach's
 * hexagon: Gemma (the Gemma mark and the Ollama logo; adapter-ollama), Argon (the Gemini mark and
 * the Google Cloud logo; adapter-gemini), local-state. Under the vault's: file-system (adapter-fs,
 * the Obsidian notes on disk), markdown, search, pdf. Right, the vault view drawn as on ViewLayers,
 * names only, four equal rows out to the right edge (y 44–321), data-access centred on the middle
 * line so the HTTP wire runs straight: vault-view (Angular logo), feat-graph · feat-plans · feat-climb, data-access and ui,
 * util, every arrow down. Column labels:
 * "coach · hexagonal", "vault · hexagonal", "vault view · layered". Under it: "Domains, hexagons,
 * layers: every boundary checked by [Nx logo]". Checked against 2097bfe (2026-12-09): the coach has two
 * composition roots stacked on the left, cli and coach-mcp (apps/coach-mcp-server, DEC-AIC-0071: decision
 * ranking for AI agents over MCP), and a fourth driven adapter, Basal (adapter-basal · DecisionModel,
 * DEC-AIC-0069). Static: no motion. No props.
 */
const uid = useId()
const id = (name: string) => `kt-whole-${name}-${uid}`

const CY = 220
const R = 74
const RI = 38
const H = Math.sqrt(3) / 2
const HH = R * H
const hex = (r: number, cx: number) =>
  [[r, 0], [r / 2, r * H], [-r / 2, r * H], [-r, 0], [-r / 2, -r * H], [r / 2, -r * H]]
    .map(([x, y]) => `${cx + x},${CY + y}`).join(' ')
// y of a hexagon's lower edge at horizontal offset dx from its centre
const bottomY = (dx: number) => Math.abs(dx) <= R / 2 ? CY + HH : CY + HH * (R - Math.abs(dx)) / (R / 2)

const COACH = 160
const WALL = 350
/** the second wall, between the vault and the vault view (scope:vault-view never imports scope:vault) */
const WALL2 = 799
const VAULT = 612
const BW = 92
const BH = 48
const MCPBOX = { x: 246 }
const SERVER = { x: 432 }
const VIEWAD = { x: 692 }
const boxes = [
  { x: MCPBOX.x, name: 'vault-mcp', tone: 'adapter' },
  { x: SERVER.x, name: 'coach-vault-mcp', tone: 'vault', fit: true },
  { x: VIEWAD.x, name: 'adapter-view', tone: 'adapter' },
]

/** where the walls start: under their Nx pill and its "no imports" */
const WALLTOP = 118
const SKILLS = { x: SERVER.x + BW / 2 - 63, y: 58, w: 126, h: 86 }
const agents = [
  { src: '/images/logos/antigravity.svg', alt: 'Antigravity' },
  { src: '/images/logos/claude.svg', alt: 'Claude Code' },
  { src: '/images/logos/openai.svg', alt: 'Codex' },
  { src: '/images/logos/cursor.svg', alt: 'Cursor' },
  { src: '/images/logos/kiro.svg', alt: 'Kiro' },
]

const CHIP = { y: 314, h: 58, gap: 14 }
/** the violet outline around each row of driven adapters, its ADAPTERS tab on the bottom edge */
const GROUP = { pad: 10, top: CHIP.y - 10, bottom: CHIP.y + CHIP.h + 10 }
// each row fills the free space between its walls (from, to); arrows land on its hexagon's lower edge
const chips = (from: number, to: number, hx: number, list: { name: string, logo?: string, logos?: string[], icon?: string }[]) => {
  const inner = to - from - 2 * GROUP.pad
  const w = (inner - (list.length - 1) * CHIP.gap) / list.length
  return list.map((c, i) => {
    const x = from + GROUP.pad + i * (w + CHIP.gap)
    const mx = x + w / 2
    const tx = hx + Math.max(-R * 0.8, Math.min(R * 0.8, (mx - hx) * 0.45))
    return { ...c, x, w, mx, tx, ty: bottomY(tx - hx) }
  })
}
const coachChips = chips(2, WALL - 14, COACH, [
  { name: 'Gemma', logos: ['/images/logos/gemma-mark.png', '/images/logos/ollama.svg'] },
  { name: 'Argon', logos: ['/images/logos/gemini-mark.png', '/images/logos/google-cloud.svg'] },
  { name: 'Basal', icon: 'rank' },
  { name: 'local-state', icon: 'history' },
])
/** the coach's two composition roots, stacked left of its hexagon; arrows land on its left edges */
const DRV = { h: 40, dy: 32 }
const drivers = [
  { name: 'cli', w: 64, cy: CY - DRV.dy },
  { name: 'coach-mcp', w: 80, cy: CY + DRV.dy },
].map(d => ({ ...d, ex: COACH - R + DRV.dy * (R / 2) / HH }))
const vaultChips = chips(WALL + 14, WALL2 - 14, VAULT, [
  { name: 'file-system', logo: '/images/logos/obsidian.webp' },
  { name: 'markdown', icon: 'tag' },
  { name: 'search', icon: 'search' },
  { name: 'pdf', icon: 'pdf' },
])
const groups = [coachChips, vaultChips].map(row => {
  const x = row[0].x - GROUP.pad
  const w = row[row.length - 1].x + row[row.length - 1].w + GROUP.pad - x
  return { x, w, cx: x + w / 2 }
})

// the vault view, drawn as on ViewLayers but names only, out to the right edge: four equal rows,
// data-access centred on the middle line so the HTTP wire runs straight
const VX = 860
const VW = 240
const LH = 54
const GAP = 20
const ROWS = {
  app: CY - LH / 2 - 2 * (LH + GAP),
  feat: CY - LH / 2 - (LH + GAP),
  mid: CY - LH / 2,
  util: CY + LH / 2 + GAP,
}
const FW = 74
const feats = [
  { name: 'feat-graph' },
  { name: 'feat-plans' },
  { name: 'feat-climb' },
].map((f, i) => ({ ...f, x: VX + i * (FW + 9) }))
const mids = [
  { name: 'data-access', x: VX, w: 134 },
  { name: 'ui', x: VX + 142, w: VW - 142 },
]
const fc = (i: number) => feats[i].x + FW / 2
const down = [
  [fc(0), ROWS.app + LH, fc(0), ROWS.feat],
  [fc(1), ROWS.app + LH, fc(1), ROWS.feat],
  [fc(2), ROWS.app + LH, fc(2), ROWS.feat],
  [fc(0), ROWS.feat + LH, fc(0), ROWS.mid],
  [fc(1), ROWS.feat + LH, fc(1), ROWS.mid],
  [fc(2), ROWS.feat + LH, fc(2), ROWS.mid],
  [VX + 67, ROWS.mid + LH, VX + 67, ROWS.util],
  [VX + 191, ROWS.mid + LH, VX + 191, ROWS.util],
].map(([x1, y1, x2, y2]) => ({ x1, y1: y1 + 2, x2, y2: y2 - 4 }))

/** the closing line, measured so the sentence and the Nx logo centre on the canvas */
const NX = 822
const NXY = 450
/** one Nx badge per style, with a short guard line to what it checks */
const badges = [
  { x: COACH, gx: COACH, y: 56, w: 168, lines: ['core never', 'imports adapters'], y1: 102, y2: CY - HH - 2 },
  { x: VAULT + 28, gx: VAULT + 18, y: 56, w: 168, lines: ['core never', 'imports adapters'], y1: 102, y2: CY - HH - 2 },
  { x: VX + VW / 2, gx: VX + VW / 2, y: 338, w: 160, lines: ['only import', 'layers below'], y1: 338, y2: CY + LH / 2 + GAP + LH + 2 },
]
</script>

<template>
  <svg class="kt-whole" viewBox="0 0 1100 462" role="img"
    aria-label="The whole architecture in one row. The coach, hexagonal: the cli and coach-mcp, its MCP server for AI agents, drive the coach's hexagon, application with the domain inside; its adapters are vault-mcp, Gemma on Ollama, Argon on Google Cloud, Basal for ranking decisions, and local-state. A wall with the Nx logo, no imports across domains, has one gate, MCP. Behind it the vault, also hexagonal: coach-vault-mcp drives the vault's hexagon, and so does adapter-view; its adapters are file-system for the Obsidian notes, markdown, search and pdf. The planning skills, run by Antigravity, Claude Code, Codex, Cursor or Kiro, reach coach-vault-mcp over MCP too. On the right the vault view, layered: the vault-view app, the graph, plans and climb features, data-access and ui, and util, every arrow down; data-access calls adapter-view over HTTP. A second Nx wall, gate HTTP, keeps the view apart. Nx badges: in each hexagon the core never imports adapters; in the view, only import layers below. Domains, hexagons, layers: every boundary checked by Nx.">
    <defs>
      <marker :id="id('head')" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M1 1 L 9 5 L 1 9" class="kt-whole__head" />
      </marker>
    </defs>

    <!-- column labels -->
    <text :x="COACH" y="30" text-anchor="middle" class="kt-whole__side">coach · <tspan class="is-hex">hexagonal</tspan></text>
    <text :x="VAULT" y="30" text-anchor="middle" class="kt-whole__side">vault · <tspan class="is-hex">hexagonal</tspan></text>
    <text :x="VX + VW / 2" y="30" text-anchor="middle" class="kt-whole__side">vault view · <tspan class="is-layer">layered</tspan></text>

    <!-- the coach, driven by the terminal's cli and the agents' coach-mcp -->
    <g v-for="d in drivers" :key="d.name">
      <rect x="0" :y="d.cy - DRV.h / 2" :width="d.w" :height="DRV.h" rx="12" class="kt-whole__box is-app" />
      <template v-if="d.name === 'cli'">
        <solar-file-terminal-bold-duotone x="8" :y="d.cy - 10" width="20" height="20" class="kt-whole__icon" />
        <text x="33" :y="d.cy + 5" class="kt-whole__bname">cli</text>
      </template>
      <text v-else :x="d.w / 2" :y="d.cy + 5" text-anchor="middle" class="kt-whole__bname is-sm"
        :textLength="d.w - 12" lengthAdjust="spacingAndGlyphs">{{ d.name }}</text>
      <path :d="`M${d.w + 2} ${d.cy} H ${d.ex - 4}`" class="kt-whole__wire" :marker-end="`url(#${id('head')})`" />
    </g>

    <polygon :points="hex(R, COACH)" class="kt-whole__hex" />
    <text :x="COACH" :y="CY - 41" text-anchor="middle" class="kt-whole__label">application</text>
    <polygon :points="hex(RI, COACH)" class="kt-whole__hex is-core" />
    <text :x="COACH" :y="CY + 6" text-anchor="middle" class="kt-whole__name">domain</text>

    <!-- the vault -->
    <polygon :points="hex(R, VAULT)" class="kt-whole__hex" />
    <text :x="VAULT" :y="CY - 41" text-anchor="middle" class="kt-whole__label">application</text>
    <polygon :points="hex(RI, VAULT)" class="kt-whole__hex is-core" />
    <text :x="VAULT" :y="CY + 6" text-anchor="middle" class="kt-whole__name">domain</text>

    <!-- the chain along the middle line -->
    <path :d="`M${MCPBOX.x - 2} ${CY} H ${COACH + R + 6}`" class="kt-whole__wire" :marker-end="`url(#${id('head')})`" />
    <circle :cx="COACH + R" :cy="CY" r="4" class="kt-whole__port" />
    <path :d="`M${SERVER.x + BW + 2} ${CY} H ${VAULT - R - 4}`" class="kt-whole__wire" :marker-end="`url(#${id('head')})`" />
    <path :d="`M${VIEWAD.x - 2} ${CY} H ${VAULT + R + 4}`" class="kt-whole__wire" :marker-end="`url(#${id('head')})`" />
    <g v-for="b in boxes" :key="b.name">
      <rect :x="b.x" :y="CY - BH / 2" :width="BW" :height="BH" rx="12" class="kt-whole__box" :class="`is-${b.tone}`" />
      <text :x="b.x + BW / 2" :y="CY + 9" text-anchor="middle" class="kt-whole__bname is-sm"
        :textLength="b.fit ? BW - 10 : undefined" :lengthAdjust="b.fit ? 'spacingAndGlyphs' : undefined">{{ b.name }}</text>
      <g v-if="b.tone === 'adapter'">
        <rect :x="b.x + BW / 2 - 40" :y="CY - BH / 2 - 10" width="80" height="20" rx="10" class="kt-whole__tab" />
        <solar-plug-circle-bold-duotone :x="b.x + BW / 2 - 33" :y="CY - BH / 2 - 6" width="12" height="12" class="kt-whole__tabicon" />
        <text :x="b.x + BW / 2 - 17" :y="CY - BH / 2 + 4" class="kt-whole__tabtext">adapter</text>
      </g>
    </g>

    <!-- the wall between coach and vault: Nx on top, one gate, MCP -->
    <path :d="`M${WALL} ${WALLTOP} V ${CY - 14} M${WALL} ${CY + 30} V 395`" class="kt-whole__wall" />
    <path :d="`M${MCPBOX.x + BW + 2} ${CY} H ${SERVER.x - 4}`" class="kt-whole__wire is-mcp" :marker-end="`url(#${id('head')})`" />
    <text :x="WALL + 10" :y="CY - 8" class="kt-whole__gate">MCP</text>

    <!-- Nx on both walls: domains never import each other -->
    <g v-for="w in [WALL, WALL2]" :key="w">
      <rect :x="w - 28" y="52" width="56" height="28" rx="14" class="kt-whole__nxpill" />
      <image href="/images/logos/nx.svg" :x="w - 18" y="58" width="36" height="16" class="kt-whole__nxlogo" />
      <text :x="w" y="96" text-anchor="middle" class="kt-whole__rulesm">no imports</text>
      <text :x="w" y="108" text-anchor="middle" class="kt-whole__rulesm">across domains</text>
    </g>

    <!-- Nx inside each style: arrows into the hexagons, arrows down the layers -->
    <g v-for="b in badges" :key="b.x">
      <path :d="`M${b.gx} ${b.y1} V ${b.y2}`" class="kt-whole__guard" />
      <rect :x="b.x - b.w / 2" :y="b.y" :width="b.w" height="46" rx="16" class="kt-whole__badge" />
      <image href="/images/logos/nx.svg" :x="b.x - b.w / 2 + 12" :y="b.y + 15" width="30" height="16" class="kt-whole__nxlogo" />
      <text v-for="(l, j) in b.lines" :key="l" :x="b.x - b.w / 2 + 52" :y="b.y + 20 + j * 15" class="kt-whole__rule">{{ l }}</text>
    </g>

    <!-- the skills, any agent's way in: the same server, over MCP -->
    <rect :x="SKILLS.x" :y="SKILLS.y" :width="SKILLS.w" :height="SKILLS.h" rx="14" class="kt-whole__skills" />
    <solar-cpu-bolt-bold-duotone :x="SKILLS.x + 12" :y="SKILLS.y + 10" width="22" height="22" class="kt-whole__icon is-hot" />
    <text :x="SKILLS.x + 42" :y="SKILLS.y + 27" class="kt-whole__bname">Skills</text>
    <image v-for="(a, i) in agents" :key="a.alt" :href="a.src" :x="SKILLS.x + 8 + i * 23" :y="SKILLS.y + 46" width="20" height="20" preserveAspectRatio="xMidYMid meet">
      <title>{{ a.alt }}</title>
    </image>
    <path :d="`M${SERVER.x + BW / 2} ${SKILLS.y + SKILLS.h + 2} V ${CY - BH / 2 - 4}`" class="kt-whole__wire is-mcp" :marker-end="`url(#${id('head')})`" />

    <!-- the second wall, between vault and vault view: one gate, HTTP -->
    <path :d="`M${WALL2} ${WALLTOP} V ${CY - 14} M${WALL2} ${CY + 30} V 395`" class="kt-whole__wall" />
    <path :d="`M${VX - 2} ${CY} H ${VIEWAD.x + BW + 4}`" class="kt-whole__wire is-http" :marker-end="`url(#${id('head')})`" />
    <text :x="WALL2 + 10" :y="CY - 8" class="kt-whole__gate is-http">HTTP</text>

    <!-- the driven adapters under each hexagon, in a violet outline with its ADAPTERS tab -->
    <g v-for="g in groups" :key="g.x">
      <rect :x="g.x" :y="GROUP.top" :width="g.w" :height="GROUP.bottom - GROUP.top" rx="14" class="kt-whole__group" />
      <rect :x="g.cx - 48" :y="GROUP.bottom - 10" width="96" height="20" rx="10" class="kt-whole__tab" />
      <solar-plug-circle-bold-duotone :x="g.cx - 41" :y="GROUP.bottom - 6" width="12" height="12" class="kt-whole__tabicon" />
      <text :x="g.cx - 25" :y="GROUP.bottom + 4" class="kt-whole__tabtext">adapters</text>
    </g>
    <g v-for="c in [...coachChips, ...vaultChips]" :key="c.name">
      <path :d="`M${c.mx} ${CHIP.y - 2} L ${c.tx} ${c.ty + 5}`" class="kt-whole__wire" :marker-end="`url(#${id('head')})`" />
      <circle :cx="c.tx" :cy="c.ty" r="3.5" class="kt-whole__port" />
      <rect :x="c.x" :y="CHIP.y" :width="c.w" :height="CHIP.h" rx="10" class="kt-whole__box is-adapter" />
      <template v-if="c.logos">
        <image v-for="(l, j) in c.logos" :key="l" :href="l" :x="c.mx - 28 + j * 32" :y="CHIP.y + 8" width="24" height="24" preserveAspectRatio="xMidYMid meet" />
      </template>
      <image v-else-if="c.logo" :href="c.logo" :x="c.mx - 12" :y="CHIP.y + 8" width="24" height="24" preserveAspectRatio="xMidYMid meet" />
      <solar-ranking-bold-duotone v-else-if="c.icon === 'rank'" :x="c.mx - 12" :y="CHIP.y + 8" width="24" height="24" class="kt-whole__icon is-cool" />
      <solar-history-bold-duotone v-else-if="c.icon === 'history'" :x="c.mx - 12" :y="CHIP.y + 8" width="24" height="24" class="kt-whole__icon is-cool" />
      <solar-hashtag-square-bold-duotone v-else-if="c.icon === 'tag'" :x="c.mx - 12" :y="CHIP.y + 8" width="24" height="24" class="kt-whole__icon is-cool" />
      <solar-magnifer-bold-duotone v-else-if="c.icon === 'search'" :x="c.mx - 12" :y="CHIP.y + 8" width="24" height="24" class="kt-whole__icon is-cool" />
      <solar-document-text-bold-duotone v-else :x="c.mx - 12" :y="CHIP.y + 8" width="24" height="24" class="kt-whole__icon is-cool" />
      <text :x="c.mx" :y="CHIP.y + 49" text-anchor="middle" class="kt-whole__chip">{{ c.name }}</text>
    </g>

    <!-- the vault view, as on ViewLayers: every arrow down -->
    <path v-for="(d, i) in down" :key="i" :d="`M${d.x1} ${d.y1} L ${d.x2} ${d.y2}`" class="kt-whole__wire" :marker-end="`url(#${id('head')})`" />

    <rect :x="VX" :y="ROWS.app" :width="VW" :height="LH" rx="12" class="kt-whole__box is-app" />
    <image href="/images/logos/angular.png" :x="VX + VW / 2 - 62" :y="ROWS.app + 14" width="26" height="26" preserveAspectRatio="xMidYMid meet" />
    <text :x="VX + VW / 2 + 14" :y="ROWS.app + 33" text-anchor="middle" class="kt-whole__lname">vault-view</text>

    <g v-for="f in feats" :key="f.name">
      <rect :x="f.x" :y="ROWS.feat" :width="FW" :height="LH" rx="12" class="kt-whole__box is-layer is-feat" />
      <text :x="f.x + FW / 2" :y="ROWS.feat + 31" text-anchor="middle" class="kt-whole__lname is-sm">{{ f.name }}</text>
    </g>

    <g v-for="m in mids" :key="m.name">
      <rect :x="m.x" :y="ROWS.mid" :width="m.w" :height="LH" rx="12" class="kt-whole__box is-layer" />
      <text :x="m.x + m.w / 2" :y="ROWS.mid + 32" text-anchor="middle" class="kt-whole__lname">{{ m.name }}</text>
    </g>

    <rect :x="VX" :y="ROWS.util" :width="VW" :height="LH" rx="12" class="kt-whole__box is-layer" />
    <text :x="VX + VW / 2" :y="ROWS.util + 32" text-anchor="middle" class="kt-whole__lname">util</text>

    <!-- one repo, kept apart by Nx -->
    <text :x="NX" :y="NXY" text-anchor="end" class="kt-whole__nx">Domains, hexagons, layers: every boundary checked by</text>
    <image href="/images/logos/nx.svg" :x="NX + 10" :y="NXY - 21" width="46" height="25" class="kt-whole__nxlogo" />
  </svg>
</template>

<style>
.kt-whole { width: 100%; height: auto; overflow: visible; font-family: var(--font-family-sans); }

.kt-whole__side { font: 800 12px var(--font-family-mono); fill: var(--kt-muted); text-transform: uppercase; letter-spacing: 0.08em; }
.kt-whole__side .is-hex { fill: var(--kt-good); }
.kt-whole__side .is-layer { fill: var(--kt-info); }

/* the same boxes and hexagons as CoachLayers, VaultLayers and ViewLayers */
.kt-whole__box { fill: var(--kt-code-bg); stroke: var(--kt-line-strong); stroke-width: 2.2; }
.kt-whole__box.is-app { stroke: var(--kt-heading); }
.kt-whole__box.is-adapter { stroke: var(--kt-c-primary); }
.kt-whole__box.is-vault { stroke: var(--kt-cool); }
/* the layered view in blue (--kt-info): apart from the green hexagons and the violet adapters */
.kt-whole__box.is-layer { stroke: var(--kt-info); }
.kt-whole__box.is-feat { fill: color-mix(in srgb, var(--kt-info) 12%, var(--kt-code-bg)); }
.kt-whole__skills { fill: var(--kt-card); stroke: var(--kt-line-strong); stroke-width: 2.2; }

.kt-whole__hex { fill: color-mix(in srgb, var(--kt-good) 6%, var(--kt-code-bg)); stroke: var(--kt-good); stroke-width: 2.5; stroke-linejoin: round; }
.kt-whole__hex.is-core { fill: color-mix(in srgb, var(--kt-good) 16%, var(--kt-code-bg)); }
.kt-whole__port { fill: var(--kt-bg); stroke: var(--kt-good); stroke-width: 2.2; }

.kt-whole__icon { color: var(--kt-heading); }
.kt-whole__icon.is-cool { color: var(--kt-cool); }
.kt-whole__icon.is-hot { color: var(--kt-hot); }

.kt-whole__label { font: 700 13px var(--font-family-mono); fill: var(--kt-fg); }
.kt-whole__name { font-size: 16px; font-weight: 800; fill: var(--kt-heading); }
.kt-whole__bname { font-size: 16px; font-weight: 800; fill: var(--kt-heading); }
.kt-whole__bname.is-sm { font-size: 12px; }
.kt-whole__chip { font: 700 11.5px var(--font-family-mono); fill: var(--kt-heading); }
.kt-whole__lname { font-size: 16px; font-weight: 800; fill: var(--kt-heading); }
.kt-whole__lname.is-sm { font-size: 11.5px; }

.kt-whole__wire { fill: none; stroke: var(--kt-line-strong); stroke-width: 2; stroke-dasharray: 5 4; }
.kt-whole__wire.is-mcp { stroke: var(--kt-good); }
.kt-whole__wire.is-http { stroke: var(--kt-info); }
.kt-whole__head { fill: none; stroke: var(--kt-line-strong); stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

.kt-whole__wall { stroke: var(--kt-heading); stroke-width: 5; stroke-linecap: round; }
.kt-whole__gate { font: 800 13px var(--font-family-mono); fill: var(--kt-good); }
.kt-whole__gate.is-http { fill: var(--kt-info); }

.kt-whole__tab { fill: var(--kt-c-primary); }
.kt-whole__tabicon { color: var(--kt-heading); }
.kt-whole__tabtext { font: 800 10px var(--font-family-mono); fill: var(--kt-heading); letter-spacing: 0.06em; text-transform: uppercase; }
.kt-whole__group { fill: none; stroke: var(--kt-c-primary); stroke-width: 1.5; stroke-dasharray: 4 4; }
.kt-whole__nxpill { fill: var(--kt-bg); stroke: var(--kt-heading); stroke-width: 2; }
/* the Nx rules: a pill on each wall, a badge over each style */
.kt-whole__badge { fill: var(--kt-bg); stroke: var(--kt-heading); stroke-width: 2; }
.kt-whole__guard { fill: none; stroke: var(--kt-heading); stroke-width: 1.6; stroke-dasharray: 2 4; stroke-linecap: round; }
.kt-whole__rule { font-size: 12px; font-weight: 800; fill: var(--kt-heading); }
.kt-whole__rulesm { font: 700 10px var(--font-family-mono); fill: var(--kt-muted); text-transform: uppercase; letter-spacing: 0.06em; }

.kt-whole__nx { font-size: 22px; font-weight: 700; fill: var(--kt-heading); }
/* the official Nx logo is near-black: shown white on the dark slide */
.kt-whole__nxlogo { filter: invert(1); }
</style>
