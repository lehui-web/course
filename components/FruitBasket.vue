<script setup>
import { ref, computed, onUnmounted } from 'vue'

const presets = [
  { label: '样例1(12)', arr: [1, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0, 0] },
  { label: '合并(8)', arr: [1, 0, 1, 1, 0, 0, 1, 0] },
]

const selectedPreset = ref(0)
const customInput = ref(presets[0].arr.join(' '))
const errorMsg = ref('')

function generateSteps(inputArr) {
  const n = inputArr.length
  const fruit = new Array(n + 2).fill(-1)
  const leftNode = new Array(n + 2).fill(0)
  const rightNode = new Array(n + 2).fill(0)
  const removed = new Array(n + 2).fill(false)

  for (let i = 1; i <= n; i++) {
    fruit[i] = inputArr[i - 1]
    leftNode[i] = i - 1
    rightNode[i] = i + 1
  }
  rightNode[0] = 1
  leftNode[n + 1] = n

  let basket = []
  let nextBasket = []
  const outputs = []
  const frames = []

  const pushFrame = (extra) => {
    frames.push({
      n,
      fruit: [...fruit],
      leftNode: [...leftNode],
      rightNode: [...rightNode],
      removed: [...removed],
      basket: [...basket],
      nextBasket: [...nextBasket],
      outputs: outputs.map((row) => [...row]),
      round: 0,
      basketPtr: 0,
      activeId: -1,
      leftId: -1,
      rightId: -1,
      desc: '',
      ...extra,
    })
  }

  pushFrame({
    desc: '初始化：建立双向链表，0 与 N+1 设为哨兵 (-1)。扫描找出每一堆连续相同水果的最左端加入初始 basket。',
  })

  for (let i = 1; i <= n; i++) {
    if (fruit[i] !== fruit[i - 1]) {
      basket.push(i)
    }
  }

  pushFrame({
    desc: '初始扫描完成：共找到 ' + basket.length + ' 堆水果，堆头编号 [' + basket.join(', ') + '] 进入初始 basket。',
  })

  let round = 0
  while (basket.length > 0) {
    round++
    nextBasket = []
    const currentRoundOut = []

    pushFrame({
      round,
      desc: '第 ' + round + ' 轮开始：当前 basket 有 ' + basket.length + ' 个待取水果，清空 nextBasket。',
    })

    for (let idx = 0; idx < basket.length; idx++) {
      const current = basket[idx]
      const left = leftNode[current]
      const right = rightNode[current]
      currentRoundOut.push(current)

      pushFrame({
        round,
        basketPtr: idx + 1,
        activeId: current,
        leftId: left,
        rightId: right,
        desc: '取出 current = ' + current + '，记录左右邻居 left = ' + left + '，right = ' + right + '。',
      })

      rightNode[left] = right
      leftNode[right] = left
      removed[current] = true

      const condSame = fruit[current] === fruit[right]
      const condDiff = fruit[left] !== fruit[right]

      let judgeText = ''
      if (right === n + 1) {
        judgeText = '右侧为哨兵 ' + (n + 1) + '，不加入 nextBasket。'
      } else if (!condSame) {
        judgeText = 'fruit[' + current + '] != fruit[' + right + ']，' + right + ' 原本就是另一堆的堆头，不重复加入。'
      } else if (!condDiff) {
        judgeText = 'fruit[' + left + '] == fruit[' + right + ']，左右同类合并为一堆，' + right + ' 不是堆头。'
      } else {
        nextBasket.push(right)
        judgeText = '满足条件！' + right + ' 成为下一轮新堆头，加入 nextBasket。'
      }

      pushFrame({
        round,
        basketPtr: idx + 1,
        activeId: current,
        leftId: left,
        rightId: right,
        desc: '断链：rightNode[' + left + ']=' + right + ', leftNode[' + right + ']=' + left + '。' + judgeText,
      })
    }

    outputs.push(currentRoundOut)
    basket = [...nextBasket]

    pushFrame({
      round,
      desc: '第 ' + round + ' 轮结束：输出 [' + currentRoundOut.join(' ') + ']，将 nextBasket 赋给 basket 准备下一轮。',
    })
  }

  pushFrame({
    round,
    desc: 'basketSize == 0，所有水果已全部装篮输出，算法结束！',
  })

  return frames
}

