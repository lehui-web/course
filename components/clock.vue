<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  size: { type: Number, default: 260 },
  accentColor: { type: String, default: '#38bdf8' }
})

const now = ref(new Date())
let timer = null

onMounted(() => {
  // 200ms 检测一次，秒数变化时瞬间跳一格
  timer = setInterval(() => {
    now.value = new Date()
  }, 200)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})

// 整数秒，实现一格一格跳动
const secInt = computed(() => now.value.getSeconds())
const minInt = computed(() => now.value.getMinutes())
const hourInt = computed(() => now.value.getHours() % 12)

const secAngle = computed(() => secInt.value * 6)
const minAngle = computed(() => minInt.value * 6 + secInt.value * 0.1)
const hourAngle = computed(() => hourInt.value * 30 + minInt.value * 0.5)

const formattedTime = computed(() => {
  const h = String(now.value.getHours()).padStart(2, '0')
  const m = String(minInt.value).padStart(2, '0')
  const s = String(secInt.value).padStart(2, '0')
  return `${h}:${m}:${s}`
})
</script>

<template>
  <div class="tick-clock-wrapper" :style="{ width: `${size}px`, height: `${size}px` }">
    <svg viewBox="0 0 240 240" class="w-full h-full">
      <!-- 外圈 -->
      <circle cx="120" cy="120" r="110" fill="rgba(15, 23, 42, 0.55)" stroke="rgba(148, 163, 184, 0.3)" stroke-width="3" />

      <!-- 60 个刻度 -->
      <g v-for="n in 60" :key="n" :transform="`rotate(${(n - 1) * 6} 120 120)`">
        <line
          x1="120"
          :y1="(n - 1) % 5 === 0 ? 16 : 20"
          x2="120"
          :y2="(n - 1) % 5 === 0 ? 29 : 26"
          :stroke="(n - 1) % 5 === 0 ? '#f8fafc' : 'rgba(148, 163, 184, 0.5)'"
          :stroke-width="(n - 1) % 5 === 0 ? 2.5 : 1.2"
          stroke-linecap="round"
        />
      </g>

      <!-- 时针 -->
      <line
        x1="120" y1="120" x2="120" y2="66"
        stroke="#f472b6" stroke-width="6" stroke-linecap="round"
        :transform="`rotate(${hourAngle} 120 120)`"
      />

      <!-- 分针 -->
      <line
        x1="120" y1="120" x2="120" y2="44"
        stroke="#818cf8" stroke-width="4" stroke-linecap="round"
        :transform="`rotate(${minAngle} 120 120)`"
      />

      <!-- 秒针（一格一格往前跳） -->
      <line
        x1="120" y1="136" x2="120" y2="30"
        :stroke="accentColor" stroke-width="2" stroke-linecap="round"
        :transform="`rotate(${secAngle} 120 120)`"
      />

      <!-- 中心轴帽 -->
      <circle cx="120" cy="120" r="5" :fill="accentColor" />
      <circle cx="120" cy="120" r="2" fill="#0f172a" />
    </svg>

    <!-- 底部数字辅助显示 -->
    <div class="digital-badge">{{ formattedTime }}</div>
  </div>
</template>

<style scoped>
.tick-clock-wrapper {
  position: relative;
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  user-select: none;
}

.digital-badge {
  position: absolute;
  bottom: 22%;
  padding: 2px 8px;
  border-radius: 4px;
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(148, 163, 184, 0.25);
  font-family: ui-monospace, monospace;
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.05em;
}
</style>