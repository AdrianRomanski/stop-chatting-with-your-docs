<script setup lang="ts">
import { useId } from 'vue'

/**
 * ai-coach as ports and adapters (ARCHITECTURE.md): a hexagon, "application" with the "domain"
 * hexagon inside it, holding the four coaching styles (feynman, socratic, cornell, devil; domain
 * coaching-style.ts). On the driving side, two composition roots pointing in: "cli", the terminal, and
 * "coach-mcp" (apps/coach-mcp-server, DEC-AIC-0071, 2026-12-08: decision ranking, rank_decisions, for AI
 * agents over MCP). On the driven side, the five adapters, each with its logo or icon, plugging into the port it
 * implements (adapter-basal · DecisionModel added by DEC-AIC-0069, 2026-12-06: Basal ranks candidate options;
 * observed at 2097bfe, 2026-12-09). The slide names two ports at most, the ones that matter, never "+ N more" (all of them:
 * adapter-vault-mcp McpVault: NotesRepository, Library, SessionLog, VaultFiling; adapter-ollama:
 * SparringPartner + 6 more, the synthesis, structure, study, elaboration and teach partners and the style
 * classifier; gemini · Judge; basal · DecisionModel; local-state · PendingJudgements, Clock). Every arrow points inward. Static: no motion. No props.
 */
const at = (_t: number) => true
const uid = useId()
const id = (name: string) => `kt-clayers-${name}-${uid}`

// flat-top hexagons around (CX, CY)
const CX = 380
const CY = 215
const R = 180
const RI = 100
const H = Math.sqrt(3) / 2
const hex = (r: number) =>
  [[r, 0], [r / 2, r * H], [-r / 2, r * H], [-r, 0], [-r / 2, -r * H], [r / 2, -r * H]]
    .map(([x, y]) => `${CX + x},${CY + y}`).join(' ')
// x of the outer hexagon's right edge at height y
const edgeX = (y: number) => CX + R - (Math.abs(y - CY) / (R * H)) * (R / 2)
const leftX = (y: number) => 2 * CX - edgeX(y)
// the driving side: two composition roots, the terminal's cli and the agents' coach-mcp
const DH = 74
const drivers = [
  { name: 'cli', does: 'composition root', cy: CY - 48 },
  { name: 'coach-mcp', does: 'agents · MCP', cy: CY + 48 },
].map(d => ({ ...d, y: d.cy - DH / 2, ex: leftX(d.cy) }))

// the coaching styles, as chips in a 2 × 2 grid inside the domain
const SW = 70
const styles = ['feynman', 'socratic', 'cornell', 'devil'].map((name, i) => ({
  name,
  x: CX - SW - 3 + (i % 2) * (SW + 6),
  y: 206 + Math.floor(i / 2) * 27,
  on: 0.9 + i * 0.12,
}))



const AX = 690
const AW = 200
const AH = 60
const adapters = [
  { name: 'vault-mcp', tech: 'coach-vault-mcp', port: ['NotesRepository · SessionLog'], tone: 'local', logo: '/images/logos/pushbased-mark.png' },
  { name: 'ollama', tech: 'Gemma · offline', port: ['SparringPartner'], tone: 'local', logo: '/images/logos/gemma-mark.png' },
  { name: 'gemini', tech: 'Argon · online', port: ['Judge'], tone: 'cloud', logo: '/images/logos/gemini-mark.png' },
  { name: 'basal', tech: 'Basal · ranking', port: ['DecisionModel'], tone: 'local', logo: '', icon: 'rank' },
  { name: 'local-state', tech: 'queue · clock', port: ['PendingJudgements · Clock'], tone: 'local', logo: '' },
].map((a, i) => {
  const cy = 68 + i * 72
  const ex = edgeX(cy)
  return { ...a, cy, y: cy - AH / 2, ex, lx: (ex + AX) / 2, on: 1.0 + i * 0.15 }
})
</script>

