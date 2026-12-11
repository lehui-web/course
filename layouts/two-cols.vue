<!--
  Usage:

```md
---
layout: two-cols
---

# Left

This shows on the left

::right::

# Right

This shows on the right
```

-->

<script setup lang="ts">
const props = defineProps({
  class: {
    type: String,
  },
  layoutClass: {
    type: String,
  },
})
</script>

<template>
  <div class="slidev-layout two-columns w-full h-full grid grid-cols-2" :class="props.layoutClass">
    <div class="col-left" :class="props.class">
      <slot />
      <slot name="left" />
    </div>
    <div class="col-right" :class="props.class">
      <slot name="right" />
    </div>
  </div>
</template>

<style scoped>
/* 精确设置两列之间的水平距离为 30px，且严格居中平分 */
.two-columns {
  column-gap: 30px;
}

.col-left,
.col-right {
  min-width: 0;
}

/* 统一压缩左右两列内部的段间距 */
.col-left :deep(p),
.col-right :deep(p) {
  margin-top: 0.25rem;
  margin-bottom: 0.25rem;
}

.col-left :deep(ul),
.col-left :deep(ol),
.col-right :deep(ul),
.col-right :deep(ol) {
  margin-top: 0.25rem;
  margin-bottom: 0.35rem;
}

.col-left :deep(li),
.col-right :deep(li) {
  margin-top: 0.1rem;
  margin-bottom: 0.1rem;
}

.col-left :deep(h1),
.col-left :deep(h2),
.col-left :deep(h3),
.col-right :deep(h1),
.col-right :deep(h2),
.col-right :deep(h3) {
  margin-top: 0.4rem;
  margin-bottom: 0.3rem;
}

/* 消除首尾元素多余的上下外边距 */
.col-left :deep(> :first-child),
.col-right :deep(> :first-child) {
  margin-top: 0;
}

.col-left :deep(> :last-child),
.col-right :deep(> :last-child) {
  margin-bottom: 0;
}
</style>
