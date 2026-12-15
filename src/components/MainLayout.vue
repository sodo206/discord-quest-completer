<script setup lang="ts">
import { Pages, useGlobalState } from '@/composables/app-state';

// Layout component for consistent page structure

const appState = useGlobalState();
const { page, setPage } = appState;

const navItems = [
  { key: Pages.HOME, label: 'Home' },
  { key: Pages.PLAYGROUND, label: 'Playground' },
] as const;

const appVersion = '25.10.7';
</script>

<template>
  <div class="relative flex h-dvh flex-col overflow-hidden bg-base text-ink">
    <!-- Ambient background -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden">
      <div class="absolute -top-40 -left-32 h-[34rem] w-[34rem] rounded-full glow-violet blur-3xl opacity-70 animate-float-slow"></div>
      <div class="absolute -bottom-52 right-[-10rem] h-[32rem] w-[32rem] rounded-full glow-cyan blur-3xl opacity-60"></div>
      <div class="absolute inset-0 opacity-[0.22]"
        style="background-image: linear-gradient(to right, rgba(255,255,255,0.045) 1px, transparent 1px), linear-gradient(to bottom, rgba(255,255,255,0.045) 1px, transparent 1px); background-size: 56px 56px; mask-image: radial-gradient(ellipse 90% 60% at 50% 0%, black 20%, transparent 75%);">
      </div>
    </div>

    <!-- Top bar -->
    <header class="relative z-30 border-b border-line/70 bg-base/70 backdrop-blur-xl">
      <div class="mx-auto flex w-full max-w-6xl items-center gap-6 px-6 py-3">
        <div class="flex min-w-0 items-center gap-3">
          <div class="relative grid h-10 w-10 place-items-center rounded-xl border border-white/10 bg-gradient-to-br from-white/10 to-white/[0.02] shadow-lg shadow-black/40">
            <img src="/logo.svg" alt="Discord Quest Completer" class="h-7 w-7 drop-shadow" />
            <span class="absolute inset-0 rounded-xl ring-1 ring-inset ring-white/5"></span>
          </div>
          <div class="min-w-0 leading-tight">
            <h1 class="truncate text-[0.95rem] font-semibold tracking-tight text-ink">
              Quest Completer
            </h1>
            <p class="truncate text-[0.7rem] text-faint">Discord verified game runner</p>
          </div>
        </div>

        <nav class="ml-auto flex items-center gap-1 rounded-xl border border-line/80 bg-surface/70 p-1">
          <button v-for="item in navItems" :key="item.key" type="button"
            class="rounded-lg px-3.5 py-1.5 text-xs font-semibold transition-colors duration-150"
            :class="page === item.key
              ? 'bg-gradient-to-br from-accent to-[#5b46e8] text-white shadow-md shadow-accent/30'
              : 'text-muted hover:bg-white/5 hover:text-ink'"
            @click="setPage(item.key)">
            {{ item.label }}
          </button>
          <span class="hidden items-center gap-1.5 rounded-lg px-3 py-1.5 text-xs font-semibold text-faint/80 sm:inline-flex">
            Settings
            <span class="rounded-full border border-line bg-white/5 px-1.5 py-px text-[0.55rem] uppercase tracking-wider text-faint">soon</span>
          </span>
        </nav>

        <a href="https://github.com/markterence/discord-quest-completer" target="_blank" rel="noreferrer"
          class="hidden h-9 w-9 place-items-center rounded-xl border border-line/80 bg-surface/70 text-muted transition-colors hover:border-line hover:bg-white/5 hover:text-ink sm:grid"
          title="View on GitHub">
          <svg viewBox="0 0 24 24" class="h-4.5 w-4.5" fill="currentColor" aria-hidden="true">
            <path d="M12 .5a12 12 0 0 0-3.79 23.4c.6.1.82-.26.82-.58v-2.03c-3.34.72-4.04-1.6-4.04-1.6-.55-1.39-1.34-1.76-1.34-1.76-1.09-.75.08-.73.08-.73 1.2.08 1.84 1.24 1.84 1.24 1.07 1.83 2.81 1.3 3.5.99.1-.77.42-1.3.76-1.6-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.13-.3-.54-1.52.12-3.17 0 0 1-.32 3.3 1.23a11.5 11.5 0 0 1 6 0c2.3-1.55 3.3-1.23 3.3-1.23.66 1.65.25 2.87.12 3.17.77.84 1.24 1.91 1.24 3.22 0 4.61-2.8 5.62-5.48 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.22.69.83.57A12 12 0 0 0 12 .5Z" />
          </svg>
        </a>
      </div>
    </header>

    <main class="relative z-10 flex-1 overflow-y-auto">
      <div class="mx-auto w-full max-w-6xl px-6 py-8">
        <slot></slot>
      </div>
    </main>

    <!-- Footer -->
    <footer class="relative z-20 border-t border-line/70 bg-base/60 backdrop-blur-xl">
      <div class="mx-auto flex w-full max-w-6xl flex-col items-center justify-between gap-3 px-6 py-4 sm:flex-row">
        <p class="flex items-center gap-1.5 text-xs text-muted">
          <span class="text-faint">&copy;</span>
          <span>2026 Discord Quest Completer</span>
        </p>
        <div class="flex items-center gap-3 text-[0.7rem] text-faint">
          <span class="chip !py-0.5 !text-[0.65rem]">v{{ appVersion }}</span>
          <span class="hidden h-3 w-px bg-line sm:block"></span>
          <a href="https://github.com/markterence/discord-quest-completer/blob/main/LICENSE"
            target="_blank" rel="noreferrer" class="transition-colors hover:text-ink">MIT License</a>
          <span class="h-3 w-px bg-line"></span>
          <a href="https://github.com/markterence/discord-quest-completer"
            target="_blank" rel="noreferrer" class="transition-colors hover:text-ink">Source</a>
        </div>
      </div>
    </footer>
  </div>
</template>
