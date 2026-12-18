<!-- components/MatchCombinationAnim.vue -->
<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'

const props = withDefaults(defineProps<{
  defaultN?: number
}>(), {
  defaultN: 4,
})

const n = ref(props.defaultN)
const isPlaying = ref(false)
const stepIndex = ref(0)
let timer: ReturnType<typeof setInterval> | null = null

// 预生成所有 (i, j) 执行步骤，仅包含有效配对 j > i
const steps = computed(() => {
  const list: Array<{ i: number; j: number }> = []
  for (let i = 1; i <= n.value - 1; i++) {
    for (let j = i + 1; j <= n.value; j++) {
      list.push({ i, j })
    }
  }
  return list
})

const currentStep = computed(() => {
  if (stepIndex.value <= 0 || stepIndex.value > steps.value.length) return null
  return steps.value[stepIndex.value - 1]
})

const matchedPairs = computed(() => {
  return steps.value.slice(0, stepIndex.value)
})

const isFinished = computed(() => stepIndex.value >= steps.value.length)

function isMatched(i: number, j: number) {
  return matchedPairs.value.some((p) => p.i === i && p.j === j)
}

function isCurrent(i: number, j: number) {
  return currentStep.value?.i === i && currentStep.value?.j === j
}

function nextStep() {
  if (stepIndex.value < steps.value.length) {
    stepIndex.value++
  } else {
    stop()
  }
}

function play() {
  if (isPlaying.value) return
  if (isFinished.value) stepIndex.value = 0
  isPlaying.value = true
  timer = setInterval(() => {
    if (stepIndex.value < steps.value.length) {
      stepIndex.value++
    } else {
      stop()
    }
  }, 650)
}

