
<script setup lang="ts">
withDefaults(defineProps<{
  leftTitle?: string
  rightTitle?: string
}>(), {
  leftTitle: '代码一',
  rightTitle: '代码二',
})
</script>

<template>
  <div class="code-compare">
    <section class="code-panel">
      <div class="code-title">{{ leftTitle }}</div>
      <div class="code-content">
        <slot name="left" />
      </div>
    </section>

    <section class="code-panel">
      <div class="code-title">{{ rightTitle }}</div>
      <div class="code-content">
        <slot name="right" />
      </div>
    </section>
  </div>
</template>

<style scoped>

.code-compare {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: 16px;
  width: 100%;
  min-width: 0;
  align-items: start;
}

.code-panel {
  min-width: 0;
  overflow: hidden;
  border: 1px solid #d1d5db;
  border-radius: 10px;
  background: transparent;
}

.code-title {
  padding: 8px 14px;
  font-size: 0.85em;
  font-weight: 600;
  color: #475569;
  background: rgba(148, 163, 184, 0.10);
  border-bottom: 1px solid #d1d5db;
}

.code-content {
  min-width: 0;
  overflow-x: auto;
}

.code-content :deep(pre) {
  margin: 0 !important;
  border-radius: 0 !important;
  min-width: 0;
  overflow-x: auto;
}

.code-content :deep(.slidev-code-wrapper) {
  margin: 0 !important;
}

@media (max-width: 600px) {
  .code-compare {
    grid-template-columns: 1fr;
  }
}

</style>
