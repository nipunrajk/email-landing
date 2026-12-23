<script setup lang="ts">
import { computed, ref } from 'vue'
import CodeView from '@/components/CodeView.vue'

// The ARC template compiled by the editor's exporter (email-canvas/src/lib/export.ts),
// trimmed and re-indented for reading. Regenerate from there if the exporter changes.
const formats = [
  {
    name: 'HTML',
    file: 'email.html',
    code: `<!--[if mso | IE]><table role="presentation" width="600"><tr><td><![endif]-->
<div class="email-container" style="margin:0px auto; max-width:600px;">
  <table align="center" border="0" cellpadding="0" role="presentation">
    <tr>
      <td align="left" style="padding:0px;">
        <div style="font-size:38px; line-height:44px;">
          Your Horizon case is still here
        </div>
      </td>
    </tr>
    <tr>
      <td align="center" bgcolor="#204735" style="border-radius:4px;">
        <a href="https://example.com/checkout" style="padding:15px 28px;">
          Complete your order
        </a>
      </td>
    </tr>
  </table>
</div>
<!--[if mso | IE]></td></tr></table><![endif]-->`,
  },
  {
    name: 'MJML',
    file: 'email.mjml',
    code: `<mj-section padding="0px">
  <mj-column width="100%" vertical-align="top" padding="32px 28px">
    <mj-text
      font-family="'Newsreader', Georgia, serif"
      font-size="38px"
      line-height="44px"
    >
      Your Horizon case is still here
    </mj-text>
    <mj-button
      href="https://example.com/checkout"
      background-color="#204735"
      color="#FFFFFF"
      width="100%"
      border-radius="4px"
      inner-padding="15px 28px"
    >
      Complete your order
    </mj-button>
  </mj-column>
</mj-section>`,
  },
  {
    name: 'React Email',
    file: 'GetdraftEmail.tsx',
    code: `import { Button, Column, Row, Section, Text } from "@react-email/components";

export default function GetdraftEmail() {
  return (
    <Section>
      <Row>
        <Column style={{ width: "100%", padding: "32px 28px" }}>
          <Text style={{ fontSize: "38px", lineHeight: "44px" }}>
            Your Horizon case is still here
          </Text>
          <Button
            href="https://example.com/checkout"
            style={{ backgroundColor: "#204735", borderRadius: "4px" }}
          >
            Complete your order
          </Button>
        </Column>
      </Row>
    </Section>
  );
}`,
  },
  {
    name: 'Blade',
    file: 'email.blade.php',
    code: `@extends('layouts.app')

@section('head')
  <title>Your Horizon case is still in your bag</title>
  <meta name="color-scheme" content="light dark" />
@endsection

@section('content')
  <div class="email-container" style="margin:0px auto; max-width:600px;">
    <table align="center" border="0" cellpadding="0" role="presentation">
      <tr>
        <td align="left" style="padding:0px;">
          <div style="font-size:38px; line-height:44px;">
            Your Horizon case is still here
          </div>
        </td>
      </tr>
    </table>
  </div>
@endsection`,
  },
]

const active = ref(0)
const current = computed(() => formats[active.value])
</script>

<template>
  <div class="panel">
    <div class="formats" role="group" aria-label="Export format">
      <button v-for="(f, i) in formats" :key="f.name" type="button" :aria-pressed="i === active" @click="active = i">
        {{ f.name }}
      </button>
    </div>
    <p class="file"><span>{{ current.file }}</span><span>Excerpt</span></p>
    <div class="scroll" tabindex="0" role="region" :aria-label="`${current.name} export excerpt`">
      <CodeView :code="current.code" />
    </div>
  </div>
</template>

<style scoped>
.panel { overflow: hidden; border-radius: 16px; background: var(--color-ink-deep); }
.formats { display: flex; gap: 4px; overflow-x: auto; padding: 16px 16px 12px; }
.formats button {
  min-height: 44px;
  padding: 0 14px;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  white-space: nowrap;
  color: color-mix(in srgb, var(--color-surface) 70%, transparent);
  cursor: pointer;
  transition: background-color 150ms ease, color 150ms ease;
}
.formats button:hover { color: var(--color-surface); }
.formats [aria-pressed='true'], .formats [aria-pressed='true']:hover { background: var(--color-surface); color: var(--color-ink); }
.panel :focus-visible { outline: 2px solid var(--color-tint); outline-offset: -2px; border-radius: 8px; }
.file {
  display: flex;
  justify-content: space-between;
  padding: 14px 30px;
  border-top: 1px solid color-mix(in srgb, var(--color-surface) 12%, transparent);
  font-family: var(--font-mono);
  font-size: 13px;
  color: color-mix(in srgb, var(--color-surface) 62%, transparent);
}
.scroll { height: 400px; overflow: auto; padding: 8px 30px 28px; }
@media (min-width: 768px) {
  .formats { padding: 28px 32px 20px; }
  .file { padding-inline: 46px; }
  .scroll { height: 460px; padding: 8px 46px 32px; }
}
</style>
