<script setup lang="ts">
import { ref, onMounted, onUnmounted, nextTick } from 'vue'

const data = [65, 80, 90, 5, 60]
const max = ref<number | string>('?')
const currentIndex = ref<number>(0)
const isAnimating = ref<boolean>(false)
const isFinished = ref<boolean>(false)

// DOM & Canvas 引用
const stageRef = ref<HTMLDivElement | null>(null)
const maxBlockRef = ref<HTMLDivElement | null>(null)
const canvasRef = ref<HTMLCanvasElement | null>(null)

// 替换 getElementById，使用组件内部作用域的 Element Ref 数组
const cardRefs = ref<HTMLDivElement[]>([])

let ctx: CanvasRenderingContext2D | null = null
let particles: Particle[] = []
let animId: number | null = null

class Particle {
  x: number; y: number; color: string; radius: number; vx: number; vy: number; alpha: number; decay: number
  constructor(x: number, y: number, color: string) {
    this.x = x; this.y = y; this.color = color
    this.radius = Math.random() * 3 + 1.5
    this.vx = (Math.random() - 0.5) * 10
    this.vy = (Math.random() - 0.5) * 10
    this.alpha = 1
    this.decay = Math.random() * 0.04 + 0.02
  }
  draw() {
    if (!ctx) return
    ctx.save()
    ctx.globalAlpha = this.alpha
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2)
    ctx.fillStyle = this.color
    ctx.fill()
    ctx.restore()
  }
  update() {
    this.x += this.vx; this.y += this.vy; this.alpha -= this.decay
  }
}

function createExplosion(x: number, y: number, color: string) {
  for (let i = 0; i < 25; i++) {
    particles.push(new Particle(x, y, color))
  }
  if (!animId) {
    animateParticles()
  }
}

function animateParticles() {
  if (ctx && canvasRef.value) {
    ctx.clearRect(0, 0, canvasRef.value.width, canvasRef.value.height)
    
    for (let i = particles.length - 1; i >= 0; i--) {
      const p = particles[i]
      if (p.alpha > 0) {
        p.update()
        p.draw()
      } else {
        particles.splice(i, 1)
      }
    }
  }

  if (particles.length > 0) {
    animId = requestAnimationFrame(animateParticles)
  } else {
    animId = null
  }
}

function spawnFloatText(x: number, y: number, text: string, color: string) {
  if (!stageRef.value) return
  const el = document.createElement('div')
  el.className = 'float-text'
  el.innerText = text
  el.style.color = color
  el.style.left = `${x}px`
  el.style.top = `${y}px`
  stageRef.value.appendChild(el)
  setTimeout(() => el.remove(), 700)
}

// 确保 Canvas 尺寸正确
function ensureCanvasSize() {
  if (canvasRef.value && stageRef.value) {
    const rect = stageRef.value.getBoundingClientRect()
    if (rect.width > 0 && rect.height > 0) {
      canvasRef.value.width = stageRef.value.offsetWidth
      canvasRef.value.height = stageRef.value.offsetHeight
      ctx = canvasRef.value.getContext('2d')
    }
  }
}

function startCollision() {
  if (currentIndex.value >= data.length || isAnimating.value) return
  isAnimating.value = true

  ensureCanvasSize()

  // 使用内部 ref 数组精确锁定本组件实例中的卡片 DOM
  const targetCard = cardRefs.value[currentIndex.value]
  if (!targetCard || !stageRef.value || !maxBlockRef.value) {
    isAnimating.value = false
    return
  }

  const targetVal = data[currentIndex.value]
  
  // 1. 获取准确的相对坐标（兼容 Slidev 全屏缩放和 Slide 变形）
  const cardRect = targetCard.getBoundingClientRect()
  const stageRect = stageRef.value.getBoundingClientRect()
  
  // 避开 offsetWidth 为 0 的计算安全边界
  const scale = stageRect.width / (stageRef.value.offsetWidth || 1)
  
  // 计算碰撞目标中心点
  const cardCenterX = (cardRect.left - stageRect.left) / scale + (targetCard.offsetWidth / 2)
  const cardCenterY = (cardRect.top - stageRect.top) / scale + (targetCard.offsetHeight / 2)

  const targetLeft = cardCenterX - 30
  const targetTop = cardCenterY - 30

  // 2. 飞出撞击
  maxBlockRef.value.style.left = `${targetLeft}px`
  maxBlockRef.value.style.top = `${targetTop}px`

  setTimeout(() => {
    const impactX = cardCenterX
    const impactY = cardCenterY

    stageRef.value?.classList.add('shake')
    setTimeout(() => stageRef.value?.classList.remove('shake'), 200)

    let isNewMax = false
    const currentMaxNum = typeof max.value === 'number' ? max.value : -Infinity

    if (currentIndex.value === 0 || targetVal > currentMaxNum) {
      max.value = targetVal
      isNewMax = true
    }

    if (isNewMax) {
      createExplosion(impactX, impactY, '#fbbf24')
      spawnFloatText(impactX - 25, impactY - 25, '+NEW!', '#38bdf8')
      maxBlockRef.value?.classList.add('power-up')
      setTimeout(() => maxBlockRef.value?.classList.remove('power-up'), 500)
    } else {
      createExplosion(impactX, impactY, '#ef4444')
      spawnFloatText(impactX - 20, impactY - 25, 'MISS', '#ef4444')
    }

    // 3. 归位
    setTimeout(() => {
      if (maxBlockRef.value) {
        maxBlockRef.value.style.left = '12px'
        maxBlockRef.value.style.top = '6px'
      }

      setTimeout(() => {
        currentIndex.value++
        isAnimating.value = false

        if (currentIndex.value >= data.length) {
          isFinished.value = true
        }
      }, 350)
    }, 400)
  }, 350)
}

