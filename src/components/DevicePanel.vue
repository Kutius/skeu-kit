<script setup>
defineProps({
  title: String,
})
</script>

<template>
  <div
    class="relative p-6 rounded-3xl transition-colors duration-300
              bg-white shadow-[0_8px_30px_rgb(0,0,0,0.04)] ring-1 ring-black/5
              dark:bg-zinc-900 dark:shadow-[0_8px_30px_rgb(0,0,0,0.8)] dark:ring-white/5"
  >
    <div
      class="absolute inset-0 rounded-3xl pointer-events-none
                bg-linear-to-b from-white/60 to-transparent opacity-50
                dark:from-white/5 dark:to-transparent dark:opacity-20"
    />

    <div class="flex justify-between items-center mb-6 relative z-10">
      <span
        class="text-xs font-bold tracking-[0.15em] uppercase text-slate-400 dark:text-zinc-500"
      >
        {{ title }}
      </span>

      <div
        class="w-1.5 h-1.5 rounded-full bg-emerald-500 shadow-[0_0_8px_rgba(16,185,129,0.4)]
                  dark:bg-emerald-400 dark:shadow-[0_0_12px_rgba(52,211,153,0.6)]"
      />
    </div>

    <div class="flex justify-center items-center min-h-40 relative z-10">
      <slot />
    </div>
  </div>
</template>
