<template>
  <div v-if="groupedResearch.length" class="research-list">
    <div v-for="(group, i) in groupedResearch" :key="group.category" class="research-group">
      <span class="research-number" aria-hidden="true">{{ String(i + 1).padStart(2, '0') }}</span>
      <h3>{{ group.category }}</h3>
      <p>{{ group.topics.join(' · ') }}</p>
      <div class="research-papers" aria-label="Related publications">
        <a v-for="paper in group.papers" :key="paper.id" :href="`/publications.html#pub-${paper.index}`">{{ paper.label }}<Icon name="external" /></a>
      </div>
    </div>
  </div>
</template>
<script setup>
import pubs from '../data/pubs.yaml'
import interests from '../data/interests.yaml'
import Icon from './Icon.vue'
const papersById = new Map([...pubs].sort((a, b) => b.year - a.year).map((paper, index) => [
  paper.id, { id: paper.id, index, label: paper.label || paper.venue },
]))
const groupedResearch = interests.map(group => ({
  ...group,
  papers: (group.papers || []).map(id => papersById.get(id)).filter(Boolean),
}))
</script>
<style scoped>

.research-list { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); }
.research-group { padding: 0 20px; border-left: 1px solid var(--color-border); }
.research-group:first-child { padding-left: 0; border-left: 0; }
.research-number { display: block; margin-bottom: 6px; color: var(--color-accent); font-size: 9px; }
.research-group h3 { max-width: 200px; font-size: 14px; font-weight: 600; line-height: 1.5; }
.research-group > p { margin-top: 6px; color: var(--color-text-secondary); font-size: 11px; line-height: 1.8; }
.research-papers { display: flex; flex-wrap: wrap; gap: 3px 8px; margin-top: 4px; }
.research-papers a { display: inline-flex; align-items: center; gap: 3px; color: var(--color-text-primary); font-size: 10px; line-height: 1.8; }
.research-papers a > svg { width: 10px; height: 10px; color: var(--color-accent); }
.research-papers a:hover { color: var(--color-accent); text-decoration: underline; text-underline-offset: 3px; }
@media (max-width: 800px) { .research-group { padding: 0 12px; } }
@media (max-width: 600px) {
  .research-list { grid-template-columns: 1fr; }
  .research-group { display: grid; grid-template-columns: 22px minmax(0, 1fr); gap: 3px 8px; padding: 12px 0; border-left: 0; border-top: 1px solid var(--color-divider); }
  .research-group:first-child { padding-top: 0; border-top: 0; }
  .research-group:last-child { padding-bottom: 0; }
  .research-number { grid-column: 1; grid-row: 1 / span 3; margin: 2px 0 0; }
  .research-group h3, .research-group > p, .research-papers { grid-column: 2; max-width: none; margin-top: 0; }
  .research-group h3 { font-size: 13px; }
}
</style>