const steps = ref(generateSteps(presets[0].arr))
const stepIndex = ref(0)
const isPlaying = ref(false)
let timer = null

const currentState = computed(() => steps.value[stepIndex.value])
const allIndices = computed(() => {
  const res = []
  for (let i = 0; i <= currentState.value.n + 1; i++) res.push(i)
  return res
})

function stopAuto() {
  isPlaying.value = false
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

function nextStep() {
  if (stepIndex.value < steps.value.length - 1) {
    stepIndex.value++
  } else {
    stopAuto()
  }
}

function prevStep() {
  stopAuto()
  if (stepIndex.value > 0) stepIndex.value--
}

function reset() {
  stopAuto()
  stepIndex.value = 0
}

function toggleAuto() {
  if (isPlaying.value) {
    stopAuto()
  } else {
    if (stepIndex.value >= steps.value.length - 1) stepIndex.value = 0
    isPlaying.value = true
    timer = setInterval(nextStep, 1100)
  }
}

function applyPreset(idx) {
  stopAuto()
  selectedPreset.value = idx
  customInput.value = presets[idx].arr.join(' ')
  errorMsg.value = ''
  steps.value = generateSteps(presets[idx].arr)
  stepIndex.value = 0
}

function applyCustom() {
  stopAuto()
  const parts = customInput.value.trim().split(/[\s,]+/).filter(Boolean)
  if (parts.length === 0 || parts.length > 18) {
    errorMsg.value = '请输入 1~18 个 0 或 1'
    return
  }
  const nums = parts.map(Number)
  if (nums.some((v) => v !== 0 && v !== 1)) {
    errorMsg.value = '只能包含 0 或 1'
    return
  }
  errorMsg.value = ''
  selectedPreset.value = -1
  steps.value = generateSteps(nums)
  stepIndex.value = 0
}

function getFruitEmoji(val) {
  if (val === 1) return '🍌'
  if (val === 0) return '🍎'
  return '🛡️'
}

function getNodeKindClass(id) {
  const val = currentState.value.fruit[id]
  if (val === 1) return 'kind-banana'
  if (val === 0) return 'kind-apple'
  return 'kind-sentinel'
}

onUnmounted(() => {
  stopAuto()
})
</script>

<template>
  <div class="fb-container">
    <!-- 顶部固定布局控制栏 -->
    <div class="toolbar">
      <div class="preset-group">
        <button
          v-for="(p, idx) in presets"
          :key="idx"
          :class="['btn-sm', { active: selectedPreset === idx }]"
          @click="applyPreset(idx)"
        >
          {{ p.label }}
        </button>
        <input
          v-model="customInput"
          class="custom-input"
          placeholder="0/1 序列"
          @keyup.enter="applyCustom"
        />
        <button class="btn-sm" @click="applyCustom">加载</button>
        <span v-if="errorMsg" class="error-text">{{ errorMsg }}</span>
      </div>

      <div class="right-controls">
        <div class="step-info">
          第 <b>{{ String(stepIndex).padStart(2, '0') }}</b>/{{ String(steps.length - 1).padStart(2, '0') }} 步 · 第 <b>{{ currentState.round }}</b> 轮
        </div>
        <div class="control-group">
          <button class="btn" :disabled="stepIndex === 0" @click="prevStep">上一步</button>
          <button class="btn primary" :disabled="stepIndex === steps.length - 1" @click="nextStep">下一步</button>
          <button class="btn btn-auto" @click="toggleAuto">{{ isPlaying ? '暂停' : '自动' }}</button>
          <button class="btn" @click="reset">重置</button>
        </div>
      </div>
    </div>

    <!-- 主体区域 -->
    <div class="visual-panel">
      <div class="section-header">
        <span class="section-title">双向链表节点（0 与 N+1 为哨兵 -1）</span>
        <div class="legend">
          <span class="leg-item"><i class="dot blue"></i>current</span>
          <span class="leg-item"><i class="dot teal"></i>left</span>
          <span class="leg-item"><i class="dot purple"></i>right</span>
        </div>
      </div>

      <div class="chain-row">
        <div
          v-for="id in allIndices"
          :key="id"
          :class="[
            'node-card',
            getNodeKindClass(id),
            {
              removed: currentState.removed[id],
              active: currentState.activeId === id,
              neighborLeft: currentState.leftId === id,
              neighborRight: currentState.rightId === id,
            },
          ]"
        >
          <div class="node-idx">{{ id }}</div>
          <div class="node-val">{{ getFruitEmoji(currentState.fruit[id]) }}{{ currentState.fruit[id] }}</div>
          <div v-if="id >= 1 && id <= currentState.n" class="node-links">
            <span>L:{{ currentState.leftNode[id] }}</span>
            <span>R:{{ currentState.rightNode[id] }}</span>
          </div>
          <div v-else class="node-links">哨兵</div>
        </div>
      </div>

      <div class="queues-row">
        <div class="queue-box">
          <div class="queue-label">basket（本轮待取，i = {{ currentState.basketPtr }}）</div>
          <div class="tag-list">
            <span
              v-for="(id, idx) in currentState.basket"
              :key="'b-' + idx"
              :class="['q-tag', { done: idx + 1 < currentState.basketPtr, curr: idx + 1 === currentState.basketPtr }]"
            >
              {{ id }}
            </span>
            <span v-if="currentState.basket.length === 0" class="empty-tip">空</span>
          </div>
        </div>

        <div class="queue-box">
          <div class="queue-label">nextBasket（下轮新堆头候选）</div>
          <div class="tag-list">
            <span v-for="(id, idx) in currentState.nextBasket" :key="'nb-' + idx" class="q-tag next">
              {{ id }}
            </span>
            <span v-if="currentState.nextBasket.length === 0" class="empty-tip">空</span>
          </div>
        </div>
      </div>

      <div class="bottom-row">
        <div class="desc-box">{{ currentState.desc }}</div>
        <div class="output-box">
          <div class="queue-label">已输出果篮：</div>
          <div class="output-lines">
            <div v-for="(line, rIdx) in currentState.outputs" :key="rIdx" class="out-line">
              <span class="round-badge">第{{ rIdx + 1 }}篮</span>
              <span class="out-nums">{{ line.join(' ') }}</span>
            </div>
            <span v-if="currentState.outputs.length === 0" class="empty-tip">尚未输出</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.fb-container {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 11px;
  color: #1e293b;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 8px 10px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  text-align: left;
  user-select: none;
}

