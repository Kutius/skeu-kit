<script setup>
defineProps({
  modelValue: {
    type: Boolean,
    default: false,
  },
})

defineEmits(['update:modelValue'])
</script>

<template>
  <div class="switch-container">
    <label class="switch-wrapper">
      <input
        type="checkbox"
        :checked="modelValue"
        @change="$emit('update:modelValue', $event.target.checked)"
      >

      <div class="switch-base">
        <div class="rocker" :class="{ 'is-on': modelValue }">
          <div class="symbol symbol-o" />
          <div class="led" />
          <div class="symbol symbol-i">|</div>
        </div>
      </div>
    </label>
  </div>
</template>

<style scoped>
/* 样式变量 */
.switch-container {
  --bg-color: #222;
  --switch-width: 120px;
  --switch-height: 180px;
  --off-color: #333;
  --led-color: #00f7ff;

  display: flex;
  justify-content: center;
  align-items: center;
  perspective: 800px; /* 3D透视 */
}

/* 隐藏真实的 checkbox */
input[type="checkbox"] {
  display: none;
}

.switch-wrapper {
  cursor: pointer;
  display: block;
}

/* 开关底座 */
.switch-base {
  width: var(--switch-width);
  height: var(--switch-height);
  background: linear-gradient(145deg, #1a1a1a, #2a2a2a);
  border-radius: 20px;
  padding: 10px;
  box-shadow:
    -1px -1px 3px rgba(255,255,255,0.1),
    5px 5px 15px rgba(0,0,0,0.5),
    inset 0 0 10px rgba(0,0,0,0.8);
  position: relative;
}

/* 翘板本体 */
.rocker {
  width: 100%;
  height: 100%;
  border-radius: 15px;
  position: relative;
  transition: all 0.2s cubic-bezier(0.4, 0.0, 0.2, 1);
  transform-origin: center center;

  /* 默认 OFF 状态：下沉上翘 */
  transform: rotateX(-15deg);
  background: linear-gradient(to bottom,
    rgba(255,255,255,0.1) 0%,
    rgba(255,255,255,0.05) 40%,
    rgba(0,0,0,0.1) 60%,
    rgba(0,0,0,0.3) 100%
  ), var(--off-color);

  box-shadow:
    0 1px 0 rgba(255,255,255,0.2) inset,
    0 -5px 10px rgba(0,0,0,0.5) inset,
    0 10px 10px rgba(0,0,0,0.5);
}

/* --- ON 状态样式 --- */
.rocker.is-on {
  /* 物理翻转：上沉下翘 */
  transform: rotateX(15deg);

  /* 光影反转 */
  background: linear-gradient(to bottom,
    rgba(0,0,0,0.3) 0%,
    rgba(0,0,0,0.1) 40%,
    rgba(255,255,255,0.05) 60%,
    rgba(255,255,255,0.1) 100%
  ), var(--off-color);

  box-shadow:
    0 -1px 0 rgba(0,0,0,0.5) inset,
    0 5px 10px rgba(0,0,0,0.2) inset,
    0 -10px 10px rgba(0,0,0,0.3);
}

/* LED 灯条 */
.led {
  position: absolute;
  top: 25px;
  left: 50%;
  transform: translateX(-50%);
  width: 30%;
  height: 6px;
  background: #111;
  border-radius: 3px;
  box-shadow: inset 0 1px 3px rgba(0,0,0,0.8);
  transition: all 0.3s ease;
}

/* 当父级 rocker 有 .is-on 类时，灯亮 */
.rocker.is-on .led {
  background: var(--led-color);
  box-shadow:
    0 0 10px var(--led-color),
    0 0 20px var(--led-color),
    inset 0 1px 3px rgba(255,255,255,0.5);
}

/* IO 标识 */
.symbol {
  position: absolute;
  width: 100%;
  text-align: center;
  color: #111;
  font-weight: bold;
  font-size: 24px;
  text-shadow: 0 1px 1px rgba(255,255,255,0.1);
  pointer-events: none;
}
.symbol-i { bottom: 25px; color: #555; transition: color 0.3s; }
.symbol-o { top: 40px; opacity: 0; }

.rocker.is-on .symbol-i {
  color: #222;
  text-shadow: none;
}
</style>
