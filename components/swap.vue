<template>
  <div class="animation-box">
    <!-- 代码面板 -->
    <div class="code-panel">
      <pre><code><span
        v-for="(line, index) in codeLines"
        :key="index"
        class="code-line"
        :class="{ active: activeLine === index + 1 }"
      >{{ line }}</span></code></pre>
    </div>

    <!-- 实验桌面 -->
    <div class="stage">
      <!-- 三个水杯 -->
      <div
        v-for="cup in cups"
        :key="cup.id"
        :ref="el => cupRefs[cup.id] = el"
        class="cup-actor"
        :style="{
          left: cup.leftPercent,
          transform: `translate(${cup.x}px, ${cup.y}px) rotate(${cup.rotate}deg)`
        }"
      >
        <div class="cup">
          <div
            class="water"
            :class="cup.waterColor"
            :style="{ height: cup.waterHeight + '%' }"
          ></div>
        </div>
        <div class="label">{{ cup.label }}</div>
      </div>
    </div>

    <!-- 控制按钮 -->
    <button class="control-btn" :disabled="isRunning" @click="playPhysicsAnimation">
      {{ hasRun ? '🔄 重新运行' : '⚡ 执行交换动画' }}
    </button>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

const codeLines = [
  'c = a; // 1. a 倒入空杯 c 备份',
  'a = b; // 2. b 倒入空杯 a',
  'b = c; // 3. c 备份倒入 b'
];

const isRunning = ref(false);
const hasRun = ref(false);
const activeLine = ref(0);
const cupRefs = reactive({});

const cups = reactive([
  { id: 'a', leftPercent: '12%', x: 0, y: 0, rotate: 0, waterColor: 'blue', waterHeight: 80, label: 'a (蓝)' },
  { id: 'b', leftPercent: '43%', x: 0, y: 0, rotate: 0, waterColor: 'red', waterHeight: 80, label: 'b (红)' },
  { id: 'c', leftPercent: '74%', x: 0, y: 0, rotate: 0, waterColor: '', waterHeight: 0, label: 'c (空)' }
]);

const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

function resetState() {
  activeLine.value = 0;

  Object.assign(cups[0], { x: 0, y: 0, rotate: 0, waterColor: 'blue', waterHeight: 80, label: 'a (蓝)' });
  Object.assign(cups[1], { x: 0, y: 0, rotate: 0, waterColor: 'red', waterHeight: 80, label: 'b (红)' });
  Object.assign(cups[2], { x: 0, y: 0, rotate: 0, waterColor: '', waterHeight: 0, label: 'c (空)' });
}

async function pourWater(sourceCup, targetCup, color, lineNum, finalSourceLabel, finalTargetLabel) {
  const sourceEl = cupRefs[sourceCup.id];
  const targetEl = cupRefs[targetCup.id];

  const isTargetOnRight = targetEl.offsetLeft > sourceEl.offsetLeft;
  const offsetX = isTargetOnRight
    ? (targetEl.offsetLeft - sourceEl.offsetLeft) - 34
    : (targetEl.offsetLeft - sourceEl.offsetLeft) + 34;
  const tiltAngle = isTargetOnRight ? 65 : -65;

  // 1. 移动到目标上方
  activeLine.value = lineNum;
  sourceCup.x = offsetX;
  sourceCup.y = -40;
  await sleep(750);

  // 2. 倾斜
  sourceCup.rotate = tiltAngle;
  await sleep(450);

  // 3. 液面转移
  sourceCup.waterHeight = 0;
  targetCup.waterColor = color;
  targetCup.waterHeight = 80;
  await sleep(800);

  // 4. 扶正
  sourceCup.rotate = 0;
  await sleep(550);

  // 5. 归位
  sourceCup.x = 0;
  sourceCup.y = 0;
  activeLine.value = 0;
  sourceCup.label = finalSourceLabel;
  targetCup.label = finalTargetLabel;
  await sleep(750);
}

async function playPhysicsAnimation() {
  if (isRunning.value) return;
  isRunning.value = true;
  resetState();
  await sleep(100);

  const [cupA, cupB, cupC] = cups;

  await pourWater(cupA, cupC, 'blue', 1, 'a (空)', 'c (蓝)');
  await pourWater(cupB, cupA, 'red', 2, 'b (空)', 'a (红)');
  await pourWater(cupC, cupB, 'blue', 3, 'c (空)', 'b (蓝)');

  hasRun.value = true;
  isRunning.value = false;
}
</script>

<style scoped>
.animation-box {
  background: #e3d8d8;
  border-radius: 12px;
  padding: 16px;
  width: 100%;
  max-width: 460px;
  margin: 0 auto;
  position: relative;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.1);
  text-align: center;
  box-sizing: border-box;
}

.code-panel {
  background: #1e1e1e;
  padding: 10px 12px;
  border-radius: 6px;
  text-align: left;
  margin-bottom: 16px;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.5);
}

.code-panel pre {
  margin: 0;
  width: 100%;
}

.code-panel code {
  font-family: 'Fira Code', Consolas, monospace;
  font-size: 13px;
  line-height: 1.5;
}

.code-line {
  display: block;
  padding: 1px 8px;
  color: #777;
  border-left: 3px solid transparent;
  transition: all 0.3s ease;
}

.code-line.active {
  color: #fff;
  background: #2d2d2d;
  border-left-color: #f1c40f;
}

.stage {
  position: relative;
  width: 100%;
  height: 180px;
  border-bottom: 3px solid #444;
  margin-bottom: 14px;
}

.cup-actor {
  position: absolute;
  bottom: 8px;
  width: 52px;
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: transform 0.75s cubic-bezier(0.4, 0, 0.2, 1);
  transform-origin: 50% 15%;
  z-index: 5;
}

.cup {
  width: 44px;
  height: 68px;
  border: 3px solid #fff;
  border-top: none;
  border-radius: 0 0 8px 8px;
  display: flex;
  align-items: flex-end;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.25);
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.08);
}

.water {
  width: 100%;
  transition: height 0.75s ease;
}

.water.blue {
  background: #3498db;
}

.water.red {
  background: #e74c3c;
}

.label {
  margin-top: 5px;
  font-size: 12px;
  color: #555;
  font-weight: bold;
  white-space: nowrap;
}

.control-btn {
  background: #238636;
  color: white;
  border: none;
  padding: 8px 20px;
  font-size: 14px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.2s;
}

.control-btn:hover:not(:disabled) {
  background: #2ea043;
}

.control-btn:disabled {
  background: #666;
  cursor: not-allowed;
}
</style>
