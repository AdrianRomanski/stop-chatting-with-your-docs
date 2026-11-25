<script setup lang="ts">
import { useId } from 'vue'

/**
 * The vault as ports and adapters, the twin of CoachLayers (ai-performance-coach ARCHITECTURE.md,
 * "The vault's ports"; ADR-AIC-0052, 2026-11-20: libs/vault/core split into domain, application
 * and one adapter per outside dependency). Same drawing as CoachLayers: a hexagon, "application"
 * (the Vault facade: filing, the climb, planning…) with the "domain" hexagon inside it, holding the
 * four PARA buckets (projects, areas, resources, archive; domain para.ts). Driving side, two boxes
 * pointing in: coach-vault (apps/vault-server, the composition root, composeVault; its 38 MCP tools
 * are the driving adapter) and adapter-view (the loopback graph view, its climb page drawn by the
 * Angular climb board). Driven side, the four adapters, each plugging into the port it implements:
 * adapter-fs · NoteStore (the Obsidian vault on disk), adapter-markdown · FrontmatterParser
 * (gray-matter), adapter-search · SearchRanker (FlexSearch), adapter-pdf · PdfReader (pdf.js). Not
 * drawn: Digest and randomHex, also from adapter-fs. Under it: domain and application import no npm
 * package and no Node (allowedExternalImports empty, no-restricted-imports). Static: no motion,
 * all of it shown at once. No props.
 */
const uid = useId()
const id = (name: string) => `kt-vlayers-${name}-${uid}`

// flat-top hexagons around (CX, CY), the same size as CoachLayers
const CX = 380
const CY = 215
const R = 180
const RI = 100
const H = Math.sqrt(3) / 2
const hex = (r: number) =>
  [[r, 0], [r / 2, r * H], [-r / 2, r * H], [-r, 0], [-r / 2, -r * H], [r / 2, -r * H]]
    .map(([x, y]) => `${CX + x},${CY + y}`).join(' ')
// x of the outer hexagon's right / left edge at height y
const edgeX = (y: number) => CX + R - (Math.abs(y - CY) / (R * H)) * (R / 2)
const leftX = (y: number) => 2 * CX - edgeX(y)

// the PARA buckets, as chips in a 2 × 2 grid inside the domain
const SW = 74
const buckets = ['projects', 'areas', 'resources', 'archive'].map((name, i) => ({
  name,
  x: CX - SW - 3 + (i % 2) * (SW + 6),
  y: 206 + Math.floor(i / 2) * 27,
}))

// driving side: the MCP server and the graph view
const DW = 176
const DH = 96
const drivers = [
  { name: 'coach-vault', does: '38 MCP tools', logo: '/images/logos/mcp.svg', tone: 'app', cy: 128 },
  { name: 'adapter-view', does: 'graph · climb board', logo: '/images/logos/angular.png', tone: 'local', cy: 302 },
].map(d => ({ ...d, y: d.cy - DH / 2, ex: leftX(d.cy) }))

const AX = 690
const AW = 204
const AH = 70
const adapters = [
  { name: 'fs', tech: 'Obsidian vault', port: 'NoteStore', logo: '/images/logos/obsidian.webp', icon: '' },
  { name: 'markdown', tech: 'gray-matter', port: 'FrontmatterParser', logo: '', icon: 'tag' },
  { name: 'search', tech: 'FlexSearch', port: 'SearchRanker', logo: '', icon: 'search' },
  { name: 'pdf', tech: 'books · pdf.js', port: 'PdfReader', logo: '', icon: 'pdf' },
].map((a, i) => {
  const cy = 84 + i * 84
  const ex = edgeX(cy)
  return { ...a, cy, y: cy - AH / 2, ex, lx: (ex + AX) / 2 }
})
</script>

