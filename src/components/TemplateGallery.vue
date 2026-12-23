<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref, useTemplateRef, watch } from 'vue'
import { site } from '@/config'
import Icon from '@/components/Icon.vue'

// The templates shipped in the editor (email-canvas/src/lib/templates.ts), named by
// what you'd send them for and grouped by the editor's own tags. Images are the
// editor's preview renders. The stage loops: the last entry stands left of the first.
const templates = [
  { tag: 'Marketing', use: 'Flash drop', brand: 'KROMA', image: 'kroma-flash-drop', height: 1854 },
  { tag: 'Marketing', use: 'Newsletter', brand: 'FOLIO', image: 'folio-curated-digest', height: 1854 },
  { tag: 'Marketing', use: 'Product launch', brand: 'Orbit', image: 'orbit-workspaces-v2', height: 1416 },
  { tag: 'Marketing', use: 'Founder’s letter', brand: 'MERIDIAN', image: 'meridian-founders-letter', height: 1718 },
  { tag: 'Marketing', use: 'Event invite', brand: 'SYNAPSE', image: 'synapse-keynote-invite', height: 1498 },
  { tag: 'Marketing', use: 'Release notes', brand: 'Getdraft', image: 'product-update-v2-4', height: 1564 },
  { tag: 'Transactional', use: 'Order confirmation', brand: 'KINETIS', image: 'kinetis-order-confirmation', height: 1413 },
  { tag: 'Transactional', use: 'Welcome', brand: 'Getdraft', image: 'welcome-to-getdraft', height: 989 },
  { tag: 'Transactional', use: 'Activation', brand: 'Pulse', image: 'pulse-saas-activation', height: 1018 },
  { tag: 'Transactional', use: 'Trial ending', brand: 'Nexus', image: 'nexus-trial-expiration', height: 972 },
  { tag: 'E-commerce', use: 'Cart recovery', brand: 'ARC', image: 'arc-cart-recovery', height: 1509 },
  { tag: 'E-commerce', use: 'Order tracking', brand: 'Atelier', image: 'atelier-order-receipt', height: 1479 },
  { tag: 'E-commerce', use: 'New collection', brand: 'AURA', image: 'aura-product-drop', height: 1833 },
]
// Each group's tab jumps to its first email; browsing on carries into the next group.
const groups = [...new Set(templates.map((t) => t.tag))].map((tag) => ({
  tag,
  first: templates.findIndex((t) => t.tag === tag),
}))
const COUNT = templates.length

// Placement by distance from the centre: how far out (in card widths, plus gaps),
// how large, how present. Anything past the last entry waits there, invisible.
const PLACES = [
  { out: 0, scale: 1, opacity: 1 },
  { out: 0.9, scale: 0.8, opacity: 0.8 },
  { out: 1.63, scale: 0.66, opacity: 0.55 },
  { out: 2.25, scale: 0.56, opacity: 0.35 },
  { out: 2.8, scale: 0.5, opacity: 0 },
]
const LAST = PLACES.length - 1

const active = ref(0)
const current = computed(() => templates[active.value])
const wanted = reactive(new Set<number>())

const wrap = (i: number) => ((i % COUNT) + COUNT) % COUNT
function offsetOf(i: number) {
  const d = wrap(i - active.value)
  return d > COUNT / 2 ? d - COUNT : d
}

const cards = computed(() =>
  templates.map((t, i) => {
    const offset = offsetOf(i)
    const distance = Math.min(Math.abs(offset), LAST)
    const place = PLACES[distance]
    const sign = Math.sign(offset)
    return {
      ...t,
      i,
      offset,
      offstage: distance === LAST,
      style: {
        transform: `translateX(calc(${sign * place.out} * var(--w) + ${sign * distance} * var(--gap))) scale(${place.scale})`,
        opacity: place.opacity,
        zIndex: LAST - distance,
        '--ratio': t.height / 720,
      },
    }
  }),
)

