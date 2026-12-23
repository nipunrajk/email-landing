<script setup lang="ts">
import { computed, ref } from 'vue'
import Icon from '@/components/Icon.vue'

type Support = 'ok' | 'partial' | 'no'
type Feature = 'font' | 'corners' | 'shadow'

// Support values come from the editor's own caniemail snapshot
// (email-canvas/src/data/caniemail-rules.json → platforms). Re-check them there
// before editing: css-at-font-face, css-border-radius, css-box-shadow.
const clients: { name: string; support: Record<Feature, Support> }[] = [
  { name: 'Outlook classic', support: { font: 'partial', corners: 'no', shadow: 'no' } },
  { name: 'Gmail', support: { font: 'no', corners: 'ok', shadow: 'no' } },
  { name: 'Yahoo', support: { font: 'no', corners: 'partial', shadow: 'no' } },
  { name: 'New Outlook', support: { font: 'no', corners: 'ok', shadow: 'ok' } },
  { name: 'Apple Mail', support: { font: 'ok', corners: 'ok', shadow: 'ok' } },
]

const features: { key: Feature; name: string; fallback: string }[] = [
  { key: 'font', name: 'Web font', fallback: 'Falls back to Arial' },
  { key: 'corners', name: 'Rounded corners', fallback: 'Can render square' },
  { key: 'shadow', name: 'Box shadow', fallback: 'Dropped' },
]

const active = ref(0)
const client = computed(() => clients[active.value])
const supports = (f: Feature) => client.value.support[f] === 'ok'

// What the ARC template weighs when the editor compiles it to HTML.
const sizeKb = 36.1
</script>

<template>
  <div class="panel">
    <div class="clients" role="group" aria-label="Preview inbox">
      <button v-for="(c, i) in clients" :key="c.name" type="button" :aria-pressed="i === active" @click="active = i">
        {{ c.name }}
      </button>
    </div>

    <div class="body">
      <div
        class="mail"
        :class="{ 'no-font': !supports('font'), 'no-corners': !supports('corners'), 'no-shadow': !supports('shadow') }"
      >
        <img src="/templates/demo-horizon.webp" width="900" height="675" loading="lazy" alt="Green cabin suitcase on a stone plinth" />
        <div class="mail-body">
          <p class="mail-title">Your case is still here</p>
          <p class="mail-copy">We’ll hold it for you until Sunday.</p>
          <span class="mail-button">Complete your order</span>
        </div>
      </div>

      <ul aria-live="polite">
        <li v-for="f in features" :key="f.key">
          <Icon :name="supports(f.key) ? 'check-circle' : 'alert'" class="size-5 shrink-0" :class="supports(f.key) ? 'text-mint' : 'text-coral'" />
          <span><strong>{{ f.name }}</strong>{{ supports(f.key) ? 'Renders as designed' : f.fallback }}</span>
        </li>
        <li>
          <Icon name="check-circle" class="size-5 shrink-0 text-mint" />
          <span><strong>Gmail clipping</strong>{{ sizeKb }} KB of the 102 KB limit</span>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.panel { overflow: hidden; border-radius: 16px; background: var(--color-canvas); padding: 16px; }
.clients { display: flex; gap: 4px; overflow-x: auto; }
.clients button {
  min-height: 44px;
  padding: 0 14px;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  white-space: nowrap;
  color: var(--color-muted);
  cursor: pointer;
  transition: background-color 150ms ease, color 150ms ease;
}
.clients button:hover { color: var(--color-ink); }
.clients [aria-pressed='true'], .clients [aria-pressed='true']:hover { background: var(--color-brand); color: var(--color-surface); }

.body { display: grid; gap: 28px; padding: 24px 4px 12px; }
.mail {
  width: 100%;
  max-width: 380px;
  margin-inline: auto;
  overflow: hidden;
  border-radius: 16px;
  background: var(--color-surface);
  box-shadow: 0 24px 48px -16px rgba(15, 29, 40, 0.35);
  transition: border-radius 260ms ease, box-shadow 260ms ease;
}
.mail img { display: block; width: 100%; aspect-ratio: 16 / 11; object-fit: cover; }
.mail-body { padding: 24px 26px 28px; }
.mail-title { display: flex; align-items: center; height: 34px; font-family: var(--font-display); font-size: 30px; font-weight: 500; line-height: 1; letter-spacing: -0.02em; white-space: nowrap; }
.mail-copy { margin: 6px 0 20px; font-size: 15px; line-height: 1.5; color: var(--color-muted); }
.mail-button { display: inline-block; padding: 13px 22px; border-radius: 24px; background: var(--color-mint); color: var(--color-surface); font-size: 15px; font-weight: 600; transition: border-radius 260ms ease; }
.no-font :is(.mail-title, .mail-copy, .mail-button) { font-family: Arial, Helvetica, sans-serif; }
.no-font .mail-title { font-size: 25px; font-weight: 700; letter-spacing: 0; }
.no-corners, .no-corners .mail-button { border-radius: 0; }
.no-shadow { box-shadow: none; }

li { display: flex; gap: 12px; padding-block: 14px; border-bottom: 1px solid var(--color-line-strong); font-size: 15px; line-height: 1.45; color: var(--color-muted); }
li:last-child { border-bottom: 0; }
li strong { display: block; font-weight: 600; color: var(--color-ink); }

@media (max-width: 389px) {
  .mail-body { padding: 20px 20px 24px; }
  .mail-title { font-size: 23px; }
  .no-font .mail-title { font-size: 19px; }
  .mail-button { padding: 12px 18px; font-size: 14px; }
}
@media (min-width: 768px) {
  .panel { padding: 28px 32px 40px; }
  .body { grid-template-columns: minmax(0, 1fr) 236px; gap: 48px; align-items: center; padding: 32px 0 0; }
}
/* Two-column rows start at 1024px, where this panel is at its narrowest. */
@media (min-width: 1024px) and (max-width: 1279px) {
  .panel { padding-inline: 24px; }
  .body { grid-template-columns: minmax(0, 1fr) 184px; gap: 28px; }
  .mail-body { padding-inline: 22px; }
}
@media (prefers-reduced-motion: reduce) { .mail, .mail-button { transition: none; } }
</style>