<template>
  <svg class="kt-vlayers" viewBox="0 0 900 430" role="img"
    aria-label="The vault as ports and adapters, the same hexagon as the coach: the application, the Vault facade with filing, the climb and planning, with the domain inside, holding the four PARA buckets: projects, areas, resources, archive. On the driving side coach-vault, the composition root with its 38 MCP tools, and adapter-view, the graph view with the climb board. On the driven side four adapters plug into the application's ports: adapter-fs for the NoteStore, the Obsidian vault on disk; adapter-markdown for the FrontmatterParser, gray-matter; adapter-search for the SearchRanker, FlexSearch; adapter-pdf for the PdfReader, pdf.js. Every arrow points inward. No npm package and no Node in the domain or the application.">
    <defs>
      <marker :id="id('head')" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M1 1 L 9 5 L 1 9" class="kt-vlayers__head" />
      </marker>
    </defs>

    <!-- side labels -->
    <text :x="10 + DW / 2" y="24" text-anchor="middle" class="kt-vlayers__side">driving side</text>
    <text :x="AX + AW / 2" y="24" text-anchor="middle" class="kt-vlayers__side">driven side</text>

    <!-- application -->
    <polygon :points="hex(R)" class="kt-vlayers__hex" />
    <solar-routing-2-bold-duotone :x="CX - 14" y="64" width="26" height="26" class="kt-vlayers__icon is-good" />
    <text :x="CX" y="106" text-anchor="middle" class="kt-vlayers__name">application</text>
    <text :x="CX" y="121" text-anchor="middle" class="kt-vlayers__does">filing · climb · planning</text>

    <!-- domain -->
    <polygon :points="hex(RI)" class="kt-vlayers__hex is-core" />
    <solar-folder-with-files-bold-duotone :x="CX - 11" y="140" width="22" height="22" class="kt-vlayers__icon is-good" />
    <text :x="CX" y="180" text-anchor="middle" class="kt-vlayers__name is-sm">domain</text>
    <text :x="CX" y="196" text-anchor="middle" class="kt-vlayers__does is-sm">rules of the vault</text>
    <text :x="CX" y="276" text-anchor="middle" class="kt-vlayers__does is-sm">no I/O</text>
    <g v-for="b in buckets" :key="b.name">
      <rect :x="b.x" :y="b.y" :width="SW" height="22" rx="11" class="kt-vlayers__chip" />
      <text :x="b.x + SW / 2" :y="b.y + 15" text-anchor="middle" class="kt-vlayers__chipname">{{ b.name }}</text>
    </g>

    <!-- driving: coach-vault and the view → application -->
    <g v-for="d in drivers" :key="d.name">
      <rect x="10" :y="d.y" :width="DW" :height="DH" rx="16" class="kt-vlayers__box" :class="`is-${d.tone}`" />
      <image :href="d.logo" :x="10 + DW / 2 - 14" :y="d.y + 10" width="28" height="28" preserveAspectRatio="xMidYMid meet" />
      <text :x="10 + DW / 2" :y="d.y + 62" text-anchor="middle" class="kt-vlayers__name is-sm">{{ d.name }}</text>
      <text :x="10 + DW / 2" :y="d.y + 82" text-anchor="middle" class="kt-vlayers__does">{{ d.does }}</text>
      <path :d="`M${10 + DW + 2} ${d.cy} H ${d.ex - 4}`" class="kt-vlayers__wire" :marker-end="`url(#${id('head')})`" />
    </g>

    <!-- driven: each adapter → its port -->
    <g v-for="a in adapters" :key="a.name">
      <path :d="`M${AX - 2} ${a.cy} H ${a.ex + 6}`" class="kt-vlayers__wire" :marker-end="`url(#${id('head')})`" />
      <circle :cx="a.ex" :cy="a.cy" r="5" class="kt-vlayers__port" />
      <text :x="a.lx" :y="a.cy - 8" text-anchor="middle" class="kt-vlayers__portname">{{ a.port }}</text>
      <rect :x="AX" :y="a.y" :width="AW" :height="AH" rx="14" class="kt-vlayers__box is-local" />
      <image v-if="a.logo" :href="a.logo" :x="AX + 14" :y="a.cy - 13" width="26" height="26" preserveAspectRatio="xMidYMid meet" />
      <solar-hashtag-square-bold-duotone v-else-if="a.icon === 'tag'" :x="AX + 13" :y="a.cy - 14" width="28" height="28" class="kt-vlayers__icon is-cool" />
      <solar-magnifer-bold-duotone v-else-if="a.icon === 'search'" :x="AX + 13" :y="a.cy - 14" width="28" height="28" class="kt-vlayers__icon is-cool" />
      <solar-document-text-bold-duotone v-else :x="AX + 13" :y="a.cy - 14" width="28" height="28" class="kt-vlayers__icon is-cool" />
      <text :x="AX + 52" :y="a.cy - 2" class="kt-vlayers__aname">
        <tspan class="kt-vlayers__pre">adapter-</tspan>{{ a.name }}
      </text>
      <text :x="AX + 52" :y="a.cy + 17" class="kt-vlayers__tech">{{ a.tech }}</text>
    </g>

    <!-- the rule both hexagons share -->
    <text :x="CX" y="415" text-anchor="middle" class="kt-vlayers__rule">No npm package, no Node in the domain or the application</text>
  </svg>
