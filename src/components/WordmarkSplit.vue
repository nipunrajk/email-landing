<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, useTemplateRef } from 'vue'

// "Getdraft" in Hanken Grotesk Bold, as one merged outline. Drawn rather than
// typeset so it is always exactly the width of the shell and needs no web font.
const VIEW_BOX = '0 0 3564 729'
const WORDMARK =
  'M326,729c-64,0 -120,-15 -169,-46c-49,-31 -87,-73 -115,-128c-28,-55 -42,-118 -42,-191c0,-73 14,-136 42,-190c28,-55 67,-97 118,-128c50,-31 108,-46 174,-46c74,0 138,19 192,56c53,37 92,87 115,152l-122,45c-15,-41 -38,-72 -69,-95c-32,-23 -71,-34 -116,-34c-41,0 -77,10 -108,29c-31,19 -55,47 -71,83c-17,35 -25,78 -25,128c0,50 8,93 25,129c16,36 40,64 71,83c31,19 67,29 108,29c21,0 43,-3 66,-9c23,-6 44,-16 63,-31c19,-15 34,-36 46,-63c6,-15 11,-32 14,-52h-168v-116h286v379h-114l-11,-70c-10,14 -21,26 -34,36c-21,17 -44,29 -70,38c-27,8 -55,12 -86,12zM942,723c-43,0 -79,-7 -110,-21c-31,-14 -56,-33 -75,-56c-20,-24 -35,-51 -44,-81c-9,-31 -14,-63 -14,-96c0,-32 5,-63 14,-94c9,-31 23,-58 42,-83c19,-25 43,-44 73,-59c29,-15 65,-23 106,-23c39,0 72,7 101,20c29,13 52,31 71,54c19,23 33,49 43,80c9,31 14,63 14,98c0,5 0,11 0,20c-1,8 -2,17 -3,26h-337c3,35 17,62 40,80c23,18 51,27 86,27c25,0 50,-4 74,-13c24,-9 45,-22 64,-39l62,84c-23,18 -45,33 -66,44c-21,11 -42,20 -64,25c-23,5 -48,7 -77,7zM1045,415c0,-14 -3,-27 -8,-39c-5,-13 -13,-24 -22,-33c-9,-9 -20,-16 -33,-21c-13,-5 -28,-8 -45,-8c-25,0 -45,5 -62,15c-17,10 -29,23 -37,39c-9,15 -14,31 -16,48l223,0c0,0 0,-1 0,-1zM1414,723c-27,0 -51,-5 -74,-15c-23,-10 -41,-26 -54,-49c-14,-23 -21,-53 -21,-91v-251h-90v-97h90v-115l126,-67v182h107v97h-107v217c0,29 4,50 12,65c7,15 22,22 45,22c7,0 14,-1 23,-2c8,-1 17,-3 27,-6v95c-14,5 -28,9 -42,12c-14,2 -28,3 -42,3zM1735,723c-43,0 -81,-11 -112,-33c-31,-23 -55,-53 -72,-92c-17,-39 -26,-83 -26,-132c0,-54 10,-100 29,-138c19,-38 44,-67 76,-87c32,-21 67,-31 105,-31c27,0 52,6 75,17c23,11 42,27 59,49c3,4 5,8 8,12v-272h123v697h-123l0,-67c-3,5 -6,9 -9,14c-18,23 -38,39 -61,49c-23,9 -47,14 -72,14zM1769,609c25,0 46,-6 64,-18c17,-12 31,-29 41,-50c9,-21 14,-46 14,-75c0,-29 -5,-54 -14,-75c-10,-21 -24,-38 -41,-49c-18,-12 -39,-18 -64,-18c-24,0 -45,6 -63,18c-18,11 -32,28 -41,49c-10,21 -15,46 -15,75c0,29 5,55 15,76c9,21 23,38 41,50c18,11 39,17 63,17zM2212,713h-125v-493h125v71c2,-4 4,-7 7,-11c15,-22 34,-39 57,-51c22,-13 45,-19 68,-19c17,0 33,2 48,7c15,4 30,11 46,21l-60,112c-7,-4 -17,-8 -28,-11c-11,-3 -23,-5 -34,-5c-13,0 -26,2 -38,7c-13,5 -24,12 -33,22c-10,10 -18,23 -24,40c-3,9 -5,21 -6,36c-2,14 -3,35 -3,62zM2898,713h-114l-8,-62c-2,4 -5,7 -8,10c-18,21 -38,37 -61,47c-23,10 -47,15 -72,15c-36,0 -68,-7 -96,-20c-29,-13 -51,-32 -67,-57c-17,-25 -25,-53 -25,-85c0,-29 6,-53 18,-73c11,-21 27,-36 46,-47c17,-10 35,-17 56,-21c20,-4 42,-6 65,-6l142,0v-12c0,-29 -9,-51 -27,-65c-19,-15 -44,-22 -75,-22c-26,0 -52,5 -79,16c-27,10 -51,24 -72,43l-63,-85c35,-28 70,-48 107,-60c36,-13 75,-19 117,-19c68,0 121,17 159,51c38,34 57,81 57,141zM2650,506c-11,0 -21,1 -31,3c-11,1 -20,5 -27,11c-7,5 -12,11 -15,18c-3,7 -5,14 -5,23c0,19 7,34 22,45c15,11 34,17 59,17c22,0 42,-5 61,-14c18,-10 33,-23 44,-40c11,-17 16,-37 16,-59v-4zM3142,713h-125v-396h-89v-97h90v-52c0,-43 7,-76 21,-99c14,-23 33,-40 57,-49c23,-9 49,-14 76,-14c21,0 39,2 54,6c15,3 29,8 43,15l-40,95c-7,-3 -14,-6 -21,-8c-7,-3 -15,-4 -22,-4c-16,0 -27,5 -34,16c-7,11 -10,25 -10,43v51h189v-115l126,-67v182h107v97h-107v217c0,29 4,50 12,65c7,15 22,22 45,22c7,0 14,-1 23,-2c8,-1 17,-3 27,-6v95c-14,5 -28,9 -42,12c-14,2 -28,3 -42,3c-27,0 -51,-5 -74,-15c-23,-10 -41,-26 -54,-49c-14,-23 -21,-53 -21,-91l0,-251h-189z'

