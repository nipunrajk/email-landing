<script setup lang="ts">
import BlocksPreview from '@/components/BlocksPreview.vue'
import InboxPreview from '@/components/InboxPreview.vue'
import ExportPreview from '@/components/ExportPreview.vue'
</script>

<!-- One email (the ARC cart recovery template) followed through import, check and
     export, so the three rows tell a single story instead of three demos. -->
<template>
  <section id="product" class="story">
    <div class="shell">
      <div class="intro">
        <!-- The design is drawn as a selected layer, the way the editor shows one. -->
        <h2 class="section-title">
          <span class="selected">Keep the design.<span class="frame" aria-hidden="true"><b>Text</b><i /><i /><i /><i /></span></span>{{ ' ' }}
          <span class="rest">Skip the rebuild.</span>
        </h2>
        <p class="section-lede">
          Email shouldn’t mean designing everything twice. Go from your original frame to something
          you can actually edit, reuse, and ship.
        </p>
      </div>

      <div class="row">
        <div class="copy">
          <h3>Your frame becomes real blocks.</h3>
          <p>
            Bring in a Figma layout and work with real text, images, and columns. Make the
            last-minute change without starting over.
          </p>
        </div>
        <BlocksPreview />
      </div>

      <div class="row flip">
        <div class="copy">
          <h3>Check before you send.</h3>
          <p>
            Every inbox drops different CSS. Spot the risky parts, and Gmail clipping, while you’re
            still working on the design.
          </p>
          <p class="credit">
            Previews are simulated, using data from
            <a href="https://www.caniemail.com" target="_blank" rel="noopener">caniemail.com</a>.
          </p>
        </div>
        <InboxPreview />
      </div>

      <div id="exports" class="row">
        <div class="copy">
          <h3>Fits right into your workflow.</h3>
          <p>
            Export HTML, MJML, React Email, or Blade. Take the design into the tools and codebase
            you already use.
          </p>
        </div>
        <ExportPreview />
      </div>
    </div>
  </section>
</template>

<style scoped>
.story { padding-block: 56px 80px; }
.intro { margin-bottom: 56px; text-align: center; }
.intro .section-title { font-size: clamp(36px, 4.8vw, 68px); }
.intro .section-lede { max-width: 62ch; margin-inline: auto; text-wrap: balance; }
.selected { position: relative; display: inline-block; white-space: nowrap; }
.rest { display: block; margin-top: 0.26em; color: var(--color-muted); }
.frame { position: absolute; inset: -0.06em -0.19em -0.1em -0.17em; border: 2px solid var(--color-brand); border-radius: 2px; pointer-events: none; }
.frame b { position: absolute; right: -2px; bottom: 100%; padding: 3px 8px; border-radius: 4px 4px 0 0; background: var(--color-brand); color: var(--color-surface); font-size: 12px; font-weight: 600; line-height: 1.3; letter-spacing: 0; }
.frame i { position: absolute; width: 10px; height: 10px; border: 2px solid var(--color-brand); border-radius: 2px; background: var(--color-surface); }
.frame i:nth-of-type(1) { left: -6px; top: -6px; }
.frame i:nth-of-type(2) { right: -6px; top: -6px; }
.frame i:nth-of-type(3) { left: -6px; bottom: -6px; }
.frame i:nth-of-type(4) { right: -6px; bottom: -6px; }
.row { display: grid; gap: 28px; }
.row + .row { margin-top: 72px; }
.row > * { min-width: 0; }
h3 { font-size: 28px; font-weight: 600; line-height: 1.12; letter-spacing: -0.04em; text-wrap: balance; }
.copy p { margin-top: 14px; max-width: 46ch; font-size: 17px; line-height: 1.6; color: var(--color-muted); text-wrap: pretty; }
.copy .credit { font-size: 14px; }
.credit a { color: var(--color-brand); text-decoration: underline; text-underline-offset: 3px; }

@media (min-width: 1024px) {
  .story { padding-block: 80px 128px; }
  .intro { margin-bottom: 80px; }
  .row { grid-template-columns: minmax(0, 4fr) minmax(0, 8fr); gap: 72px; align-items: center; }
  .row + .row { margin-top: 112px; }
  .flip { grid-template-columns: minmax(0, 8fr) minmax(0, 4fr); }
  .flip .copy { order: 1; }
  h3 { font-size: 34px; }
}
</style>