<template>
  <svg class="kt-clayers" viewBox="0 0 900 390" role="img"
    aria-label="Ports and adapters: the application hexagon with the domain inside, holding the four coaching styles: feynman, socratic, cornell, devil. On the driving side two composition roots: the cli for the terminal, and coach-mcp, which offers decision ranking to AI agents over MCP. On the driven side five adapters plug into the application's ports: vault-mcp for coach-vault-mcp, the vault server over MCP, ollama for Gemma's seven partners, gemini for Argon, basal for Basal, which ranks options, local-state for the queue and the clock. Every arrow points inward.">
    <defs>
      <marker :id="id('head')" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
        <path d="M1 1 L 9 5 L 1 9" class="kt-clayers__head" />
      </marker>
    </defs>

    <!-- side labels -->
    <g class="kt-clayers__part" :class="{ 'is-on': at(0.7) }">
      <text x="95" y="24" text-anchor="middle" class="kt-clayers__side">driving side</text>
    </g>
    <g class="kt-clayers__part" :class="{ 'is-on': at(1.0) }">
      <text :x="AX + AW / 2" y="24" text-anchor="middle" class="kt-clayers__side">driven side</text>
    </g>

    <!-- application -->
    <g class="kt-clayers__part" :class="{ 'is-on': at(0.1) }">
      <polygon :points="hex(R)" class="kt-clayers__hex" />
      <solar-routing-2-bold-duotone :x="CX - 14" y="70" width="26" height="26" class="kt-clayers__icon is-good" />
      <text :x="CX" y="118" text-anchor="middle" class="kt-clayers__name">application</text>
    </g>

    <!-- domain -->
    <g class="kt-clayers__part" :class="{ 'is-on': at(0.4) }">
      <polygon :points="hex(RI)" class="kt-clayers__hex is-core" />
      <solar-lightbulb-bolt-bold-duotone :x="CX - 11" y="140" width="22" height="22" class="kt-clayers__icon is-good" />
      <text :x="CX" y="180" text-anchor="middle" class="kt-clayers__name is-sm">domain</text>
      <text :x="CX" y="196" text-anchor="middle" class="kt-clayers__does is-sm">rules of learning</text>
      <text :x="CX" y="276" text-anchor="middle" class="kt-clayers__does is-sm">no I/O</text>
    </g>
    <g v-for="st in styles" :key="st.name" class="kt-clayers__part" :class="{ 'is-on': at(st.on) }">
      <rect :x="st.x" :y="st.y" :width="SW" height="22" rx="11" class="kt-clayers__style" />
      <text :x="st.x + SW / 2" :y="st.y + 15" text-anchor="middle" class="kt-clayers__stylename">{{ st.name }}</text>
    </g>

    <!-- driving: the terminal's cli and the agents' coach-mcp → application -->
    <g v-for="d in drivers" :key="d.name" class="kt-clayers__part" :class="{ 'is-on': at(0.7) }">
      <rect x="10" :y="d.y" width="170" :height="DH" rx="16" class="kt-clayers__box is-app" />
      <solar-file-terminal-bold-duotone v-if="d.name === 'cli'" x="22" :y="d.cy - 14" width="28" height="28" class="kt-clayers__icon" />
      <image v-else href="/images/logos/mcp.svg" x="22" :y="d.cy - 14" width="28" height="28" class="kt-clayers__mcp" />
      <text x="60" :y="d.cy - 1" class="kt-clayers__name">{{ d.name }}</text>
      <text x="60" :y="d.cy + 17" class="kt-clayers__does">{{ d.does }}</text>
      <path :d="`M182 ${d.cy} H ${d.ex - 4}`" class="kt-clayers__wire" :marker-end="`url(#${id('head')})`" />
    </g>

    <!-- driven: each adapter → its port -->
    <g v-for="a in adapters" :key="a.name" class="kt-clayers__part" :class="{ 'is-on': at(a.on) }">
      <path :d="`M${AX - 2} ${a.cy} H ${a.ex + 6}`" class="kt-clayers__wire" :marker-end="`url(#${id('head')})`" />
      <circle :cx="a.ex" :cy="a.cy" r="5" class="kt-clayers__port" />
      <text v-for="(p, j) in a.port" :key="p" :x="a.lx" :y="a.cy - 8 - (a.port.length - 1 - j) * 13" text-anchor="middle" class="kt-clayers__portname">{{ p }}</text>
      <rect :x="AX" :y="a.y" :width="AW" :height="AH" rx="14" class="kt-clayers__box" :class="`is-${a.tone}`" />
      <image v-if="a.logo" :href="a.logo" :x="AX + 14" :y="a.cy - 13" width="26" height="26" preserveAspectRatio="xMidYMid meet" />
      <solar-ranking-bold-duotone v-else-if="a.icon === 'rank'" :x="AX + 13" :y="a.cy - 14" width="28" height="28" class="kt-clayers__icon is-cool" />
      <solar-history-bold-duotone v-else :x="AX + 13" :y="a.cy - 14" width="28" height="28" class="kt-clayers__icon is-cool" />
      <text :x="AX + 52" :y="a.cy - 2" class="kt-clayers__aname">
        <tspan class="kt-clayers__pre">adapter-</tspan>{{ a.name }}
      </text>
      <text :x="AX + 52" :y="a.cy + 17" class="kt-clayers__tech" :class="`is-${a.tone}`">{{ a.tech }}</text>
    </g>

  </svg>