// Only fetch artwork for the cards on stage and the next one out.
const want = (i: number) => wanted.add(wrap(i))
function select(i: number) {
  active.value = wrap(i)
}
watch(
  active,
  (i) => {
    for (let d = -LAST; d <= LAST; d++) want(i + d)
  },
  { immediate: true },
)

// Drag or swipe. A press that hardly moves is still a click.
const stage = useTemplateRef<HTMLDivElement>('stage')
const drag = ref(0)
const dragging = ref(false)
let startX: number | null = null
let moved = false

function onDown(e: PointerEvent) {
  if (e.button !== 0) return
  startX = e.clientX
  moved = false
}
function onMove(e: PointerEvent) {
  if (startX === null) return
  const dx = e.clientX - startX
  if (!moved && Math.abs(dx) > 6) {
    moved = true
    dragging.value = true
    stage.value?.setPointerCapture(e.pointerId)
  }
  if (moved) drag.value = dx
}
function onUp() {
  if (startX === null) return
  startX = null
  dragging.value = false
  if (Math.abs(drag.value) > 50) select(active.value - Math.sign(drag.value))
  drag.value = 0
}
function onClick(e: MouseEvent, i: number, offset: number) {
  if (moved || offset !== 0) e.preventDefault()
  if (!moved && offset !== 0) select(i)
}

// Sideways trackpad scrolling, one card per gesture.
let wheelTotal = 0
let wheelLock = 0
function onWheel(e: WheelEvent) {
  if (Math.abs(e.deltaX) <= Math.abs(e.deltaY)) return
  e.preventDefault()
  if (e.timeStamp < wheelLock) return
  wheelTotal += e.deltaX
  if (Math.abs(wheelTotal) < 60) return
  select(active.value + Math.sign(wheelTotal))
  wheelTotal = 0
  wheelLock = e.timeStamp + 450
}
onMounted(() => stage.value?.addEventListener('wheel', onWheel, { passive: false }))
onBeforeUnmount(() => stage.value?.removeEventListener('wheel', onWheel))
</script>

<template>
  <section id="templates" class="templates">
    <div class="shell head">
      <h2 class="section-title">Start one step ahead.</h2>
      <p class="section-lede">
        {{ COUNT }} finished emails, ready to edit. Pick the one you need to send.
      </p>
    </div>

    <div class="groups" role="group" aria-label="Type of email">
      <button
        v-for="g in groups"
        :key="g.tag"
        type="button"
        :aria-pressed="g.tag === current.tag"
        @click="select(g.first)"
        @pointerenter="want(g.first)"
      >
        {{ g.tag }}
      </button>
    </div>

    <div
      ref="stage"
      class="stage"
      :class="{ dragging }"
      @pointerdown="onDown"
      @pointermove="onMove"
      @pointerup="onUp"
      @pointercancel="onUp"
      @dragstart.prevent
    >
      <div class="track" :style="{ transform: `translateX(${drag}px)` }">
        <a
          v-for="c in cards"
          :key="c.image"
          class="card"
          :class="{ current: c.offset === 0, offstage: c.offstage }"
          :style="c.style"
          :href="site.editorUrl"
          :tabindex="c.offset === 0 ? 0 : -1"
          :aria-hidden="c.offset === 0 ? undefined : 'true'"
          @click="onClick($event, c.i, c.offset)"
        >
          <img
            v-if="wanted.has(c.i)"
            :src="`/templates/${c.image}.webp`"
            :srcset="`/templates/${c.image}.webp 720w, /templates/${c.image}-960.webp 960w`"
            sizes="(min-width: 768px) 440px, 270px"
            width="720"
            :height="c.height"
            loading="lazy"
            decoding="async"
            :alt="`${c.use} email template by the sample brand ${c.brand}. Opens the editor.`"
          />
        </a>
      </div>
    </div>

    <div class="caption">
      <button type="button" aria-label="Previous template" @click="select(active - 1)">
        <Icon name="arrow-right" class="size-5 rotate-180" />
      </button>
      <p aria-live="polite">
        <strong>{{ current.use }}</strong>
        <span>{{ active + 1 }} of {{ COUNT }}</span>
      </p>
      <button type="button" aria-label="Next template" @click="select(active + 1)">
        <Icon name="arrow-right" class="size-5" />
      </button>
    </div>
  </section>
