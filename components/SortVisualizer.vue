<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'

// 支持在 Slidev Markdown 中通过 Props 自定义初始数据与动画速度
const props = withDefaults(
  defineProps<{
    initialData?: number[]
    speed?: number
  }>(),
  {
    initialData: () => [45, 12, 89, 33, 67, 21, 50, 8],
    speed: 350,
  }
)

// 状态定义
const numbers = ref<number[]>([...props.initialData])
const activeIndices = ref<number[]>([]) // 当前正在比较/交换的元素索引
const sortedIndices = ref<Set<number>>(new Set()) // 已完成排序的元素索引
const currentStepText = ref('准备就绪，点击“播放”或“单步”进行演示')
const isRunning = ref(false)
const algorithm = ref<'bubble' | 'selection' | 'insertion'>('bubble')
const stepDelay = ref(props.speed)

let timer: ReturnType<typeof setInterval> | null = null
type StepState = { array: number[]; active: number[]; sorted: number[]; msg: string }
let gen: Generator<StepState, void, unknown> | null = null

// --- 算法生成器 (Generator) 实现分步执行，零额外依赖 ---

// 冒泡排序生成器
function* bubbleSortGen(arr: number[]): Generator<StepState, void, unknown> {
  const a = [...arr]
  const n = a.length
  const sorted = new Set<number>()

  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - i - 1; j++) {
      yield {
        array: [...a],
        active: [j, j + 1],
        sorted: Array.from(sorted),
        msg: `比较位置 ${j} (${a[j]}) 与 ${j + 1} (${a[j + 1]})`,
      }
      if (a[j] > a[j + 1]) {
        ;[a[j], a[j + 1]] = [a[j + 1], a[j]]
        yield {
          array: [...a],
          active: [j, j + 1],
          sorted: Array.from(sorted),
          msg: `发现逆序，交换 ${a[j + 1]} 与 ${a[j]}`,
        }
      }
    }
    sorted.add(n - 1 - i)
    yield {
      array: [...a],
      active: [],
      sorted: Array.from(sorted),
      msg: `第 ${i + 1} 轮结束，最大值 ${a[n - 1 - i]} 已就位`,
    }
  }
  sorted.add(0)
  yield { array: [...a], active: [], sorted: Array.from(sorted), msg: '排序全部完成！' }
}

// 选择排序生成器
function* selectionSortGen(arr: number[]): Generator<StepState, void, unknown> {
  const a = [...arr]
  const n = a.length
  const sorted = new Set<number>()

  for (let i = 0; i < n; i++) {
    let minIdx = i
    for (let j = i + 1; j < n; j++) {
      yield {
        array: [...a],
        active: [minIdx, j],
        sorted: Array.from(sorted),
        msg: `寻找最小值：比较当前极小值 (${a[minIdx]}) 与 ${a[j]}`,
      }
      if (a[j] < a[minIdx]) {
        minIdx = j
      }
    }
    if (minIdx !== i) {
      ;[a[i], a[minIdx]] = [a[minIdx], a[i]]
      yield {
        array: [...a],
        active: [i, minIdx],
        sorted: Array.from(sorted),
        msg: `交换最小值 ${a[i]} 到已排序区域末尾`,
      }
    }
    sorted.add(i)
  }
  yield { array: [...a], active: [], sorted: Array.from(sorted), msg: '排序完成！' }
}

// 计算柱状图相对高度的最大基准
const maxValue = computed(() => Math.max(...numbers.value, 1))

// 初始化算法生成器
function initGenerator() {
  if (algorithm.value === 'bubble') {
    gen = bubbleSortGen(numbers.value)
  } else if (algorithm.value === 'selection') {
    gen = selectionSortGen(numbers.value)
  }
}

// 单步执行
function nextStep() {
  if (!gen) initGenerator()
  const res = gen!.next()
  if (!res.done && res.value) {
    numbers.value = res.value.array
    activeIndices.value = res.value.active
    sortedIndices.value = new Set(res.value.sorted)
    currentStepText.value = res.value.msg
    return true
  } else {
    pause()
    currentStepText.value = '🎉 排序已完成！'
    return false
  }
}

// 自动播放
function play() {
  if (isRunning.value) return
  if (!gen) initGenerator()
  isRunning.value = true
  timer = setInterval(() => {
    const hasNext = nextStep()
    if (!hasNext) pause()
  }, stepDelay.value)
}

