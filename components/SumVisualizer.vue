<template>
  <div class="sum-animation-card">

    <!-- 1 到 10 数字序列卡片 -->
    <div class="numbers-grid">
      <div
        v-for="i in 10"
        :key="i"
        class="num-card"
        :class="{
          'current': i - 1 === currentIndex,
          'done': i - 1 < currentIndex
        }"
      >
        <span class="num-val">{{ i }}</span>
      </div>
    </div>

    <!-- 动态算式演练区 -->
    <div class="formula-stage">
      <div class="step-status">
        <span v-if="currentIndex >= 0 && currentIndex < 10" class="status-badge active">
          正在计算第 {{ currentIndex + 1 }} 步
        </span>
        <span v-else-if="currentIndex >= 10" class="status-badge complete">
          🎉 计算完成！最终结果为 {{ currentSum }}
        </span>
        <span v-else class="status-badge ready">
          准备就绪，点击开始
        </span>
      </div>

      <!-- 算式展示：新值 = 旧值 + 数值 -->
      <div class="equation">
        <!-- 新值 -->
        <div class="calc-block new-sum" :class="{ 'pulse': isUpdating }">
          <span class="block-label">新值</span>
          <span class="block-num">{{ currentSum }}</span>
        </div>

        <span class="symbol">=</span>

        <!-- 旧值 -->
        <div class="calc-block old-sum">
          <span class="block-label">旧值</span>
          <span class="block-num">{{ previousSum }}</span>
        </div>

        <span class="symbol">+</span>

        <!-- 数值 -->
        <Transition name="pop" mode="out-in">
          <div :key="currentIndex" class="calc-block current-i" v-if="currentIndex >= 0 && currentIndex < 10">
            <span class="block-label">数值</span>
            <span class="block-num">{{ currentNumber }}</span>
          </div>
          <div class="calc-block current-i empty" v-else>
            <span class="block-label">数值</span>
            <span class="block-num">-</span>
          </div>
        </Transition>
      </div>
    </div>

    <!-- 控制面板 -->
    <div class="controls">
      <button @click="togglePlay" :disabled="isCompleted" class="btn primary">
        {{ isPlaying ? '暂停' : (currentIndex === -1 ? '开始播放' : '继续') }}
      </button>
      <button @click="nextStep" :disabled="isPlaying || isCompleted" class="btn secondary">
        单步执行
      </button>
      <button @click="reset" class="btn outline">重置</button>

      <div class="speed-slider">
        <span>播放间隔:</span>
        <input
          type="range"
          min="300"
          max="2000"
          step="100"
          v-model.number="speed"
        />
        <span class="speed-val">{{ (speed / 1000).toFixed(1) }}s</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onUnmounted } from 'vue'

const currentIndex = ref(-1) // 当前索引 (-1 初始, 0~9 代表加数 1~10, 10 代表完成)
const previousSum = ref(0)   // 旧值
const currentSum = ref(0)    // 新值
const isPlaying = ref(false)
const isUpdating = ref(false)
const speed = ref(1000)      // 动画间隔 (ms)

let timer = null

// 计算当前正在相加的数字
const currentNumber = computed(() => {
  return (currentIndex.value >= 0 && currentIndex.value < 10) ? currentIndex.value + 1 : 0
})

// 是否已全部计算完毕
const isCompleted = computed(() => currentIndex.value >= 10)

// 单步向前推进
const stepForward = () => {
  if (currentIndex.value < 9) {
    currentIndex.value++
    previousSum.value = currentSum.value
    
    isUpdating.value = true
    // 数字跳动微动效
    setTimeout(() => {
      currentSum.value = previousSum.value + currentNumber.value
      isUpdating.value = false
    }, 150)
  } else {
    // 处理最后一步（第10步计算完成后移至完成状态）
    currentIndex.value++
    pause()
  }
}

// 单步执行按钮 handler
const nextStep = () => {
  if (isCompleted.value) return
  stepForward()
}

// 开启/暂停播放
const togglePlay = () => {
  if (isPlaying.value) {
    pause()
  } else {
    if (isCompleted.value) return
    isPlaying.value = true
    
    // 如果处于初始状态，先直接推进第一步
    if (currentIndex.value === -1) {
      stepForward()
    }
    
    scheduleNextTick()
  }
}

