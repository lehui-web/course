<script setup>
import { useNav } from '@slidev/client'

const { currentPage, total } = useNav()
</script>

<template>
  <div class="custom-page-text">
    {{ currentPage }} / {{ total }}
  </div>
</template>

<style>
/* 隐藏主题自带右下角页码（包括框和文字） */
footer.absolute.bottom-1.right-1.left-0 > div.absolute.bottom-0.right-0 > span.bg-neutral-100 {
  display: none !important;
}

/* 你的纯文字页码样式（无背景/无胶囊） */
.custom-page-text {
  position: fixed;
  right: 1.5rem;
  bottom: 1rem;
  z-index: 50;
  font-size: 0.85rem;
  color: #64748b;
  background: transparent;
  border: none;
  box-shadow: none;
  pointer-events: none;
  user-select: none;
}

.dark .custom-page-text {
  color: #94a3b8;
}
</style>