.toolbar {
  display: flex;
align-items: center;
justify-content: space-between;
gap: 6px;
padding-bottom: 6px;
border-bottom: 1px solid #e2e8f0;
height: 28px;
}
.preset-group,
.right-controls,
.control-group {
display: flex;
align-items: center;
gap: 4px;
flex-shrink: 0;
}
.custom-input {
width: 115px;
height: 22px;
padding: 0 6px;
font-size: 11px;
border: 1px solid #cbd5e1;
border-radius: 4px;
background: #fff;
}
.error-text {
color: #dc2626;
font-size: 10.5px;
margin-left: 2px;
}
.btn,
.btn-sm {
height: 22px;
padding: 0 7px;
font-size: 11px;
line-height: 20px;
border-radius: 4px;
border: 1px solid #cbd5e1;
background: #fff;
cursor: pointer;
white-space: nowrap;
flex-shrink: 0;
}
.btn-auto {
width: 44px;
text-align: center;
padding: 0;
}
.btn:disabled {
opacity: 0.4;
cursor: not-allowed;
}
.btn.primary,
.btn-sm.active {
background: #2563eb;
color: #fff;
border-color: #2563eb;
}
.step-info {
font-size: 11px;
color: #475569;
font-variant-numeric: tabular-nums;
width: 118px;
text-align: right;
margin-right: 4px;
flex-shrink: 0;
}
.visual-panel {
background: #fff;
border: 1px solid #e2e8f0;
border-radius: 6px;
padding: 7px 9px;
display: flex;
flex-direction: column;
gap: 7px;
}
.section-header {
display: flex;
justify-content: space-between;
align-items: center;
}
.section-title {
font-weight: 700;
font-size: 11.5px;
color: #334155;
}
.legend {
display: flex;
gap: 8px;
font-size: 10.5px;
color: #475569;
}
.leg-item {
display: flex;
align-items: center;
gap: 3px;
}
.dot {
width: 8px;
height: 8px;
border-radius: 2px;
display: inline-block;
}
.dot.blue { background: #2563eb; }
.dot.teal { background: #0d9488; }
.dot.purple { background: #9333ea; }
.chain-row {
display: flex;
flex-wrap: wrap;
gap: 4px;
}
.node-card {
width: 44px;
border: 1.5px solid #cbd5e1;
border-radius: 5px;
padding: 2px;
text-align: center;
background: #fff;
transition: opacity 0.2s, border-color 0.2s, box-shadow 0.2s;
}
.node-card.kind-banana {
background: #fefce8;
border-color: #facc15;
}
.node-card.kind-apple {
background: #fef2f2;
border-color: #f87171;
}
.node-card.kind-sentinel {
background: #f1f5f9;
border-color: #94a3b8;
width: 38px;
}
.node-card.removed {
opacity: 0.25;
border-style: dashed;
}
.node-card.active {
opacity: 1;
border-color: #2563eb;
box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.35);
}
.node-card.neighborLeft {
border-color: #0d9488;
box-shadow: 0 0 0 1.5px rgba(13, 148, 136, 0.3);
}
.node-card.neighborRight {
border-color: #9333ea;
box-shadow: 0 0 0 1.5px rgba(147, 51, 234, 0.3);
}
.node-idx {
font-size: 9.5px;
font-weight: 700;
color: #64748b;
line-height: 1.1;
}
.node-val {
font-size: 10.5px;
font-weight: 600;
line-height: 1.2;
}
.node-links {
display: flex;
justify-content: space-around;
font-size: 9px;
color: #475569;
border-top: 1px dashed #e2e8f0;
margin-top: 1px;
padding-top: 1px;
}
.queues-row {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 8px;
}
.queue-box,
.output-box {
background: #f8fafc;
border: 1px solid #e2e8f0;
border-radius: 5px;
padding: 4px 8px;
}
.queue-label {
font-size: 10.5px;
font-weight: 600;
color: #475569;
margin-bottom: 3px;
}
.tag-list {
display: flex;
flex-wrap: wrap;
gap: 4px;
height: 20px;
align-items: center;
overflow: hidden;
}
.q-tag {
background: #e0e7ff;
color: #1d4ed8;
font-weight: 700;
padding: 0 6px;
height: 18px;
line-height: 18px;
border-radius: 3px;
font-size: 10.5px;
}
.q-tag.curr {
background: #2563eb;
color: #fff;
}
.q-tag.done {
background: #e2e8f0;
color: #94a3b8;
text-decoration: line-through;
}
.q-tag.next {
background: #f3e8ff;
color: #7e22ce;
}
.bottom-row {
display: grid;
grid-template-columns: 1.35fr 1fr;
gap: 8px;
height: 64px;
}
.desc-box {
background: #eff6ff;
border-left: 3px solid #2563eb;
padding: 5px 8px;
border-radius: 4px;
font-size: 11px;
line-height: 1.35;
color: #1e3a8a;
height: 100%;
box-sizing: border-box;
overflow-y: auto;
}
.output-box {
height: 100%;
box-sizing: border-box;
display: flex;
flex-direction: column;
}
.output-lines {
display: flex;
flex-direction: column;
gap: 2px;
overflow-y: auto;
flex: 1;
}
.out-line {
display: flex;
align-items: center;
gap: 5px;
font-size: 10.5px;
}
.round-badge {
background: #dcfce7;
color: #15803d;
padding: 0 4px;
border-radius: 3px;
font-weight: 600;
font-size: 9.5px;
}
.out-nums {
font-family: Consolas, monospace;
font-weight: 600;
color: #0f172a;
}
.empty-tip {
color: #94a3b8;
font-size: 10.5px;
}

</style>