// 调度下一次循环（保证修改 speed 时即时生效）
const scheduleNextTick = () => {
  if (!isPlaying.value) return
  timer = setTimeout(() => {
    if (currentIndex.value < 9) {
      stepForward()
      scheduleNextTick()
    } else {
      stepForward()
    }
  }, speed.value)
}

const pause = () => {
  isPlaying.value = false
  if (timer) {
    clearTimeout(timer)
    timer = null
  }
}

// 动态监听速度调节
watch(speed, () => {
  if (isPlaying.value) {
    if (timer) clearTimeout(timer)
    scheduleNextTick()
  }
})

// 重置
const reset = () => {
  pause()
  currentIndex.value = -1
  previousSum.value = 0
  currentSum.value = 0
}

onUnmounted(() => {
  pause()
})
</script>

<style scoped>
.sum-animation-card {
  max-width: 680px;
  margin: 20px auto;
  padding: 24px;
  background: #282a36;
  border-radius: 16px;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.01);
  border: 1px solid #343746;
  font-family: system-ui, -apple-system, sans-serif;
  user-select: none;
}

.header {
  text-align: center;
  margin-bottom: 20px;
}


/* 1-10 序列视图 */
.numbers-grid {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.num-card {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  background:#bd93f9;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.num-card.current {
  border-color: #3b82f6;
  background: #eff6ff;
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.25);
}

.num-card.done {
  background: #f1f5f9;
  border-color: #cbd5e1;
  opacity: 0.5;
}

.num-val {
  font-size: 20px;
  font-weight: 700;
  color: #1e293b;
}

/* 计算区域 */
.formula-stage {
  background: #f8fafc;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 24px;
  border: 1px solid #e2e8f0;
}

.step-status {
  text-align: center;
  margin-bottom: 16px;
  min-height: 24px;
}

.status-badge {
  font-size: 14px;
  font-weight: 600;
  padding: 4px 12px;
  border-radius: 20px;
  display: inline-block;
}
.status-badge.ready { color: #64748b; background: #e2e8f0; }
.status-badge.active { color: #2563eb; background: #dbeafe; }
.status-badge.complete { color: #16a34a; background: #dcfce7; }

.equation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.calc-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 90px;
  height: 70px;
  border-radius: 10px;
  background: #ffffff;
  border: 2px solid #cbd5e1;
  transition: all 0.25s ease;
}

.block-label {
  font-size: 11px;
  color: #64748b;
  margin-bottom: 2px;
}

.block-num {
  font-size: 22px;
  font-weight: bold;
  color: #0f172a;
}

.current-i {
  background: #fef3c7;
  border-color: #f59e0b;
}
.current-i.empty {
  background: #ffffff;
  border-color: #cbd5e1;
}

.new-sum {
  background: #dcfce7;
  border-color: #22c55e;
}

.new-sum.pulse {
  transform: scale(1.08);
  box-shadow: 0 0 15px rgba(34, 197, 94, 0.4);
}

.symbol {
  font-size: 24px;
  font-weight: bold;
  color: #94a3b8;
}

/* 控制区域 */
.controls {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
}

.btn {
  padding: 8px 18px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn.primary { background: #2563eb; color: #fff; }
.btn.primary:hover:not(:disabled) { background: #1d4ed8; }

.btn.secondary { background: #e2e8f0; color: #334155; }
.btn.secondary:hover:not(:disabled) { background: #cbd5e1; }

.btn.outline { background: transparent; border: 1px solid #cbd5e1; color: #64748b; }
.btn.outline:hover:not(:disabled) { background: #f1f5f9; }

.btn:disabled { opacity: 0.4; cursor: not-allowed; }

.speed-slider {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: white;
  margin-left: 10px;
}

.speed-val {
  min-width: 32px;
}

/* 动画 */
.pop-enter-active {
  animation: pop-in 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.pop-leave-active {
  animation: pop-out 0.15s ease-in;
}

@keyframes pop-in {
  0% { transform: scale(0.6); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

@keyframes pop-out {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(0.6); opacity: 0; }
}
</style>