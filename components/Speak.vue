<!-- components/Speak.vue -->
<script>
const ipaCache = new Map()
</script>

<script setup>
import { ref, watchEffect, useSlots } from 'vue'

const props = defineProps({
  ipa: String,        // 手动指定音标（优先级最高）
  noIpa: Boolean,     // 加 no-ipa 可隐藏音标
  text: String,       // 自定义朗读文本
  src: String,        // 本地音频路径
  lang: {
    type: String,
    default: 'en-US'
  }
})

const slots = useSlots()
const wordEl = ref(null)
const isPlaying = ref(false)
const autoIpa = ref('')

// 监听单词变化并自动查询音标（兼容 Slidev 翻页缓存）
watchEffect(async () => {
  if (props.noIpa) {
    autoIpa.value = ''
    return
  }
  if (props.ipa) {
    autoIpa.value = props.ipa
    return
  }

  // 提取插槽里的纯文本
  const slotNodes = slots.default?.() || []
  const slotText = slotNodes.map(n => (typeof n.children === 'string' ? n.children : '')).join('')
  const raw = (props.text || slotText).trim()
  const cleanWord = raw.replace(/^[^a-zA-Z]+|[^a-zA-Z]+$/g, '').toLowerCase()

  if (!cleanWord || cleanWord.includes(' ')) return

  if (ipaCache.has(cleanWord)) {
    autoIpa.value = ipaCache.get(cleanWord)
    return
  }

  try {
    // 优先使用有道词典公开接口（国内秒开）
    const res = await fetch(`https://youdao.com{encodeURIComponent(cleanWord)}`)
    const data = await res.json()
    const simpleWord = data?.simple?.word?.[0]
    // 美音用 usphone，英音用 ukphone
    const phone = props.lang === 'en-GB'
      ? (simpleWord?.ukphone || simpleWord?.usphone)
      : (simpleWord?.usphone || simpleWord?.ukphone)

    if (phone) {
      const formatted = `/${phone}/`
      ipaCache.set(cleanWord, formatted)
      autoIpa.value = formatted
    }
  } catch (e) {
    // 即使接口失败也绝不影响页面渲染
  }
})

function handleClick() {
  if (props.src) {
    const audio = new Audio(props.src)
    isPlaying.value = true
    audio.onended = () => (isPlaying.value = false)
    audio.play()
    return
  }

  const content = props.text || wordEl.value?.innerText
  if (!content) return

  window.speechSynthesis.cancel()
  const utter = new SpeechSynthesisUtterance(content)
  utter.lang = props.lang
  utter.rate = 0.9

  isPlaying.value = true
  utter.onend = () => (isPlaying.value = false)
  utter.onerror = () => (isPlaying.value = false)

  window.speechSynthesis.speak(utter)
}
</script>

<template>
  <span
    @click.stop="handleClick"
    class="cursor-pointer select-none inline-flex items-baseline gap-1.5 group"
    title="点击发音"
  >
    <!-- 单词：杏橙色 -->
    <span
      ref="wordEl"
      class="text-[#ffb86c] group-hover:text-[#ffd199] transition-colors"
      :class="{ 'text-[#ffd199]': isPlaying }"
    >
      <slot />
    </span>

    <!-- 自动查询到的音标 -->
    <span v-if="autoIpa" class="text-sm text-gray-400 font-normal">
      {{ autoIpa }}
    </span>
  </span>
</template>