</template>

<style>
.kt-clayers {
  width: 100%;
  height: auto;
  overflow: visible;
  font-family: var(--font-family-sans);
}

.kt-clayers__part {
  opacity: 0;
}

.kt-clayers__part.is-on { opacity: 1; }

/* engine boxes, as in TwoTiers: primary = on the laptop, secondary = the cloud */
.kt-clayers__box { fill: var(--kt-code-bg); stroke: var(--kt-line-strong); stroke-width: 2.5; }
.kt-clayers__box.is-local { stroke: var(--kt-c-primary); }
.kt-clayers__box.is-cloud { stroke: var(--kt-c-secondary); }
.kt-clayers__box.is-app { stroke: var(--kt-heading); }

.kt-clayers__hex { fill: color-mix(in srgb, var(--kt-good) 6%, var(--kt-code-bg)); stroke: var(--kt-good); stroke-width: 2.5; stroke-linejoin: round; }
.kt-clayers__hex.is-core { fill: color-mix(in srgb, var(--kt-good) 16%, var(--kt-code-bg)); }

.kt-clayers__icon { color: var(--kt-heading); }
.kt-clayers__icon.is-good { color: var(--kt-good); }
.kt-clayers__icon.is-cool { color: var(--kt-cool); }

.kt-clayers__name { font-size: 20px; font-weight: 800; fill: var(--kt-heading); }
.kt-clayers__name.is-sm { font-size: 17px; }
.kt-clayers__does { font: 600 12px var(--font-family-mono); fill: var(--kt-muted); }
.kt-clayers__does.is-sm { font-size: 11px; }
.kt-clayers__pre { font: 600 11px var(--font-family-mono); fill: var(--kt-subtle); }
.kt-clayers__aname { font-size: 15px; font-weight: 800; fill: var(--kt-heading); }
.kt-clayers__tech { font: 700 12px var(--font-family-mono); fill: var(--kt-muted); }
.kt-clayers__tech.is-local { fill: var(--kt-cool); }
.kt-clayers__tech.is-cloud { fill: var(--kt-hot); }

.kt-clayers__style { fill: var(--kt-tint-success); stroke: var(--kt-good); stroke-width: 1.3; }
.kt-clayers__stylename { font: 700 11px var(--font-family-mono); fill: var(--kt-heading); }

.kt-clayers__side { font: 800 12px var(--font-family-mono); fill: var(--kt-muted); text-transform: uppercase; letter-spacing: 0.08em; }
.kt-clayers__port { fill: var(--kt-bg); stroke: var(--kt-good); stroke-width: 2.5; }
.kt-clayers__portname { font: 700 10.5px var(--font-family-mono); fill: var(--kt-good); }

.kt-clayers__wire {
  fill: none;
  stroke: var(--kt-line-strong);
  stroke-width: 2.2;
  stroke-dasharray: 6 5;
}
.kt-clayers__head { fill: none; stroke: var(--kt-line-strong); stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }



</style>