function stop() {
  isPlaying.value = false
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

function reset() {
  stop()
  stepIndex.value = 0
}

function changeN(newN: number) {
  n.value = newN
  reset()
}

onUnmounted(() => {
  stop()
})
</script>

<template>
  <div class="p-4 rounded-xl border border-gray-200 dark:border-gray-700 bg-white/90 dark:bg-gray-900/90 text-sm shadow-sm">
    <!-- 顶部控制栏 -->
    <div class="flex flex-wrap items-center justify-between gap-3 mb-4 pb-3 border-b border-gray-200 dark:border-gray-700">
      <div class="flex items-center gap-2">
        <span class="font-semibold text-gray-700 dark:text-gray-200">球队数 n:</span>
        <button
          v-for="val in [3, 4, 5, 6]"
          :key="val"
          @click="changeN(val)"
          class="px-2.5 py-1 rounded-md text-xs font-mono transition"
          :class="n === val
            ? 'bg-blue-600 text-white'
            : 'bg-gray-100 dark:bg-gray-800 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-700'"
        >
          {{ val }}
        </button>
      </div>

      <div class="flex items-center gap-2">
        <button
          @click="isPlaying ? stop() : play()"
          class="px-3 py-1 rounded-md text-xs font-medium transition"
          :class="isPlaying
            ? 'bg-amber-500 text-white hover:bg-amber-600'
            : 'bg-emerald-600 text-white hover:bg-emerald-700'"
        >
          {{ isPlaying ? '暂停' : (isFinished ? '重新播放' : '自动播放') }}
        </button>
        <button
          @click="nextStep"
          :disabled="isFinished"
          class="px-3 py-1 rounded-md text-xs font-medium bg-blue-100 dark:bg-blue-900/50 text-blue-700 dark:text-blue-300 hover:bg-blue-200 disabled:opacity-40 transition"
        >
          单步
        </button>
        <button
          @click="reset"
          class="px-3 py-1 rounded-md text-xs font-medium bg-gray-100 dark:bg-gray-800 text-gray-700 dark:text-gray-300 hover:bg-gray-200 transition"
        >
          重置
        </button>
      </div>
    </div>

    <!-- 主体两栏 -->
    <div class="grid grid-cols-[1.2fr_1fr] gap-5 items-start">
      <!-- 左侧：n x n 矩阵视图 -->
      <div>
        <div class="text-xs text-gray-500 dark:text-gray-400 mb-2">
          外层行 <code class="font-mono font-bold text-blue-600">i</code>，内层列 <code class="font-mono font-bold text-emerald-600">j = i + 1</code>（仅右上三角有效）
        </div>

        <div
          class="inline-grid gap-1.5 font-mono text-xs"
          :style="{ gridTemplateColumns: `repeat(${n + 1}, minmax(2.6rem, 1fr))` }"
        >
          <!-- 左上角表头 -->
          <div class="flex items-center justify-center text-gray-400">i \ j</div>
          <div
            v-for="j in n"
            :key="`col-${j}`"
            class="h-7 flex items-center justify-center rounded font-bold"
            :class="currentStep?.j === j ? 'bg-emerald-500 text-white' : 'bg-gray-100 dark:bg-gray-800 text-gray-600 dark:text-gray-300'"
          >
            {{ j }}
          </div>

          <!-- 矩阵行 -->
          <template v-for="i in n" :key="`row-${i}`">
            <div
              class="h-9 flex items-center justify-center rounded font-bold"
              :class="currentStep?.i === i ? 'bg-blue-600 text-white' : 'bg-gray-100 dark:bg-gray-800 text-gray-600 dark:text-gray-300'"
            >
              {{ i }}
            </div>

            <div
              v-for="j in n"
              :key="`cell-${i}-${j}`"
              class="h-9 flex items-center justify-center rounded border transition-all duration-300 select-none"
              :class="[
                i === j
                  ? 'bg-gray-100 dark:bg-gray-800/60 border-transparent text-gray-400 line-through'
                  : i > j
                    ? 'bg-gray-50 dark:bg-gray-900 border-dashed border-gray-200 dark:border-gray-700 text-gray-300 dark:text-gray-600'
                    : isCurrent(i, j)
                      ? 'bg-amber-400 border-amber-500 text-gray-900 font-bold scale-105 shadow-md'
                      : isMatched(i, j)
                        ? 'bg-emerald-100 dark:bg-emerald-900/50 border-emerald-400 text-emerald-800 dark:text-emerald-200 font-semibold'
                        : 'bg-white dark:bg-gray-800 border-gray-200 dark:border-gray-700 text-gray-400'
              ]"
            >
              <span v-if="i === j">-</span>
              <span v-else-if="i > j">重</span>
              <span v-else>{{ i }}v{{ j }}</span>
            </div>
          </template>
        </div>

        <!-- 状态指示 -->
        <div class="mt-3 text-xs text-gray-600 dark:text-gray-300 font-mono">
          <span v-if="currentStep">
            当前执行: <b class="text-blue-600">i={{ currentStep.i }}</b>,
            <b class="text-emerald-600">j={{ currentStep.j }}</b>
            → 输出 <b class="text-amber-600">{{ currentStep.i }} vs {{ currentStep.j }}</b>
          </span>
          <span v-else class="text-gray-400">点击“自动播放”或“单步”开始演示</span>
        </div>
      </div>

      <!-- 右侧：实时输出清单 -->
      <div class="rounded-lg bg-gray-50 dark:bg-gray-800/70 p-3 border border-gray-200 dark:border-gray-700">
        <div class="flex items-center justify-between text-xs font-semibold mb-2">
          <span>输出对战清单</span>
          <span class="font-mono text-emerald-600 dark:text-emerald-400">
            {{ stepIndex }} / {{ steps.length }} 场
          </span>
        </div>

        <div class="grid grid-cols-2 gap-1.5 max-h-48 overflow-y-auto pr-1 font-mono text-xs">
          <div
            v-for="(pair, idx) in matchedPairs"
            :key="`${pair.i}-${pair.j}`"
            class="px-2 py-1 rounded border transition-all"
            :class="idx === matchedPairs.length - 1
              ? 'bg-amber-100 dark:bg-amber-900/40 border-amber-400 font-bold'
              : 'bg-white dark:bg-gray-900 border-gray-200 dark:border-gray-700'"
          >
            {{ pair.i }} vs {{ pair.j }}
          </div>
          <div v-if="matchedPairs.length === 0" class="col-span-2 text-gray-400 py-4 text-center">
            等待输出…
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
