<script setup lang="ts">
import { ref, computed, watch } from 'vue'

// 1. 界面缩放控制 (默认 100%)
const scaleSize = ref(1.0)
function setScale(delta: number) {
  const newScale = Math.round((scaleSize.value + delta) * 10) / 10
  if (newScale >= 0.6 && newScale <= 1.4) {
    scaleSize.value = newScale
  }
}

// 2. 可编辑的 for 循环三要素（头部、条件、尾部）
const initExpr = ref('int i = 0')       // 循环初始化
const conditionExpr = ref('i < 3')      // 循环条件
const updateExpr = ref('i++')           // 循环迭代尾部

// 3. 执行与自动播放状态
const currentStepIndex = ref(0)
const isAutoPlaying = ref(false)
const evalErrorMsg = ref('')
let timer: ReturnType<typeof setInterval> | null = null

// 解析初始化变量名与初始数字
function parseInitVar(): { varName: string; initialVal: number } {
  const match = initExpr.value.match(/(?:int|let|var)?\s*([a-zA-Z_$][a-zA-Z0-9_$]*)\s*=\s*(-?\d+)/)
  if (match) {
    return { varName: match[1], initialVal: parseInt(match[2], 10) }
  }
  return { varName: 'i', initialVal: 0 }
}

// 4. 步骤数据结构定义
interface Step {
  loopIndex: number
  phase: '头部（初始化）' | '判断部分' | '循环主体' | '结尾部分（更新）' | '判断部分（终止）'
  codeLine: number
  description: string
  vars: { i: number; condition: string }
}

// 动态生成单步轨迹 (基于用户输入的 initExpr, conditionExpr, updateExpr)
const steps = computed<Step[]>(() => {
  const generatedSteps: Step[] = []
  const { varName, initialVal } = parseInitVar()
  let currentVal = initialVal
  let loopCount = 1

  // 第一步：头部初始化
  generatedSteps.push({
    loopIndex: loopCount,
    phase: '头部（初始化）',
    codeLine: 1,
    description: `第 1 轮循环 - 执行头部：执行 ${initExpr.value}，在内存中创建变量 ${varName} 并赋值为 ${currentVal}。`,
    vars: { i: currentVal, condition: '未判断' }
  })

  // 防止死循环的安全保护机制
  const MAX_LOOPS = 50

  while (loopCount <= MAX_LOOPS) {
    // 评估条件表达式
    let isCondTrue = false
    try {
      const sanitizedCond = conditionExpr.value.replace(new RegExp(`\\b${varName}\\b`, 'g'), currentVal.toString())
      isCondTrue = Boolean(new Function(`return (${sanitizedCond});`)())
    } catch (e: any) {
      evalErrorMsg.value = `条件语法错误: ${e.message}`
      break
    }

    const condStr = `${conditionExpr.value} (${currentVal} 符合？)`

    if (!isCondTrue) {
      // 条件不成立，加入终止步骤并退出
      generatedSteps.push({
        loopIndex: loopCount,
        phase: '判断部分（终止）',
        codeLine: 1,
        description: `第 ${loopCount} 轮循环 - 条件判断：${conditionExpr.value} 结果为 false！循环终止。`,
        vars: { i: currentVal, condition: `${condStr} (false)` }
      })
      break
    }

    // 条件成立，添加判断节点
    generatedSteps.push({
      loopIndex: loopCount,
      phase: '判断部分',
      codeLine: 1,
      description: `第 ${loopCount} 轮循环 - 条件判断：${conditionExpr.value} 结果为 true，进入循环主体。`,
      vars: { i: currentVal, condition: `${condStr} (true)` }
    })

    // 执行循环主体
    generatedSteps.push({
      loopIndex: loopCount,
      phase: '循环主体',
      codeLine: 2,
      description: `第 ${loopCount} 轮循环 - 执行主体：执行 cout << ${varName} << endl;，控制台输出 ${currentVal}。`,
      vars: { i: currentVal, condition: 'true' }
    })

    // 计算尾部更新后的值
    let nextVal = currentVal
    if (updateExpr.value.includes('++')) {
      nextVal = currentVal + 1
    } else if (updateExpr.value.includes('--')) {
      nextVal = currentVal - 1
    } else {
      const addMatch = updateExpr.value.match(/\+=\s*(-?\d+)/)
      const subMatch = updateExpr.value.match(/-=\s*(-?\d+)/)
      if (addMatch) nextVal = currentVal + parseInt(addMatch[1], 10)
      else if (subMatch) nextVal = currentVal - parseInt(subMatch[1], 10)
      else nextVal = currentVal + 1
    }

    // 执行结尾更新
    generatedSteps.push({
      loopIndex: loopCount,
      phase: '结尾部分（更新）',
      codeLine: 1,
      description: `第 ${loopCount} 轮循环 - 结尾更新：执行 ${updateExpr.value}，变量 ${varName} 的值更新为 ${nextVal}。`,
      vars: { i: nextVal, condition: '已更新' }
    })

    currentVal = nextVal
    loopCount++
  }

  return generatedSteps
})