function resetDemo() {
  max.value = '?'
  currentIndex.value = 0
  isAnimating.value = false
  isFinished.value = false
  
  particles = []
  if (animId) {
    cancelAnimationFrame(animId)
    animId = null
  }
  if (ctx && canvasRef.value) {
    ctx.clearRect(0, 0, canvasRef.value.width, canvasRef.value.height)
  }

  if (maxBlockRef.value) {
    maxBlockRef.value.style.left = '12px'
    maxBlockRef.value.style.top = '6px'
  }
}

onMounted(() => {
  nextTick(() => {
    ensureCanvasSize()
  })
})

onUnmounted(() => {
  if (animId) {
    cancelAnimationFrame(animId)
  }
})
</script>

<template>
  <div class="flex flex-col items-center justify-center my-2 select-none">
    <div ref="stageRef" class="stage">
      <canvas ref="canvasRef" class="fx-canvas"></canvas>

      <!-- 家园线 -->
      <div class="max-home">
        <!-- MAX 方块 -->
        <div ref="maxBlockRef" class="max-block">
          <span class="label">MAX</span>
          <span class="val">{{ max }}</span>
        </div>
      </div>

      <!-- 数组项列表 -->
      <div class="array-list">
        <div 
          v-for="(val, idx) in data" 
          :key="idx" 
          :ref="(el) => { if (el) cardRefs[idx] = el as HTMLDivElement }"
          class="element-card"
          :class="{ 'active-target': idx === currentIndex }"
        >
          {{ val }}
          <span class="index-tag">i={{ idx }}</span>
        </div>
      </div>
    </div>

    <!-- 控制按钮 -->
    <div class="flex gap-4 mt-4">
      <button 
        @click="startCollision" 
        :disabled="isFinished || isAnimating"
        class="btn-primary"
      >
        {{ isFinished ? '碰撞完成' : '💥 发射碰撞' }}
      </button>

      <button 
        @click="resetDemo" 
        class="btn-reset"
      >
        重置
      </button>
    </div>
  </div>
</template>

<style scoped>
.stage.shake {
  animation: shake 0.2s cubic-bezier(.36,.07,.19,.97) both;
}
@keyframes shake {
  20%, 80% { transform: translate3d(2px, 1px, 0); }
  40%, 60% { transform: translate3d(-3px, -2px, 0); }
}

.stage {
  position: relative;
  width: 520px;
  height: 220px;
  background: #0f172a;
  border: 1.5px solid #334155;
  border-radius: 14px;
  padding: 12px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(0,0,0,0.5);
}

.fx-canvas {
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100%;
  pointer-events: none;
  z-index: 50;
}

.max-home {
  height: 70px;
  position: relative;
  border-bottom: 1px dashed #334155;
}

.max-block {
  position: absolute;
  left: 12px;
  top: 6px;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #f59e0b, #d97706);
  border: 2px solid #fef08a;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #fff;
  box-shadow: 0 0 15px rgba(245, 158, 11, 0.5);
  transition: left 0.35s cubic-bezier(0.4, 0, 0.2, 1), top 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 40;
}

.max-block .label { font-size: 0.55rem; color: #fef08a; font-weight: 800; }
.max-block .val { font-size: 1.3rem; font-weight: 900; line-height: 1.1; }

.max-block.power-up {
  animation: powerUp 0.4s ease;
}
@keyframes powerUp {
  50% { filter: brightness(1.8) drop-shadow(0 0 12px #38bdf8); transform: scale(1.15); }
}

.array-list {
  display: flex;
  justify-content: space-around;
  align-items: center;
  height: 100px;
}

.element-card {
  width: 56px;
  height: 56px;
  background: #1e293b;
  border: 1.5px solid #334155;
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.1rem;
  font-weight: 800;
  color: #94a3b8;
  position: relative;
  transition: border-color 0.2s;
}

.element-card.active-target {
  border-color: #38bdf8;
}

.element-card .index-tag {
  position: absolute;
  bottom: -20px;
  font-size: 0.65rem;
  color: #64748b;
  font-family: monospace;
}

:deep(.float-text) {
  position: absolute;
  font-weight: 900;
  font-size: 0.9rem;
  pointer-events: none;
  z-index: 100;
  animation: floatUp 0.7s ease-out forwards;
}
@keyframes floatUp {
  0% { opacity: 1; transform: translateY(0) scale(0.8); }
  50% { opacity: 1; transform: translateY(-20px) scale(1.1); }
  100% { opacity: 0; transform: translateY(-35px) scale(1); }
}

.btn-primary {
  background: linear-gradient(135deg, #10b981, #059669);
  color: #fff;
  border: none;
  padding: 0.45rem 1.2rem;
  border-radius: 8px;
  font-weight: 700;
  font-size: 0.85rem;
  cursor: pointer;
  transition: all 0.2s;
}
.btn-primary:hover:not(:disabled) { opacity: 0.9; transform: translateY(-1px); }
.btn-primary:disabled { background: #334155; color: #64748b; cursor: not-allowed; }

.btn-reset {
  background: #334155;
  color: #f8fafc;
  border: none;
  padding: 0.45rem 1rem;
  border-radius: 8px;
  font-weight: 700;
  font-size: 0.85rem;
  cursor: pointer;
}
.btn-reset:hover { background: #475569; }
</style>