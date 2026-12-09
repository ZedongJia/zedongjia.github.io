<template>
  <ol class="experience-list">
    <li v-for="item in experience" :key="`${item.organization}-${item.period}`" class="experience-item">
      <p class="experience-period">{{ item.period }}<span>{{ item.type === 'internship' ? 'Internship' : 'Education' }}</span></p>
      <h3><a v-if="item.url" :href="item.url" target="_blank" rel="noopener noreferrer">{{ item.organization }}</a><template v-else>{{ item.organization }}</template></h3>
      <p class="experience-role">{{ item.role }}</p>
      <p v-if="item.team" class="experience-detail">{{ item.team }}</p>
      <p v-if="item.detail" class="experience-detail">{{ item.detail }}</p>
    </li>
  </ol>
</template>
<script setup>
import experience from '../data/experience.yaml'
</script>
<style scoped>
.experience-list { display: flex; flex-direction: column; gap: 18px; }
.experience-item { position: relative; padding-left: 1.25rem; border-left: 1px solid var(--color-border); }
.experience-item::before { content: ''; position: absolute; top: 5px; left: -3px; width: 5px; height: 5px; border-radius: 50%; background: var(--color-accent); }
.experience-period { display: flex; align-items: center; flex-wrap: wrap; gap: .5rem .75rem; color: var(--color-text-muted); font-size: var(--text-meta); }
.experience-period > span { color: var(--color-accent); }
.experience-item h3 { margin-top: 4px; font-size: var(--text-body); font-weight: 600; }
.experience-item h3 a { color: inherit; }
.experience-item h3 a:hover { color: var(--color-accent); }
.experience-role { margin-top: 4px; color: var(--color-text-secondary); font-size: var(--text-sm); }
.experience-detail { margin-top: 2px; color: var(--color-text-muted); font-size: var(--text-meta); line-height: 1.65; }
</style>