// 暂停
function pause() {
  isRunning.value = false
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

// 重置
function reset() {
  pause()
  numbers.value = [...props.initialData]
  activeIndices.value = []
  sortedIndices.value = new Set()
  currentStepText.value = '已重置，准备开始'
  gen = null
}

// 随机生成数据
function shuffle() {
  pause()
  numbers.value = Array.from({ length: 8 }, () => Math.floor(Math.random() * 80) + 15)
  activeIndices.value = []
  sortedIndices.value = new Set()
  currentStepText.value = '随机生成新数据'
  gen = null
}

function handleAlgoChange(e: Event) {
  algorithm.value = (e.target as HTMLSelectElement).value as any
  reset()
}

onUnmounted(() => pause())
</script>

<template>
  <div class="sort-visualizer-container">
    <!-- 顶部控制栏 -->
    <div class="controls-bar">
      <div class="select-group">
        <label>算法：</label>
        <select :value="algorithm" @change="handleAlgoChange" :disabled="isRunning">
          <option value="bubble">冒泡排序 (Bubble Sort)</option>
          <option value="selection">选择排序 (Selection Sort)</option>
        </select>
      </div>

      <div class="btn-group">
        <button v-if="!isRunning" class="btn btn-primary" @click="play">
          <i class="fa-solid fa-play"></i> 播放
        </button>
        <button v-else class="btn btn-warning" @click="pause">
          <i class="fa-solid fa-pause"></i> 暂停
        </button>
        <button class="btn btn-secondary" :disabled="isRunning" @click="nextStep">
          <i class="fa-solid fa-forward-step"></i> 单步
        </button>
        <button class="btn btn-outline" @click="reset">重置</button>
        <button class="btn btn-outline" :disabled="isRunning" @click="shuffle">随机</button>
      </div>
    </div>

    <!-- 步骤解析提示框 -->
    <div class="step-info">
      <span class="info-badge">状态</span>
      <span class="info-text">{{ currentStepText }}</span>
    </div>

    <!-- 柱状图可视化展示区 -->
    <div class="bars-wrapper">
      <div
        v-for="(val, idx) in numbers"
        :key="idx"
        class="bar-item"
        :class="{
          'is-active': activeIndices.includes(idx),
          'is-sorted': sortedIndices.has(idx),
        }"
        :style="{ height: `${(val / maxValue) * 100}%` }"
      >
        <span class="bar-value">{{ val }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.sort-visualizer-container {
  background: rgba(15, 23, 42, 0.65);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 20px;
  color: #f8fafc;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(8px);
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
}

.controls-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  gap: 12px;
  flex-wrap: wrap;
}

.select-group {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
}

.select-group select {
  background: #1e293b;
  color: #f8fafc;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 6px;
  padding: 6px 12px;
  font-size: 14px;
  outline: none;
  cursor: pointer;
}

.btn-group {
  display: flex;
  gap: 8px;
}

.btn {
  padding: 6px 14px;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: all 0.2s ease;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: #6366f1;
  color: #ffffff;
}

.btn-primary:hover:not(:disabled) {
  background: #4f46e5;
}

.btn-warning {
  background: #f59e0b;
  color: #ffffff;
}

.btn-secondary {
  background: #334155;
  color: #f8fafc;
}

.btn-secondary:hover:not(:disabled) {
  background: #475569;
}

.btn-outline {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #cbd5e1;
}

.btn-outline:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.05);
}

.step-info {
  background: rgba(30, 41, 59, 0.8);
  border-left: 4px solid #6366f1;
  padding: 8px 12px;
  border-radius: 4px;
  font-size: 14px;
  margin-bottom: 24px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.info-badge {
  background: #4f46e5;
  color: #fff;
  font-size: 11px;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: 700;
  text-transform: uppercase;
}

.info-text {
  color: #e2e8f0;
}

.bars-wrapper {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 12px;
  height: 220px;
  padding-top: 20px;
  border-bottom: 2px solid rgba(255, 255, 255, 0.1);
}

.bar-item {
  flex: 1;
  max-width: 60px;
  background: linear-gradient(180deg, #38bdf8 0%, #0284c7 100%);
  border-radius: 6px 6px 0 0;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 8px;
  transition: height 0.3s cubic-bezier(0.4, 0, 0.2, 1), background 0.2s ease, transform 0.2s ease;
  position: relative;
}

.bar-value {
  font-size: 13px;
  font-weight: 700;
  color: #ffffff;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
}

/* 高亮对比/交换状态 */
.bar-item.is-active {
  background: linear-gradient(180deg, #fbbf24 0%, #d97706 100%);
  transform: scaleY(1.05);
  box-shadow: 0 0 12px rgba(245, 158, 11, 0.6);
}

/* 已排序确定位置状态 */
.bar-item.is-sorted {
  background: linear-gradient(180deg, #34d399 0%, #059669 100%);
}
</style>
```eof

### 在 Slidev 中的使用指南

1. **放置文件**：将上方代码另存为 Slidev 项目根目录下的 `components/SortVisualizer.vue`。
2. **在 Markdown 幻灯片中调用**：Slidev 会自动加载 `components/` 目录下的组件，无需手动 import，直接在 Markdown 文件中写入即可：

```markdown
---
theme: default
---

# 冒泡排序与选择排序算法演示

<SortVisualizer :initialData="[50, 18, 92, 41, 73, 25]" :speed="300" />