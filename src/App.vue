<script setup>
import { isDark, toggleDark } from '~/composables/dart'
</script>

<template>
  <div
    class="min-h-screen transition-colors duration-300
              bg-slate-50 text-slate-900
              dark:bg-zinc-950 dark:text-zinc-100"
  >
    <header
      class="sticky top-0 z-50 flex items-center justify-between px-8 h-16
                   border-b border-black/5 backdrop-blur-xl bg-white/70
                   dark:bg-zinc-900/70 dark:border-white/5"
    >
      <div class="flex items-center gap-3">
        <span class="text-xl">💠</span>
        <h1 class="font-semibold tracking-tight text-lg">
          UI TACTILE LAB
        </h1>
      </div>

      <button
        class="group relative flex items-center justify-center w-10 h-10 rounded-full
               bg-white border border-slate-200 shadow-sm
               hover:scale-105 active:scale-95 transition-all
               dark:bg-zinc-800 dark:border-zinc-700 dark:shadow-black/50"
        title="Toggle Theme"
        @click="toggleDark()"
      >
        <Transition
          enter-active-class="transition-all duration-300 ease-out"
          enter-from-class="opacity-0 scale-50 rotate-90"
          enter-to-class="opacity-100 scale-100 rotate-0"
          leave-active-class="transition-all duration-200 ease-in"
          leave-from-class="opacity-100 scale-100"
          leave-to-class="opacity-0 scale-50"
          mode="out-in"
        >
          <span v-if="!isDark" key="sun" class="absolute text-amber-500 text-lg">
            ☀
          </span>
          <span v-else key="moon" class="absolute text-indigo-400 text-lg">
            ☾
          </span>
        </Transition>
      </button>
    </header>

    <main class="max-w-6xl mx-auto p-8">
      <router-view />
    </main>
  </div>
</template>
