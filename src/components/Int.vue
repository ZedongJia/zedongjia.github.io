<template>
  <ul v-if="groupedResearch.length" class="research-list" aria-label="Research interests">
    <li v-for="group in groupedResearch" :key="group.category" class="research-group">
      <h3><Icon :name="group.icon" />{{ group.category }}</h3>
      <ul class="research-branches">
        <li v-for="branch in group.branches" :key="branch.category" class="research-branch">
          <h4>{{ branch.category }}</h4>
          <ul class="research-papers" :aria-label="branch.category + ' publications'">
            <li v-for="paper in branch.papers" :key="paper.id">
              <a :href="`/publications.html#pub-${paper.id}`" :title="paper.title"><span class="research-method">{{ paper.shortName }}</span><span class="research-venue">{{ paper.label }}</span><span class="sr-only">: {{ paper.title }}</span><Icon name="external" /></a>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</template>
<script setup>
import pubs from '../data/pubs.yaml'
import interests from '../data/interests.yaml'
import Icon from './Icon.vue'
const papersById = new Map(pubs.map(paper => [
  paper.id, { id: paper.id, title: paper.title, shortName: paper.short_name || paper.id, label: paper.label || paper.venue },
]))
const groupedResearch = interests.map(group => ({
  ...group,
  branches: group.branches.map(branch => ({
    ...branch,
    papers: branch.papers.map(id => papersById.get(id)).filter(Boolean),
  })),
}))
</script>
<style scoped>

.research-list { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); }
.research-group { padding: 0 20px; border-left: 1px solid var(--color-border); }
.research-group:first-child { padding-left: 0; border-left: 0; }
.research-group h3 { display: flex; align-items: center; gap: 8px; font-size: var(--text-body); font-weight: 600; line-height: 1.5; }
.research-group h3 > svg { width: 18px; height: 18px; color: var(--color-accent); }
.research-branches { margin: 12px 0 0 9px; }
.research-branch { position: relative; padding: 0 0 14px 16px; border-left: 1px solid var(--color-accent-border); }
.research-branch::before { position: absolute; top: 12px; left: 0; width: 11px; border-top: 1px solid var(--color-accent-border); content: ''; }
.research-branch:last-child { padding-bottom: 0; border-left-color: transparent; }
.research-branch:last-child::after { position: absolute; top: 0; left: -1px; height: 12px; border-left: 1px solid var(--color-accent-border); content: ''; }
.research-branch h4 { font-size: var(--text-sm); font-weight: 500; line-height: 1.5; }
.research-papers { display: grid; gap: 3px; margin-top: 6px; }
.research-papers a { display: grid; grid-template-columns: minmax(0, 1fr) max-content 14px; align-items: center; gap: 8px; min-width: 0; color: var(--color-text-primary); font-size: var(--text-meta); line-height: 1.7; }
.research-method { min-width: 0; font-weight: 500; overflow-wrap: anywhere; }
.research-venue { color: var(--color-text-secondary); text-align: right; white-space: nowrap; }
.research-papers a > svg { width: 14px; height: 14px; color: var(--color-accent); }
.research-papers a:hover { color: var(--color-accent); text-decoration: underline; text-underline-offset: 3px; }
@media (max-width: 900px) {
  .research-list { grid-template-columns: 1fr; }
  .research-group { padding: 14px 0; border-left: 0; border-top: 1px solid var(--color-divider); }
  .research-group:first-child { padding-top: 0; border-top: 0; }
  .research-group:last-child { padding-bottom: 0; }
  .research-branches { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0 24px; }
  .research-branch { padding-bottom: 0; }
}
@media (max-width: 600px) {
  .research-branches { display: block; }
  .research-branch { padding-bottom: 14px; }
}
</style>