</template>

<style>
.kt-vlayers {
  width: 100%;
  height: auto;
  overflow: visible;
  font-family: var(--font-family-sans);
}

/* the same boxes and hexagons as CoachLayers */
.kt-vlayers__box { fill: var(--kt-code-bg); stroke: var(--kt-line-strong); stroke-width: 2.5; }
.kt-vlayers__box.is-local { stroke: var(--kt-c-primary); }
.kt-vlayers__box.is-app { stroke: var(--kt-heading); }

.kt-vlayers__hex { fill: color-mix(in srgb, var(--kt-good) 6%, var(--kt-code-bg)); stroke: var(--kt-good); stroke-width: 2.5; stroke-linejoin: round; }
.kt-vlayers__hex.is-core { fill: color-mix(in srgb, var(--kt-good) 16%, var(--kt-code-bg)); }

.kt-vlayers__icon { color: var(--kt-heading); }
.kt-vlayers__icon.is-good { color: var(--kt-good); }
.kt-vlayers__icon.is-cool { color: var(--kt-cool); }

.kt-vlayers__name { font-size: 20px; font-weight: 800; fill: var(--kt-heading); }
.kt-vlayers__name.is-sm { font-size: 17px; }
.kt-vlayers__does { font: 600 12px var(--font-family-mono); fill: var(--kt-muted); }
.kt-vlayers__does.is-sm { font-size: 11px; }
.kt-vlayers__pre { font: 600 11px var(--font-family-mono); fill: var(--kt-subtle); }
.kt-vlayers__aname { font-size: 15px; font-weight: 800; fill: var(--kt-heading); }
.kt-vlayers__tech { font: 700 12px var(--font-family-mono); fill: var(--kt-cool); }

.kt-vlayers__chip { fill: var(--kt-tint-success); stroke: var(--kt-good); stroke-width: 1.3; }
.kt-vlayers__chipname { font: 700 11px var(--font-family-mono); fill: var(--kt-heading); }

.kt-vlayers__side { font: 800 12px var(--font-family-mono); fill: var(--kt-muted); text-transform: uppercase; letter-spacing: 0.08em; }
.kt-vlayers__port { fill: var(--kt-bg); stroke: var(--kt-good); stroke-width: 2.5; }
.kt-vlayers__portname { font: 700 10.5px var(--font-family-mono); fill: var(--kt-good); }

.kt-vlayers__wire { fill: none; stroke: var(--kt-line-strong); stroke-width: 2.2; stroke-dasharray: 6 5; }
.kt-vlayers__head { fill: none; stroke: var(--kt-line-strong); stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }

.kt-vlayers__rule { font-size: 17px; font-weight: 700; fill: var(--kt-fg); }
</style>
