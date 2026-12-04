vue_code_v2 = '''<script setup lang="ts">
import { ref, computed } from 'vue'

// 1. 输入数据与响应式状态
const totalCandy = ref(10) // 糖果总数（被除数）
const numPeople = ref(3)   // 人数（除数）

// 缩放大小状态 (0.6 ~ 1.4)
const scaleSize = ref(0.75)

const isAutoPlaying = ref(false) // 是否正在自动播放
const currentStep = ref(0)       // 0: 未开始, 1: 进行中, 2: 已完成

// 存储糖果分布状态：
const tableCandies = ref<number[]>([])
const persons = ref<number[][]>([])
const remainderCandies = ref<number[]>([])

// 模拟追踪步骤的游标
let currentRound = 0
let currentPersonIndex = 0

// 计算当前结果
const quotient = computed(() => Math.floor(totalCandy.value / numPeople.value))
const remainder = computed(() => totalCandy.value % numPeople.value)

// 提示文本
const stepActionText = ref('点击“下一步”或“自动播放”开始分糖果')

// 初始化与重置
function initSimulation() {
  isAutoPlaying.value = false
  currentStep.value = 0
  currentRound = 0
  currentPersonIndex = 0
  tableCandies.value = Array.from({ length: totalCandy.value }, (_, i) => i + 1)
  persons.value = Array.from({ length: numPeople.value }, () => [])
  remainderCandies.value = []
  stepActionText.value = '准备就绪，点击“下一步”开始分糖果'
}

// 单步执行函数 (核心 Step-by-Step 逻辑)
function stepNext(): boolean {
  if (currentStep.value === 0) {
    currentStep.value = 1
  }

  const count = totalCandy.value
  const people = numPeople.value
  const fullRounds = Math.floor(count / people)

  // 阶段 1: 轮流发糖给每一个人（整除部分）
  if (currentRound < fullRounds) {
    if (tableCandies.value.length > 0) {
      const candy = tableCandies.value.shift()!
      persons.value[currentPersonIndex].push(candy)
      stepActionText.value = `[分糖] 将 糖果 #${candy} 分给 第 ${currentPersonIndex + 1} 个人`

      // 递进轮次与指针
      currentPersonIndex++
      if (currentPersonIndex >= people) {
        currentPersonIndex = 0
        currentRound++
      }
      return true
    }
  }

  // 阶段 2: 剩余不够一轮的糖果移入余数区
  if (tableCandies.value.length > 0) {
    const candy = tableCandies.value.shift()!
    remainderCandies.value.push(candy)
    stepActionText.value = `[取余] 剩余糖果不足平分，将 糖果 #${candy} 放入余数区`
    return true
  }

  // 分配完毕
  currentStep.value = 2
  isAutoPlaying.value = false
  stepActionText.value = `🎉 分糖完成！每人分得 ${quotient.value} 块（取整 / ），还剩 ${remainder.value} 块（取余 % ）`
  return false
}

// 自动播放控制器
let timer: any = null
async function startAutoPlay() {
  if (isAutoPlaying.value) {
    // 暂停
    isAutoPlaying.value = false
    if (timer) clearInterval(timer)
    return
  }

  if (currentStep.value === 2) {
    initSimulation()
  }

  isAutoPlaying.value = true
  timer = setInterval(() => {
    const hasMore = stepNext()
    if (!hasMore) {
      clearInterval(timer)
    }
  }, 400)
}

// 界面缩放控制
function setScale(delta: number) {
  const newScale = Math.round((scaleSize.value + delta) * 10) / 10
  if (newScale >= 0.6 && newScale <= 1.4) {
    scaleSize.value = newScale
  }
}

// 首次加载初始化
initSimulation()
</script>

<template>
  <div class="candy-visualizer-wrapper" :style="{ transform: `scale(${scaleSize})`, transformOrigin: 'top center' }">
    <div class="candy-visualizer">
      <!-- 1. 参数控制与缩放栏 -->
      <div class="control-panel">
        <div class="input-group">
          <label>🍬 糖果总数:</label>
          <input 
            v-model.number="totalCandy" 
            type="number" 
            min="1" 
            max="30" 
            :disabled="isAutoPlaying || currentStep === 1"
            @change="initSimulation"
          />
        </div>

        <div class="input-group">
          <label>👥 人数:</label>
          <input 
            v-model.number="numPeople" 
            type="number" 
            min="1" 
            max="8" 
            :disabled="isAutoPlaying || currentStep === 1"
            @change="initSimulation"
          />
        </div>

        <!-- 单步与播放控制按钮组件 -->
        <div class="btn-group">
          <button 
            class="btn-step" 
            @click="stepNext" 
            :disabled="isAutoPlaying || currentStep === 2"
          >
            ⏭ 单步执行
          </button>
          
          <button 
            class="btn-primary" 
            @click="startAutoPlay" 
            :disabled="currentStep === 2 && !isAutoPlaying"
          >
            {{ isAutoPlaying ? '⏸ 暂停' : '▶ 自动播放' }}
          </button>

          <button 
            class="btn-secondary" 
            @click="initSimulation" 
            :disabled="isAutoPlaying"
          >
            ↺ 重置
          </button>
        </div>

        <!-- 界面大小/缩放调节栏 -->
        <div class="zoom-controls">
          <span class="zoom-label">界面大小:</span>
          <button class="btn-zoom" @click="setScale(-0.1)" :disabled="scaleSize <= 0.6">-</button>
          <span class="zoom-val">{{ Math.round(scaleSize * 100) }}%</span>
          <button class="btn-zoom" @click="setScale(0.1)" :disabled="scaleSize >= 1.4">+</button>
        </div>
      </div>

      <!-- 2. 核心说明与运算公式看板 -->
      <div class="formula-board">
        <div class="math-expr">
          <span class="num dividend">{{ totalCandy }}</span>
          <span class="op">÷</span>
          <span class="num divisor">{{ numPeople }}</span>
          <span class="op">=</span>
          <span class="num quotient-highlight">{{ quotient }}</span>
          <span class="unit">（每人分到 / 取整）</span>
          <span class="op">......</span>
          <span class="num remainder-highlight">{{ remainder }}</span>
          <span class="unit">（剩余 / 取余）</span>
        </div>
        <div class="action-status-bar">
          <span class="status-msg">{{ stepActionText }}</span>
        </div>
      </div>

      <!-- 3. 主演示画布区 -->
      <div class="canvas-area">
        <!-- 待分区 -->
        <div class="table-zone">
          <div class="zone-title">桌上的糖果 (待分配: {{ tableCandies.length }} 块)</div>
          <div class="candy-list">
            <TransitionGroup name="candy-bounce">
              <div 
                v-for="c in tableCandies" 
                :key="'table-' + c" 
                class="candy-item"
              >
                🍬
                <span class="candy-num">#{{ c }}</span>
              </div>
            </TransitionGroup>
            <div v-if="tableCandies.length === 0" class="empty-tip">桌上的糖果已拿完</div>
          </div>
        </div>

        <!-- 人员分配区（取整 / 结果） -->
        <div class="people-zone">
          <div class="zone-title">每个人分到的糖果 (取整运算符 / 的结果: 每人 {{ quotient }} 块)</div>
          <div class="people-grid">
            <div 
              v-for="(pCandies, index) in persons" 
              :key="'person-' + index" 
              class="person-card"
            >
              <div class="person-header">
                <span class="avatar">👤</span>
                <span class="name">第 {{ index + 1 }} 个人</span>
                <span class="badge">{{ pCandies.length }} 块</span>
              </div>
              <div class="person-candies">
                <TransitionGroup name="candy-bounce">
                  <div 
                    v-for="c in pCandies" 
                    :key="'p' + index + '-' + c" 
                    class="candy-item person-candy"
                  >
                    🍬
                  </div>
                </TransitionGroup>
              </div>
            </div>
          </div>
        </div>

        <!-- 剩糖区（取余 % 结果） -->
        <div class="remainder-zone">
          <div class="zone-title">剩下的糖果 (取余运算符 % 的结果: {{ remainderCandies.length }} 块)</div>
          <div class="remainder-box">
            <TransitionGroup name="candy-bounce">
              <div 
                v-for="c in remainderCandies" 
                :key="'rem-' + c" 
                class="candy-item remainder-candy"
              >
                🍬
                <span class="candy-num">#{{ c }}</span>
              </div>
            </TransitionGroup>
            <div v-if="remainderCandies.length === 0 && currentStep === 2" class="empty-tip success">
              刚好全部分完！余数为 0
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.candy-visualizer-wrapper {
  transition: transform 0.2s ease-out;
  width: 100%;
}

.candy-visualizer {
  background: #1e1e2e;
  color: #cdd6f4;
  border-radius: 12px;
  padding: 20px;
  font-family: system-ui, -apple-system, sans-serif;
  max-width: 600px;
  margin: 0 auto;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

/* 控制栏 */
.control-panel {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
  background: #181825;
  padding: 12px 16px;
  border-radius: 8px;
  border: 1px solid #313244;
}

.input-group {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.85rem;
}

.input-group input {
  width: 50px;
  background: #313244;
  border: 1px solid #45475a;
  color: #cdd6f4;
  padding: 4px;
  border-radius: 6px;
  text-align: center;
  font-size: 0.95rem;
  font-weight: bold;
}

.btn-group {
  display: flex;
  gap: 6px;
}

button {
  padding: 6px 12px;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  border: none;
  font-size: 0.85rem;
  transition: all 0.2s;
}

.btn-step {
  background: #f9e2af;
  color: #11111b;
}

.btn-step:hover:not(:disabled) {
  background: #fae3b0;
}

.btn-primary { background: #89b4fa; color: #11111b; }
.btn-primary:hover:not(:disabled) { background: #b4befe; }
.btn-secondary { background: #313244; color: #cdd6f4; }
.btn-secondary:hover:not(:disabled) { background: #45475a; }
button:disabled { opacity: 0.4; cursor: not-allowed; }

/* 缩放控制栏 */
.zoom-controls {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 6px;
  background: #252538;
  padding: 4px 8px;
  border-radius: 6px;
  border: 1px solid #313244;
}

.zoom-label {
  font-size: 0.75rem;
  color: #a6adc8;
}

.zoom-val {
  font-size: 0.8rem;
  font-weight: bold;
  color: #89b4fa;
  min-width: 38px;
  text-align: center;
}

.btn-zoom {
  background: #313244;
  color: #cdd6f4;
  width: 24px;
  height: 24px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
}

.btn-zoom:hover:not(:disabled) {
  background: #45475a;
}

/* 运算公式与动作提醒看板 */
.formula-board {
  margin-top: 14px;
  background: #252538;
  border-radius: 8px;
  padding: 12px;
  text-align: center;
  border: 1px solid #45475a;
}

.math-expr {
  font-size: 1.1rem;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  flex-wrap: wrap;
}

.num { padding: 2px 8px; border-radius: 4px; }
.dividend { background: #45475a; color: #f9e2af; }
.divisor { background: #45475a; color: #89b4fa; }
.quotient-highlight { background: #a6e3a1; color: #11111b; font-size: 1.2rem; }
.remainder-highlight { background: #f38ba8; color: #11111b; font-size: 1.2rem; }
.unit { font-size: 0.75rem; color: #a6adc8; font-weight: normal; }

.action-status-bar {
  margin-top: 8px;
  background: #181825;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 0.85rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: 1px solid #313244;
}

.status-icon { color: #89b4fa; font-weight: bold; }
.status-msg { color: #f9e2af; font-weight: 500; }

/* 画布区域 */
.canvas-area {
  margin-top: 14px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.zone-title {
  font-size: 0.8rem;
  color: #89b4fa;
  margin-bottom: 6px;
  font-weight: bold;
}

.candy-item {
  background: #313244;
  border: 1px solid #45475a;
  padding: 4px 8px;
  border-radius: 16px;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 1rem;
  box-shadow: 0 2px 6px rgba(0,0,0,0.2);
}

.candy-num { font-size: 0.65rem; color: #a6adc8; }

.table-zone {
  background: #181825;
  padding: 10px;
  border-radius: 8px;
  border: 1px dashed #45475a;
}

.candy-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  min-height: 40px;
  align-items: center;
}

.empty-tip { color: #585b70; font-size: 0.8rem; font-style: italic; }
.empty-tip.success { color: #a6e3a1; }

.people-zone {
  background: #181825;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #313244;
}

.people-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 10px;
}

.person-card {
  background: #252538;
  border-radius: 8px;
  padding: 8px;
  border: 1px solid #313244;
}

.person-header {
  display: flex;
  align-items: center;
  gap: 4px;
  border-bottom: 1px solid #313244;
  padding-bottom: 4px;
  margin-bottom: 6px;
}

.person-header .name { font-size: 0.8rem; font-weight: bold; }
.person-header .badge {
  margin-left: auto;
  background: #a6e3a1;
  color: #11111b;
  font-size: 0.7rem;
  padding: 1px 5px;
  border-radius: 8px;
  font-weight: bold;
}

.person-candies {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  min-height: 36px;
}

.person-candy {
  padding: 2px 6px;
  background: rgba(166, 227, 161, 0.15);
  border-color: #a6e3a1;
}

.remainder-zone {
  background: #181825;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #f38ba8;
}

.remainder-box {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  min-height: 36px;
  align-items: center;
}

.remainder-candy {
  background: rgba(243, 139, 168, 0.15);
  border-color: #f38ba8;
}

/* 动画过渡 */
.candy-bounce-enter-active {
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.candy-bounce-leave-active {
  transition: all 0.25s ease-in;
}
.candy-bounce-enter-from {
  opacity: 0;
  transform: translateY(-15px) scale(0.5);
}
.candy-bounce-leave-to {
  opacity: 0;
  transform: translateY(15px) scale(0.5);
}
</style>