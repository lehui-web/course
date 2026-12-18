<!-- global-top.vue -->
<template>
  <!-- 仅在满足显示条件时渲染右上角 Logo -->
  <div v-if="shouldShowLogo" class="slidev-corner-logo">
    <img src="/image/logo3.png" alt="Logo" />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $slidev } = useSlideContext()

const shouldShowLogo = computed(() => {
  const nav = $slidev.nav
  const page = nav.currentPage
  const frontmatter = nav.currentFrontmatter || {}

  // 1. 若当前页 Frontmatter 显式声明 hideLogo: true，则不显示
  if (frontmatter.hideLogo) return false

  return true
})
</script>

<style scoped>
.slidev-corner-logo {
  position: fixed;
  top: 18px;
  right: 22px;
  z-index: 40;
  pointer-events: none; /* 避免遮挡右上角工具栏或页面点击 */
}

.slidev-corner-logo img {
  height: 36px;
  width: auto;
  display: block;
}
</style>
