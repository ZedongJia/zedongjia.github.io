<template>
  <div class="section-heading">
    <div><p v-if="eyebrow" class="eyebrow">{{ eyebrow }}</p><h2><Icon v-if="icon" :name="icon" />{{ title }}</h2></div>
    <slot />
  </div>
</template>
<script setup>
import Icon from './Icon.vue'
defineProps({ title: { type: String, required: true }, eyebrow: { type: String, default: '' }, icon: { type: String, default: '' } })
</script>
<style scoped>
.section-heading { display: flex; align-items: end; justify-content: space-between; gap: 16px; margin-bottom: 16px; }
.eyebrow { margin-bottom: 6px; }
h2 { display: flex; align-items: center; gap: 10px; font-size: 2rem; font-weight: 600; line-height: 1.3; letter-spacing: -.015em; }
h2 > svg { width: 24px; height: 24px; color: var(--color-accent); }
@media (max-width: 600px) { .section-heading { align-items: start; flex-direction: column; gap: 10px; } h2 { font-size: 1.875rem; } }
</style>
