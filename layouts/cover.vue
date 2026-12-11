<script setup lang="js">
import { computed } from 'vue'

const props = defineProps({
  background: {
    default: '',
  },
  color: {
    default: 'white',
  },
})

const colorscheme = computed(() => {
  return `neversink-${props.color}-scheme`
})

const bgStyle = computed(() => {
  if (!props.background) return {}
  const url = props.background.startsWith('http') || props.background.startsWith('/') || props.background.startsWith('.')
    ? props.background
    : `/${props.background}`
  return {
    backgroundImage: `url('${url}')`,
    backgroundSize: 'cover',
    backgroundPosition: 'center',
    backgroundRepeat: 'no-repeat',
  }
})
</script>

<template>
  <div
    class="slidev-layout cover h-full slidecolor relative overflow-hidden"
    :class="[colorscheme, { 'has-bg': !!background }]"
    :style="bgStyle"
  >
    <div v-if="background" class="cover-scrim" />
    <div class="myauto w-full cover-content">
      <slot />
    </div>
    <div class="note absolute bottom-3 cover-content">
      <slot name="note" />
    </div>
  </div>
</template>

<style>
/* cover slide type */

.slidev-layout.cover {
  font-family: var(--neversink-main-font);
  font-weight: 300;
  margin-bottom: 0px;
}

.slidev-layout.cover.has-bg .cover-scrim {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  z-index: 1;
  pointer-events: none;
}

.slidev-layout.cover.has-bg .cover-content {
  position: relative;
  z-index: 2;
  color: #ffffff;
}

.slidev-layout.cover p {
  letter-spacing: 0.05em;
  font-size: 0.85em;
  line-height: 1.4em;
}

.slidev-layout.cover strong {
  font-weight: 500;
}

.slidev-layout.cover .note {
  font-weight: 300;
  font-size: 0.9rem;
  margin-right: 200px;
}

.slidev-layout.cover h1 {
  font-family: var(--neversink-title-font);
  font-weight: 500;
  font-size: 3em;
  line-height: normal;
  margin-bottom: 0.9rem;
  margin-top: 40px;
}

.slidev-layout.cover h2 {
  font-family: var(--neversink-title-font);
  font-weight: 500;
  font-size: 2.5em;
  line-height: normal;
  margin-bottom: 0.9rem;
  margin-top: 40px;
}

.slidev-layout.cover h3 {
  font-family: var(--neversink-title-font);
  font-weight: 500;
  font-size: 1.9em;
  line-height: normal;
  margin-bottom: 0.9rem;
  margin-top: 40px;
}

.slidev-layout.cover h1 + p,
.slidev-layout.cover h2 + p,
.slidev-layout.cover h3 + p {
  padding: 0;
  margin: 0;
  opacity: 1;
}

/* this is specific to this instance */
.slidev-layout.cover h1,
.slidev-layout.cover h2,
.slidev-layout.cover h3 {
  padding-bottom: 0.3em;
  border-bottom: none;
}
</style>