</template>

<style scoped>
/* --h leaves room for the header, tabs and caption, so one screen holds them all. */
.templates {
  --w: 270px;
  --h: clamp(340px, calc(100svh - 330px), 480px);
  --gap: 14px;
  overflow: hidden;
  padding-block: 72px;
  background: var(--color-canvas);
}
.head { text-align: center; }
.head .section-lede { margin-inline: auto; }

.groups { display: flex; flex-wrap: wrap; justify-content: center; gap: 4px; margin-top: 28px; padding-inline: 16px; }
.groups button {
  min-height: 44px;
  padding: 0 12px;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  white-space: nowrap;
  color: var(--color-muted);
  cursor: pointer;
  transition: color 150ms ease, background-color 150ms ease;
}
.groups button:hover { color: var(--color-ink); }
.groups [aria-pressed='true'], .groups [aria-pressed='true']:hover { background: var(--color-brand); color: var(--color-surface); }

.stage { position: relative; height: var(--h); margin-top: 28px; touch-action: pan-y; user-select: none; cursor: grab; }
.stage.dragging { cursor: grabbing; }
.track { position: absolute; inset: 0; transition: transform 600ms cubic-bezier(0.22, 1, 0.36, 1); }
/* An email shorter than the stage gets a card its own size, centred. */
.card {
  position: absolute;
  inset-block: 0;
  left: calc(50% - var(--w) / 2);
  width: var(--w);
  height: min(100%, var(--w) * var(--ratio));
  margin-block: auto;
  overflow: hidden;
  border-radius: 14px;
  background: var(--color-surface);
  box-shadow: 0 0 0 1px var(--color-line), 0 18px 44px -18px rgba(15, 29, 40, 0.3);
  container-type: size;
  transition: transform 600ms cubic-bezier(0.22, 1, 0.36, 1), opacity 600ms ease;
}
.card.offstage { visibility: hidden; transition: transform 600ms cubic-bezier(0.22, 1, 0.36, 1), opacity 600ms ease, visibility 0s 600ms; }
.card:not(.current) { cursor: pointer; }
.card:focus-visible { outline-offset: 3px; border-radius: 14px; }
.card img { display: block; width: 100%; height: auto; transition: transform 700ms ease; }
.dragging .track { transition: none; }
.dragging .card { cursor: grabbing; }

/* Fixed width, so the arrows stay put while the name changes. */
.caption { display: flex; align-items: center; justify-content: space-between; width: var(--w); margin: 24px auto 0; }
.caption button {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--color-surface);
  color: var(--color-brand);
  box-shadow: 0 0 0 1px var(--color-line);
  cursor: pointer;
  transition: background-color 150ms ease, color 150ms ease;
}
.caption button:hover { background: var(--color-brand); color: var(--color-surface); }
.caption button:focus-visible { border-radius: 50%; }
.caption p { text-align: center; }
.caption strong { display: block; font-size: 17px; font-weight: 600; line-height: 1.4; color: var(--color-ink); }
.caption span { font-size: 14px; line-height: 1.4; font-variant-numeric: tabular-nums; color: var(--color-muted); }

@media (max-width: 359px) {
  .groups { gap: 0; }
  .groups button { padding: 0 8px; font-size: 14px; }
}
@media (min-width: 768px) {
  .templates { --w: 440px; --h: clamp(400px, calc(100svh - 268px), 600px); --gap: 36px; }
  .groups button { padding: 0 16px; }
}
@media (min-width: 1024px) { .templates { padding-block: 88px 112px; } }

/* Resting the pointer on the front email reads it top to bottom. */
@media (hover: hover) and (prefers-reduced-motion: no-preference) {
  .stage:not(.dragging) .current:hover img { transform: translateY(calc(-100% + 100cqh)); transition: transform 6s cubic-bezier(0.4, 0, 0.3, 1) 250ms; }
}
@media (prefers-reduced-motion: reduce) {
  .track, .card, .card.offstage, .card img { transition: none; }
}
</style>