const mask = `url("data:image/svg+xml,${encodeURIComponent(
  `<svg xmlns="http://www.w3.org/2000/svg" viewBox="${VIEW_BOX}" preserveAspectRatio="none"><path d="${WORDMARK}"/></svg>`,
)}")`

// What the right-hand side is made of: the footer's own headline and button, as
// the email they would export to.
const HTML = `<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width"><meta name="color-scheme" content="light dark"><title>Getdraft</title></head><body style="margin:0;padding:0"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr><td align="center" style="padding:40px 16px"><!--[if mso]><table role="presentation" width="600"><tr><td><![endif]--><table role="presentation" width="100%" style="max-width:600px;border-radius:12px"><tr><td style="padding:32px 40px 0"><img src="logo.png" width="120" height="32" alt="Getdraft" style="display:block;border:0"></td></tr><tr><td style="padding:28px 40px 0;font:600 32px/38px Helvetica,Arial,sans-serif">Take a Figma frame all the way to the inbox.</td></tr><tr><td style="padding:28px 40px 40px"><a href="https://" style="display:inline-block;padding:14px 24px;border-radius:8px;text-decoration:none">Try the editor</a></td></tr></table><!--[if mso]></td></tr></table><![endif]--></td></tr></table></body></html>`

// Enough copies to fill the word at its widest. Tag names are split out so they
// can be brighter than their attributes.
const code = HTML.repeat(3)
  .split(/(<\/?[!a-z][\w-]*|\/?>)/)
  .filter(Boolean)
  .map((text) => ({ text, tag: /^[<>/]/.test(text) }))

// Where the line rests: through the bowl of the "d", so one letter is half
// design and half HTML.
const REST = 50

const rootRef = useTemplateRef<HTMLDivElement>('rootRef')
const split = ref(100)
const following = ref(false)
const nearLeft = computed(() => split.value < 9)
const nearRight = computed(() => split.value > 91)

let observer: IntersectionObserver | null = null

function follow(event: PointerEvent) {
  const box = rootRef.value?.getBoundingClientRect()
  if (!box) return
  observer?.disconnect()
  following.value = true
  split.value = Math.min(100, Math.max(0, ((event.clientX - box.left) / box.width) * 100))
}

// A mouse that wanders off lets go of the line. A finger that lifts has put it
// somewhere on purpose, so it stays.
function release(event: PointerEvent) {
  if (event.pointerType !== 'mouse') return
  following.value = false
  split.value = REST
}

const KEYS: Record<string, (value: number) => number> = {
  ArrowLeft: (value) => value - 5,
  ArrowDown: (value) => value - 5,
  ArrowRight: (value) => value + 5,
  ArrowUp: (value) => value + 5,
  Home: () => 0,
  End: () => 100,
}

function nudge(event: KeyboardEvent) {
  const move = KEYS[event.key]
  if (!move) return
  event.preventDefault()
  following.value = true
  split.value = Math.min(100, Math.max(0, move(split.value)))
}

onMounted(() => {
  // Arrives as a finished design, then the line draws back to show the markup.
  observer = new IntersectionObserver(
    ([entry]) => {
      if (!entry?.isIntersecting) return
      split.value = REST
      observer?.disconnect()
    },
    { threshold: 0.7 },
  )
  if (rootRef.value) observer.observe(rootRef.value)
})

onUnmounted(() => observer?.disconnect())
</script>

