<template>
  <div class="relative flex min-h-screen items-center justify-center overflow-hidden p-4">
    <!-- Background -->
    <div
      class="absolute inset-0 bg-gradient-to-br from-gray-50 via-primary-50/30 to-gray-100 dark:from-dark-950 dark:via-dark-900 dark:to-dark-950"
    ></div>

    <!-- Decorative Elements -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden">
      <!-- Gradient Orbs -->
      <div
        class="absolute -right-40 -top-40 h-80 w-80 rounded-full bg-primary-400/20 blur-3xl"
      ></div>
      <div
        class="absolute -bottom-40 -left-40 h-80 w-80 rounded-full bg-primary-500/15 blur-3xl"
      ></div>
      <div
        class="absolute left-1/2 top-1/2 h-96 w-96 -translate-x-1/2 -translate-y-1/2 rounded-full bg-primary-300/10 blur-3xl"
      ></div>

      <!-- Grid Pattern -->
      <div
        class="absolute inset-0 bg-[linear-gradient(rgba(91,91,214,0.04)_1px,transparent_1px),linear-gradient(90deg,rgba(91,91,214,0.04)_1px,transparent_1px)] bg-[size:64px_64px]"
      ></div>
    </div>

    <!-- Aero Shards Background: full-page (WebGPU, silent when unsupported) -->
    <div class="pointer-events-none fixed inset-0" aria-hidden="true">
      <AeroShards />
    </div>

    <!-- Content Container -->
    <div class="relative z-10 w-full max-w-md md:max-w-4xl">
      <!-- Card: brand column + form column -->
      <div
        class="card-glass grid overflow-hidden rounded-[18px] shadow-card md:grid-cols-[320px_minmax(0,1fr)]"
      >
        <!-- Brand Column (mobile: top strip) -->
        <div
          class="relative overflow-hidden bg-gradient-to-br from-[#5B5BD6] via-primary-600 to-[#22B8CF] text-white"
        >
          <div
            class="pointer-events-none absolute -right-16 -top-16 h-48 w-48 rounded-full bg-white/10 blur-2xl"
          ></div>
          <div
            class="pointer-events-none absolute -bottom-20 -left-10 h-48 w-48 rounded-full bg-cyan-300/20 blur-2xl"
          ></div>
          <div
            class="relative flex items-center gap-4 p-5 sm:p-6 md:h-full md:flex-col md:items-start md:justify-center md:p-9"
          >
            <template v-if="settingsLoaded">
              <div
                class="inline-flex h-12 w-12 shrink-0 items-center justify-center overflow-hidden rounded-2xl bg-white/15 shadow-lg ring-1 ring-white/25 backdrop-blur md:mb-6 md:h-16 md:w-16"
              >
                <img :src="siteLogo || '/logo.svg'" alt="Logo" class="h-full w-full object-contain" />
              </div>
              <div class="min-w-0">
                <h1 class="truncate text-xl font-bold md:text-3xl">
                  {{ siteName }}
                </h1>
                <p class="mt-1 text-xs text-white/75 md:mt-3 md:text-sm md:leading-relaxed">
                  {{ siteSubtitle }}
                </p>
              </div>
            </template>
          </div>
        </div>

        <!-- Form Column -->
        <div class="min-w-0 p-6 sm:p-8 md:p-10">
          <slot />
        </div>
      </div>

      <!-- Footer Links -->
      <div class="mt-6 text-center text-sm">
        <slot name="footer" />
      </div>

      <!-- Copyright -->
      <div class="mt-8 text-center text-xs text-gray-400 dark:text-dark-500">
        &copy; {{ currentYear }} {{ siteName }}. All rights reserved.
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue'
import { useAppStore } from '@/stores'
import { sanitizeUrl } from '@/utils/url'
import AeroShards from '@/components/background/AeroShards.vue'

const appStore = useAppStore()

const siteName = computed(() => appStore.siteName || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.siteLogo || '', { allowRelative: true, allowDataUrl: true }))
const siteSubtitle = computed(() => appStore.cachedPublicSettings?.site_subtitle || 'Subscription to API Conversion Platform')
const settingsLoaded = computed(() => appStore.publicSettingsLoaded)

const currentYear = computed(() => new Date().getFullYear())

onMounted(() => {
  appStore.fetchPublicSettings()
})
</script>

<style scoped>
.text-gradient {
  @apply bg-gradient-to-r from-[#5B5BD6] to-[#22B8CF] bg-clip-text text-transparent;
}
</style>
