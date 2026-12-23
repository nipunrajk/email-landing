<script setup lang="ts">
import { computed, ref } from 'vue'
import Icon from '@/components/Icon.vue'

// Outlines are percentages of public/templates/arc-cart-recovery.webp, measured
// from the artwork. Re-measure them if that image is ever regenerated.
const blocks = [
  { type: 'Text', detail: 'Reservation note', icon: 'align-left', x: 2.7, y: 6.7, w: 94.7, h: 10.2 },
  { type: 'Image', detail: 'Horizon case', icon: 'image', x: 0, y: 19.1, w: 100, h: 35.8 },
  { type: 'Text', detail: 'Product details', icon: 'align-left', x: 2.7, y: 56.3, w: 94.7, h: 7.5 },
  { type: 'Button', detail: 'Complete order', icon: 'bolt', x: 3.7, y: 65.2, w: 92.7, h: 5.1 },
  { type: 'Columns', detail: 'Three guarantees', icon: 'layers', x: 2.7, y: 78.3, w: 94.7, h: 7.3 },
]

const active = ref(1)
const block = computed(() => blocks[active.value])
</script>

<template>
  <div class="panel">
    <div class="list" role="group" aria-label="Blocks in this email">
      <button
        v-for="(b, i) in blocks"
        :key="i"
        type="button"
        :aria-pressed="i === active"
        @click="active = i"
      >
        <Icon :name="b.icon" class="size-[18px] shrink-0" />
        <span><strong>{{ b.type }}</strong><span class="detail">{{ b.detail }}</span></span>
      </button>
    </div>

    <div class="window">
      <div class="email" :style="{ '--bottom': `${block.y + block.h}%` }">
        <img
          src="/templates/arc-cart-recovery.webp"
          width="720"
          height="1509"
          loading="lazy"
          alt="Cart recovery email with a product photo, order details, a button and three guarantee columns"
        />
        <div
          class="outline"
          aria-hidden="true"
          :style="{ left: `${block.x}%`, top: `${block.y}%`, width: `${block.w}%`, height: `${block.h}%` }"
        >
          <span>{{ block.type }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.panel { display: grid; gap: 16px; overflow: hidden; border-radius: 16px; background: var(--color-canvas); padding: 16px 16px 0; }
.list { display: flex; gap: 4px; overflow-x: auto; }
.list button {
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 44px;
  padding: 0 14px;
  border-radius: 8px;
  text-align: left;
  white-space: nowrap;
  color: var(--color-muted);
  cursor: pointer;
  transition: background-color 150ms ease, color 150ms ease;
}
.list button:hover { color: var(--color-ink); }
.list [aria-pressed='true'] { background: var(--color-brand); color: var(--color-surface); }
.list [aria-pressed='true']:hover { color: var(--color-surface); }
.list strong { display: block; font-size: 15px; font-weight: 600; line-height: 1.3; }
.detail { display: none; }

.window { height: 440px; overflow: hidden; container-type: size; border-radius: 10px 10px 0 0; box-shadow: 0 0 0 1px var(--color-line), var(--shadow-workbench); }
/* Scrolls only as far as it must to bring the chosen block into the window. */
.email { position: relative; transform: translateY(min(0px, 100cqh - var(--bottom) - 32px)); transition: transform 500ms cubic-bezier(0.22, 1, 0.36, 1); }
.email img { display: block; width: 100%; height: auto; }
.outline { position: absolute; border: 2px solid var(--color-brand); border-radius: 2px; transition: left 320ms ease, top 320ms ease, width 320ms ease, height 320ms ease; }
.outline span { position: absolute; right: -2px; bottom: 100%; padding: 3px 8px; border-radius: 4px 4px 0 0; background: var(--color-brand); color: var(--color-surface); font-size: 12px; font-weight: 600; line-height: 1.3; }

@media (min-width: 768px) {
  .panel { grid-template-columns: 210px minmax(0, 1fr); gap: 40px; padding: 40px 48px 0 32px; }
  .list { flex-direction: column; align-self: center; overflow: visible; padding-bottom: 40px; }
  .list button { min-height: 58px; }
  .detail { display: block; margin-top: 1px; font-size: 14px; }
  .window { height: 520px; }
}
@media (prefers-reduced-motion: reduce) { .email, .outline { transition: none; } }
</style>
