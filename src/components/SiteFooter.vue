<script setup lang="ts">
import { ref } from 'vue'
import { RouterLink } from 'vue-router'
import { site } from '@/config'
import { joinWaitlist } from '@/waitlist'
import Icon from '@/components/Icon.vue'
import WordmarkSplit from '@/components/WordmarkSplit.vue'

const email = ref('')
const honeypot = ref('')
const status = ref<'idle' | 'sending' | 'done' | 'error'>('idle')

async function handleWaitlistSubmit() {
  if (status.value === 'sending') return
  status.value = 'sending'
  try {
    await joinWaitlist(email.value.trim(), honeypot.value)
    status.value = 'done'
  } catch (err) {
    console.error('Waitlist sign-up failed', err)
    status.value = 'error'
  }
}

const year = new Date().getFullYear()

// Mirrors SiteHeader's nav, in the same order, so the two ends of the page offer
// the same path through the content.
const footerNav = [
  { label: 'Product', href: '#product' },
  { label: 'Export formats', href: '#exports' },
  { label: 'Templates', href: '#templates' },
]
</script>

<template>
  <footer>
      <div class="overflow-hidden bg-ink-deep text-white">
        <div class="shell relative z-10 pt-20 lg:pt-28">
          <h2 class="section-title max-w-[15ch]">Take a Figma frame all the way to the inbox.</h2>

          <div class="mt-9 grid gap-10 lg:grid-cols-[1fr_auto] lg:items-end">
          <div class="max-w-xl">
            <p class="max-w-[46ch] text-[17px] leading-relaxed text-white/75">
              Some features are limited until the full release. Leave your email and we’ll tell you
              when it opens.
            </p>

            <p
              v-if="status === 'done'"
              class="mt-5 inline-flex items-center gap-2 rounded-lg border border-white/15 bg-white/[0.06] px-4 py-3 text-[14px] font-medium text-white"
              role="status"
            >
              <Icon name="check-circle" class="size-4 text-tint" />
              You’re on the list. We’ll email you when the full version opens.
            </p>

            <form
              v-else
              class="mt-4 flex flex-col gap-3 sm:flex-row"
              @submit.prevent="handleWaitlistSubmit"
            >
              <label class="sr-only" for="waitlist-email">Email address</label>
              <input
                id="waitlist-email"
                v-model="email"
                type="email"
                name="email"
                autocomplete="email"
                placeholder="you@company.com"
                required
                :disabled="status === 'sending'"
                class="h-12 w-full rounded-lg border border-white/25 bg-white/[0.05] px-4 text-[16px] text-white placeholder-white/60 shadow-inner backdrop-blur-sm transition-colors focus:border-brand-bright focus:bg-white/10 focus:outline-none focus:ring-2 focus:ring-brand-bright/30 disabled:opacity-60 sm:w-[300px]"
              />
              <!-- Honeypot: hidden from people and screen readers, bots fill it. -->
              <input
                v-model="honeypot"
                type="text"
                name="website"
                tabindex="-1"
                autocomplete="off"
                aria-hidden="true"
                class="absolute -left-[9999px] size-0 opacity-0"
              />
              <!-- Inverted rather than brand-filled: --color-brand is 1.4:1 against
                   --color-ink-deep, so a navy button disappears into the card, and
                   --color-brand-bright sits in a dead zone where no label colour
                   clears 4.5:1. The sheet on the darkroom table reads as primary at
                   17:1 and is what the surface token is for. -->
              <button
                type="submit"
                :disabled="status === 'sending'"
                class="inline-flex h-12 w-full items-center justify-center gap-2 rounded-lg bg-surface px-6 text-[14px] font-semibold text-ink transition-colors hover:bg-subtle active:scale-[0.98] disabled:opacity-60 sm:w-auto"
              >
                <span>{{ status === 'sending' ? 'Sending…' : 'Notify me' }}</span>
              </button>
            </form>
            <p v-if="status === 'error'" class="mt-3 text-[13px] text-coral-soft" role="alert">
              Couldn’t save that. Please try again in a moment.
            </p>
          </div>

          <a :href="site.editorUrl" class="btn btn-outline-invert btn-lg justify-self-start">
            Try the editor
            <Icon name="arrow-right" class="size-4" />
          </a>
          </div>
        </div>

        <div class="shell pt-20 pb-14 sm:pt-22 sm:pb-10">
          <WordmarkSplit />
        </div>

        <div
          class="shell relative z-10 flex flex-col-reverse gap-4 py-6 text-[14px] text-white/65 sm:flex-row sm:items-center sm:justify-between"
        >
          <span>© {{ year }} {{ site.name }}</span>

          <nav aria-label="Footer" class="flex flex-wrap items-center gap-x-6">
            <a
              v-for="item in footerNav"
              :key="item.href"
              :href="item.href"
              class="inline-flex min-h-11 items-center rounded transition-colors duration-150 hover:text-white"
            >
              {{ item.label }}
            </a>
            <RouterLink
              to="/privacy"
              class="inline-flex min-h-11 items-center rounded transition-colors duration-150 hover:text-white"
            >
              Privacy
            </RouterLink>
          </nav>
        </div>
      </div>
  </footer>
</template>
