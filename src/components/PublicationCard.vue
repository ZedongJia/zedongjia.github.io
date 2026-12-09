<template>
  <article :id="`pub-${paper.id}`" class="pub-item" :class="{ 'pub-highlight': highlighted, 'has-figure': paper.image }">
    <span v-if="paper.legacy_index !== undefined" :id="`pub-${paper.legacy_index}`" class="pub-legacy-anchor" aria-hidden="true"></span>
    <button v-if="paper.image" class="pub-figure" type="button" :aria-label="`Enlarge figure: ${paper.title}`" aria-haspopup="dialog" @click="$emit('preview', paper)">
      <span class="figure-image"><img :src="paper.image" :alt="paper.image_alt" :width="paper.image_width" :height="paper.image_height" loading="lazy" decoding="async" /></span>
      <span class="figure-caption">{{ paper.image_caption }}<Icon name="external" /></span>
    </button>
    <div class="pub-content">
      <div class="pub-heading">
        <span class="pub-label">{{ paper.label || `${paper.venue} ${paper.year}` }}</span>
        <span v-if="paper.ccf" class="pub-rank">CCF {{ paper.ccf }}</span>
        <span v-if="paper.thcpl" class="pub-rank">THCPL {{ paper.thcpl }}</span>
      </div>
      <h3 class="pub-title"><a v-if="paper.paper" :href="paper.paper" target="_blank" rel="noopener noreferrer">{{ paper.title }}</a><template v-else>{{ paper.title }}</template></h3>
      <p v-if="paper.summary" class="pub-summary">{{ paper.summary }}</p>
      <p class="pub-authors">
        <template v-for="(author, i) in paper.authors" :key="author">
          <AuthorTooltip v-if="authorInfo(author)" :info="authorInfo(author)" :is-me="author.includes('Zedong Jia')" :name="author">{{ author }}</AuthorTooltip><strong v-else-if="author.includes('Zedong Jia')" class="author-highlight">{{ author }}</strong><span v-else>{{ author }}</span><span v-if="i < paper.authors.length - 1">, </span>
        </template>
      </p>
      <div class="pub-bottom">
        <div v-if="paper.paper || paper.code" class="pub-actions">
          <a v-if="paper.paper" :href="paper.paper" target="_blank" rel="noopener noreferrer"><Icon name="paper" />Paper<span class="sr-only">: {{ paper.title }}</span><Icon class="action-arrow" name="external" /></a>
          <a v-if="paper.code" :href="paper.code" target="_blank" rel="noopener noreferrer"><Icon name="github" />Code<span class="sr-only">: {{ paper.title }}</span><Icon class="action-arrow" name="external" /></a>
        </div>
        <span class="pub-topic">{{ paper.topic }}</span>
      </div>
    </div>
  </article>
</template>

<script setup>
import AuthorTooltip from './AuthorTooltip.vue'
import Icon from './Icon.vue'
import authors from '../data/authors.yaml'
defineProps({ paper: { type: Object, required: true }, highlighted: { type: Boolean, default: false } })
defineEmits(['preview'])
function authorInfo(author) {
  const info = authors[author.replace(/\*+$/, '').trim()]
  return info && (info.homepage || info.orcid || info.institution || info.title || info.lab || info.department) ? info : null
}
</script>

<style scoped>

.pub-item { position: relative; padding: 16px 0; border-bottom: 1px solid var(--color-divider); }
.pub-legacy-anchor { position: absolute; top: 0; left: 0; width: 1px; height: 1px; pointer-events: none; }
.pub-item.has-figure { display: grid; grid-template-columns: 208px minmax(0, 1fr); align-items: center; gap: 20px; }
.pub-item:hover { z-index: 2; }
.pub-content { min-width: 0; }
.pub-figure { display: flex; flex-direction: column; align-self: start; width: 100%; padding: 0; border: 1px solid var(--color-border); border-radius: 6px; background: var(--color-bg-card); overflow: hidden; text-align: left; transition: border-color var(--transition-fast); }
.pub-figure:hover { border-color: var(--color-accent); }
.figure-image { display: block; width: 100%; height: 126px; padding: 10px; background: white; }
.figure-image img { width: 100%; height: 100%; object-fit: contain; }
.figure-caption { display: flex; align-items: center; justify-content: space-between; gap: 8px; width: 100%; padding: 6px 10px; border-top: 1px solid var(--color-border); color: var(--color-text-muted); font-size: var(--text-meta); line-height: 1.5; }
.figure-caption > svg { width: 16px; height: 16px; color: var(--color-accent); }
.pub-heading { display: flex; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 6px; }
.pub-label { color: var(--color-accent); font-size: var(--text-meta); font-weight: 500; line-height: 1.6; }
.pub-rank { padding: 1px 4px; border: 1px solid var(--color-border); color: var(--color-text-muted); font-size: var(--text-meta); line-height: 1.6; }
.pub-title { font-size: 1.375rem; font-weight: 600; line-height: 1.45; }
.pub-title a { color: inherit; }
.pub-title a:hover { color: var(--color-accent); }
.pub-summary { margin-top: 8px; color: var(--color-text-secondary); font-size: var(--text-sm); line-height: 1.65; }
.pub-authors { margin-top: 8px; color: var(--color-text-muted); font-size: var(--text-meta); line-height: 1.65; }
.pub-authors .author-highlight { color: var(--color-text-primary); font-weight: 600; }
.pub-authors :deep(.author-link:not(.author-highlight)) { color: inherit; }
.pub-bottom { display: flex; align-items: center; flex-wrap: wrap; gap: 8px 18px; margin-top: 8px; }
.pub-actions { display: flex; gap: 16px; }
.pub-actions a { display: inline-flex; align-items: center; gap: 6px; padding-bottom: 2px; border-bottom: 1px solid var(--color-accent-border); color: var(--color-text-primary); font-size: var(--text-meta); }
.pub-actions a:hover { color: var(--color-accent); border-color: currentColor; }
.pub-actions :deep(svg) { width: 16px; height: 16px; }
.pub-actions a > .action-arrow { width: 14px; height: 14px; color: var(--color-accent); }
.pub-topic { color: var(--color-text-muted); font-size: var(--text-meta); }
.pub-highlight { outline: 2px solid var(--color-accent-border); outline-offset: 8px; background: var(--color-accent-bg); }
@media (max-width: 850px) { .pub-item.has-figure { grid-template-columns: 180px minmax(0, 1fr); gap: 18px; } }
@media (max-width: 600px) { .pub-item.has-figure { grid-template-columns: 1fr; gap: 14px; padding: 16px 0; } .figure-image { height: 160px; } }
</style>