const currentStep = computed(() => {
  if (steps.value.length === 0) return null
  const idx = Math.min(currentStepIndex.value, steps.value.length - 1)
  return steps.value[idx]
})

// 5. 交互控制方法
function nextStep() {
  if (currentStepIndex.value < steps.value.length - 1) {
    currentStepIndex.value++
  } else {
    stopAutoPlay()
  }
}

function prevStep() {
  if (currentStepIndex.value > 0) currentStepIndex.value--
}

function reset() {
  stopAutoPlay()
  currentStepIndex.value = 0
  evalErrorMsg.value = ''
}

function stopAutoPlay() {
  isAutoPlaying.value = false
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

function toggleAutoPlay() {
  if (isAutoPlaying.value) {
    stopAutoPlay()
  } else {
    if (currentStepIndex.value >= steps.value.length - 1) {
      currentStepIndex.value = 0
    }
    isAutoPlaying.value = true
    timer = setInterval(() => {
      if (currentStepIndex.value < steps.value.length - 1) {
        currentStepIndex.value++
      } else {
        stopAutoPlay()
      }
    }, 800)
  }
}

// 表达式修改时重置动画
watch([initExpr, conditionExpr, updateExpr], () => {
  reset()
})

// 6. 控制台输出日志追踪
const consoleLogs = computed(() => {
  const logs: string[] = []
  if (!steps.value.length) return logs
  for (let idx = 0; idx <= currentStepIndex.value && idx < steps.value.length; idx++) {
    if (steps.value[idx].phase === '循环主体') {
      logs.push(`> ${steps.value[idx].vars.i}`)
    }
  }
  return logs
})
</script>

<template>
  <div 
    class="for-loop-visualizer-wrapper" 
    :style="{ transform: `scale(${scaleSize})`, transformOrigin: 'top center' }"
  >
    <div class="for-loop-container" v-if="currentStep">
      <!-- 头部控制栏 -->
      <div class="control-header">
        <div class="step-info">
          <span class="badge">第 {{ currentStep.loopIndex }} 轮循环</span>
          <span class="phase-tag">{{ currentStep.phase }}</span>
        </div>

        <div class="button-group">
          <button @click="prevStep" :disabled="currentStepIndex === 0 || isAutoPlaying">上一步</button>
          <button @click="nextStep" :disabled="currentStepIndex >= steps.length - 1 || isAutoPlaying" class="btn-primary">下一步</button>
          <button @click="toggleAutoPlay" class="btn-accent">
            {{ isAutoPlaying ? '⏸ 暂停' : '▶ 自动播放' }}
          </button>
          <button @click="reset" :disabled="isAutoPlaying">重置</button>
        </div>

        <!-- 缩放控制栏 -->
        <div class="zoom-controls">
          <span class="zoom-label">界面大小:</span>
          <button class="btn-zoom" @click="setScale(-0.1)" :disabled="scaleSize <= 0.6">-</button>
          <span class="zoom-val">{{ Math.round(scaleSize * 100) }}%</span>
          <button class="btn-zoom" @click="setScale(0.1)" :disabled="scaleSize >= 1.4">+</button>
        </div>
      </div>

      <!-- 代码与状态看板 -->
      <div class="main-content">
        <!-- C++ 代码块 & 可编辑输入框 -->
        <div class="code-panel">
          <div class="panel-title">C++ 源码（点击表达式可直接修改）</div>
          <div class="editable-code-block">
            <div class="code-line" :class="{ highlight: currentStep.codeLine === 1 }">
              <span class="kw">for</span> <span class="sym">(</span>
              
              <!-- 1. 初始化输入框 -->
              <input 
                v-model="initExpr" 
                class="code-input init-input"
                :class="{ active: currentStep.phase.includes('头部') }"
                placeholder="int i = 0"
                :disabled="isAutoPlaying"
              />
              <span class="sym">;</span>

              <!-- 2. 判断条件输入框 -->
              <input 
                v-model="conditionExpr" 
                class="code-input cond-input"
                :class="{ active: currentStep.phase.includes('判断') }"
                placeholder="i < 3"
                :disabled="isAutoPlaying"
              />
              <span class="sym">;</span>

              <!-- 3. 结尾更新输入框 -->
              <input 
                v-model="updateExpr" 
                class="code-input update-input"
                :class="{ active: currentStep.phase.includes('结尾') }"
                placeholder="i++"
                :disabled="isAutoPlaying"
              />

              <span class="sym">) {</span>
            </div>

            <div class="code-line" :class="{ active: currentStep.codeLine === 2 }">
              <span class="indent">&nbsp;&nbsp;</span>
              <span class="func">cout</span> <span class="sym">&lt;&lt;</span> <span class="var">i</span> <span class="sym">&lt;&lt;</span> <span class="func">endl</span><span class="sym">;</span>
            </div>

            <div class="code-line">
              <span class="sym">}</span>
            </div>
          </div>
          <div v-if="evalErrorMsg" class="error-msg">⚠️ {{ evalErrorMsg }}</div>
        </div>

        <!-- 运行时变量与控制台展示 -->
        <div class="status-panel">
          <div class="panel-title">运行状态 & 内存</div>
          <div class="memory-card">
            <div class="mem-item">
              <span class="label">变量 i:</span>
              <span class="value">{{ currentStep.vars.i }}</span>
            </div>
            <div class="mem-item">
              <span class="label">条件判断:</span>
              <span class="value" :class="{ danger: currentStep.vars.condition.includes('false') }">
                {{ currentStep.vars.condition }}
              </span>
            </div>
          </div>

          <div class="desc-card">
            <div class="desc-title">当前执行说明</div>
            <p>{{ currentStep.description }}</p>
          </div>

          <div class="console-card">
            <div class="desc-title">控制台输出</div>
            <div class="console-box">
              <div v-if="consoleLogs.length === 0" class="placeholder">无输出</div>
              <div v-for="(log, i) in consoleLogs" :key="i" class="log-line">{{ log }}</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 底部四个阶段对应的高亮指示器 -->
      <div class="flow-chart">
        <div class="flow-node" :class="{ active: currentStep.phase.includes('头部') }">1. 头部</div>
        <div class="arrow">➔</div>
        <div class="flow-node" :class="{ active: currentStep.phase.includes('判断') }">2. 判断部分</div>
        <div class="arrow">➔</div>
        <div class="flow-node" :class="{ active: currentStep.phase.includes('循环主体') }">3. 循环主体</div>
        <div class="arrow">➔</div>
        <div class="flow-node" :class="{ active: currentStep.phase.includes('结尾') }">4. 结尾部分</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.for-loop-visualizer-wrapper {
  transition: transform 0.2s ease-out;
  width: 100%;
}

.for-loop-container {
  background: #1e1e2e;
  color: #cdd6f4;
  border-radius: 12px;
  padding: 16px;
  font-family: 'Fira Code', monospace, sans-serif;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  max-width: 880px;
  margin: 0 auto;
}

.control-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid #313244;
  flex-wrap: wrap;
  gap: 8px;
}

