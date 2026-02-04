<script setup>
import { ref } from 'vue'
import RetroKnob from '~/components/base/RetroKnob.vue'
import RockerSwitch from '~/components/base/RockerSwitch.vue'
import DevicePanel from '~/components/DevicePanel.vue'

const knobValue = ref(60)
const switchState = ref(false)
</script>

<template>
  <div class="space-y-10">
    <div class="text-center space-y-2">
      <h2
        class="text-3xl font-semibold tracking-tight text-slate-900 dark:text-white"
      >
        Tactile Collection
      </h2>
      <p class="text-slate-500 dark:text-zinc-400 max-w-lg mx-auto">
        A study of modern skeuomorphism. Switch modes to observe how material and lighting adapt.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      <DevicePanel title="Volume Control">
        <div class="flex flex-col items-center gap-6">
          <RetroKnob v-model="knobValue" />

          <span
            class="font-mono text-xl font-medium tabular-nums text-slate-700 dark:text-zinc-300"
          >
            {{ knobValue }}%
          </span>
        </div>
      </DevicePanel>

      <DevicePanel title="Main Power">
        <div class="flex flex-col items-center gap-6">
          <RockerSwitch v-model="switchState" />

          <span
            class="text-xs font-bold tracking-widest px-3 py-1 rounded-full transition-colors
                       bg-slate-100 text-slate-500
                       dark:bg-zinc-800 dark:text-zinc-400"
            :class="{ 'bg-blue-500! text-white! shadow-lg! shadow-blue-500/30': switchState }"
          >
            {{ switchState ? 'ACTIVE' : 'STANDBY' }}
          </span>
        </div>
      </DevicePanel>
    </div>
  </div>
</template>
