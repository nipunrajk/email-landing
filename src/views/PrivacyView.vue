<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { site } from '@/config'
import SiteHeader from '@/components/SiteHeader.vue'

const year = new Date().getFullYear()

const sections = [
  {
    heading: 'The waitlist form',
    body: 'When you submit the waitlist form, four fields are recorded: the email address you typed, the time of submission, a campaign source (for example linkedin, if you arrived from a tagged link), and the referring page your browser reported. Nothing else is collected, and the form sets no cookies.',
  },
  {
    heading: 'Where the form goes',
    body: 'The submission is sent directly to a Google Sheet through an Apps Script endpoint, which appends one row. It is not routed through any other service.',
  },
  {
    heading: 'Why the form is there',
    body: 'Solely to email you once when the full version of Getdraft opens. The address is not sold, shared, or used for marketing beyond that notice.',
  },
  {
    heading: 'How long your waitlist entry is kept',
    body: 'Until the launch announcement is sent, and until you ask for it to be removed. Removing your row also removes your address.',
  },
  {
    heading: 'Getting your waitlist entry removed',
    body: 'Reply to the launch email, or write to the address that sent it, and the row is deleted from the sheet.',
  },
  {
    heading: 'Using the editor without an account',
    body: 'Your draft is saved in your own browser, on your device. It is not saved to our servers.',
  },
  {
    heading: 'Using the editor with an account',
    body: 'When you sign in, we store your email address and what you save: projects, saved blocks, brand settings and uploaded images. This lets you open your work again later. Uploaded images have public web addresses, because an email can only show images that anyone can load. Signing in uses cookies to keep you signed in.',
  },
  {
    heading: 'Services the editor uses',
    body: 'Supabase handles sign-in and stores account data. Vercel hosts the editor and counts page visits. If you import from Figma, your access token is used to fetch the frame you chose. If you turn on AI import, details of that design are sent to OpenAI. If you send a test email, Resend delivers it.',
  },
]
</script>

<template>
  <div id="top" class="min-h-svh bg-canvas text-ink">
    <SiteHeader />

    <main class="pt-14 pb-20 sm:pt-20 sm:pb-28">
      <div class="shell">
        <div class="mx-auto max-w-[68ch]">
          <RouterLink
            to="/"
            class="inline-flex min-h-11 items-center gap-1.5 text-[14px] font-medium text-muted transition-colors hover:text-ink"
          >
            <span aria-hidden="true">←</span>
            Back to {{ site.name }}
          </RouterLink>

          <div class="mt-6"><span class="eyebrow">Privacy</span></div>
          <h1
            class="mt-3 font-display text-[38px] leading-[1.06] font-medium tracking-[-0.015em] text-balance sm:text-[52px]"
          >
            What Getdraft collects
          </h1>
          <p class="mt-4 text-[17px] leading-relaxed text-pretty text-muted">
            This website has one form, no accounts, no tracking scripts and no third-party
            analytics. The {{ site.name }} editor is separate: you can use it without an account,
            or sign in to save your work. This page covers both.
          </p>

          <div class="mt-12 space-y-9">
            <section v-for="s in sections" :key="s.heading">
              <h2 class="font-display text-[22px] leading-tight font-medium tracking-[-0.015em]">
                {{ s.heading }}
              </h2>
              <p class="mt-2.5 text-[15.5px] leading-relaxed text-pretty text-muted">
                {{ s.body }}
              </p>
            </section>
          </div>

          <p class="mt-12 border-t border-line pt-6 text-[13px] text-muted">
            Last updated {{ year }}. If anything here is unclear, write to the address that sent
            the launch email and it will be clarified here.
          </p>
        </div>
      </div>
    </main>
  </div>
</template>