.step-info { display: flex; gap: 8px; align-items: center; }
.badge { background: #89b4fa; color: #11111b; font-weight: bold; padding: 4px 8px; border-radius: 4px; font-size: 0.85rem; }
.phase-tag { background: #313244; color: #a6adc8; padding: 4px 8px; border-radius: 4px; font-size: 0.85rem; }

.button-group { display: flex; gap: 6px; }
button { background: #313244; color: #cdd6f4; border: 1px solid #45475a; padding: 4px 10px; border-radius: 4px; cursor: pointer; font-size: 0.85rem; }
button:hover:not(:disabled) { background: #45475a; }
button:disabled { opacity: 0.4; cursor: not-allowed; }
.btn-primary { background: #89b4fa; color: #11111b; font-weight: bold; border: none; }
.btn-accent { background: #f9e2af; color: #11111b; font-weight: bold; border: none; }

.zoom-controls {
  display: flex;
  align-items: center;
  gap: 4px;
  background: #181825;
  padding: 2px 8px;
  border-radius: 6px;
  border: 1px solid #313244;
}

.zoom-label { font-size: 0.75rem; color: #a6adc8; }
.zoom-val { font-size: 0.8rem; font-weight: bold; color: #89b4fa; min-width: 36px; text-align: center; }
.btn-zoom {
  background: #313244; color: #cdd6f4; width: 22px; height: 22px;
  padding: 0; display: flex; align-items: center; justify-content: center; border-radius: 4px; border: none; cursor: pointer;
}

.main-content { display: flex; gap: 12px; }
.code-panel, .status-panel { flex: 1; background: #181825; border-radius: 8px; padding: 12px; border: 1px solid #313244; }
.panel-title { font-size: 0.75rem; text-transform: uppercase; color: #6c7086; margin-bottom: 8px; }

/* 可编辑代码框样式 */
.editable-code-block {
  background: #11111b;
  padding: 12px 8px;
  border-radius: 6px;
  font-size: 0.9rem;
  line-height: 2;
}

.code-line {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-wrap: wrap;
}

.kw { color: #cba6f7; font-weight: bold; }
.sym { color: #f9e2af; font-weight: bold; }
.func { color: #74c7ec; }
.var { color: #fab387; font-weight: bold; }

.code-input {
  background: #181825;
  border: 1px solid #45475a;
  color: #a6e3a1;
  padding: 2px 6px;
  border-radius: 4px;
  font-family: inherit;
  font-size: 0.85rem;
  font-weight: bold;
  transition: all 0.2s;
}

.init-input { width: 95px; color: #f9e2af; }
.cond-input { width: 65px; color: #89b4fa; }
.update-input { width: 55px; color: #f38ba8; }

.code-input.active {
  background: #313244;
  border-color: #f9e2af;
  box-shadow: 0 0 6px rgba(249, 226, 175, 0.4);
}

.error-msg {
  color: #f38ba8;
  font-size: 0.8rem;
  margin-top: 6px;
}

.memory-card { display: flex; gap: 8px; margin-bottom: 8px; }
.mem-item { flex: 1; background: #313244; padding: 6px 10px; border-radius: 4px; display: flex; justify-content: space-between; font-size: 0.85rem; }
.value { color: #a6e3a1; font-weight: bold; }
.value.danger { color: #f38ba8; }

.desc-card { background: #313244; padding: 8px 10px; border-radius: 4px; margin-bottom: 8px; font-size: 0.85rem; }
.desc-title { font-size: 0.75rem; color: #89b4fa; margin-bottom: 4px; }
.desc-card p { margin: 0; }

.console-box { background: #11111b; border-radius: 4px; padding: 6px; min-height: 50px; font-size: 0.85rem; }
.placeholder { color: #585b70; font-style: italic; }
.log-line { color: #a6e3a1; }

.flow-chart { display: flex; align-items: center; justify-content: space-between; margin-top: 12px; padding-top: 8px; border-top: 1px solid #313244; }
.flow-node { background: #313244; padding: 4px 10px; border-radius: 4px; font-size: 0.8rem; color: #a6adc8; transition: all 0.3s; }
.flow-node.active { background: #f9e2af; color: #11111b; font-weight: bold; transform: scale(1.05); }
.arrow { color: #585b70; font-size: 0.8rem; }
</style>