<template>
  <div
    ref="rootRef"
    class="split"
    :class="{ following }"
    :style="{ '--split': `${split}%`, '--wordmark': mask }"
    @pointerdown="follow"
    @pointermove="follow"
    @pointerleave="release"
  >
    <div class="side design" aria-hidden="true">
      <svg :viewBox="VIEW_BOX"><path :d="WORDMARK" /></svg>
    </div>

    <div class="side html" aria-hidden="true">
      <div class="code"><span v-for="(part, i) in code" :key="i" :class="{ tag: part.tag }">{{ part.text }}</span></div>
      <svg :viewBox="VIEW_BOX"><path :d="WORDMARK" /></svg>
    </div>

    <div class="line">
      <span class="label label-design" :class="{ faded: nearLeft }" aria-hidden="true">Design</span>
      <span class="label label-html" :class="{ faded: nearRight }" aria-hidden="true">HTML</span>
      <span
        class="knob"
        role="slider"
        tabindex="0"
        aria-label="Compare the design with its HTML"
        aria-valuemin="0"
        aria-valuemax="100"
        :aria-valuenow="Math.round(split)"
        :aria-valuetext="`${Math.round(split)}% design, ${100 - Math.round(split)}% HTML`"
        @keydown="nudge"
      >
        <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M7 6 3 10l4 4M13 6l4 4-4 4" /></svg>
      </span>
    </div>
  </div>
</template>

<style>
/* Registered so the split can be transitioned. Browsers without @property move
   the line in one step instead. */
@property --split {
  syntax: '<percentage>';
  inherits: true;
  initial-value: 50%;
}
</style>

<style scoped>
.split {
  position: relative;
  aspect-ratio: 3564 / 729;
  cursor: ew-resize;
  touch-action: pan-y;
  user-select: none;
  transition: --split 1.5s cubic-bezier(0.65, 0, 0.2, 1);
}
/* A little lag, so the line glides after the pointer rather than sticking to it. */
.split.following { transition: --split 180ms ease-out; }

/* The area that answers the pointer reaches past the letters, so the line does
   not let go at the top of an "e". */
.split::before { content: ''; position: absolute; inset: -44px 0 -28px; }

.side { position: absolute; inset: 0; pointer-events: none; }
.side svg { position: absolute; inset: 0; width: 100%; height: 100%; overflow: visible; }

.design { clip-path: inset(-2px calc(100% - var(--split)) -2px -2px); }
.design path { fill: var(--color-surface); }

.html { clip-path: inset(-2px -2px -2px var(--split)); }
.html path { fill: none; stroke: var(--color-brand-bright); stroke-width: 1.25px; vector-effect: non-scaling-stroke; }

.code {
  position: absolute;
  inset: 0;
  overflow: hidden;
  background: var(--color-brand);
  color: color-mix(in srgb, var(--color-tint) 62%, transparent);
  font: 500 11px/13.5px var(--font-mono);
  word-break: break-all;
  -webkit-mask: var(--wordmark) 0 0 / 100% 100% no-repeat;
  mask: var(--wordmark) 0 0 / 100% 100% no-repeat;
}
.code .tag { color: var(--color-surface); }
/* Light spilling off the line onto the markup it has just uncovered. */
.code::after {
  content: '';
  position: absolute;
  inset-block: 0;
  left: var(--split);
  width: 16%;
  background: linear-gradient(90deg, color-mix(in srgb, var(--color-brand-bright) 72%, transparent), transparent);
}

.line { position: absolute; inset-block: -40px -24px; left: var(--split); width: 1px; background: var(--color-tint); pointer-events: none; }

.label { position: absolute; top: 0; font-size: 13px; line-height: 1; font-weight: 500; white-space: nowrap; color: var(--color-tint); transition: opacity 150ms ease; }
.label-design { right: 12px; }
.label-html { left: 12px; }
.label.faded { opacity: 0; }

.knob {
  position: absolute;
  /* Centred on the letters, not on the line, which runs longer above them. */
  top: calc(50% + 8px);
  left: 50%;
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--color-surface);
  color: var(--color-ink);
  box-shadow: 0 6px 20px color-mix(in srgb, var(--color-ink-deep) 55%, transparent);
  transform: translate(-50%, -50%);
}
.knob svg { width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.knob:focus-visible { outline: 2px solid var(--color-surface); outline-offset: 3px; }

@media (max-width: 767px) {
  .code { font-size: 6.5px; line-height: 8px; }
  /* The letters are smaller than the handle here, so it hangs below them. */
  .line { inset-block: -30px -26px; }
  .split::before { bottom: -48px; }
  .knob { top: 100%; width: 32px; height: 32px; }
  .knob svg { width: 15px; height: 15px; }
}

@media (prefers-reduced-motion: reduce) {
  .split, .split.following { transition: none; }
}
</style>
