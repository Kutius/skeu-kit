<script setup>
import { computed, onUnmounted, ref } from 'vue'

// 定义 Props 和 Emits，实现 v-model
const props = defineProps({
  modelValue: { type: Number, default: 0 }, // 0 到 100
  min: { type: Number, default: 0 },
  max: { type: Number, default: 100 },
  size: { type: String, default: '150px' },
})

const emit = defineEmits(['update:modelValue', 'change'])

const knobRef = ref(null)
const isDragging = ref(false)
const startAngle = ref(0)
const currentRotation = ref(0)

// 将传入的 modelValue (0-100) 映射回角度 (-150deg 到 150deg)
// 这里的逻辑需要根据初始值反推角度，为简化演示，这里主要关注交互逻辑
// 实际项目中需要一个 watchEffect 来同步外部传入的 modelValue

const knobStyle = computed(() => ({
  width: props.size,
  height: props.size,
  transform: `rotate(${currentRotation.value}deg)`,
}))

// 计算角度的工具函数
function getAngle(clientX, clientY) {
  if (!knobRef.value)
    return 0
  const rect = knobRef.value.getBoundingClientRect()
  const centerX = rect.left + rect.width / 2
  const centerY = rect.top + rect.height / 2
  return Math.atan2(clientY - centerY, clientX - centerX) * (180 / Math.PI)
}

function handleStart(e) {
  isDragging.value = true
  const clientX = e.touches ? e.touches[0].clientX : e.clientX
  const clientY = e.touches ? e.touches[0].clientY : e.clientY
  // 记录点击时的初始角度差
  startAngle.value = getAngle(clientX, clientY) - currentRotation.value

  // 添加全局监听，防止鼠标移出旋钮范围失效
  window.addEventListener('mousemove', handleMove)
  window.addEventListener('mouseup', handleEnd)
  window.addEventListener('touchmove', handleMove)
  window.addEventListener('touchend', handleEnd)
}

function handleMove(e) {
  if (!isDragging.value)
    return
  const clientX = e.touches ? e.touches[0].clientX : e.clientX
  const clientY = e.touches ? e.touches[0].clientY : e.clientY

  let angle = getAngle(clientX, clientY) - startAngle.value

  // 限制角度范围 (-150 ~ 150)
  if (angle < -150)
    angle = -150
  if (angle > 150)
    angle = 150

  currentRotation.value = angle

  // 计算百分比并抛出事件
  const percent = Math.round(((angle + 150) / 300) * 100)
  emit('update:modelValue', percent)
}

function handleEnd() {
  isDragging.value = false
  emit('change', props.modelValue)
  // 移除全局监听
  window.removeEventListener('mousemove', handleMove)
  window.removeEventListener('mouseup', handleEnd)
  window.removeEventListener('touchmove', handleMove)
  window.removeEventListener('touchend', handleEnd)
}

// 清理
onUnmounted(() => {
  window.removeEventListener('mousemove', handleMove)
  window.removeEventListener('mouseup', handleEnd)
})
</script>

<template>
  <div class="knob-container" :style="{ width: `calc(${size} + 20px)`, height: `calc(${size} + 20px)` }">
    <div
      ref="knobRef"
      class="knob"
      :style="knobStyle"
      @mousedown="handleStart"
      @touchstart.prevent="handleStart"
    >
      <div class="indicator" />
    </div>
  </div>
</template>

<style scoped>
/* 这里填入之前 Demo 中的 CSS，注意将 var(--knob-size) 替换为动态 style 或者保留变量 */
.knob-container {
  /* 凹槽样式 */
  border-radius: 50%;
  background: #222;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: inset 0 4px 10px rgba(0,0,0,0.8), 0 1px 1px rgba(255,255,255,0.1);
}

.knob {
  /* 旋钮主体样式 */
  border-radius: 50%;
  cursor: grab;
  position: relative;
  background: conic-gradient(from 180deg at 50% 50%, #444 0deg, #888 45deg, #444 90deg, #888 135deg, #444 180deg, #888 225deg, #444 270deg, #888 315deg, #444 360deg);
  box-shadow: 0 10px 20px rgba(0,0,0,0.6), inset 0 2px 2px rgba(255,255,255,0.4), inset 0 -2px 5px rgba(0,0,0,0.5);
}

.knob:active {
  cursor: grabbing;
}

.indicator {
  /* 指示点样式 */
  position: absolute;
  top: 10%;
  left: 50%;
  transform: translateX(-50%);
  width: 6%;
  height: 6%;
  background: #ff3e3e;
  border-radius: 50%;
  box-shadow: 0 0 5px #ff3e3e, inset 0 1px 1px rgba(255,255,255,0.5);
}
</style>
