<script setup lang="ts">
import Ctas from '@/components/Ctas.vue'
import EditorWorkbench from '@/components/EditorWorkbench.vue'
import CompatibilityBar from '@/components/CompatibilityBar.vue'
import Icon from '@/components/Icon.vue'
</script>

<template>
  <section class="launch-hero">
    <div class="shell">
      <div class="hero-copy">
        <a href="#product" class="release-link"><span class="release-tag">FIGMA → EMAIL</span> Your design. Ready for the inbox. <Icon name="arrow-right" class="size-3.5" /></a>
        <h1>Great emails start<br />with a <span>better canvas.</span></h1>
        <p>Bring your Figma designs to life as editable emails.<br class="hidden sm:block" /> Fine-tune every block. Export code your team can ship.</p>
        <Ctas size="lg" align="center" />
        <div class="hero-footnote"><span>No account needed</span><span class="footnote-dot" /> <span>Works in your browser</span></div>
      </div>
      <div id="demo" class="mt-14">
        <EditorWorkbench />
      </div>
      <CompatibilityBar />
    </div>
  </section>
</template>
