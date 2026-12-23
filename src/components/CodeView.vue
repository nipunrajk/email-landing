<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ code: string }>()

type Kind = 'tag' | 'string' | 'comment' | 'plain'

// Enough of a tokenizer for markup excerpts: comments, strings, then tag names
// and Blade directives. Everything else is plain text.
const TOKENS =
  /(<!--[\s\S]*?-->|\{\{--[\s\S]*?--\}\})|("[^"\n]*"|'[^'\n]*')|(<\/?[A-Za-z][\w-]*|\/?>|@[a-z]+)/g

const parts = computed(() => {
  const out: { text: string; kind: Kind }[] = []
  let last = 0
  for (const m of props.code.matchAll(TOKENS)) {
    if (m.index > last) out.push({ text: props.code.slice(last, m.index), kind: 'plain' })
    out.push({ text: m[0], kind: m[1] ? 'comment' : m[2] ? 'string' : 'tag' })
    last = m.index + m[0].length
  }
  if (last < props.code.length) out.push({ text: props.code.slice(last), kind: 'plain' })
  return out
})
</script>

<template>
  <pre class="code"><code><span v-for="(p, i) in parts" :key="i" :class="p.kind">{{ p.text }}</span></code></pre>
</template>

<style scoped>
.code {
  margin: 0;
  font-family: var(--font-mono);
  font-size: 13px;
  line-height: 1.6;
  color: var(--color-surface);
}
.tag { color: var(--color-tint); }
.string { color: color-mix(in srgb, var(--color-surface) 66%, transparent); }
.comment { color: color-mix(in srgb, var(--color-surface) 52%, transparent); }
</style>
