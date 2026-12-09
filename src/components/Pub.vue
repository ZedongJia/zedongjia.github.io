<template>
  <div class="pub-list">
      <div class="pub-toolbar">
        <label class="pub-search" for="publication-search">
          <Icon name="search" />
          <span class="sr-only">Search publications</span>
          <input id="publication-search" v-model.trim="searchQuery" type="search" placeholder="Search title, author, venue, or topic…" />
        </label>
        <div class="pub-filter" role="group" aria-label="Filter publications by topic">
          <button type="button" :class="{ active: !selectedTags.length }" :aria-pressed="!selectedTags.length" @click="selectedTags = []">All topics</button>
          <button v-for="tag in availableTags" :key="tag" type="button" :class="{ active: selectedTags.includes(tag) }" :aria-pressed="selectedTags.includes(tag)" @click="toggleTag(tag)">{{ tag }}</button>
        </div>
        <div class="results-line">
          <p role="status" aria-live="polite" aria-atomic="true">{{ filteredPapers.length }} {{ filteredPapers.length === 1 ? 'publication' : 'publications' }}<span v-if="hasFilters"> found</span></p>
          <button v-if="hasFilters" class="reset-button" type="button" @click="resetFilters">Clear filters <Icon name="close" /></button>
          <span v-else class="figure-hint">Click a figure to explore</span>
        </div>
      </div>
    <div v-if="filteredGroups.length" class="pub-results">
      <section v-for="group in filteredGroups" :id="'pub-year-' + group.year" :key="group.year" class="pub-year-group" :aria-label="`Publications from ${group.year}`">
        <h2 class="pub-year-title">{{ group.year }}<span>{{ group.papers.length }} {{ group.papers.length === 1 ? 'paper' : 'papers' }}</span></h2>
        <PublicationCard v-for="paper in group.papers" :key="paper.globalIndex" :paper="paper" :highlighted="highlightedIndex === paper.globalIndex" @preview="openFigure" />
      </section>
    </div>
    <div v-else class="pub-empty"><h3>No matching publications</h3><p>Try another keyword or remove a topic filter.</p><button type="button" class="reset-button" @click="resetFilters">Clear filters <Icon name="external" /></button></div>
    <dialog ref="figureDialog" class="figure-dialog" aria-labelledby="figure-title" @click="closeOnBackdrop" @close="onDialogClosed">
      <template v-if="previewPaper">
        <div class="dialog-header">
          <div><p class="eyebrow">{{ previewPaper.label }}</p><h2 id="figure-title">{{ previewPaper.title }}</h2></div>
          <button type="button" class="dialog-close" aria-label="Close figure" autofocus @click="figureDialog.close()"><Icon name="close" /></button>
        </div>
        <img class="dialog-image" :src="previewPaper.image" :alt="previewPaper.image_alt" :width="previewPaper.image_width" :height="previewPaper.image_height" />
        <div class="dialog-caption"><p>{{ previewPaper.image_caption }} · Original figure from the paper.</p><a v-if="previewPaper.paper" :href="previewPaper.paper" target="_blank" rel="noopener noreferrer">Read paper <Icon name="external" /></a></div>
      </template>
    </dialog>
  </div>
</template>

<script setup>
import { ref, computed, nextTick, onMounted, onUnmounted } from 'vue'
import PublicationCard from './PublicationCard.vue'
import Icon from './Icon.vue'
import pubs from '../data/pubs.yaml'
const searchQuery = ref('')
const selectedTags = ref([])
const sortedPapers = [...pubs].sort((a, b) => b.year - a.year).map((paper, globalIndex) => ({ ...paper, globalIndex }))
const displayTags = paper => paper.tags?.length ? paper.tags : (paper.topic ? [paper.topic] : [])
const availableTags = [...new Set(sortedPapers.flatMap(displayTags))].sort((a, b) => a.localeCompare(b))
const hasFilters = computed(() => Boolean(searchQuery.value || selectedTags.value.length))
const filteredPapers = computed(() => {
  const keyword = searchQuery.value.toLocaleLowerCase()
  return sortedPapers.filter(paper => {
    const searchable = [paper.title, paper.short_name, paper.image_caption, paper.summary, paper.venue, paper.label, paper.year, paper.research_area, paper.research_subarea, ...paper.authors, ...displayTags(paper)].filter(Boolean).join(' ').toLocaleLowerCase()
    return (!keyword || searchable.includes(keyword)) && selectedTags.value.every(tag => displayTags(paper).includes(tag))
  })
})
const filteredGroups = computed(() => {
  const groups = new Map()
  filteredPapers.value.forEach(paper => {
    if (!groups.has(paper.year)) groups.set(paper.year, { year: paper.year, papers: [] })
    groups.get(paper.year).papers.push(paper)
  })
  return [...groups.values()]
})
function toggleTag(tag) {
  selectedTags.value = selectedTags.value.includes(tag) ? selectedTags.value.filter(item => item !== tag) : [...selectedTags.value, tag]
}
function resetFilters() { searchQuery.value = ''; selectedTags.value = [] }
async function revealSection(id) {
  const match = id.match(/^pub-year-(\d{4})$/)
  if (match && sortedPapers.some(paper => paper.year === Number(match[1]))) resetFilters()
  await nextTick()
}
defineExpose({ revealSection })

const figureDialog = ref(null)
const previewPaper = ref(null)
let previewTrigger
let previousOverflow = ''
async function openFigure(paper) {
  previewTrigger = document.activeElement
  previewPaper.value = paper
  await nextTick()
  previousOverflow = document.body.style.overflow
  figureDialog.value.showModal()
  document.body.style.overflow = 'hidden'
}
function onDialogClosed() {
  document.body.style.overflow = previousOverflow
  previewPaper.value = null
  previewTrigger?.focus({ preventScroll: true })
}
function closeOnBackdrop(event) {
  if (event.target !== figureDialog.value) return
  const { left, right, top, bottom } = figureDialog.value.getBoundingClientRect()
  if (event.clientX < left || event.clientX > right || event.clientY < top || event.clientY > bottom) figureDialog.value.close()
}
const highlightedIndex = ref(-1)
let highlightTimer
async function handleHashChange() {
  const yearMatch = window.location.hash.match(/^#pub-year-(\d{4})$/)
  if (yearMatch) {
    const id = 'pub-year-' + yearMatch[1]
    await revealSection(id)
    document.getElementById(id)?.scrollIntoView({ block: 'start' })
    return
  }
  const match = window.location.hash.match(/^#pub-([a-z0-9-]+)$/)
  if (!match) return
  const target = sortedPapers.find(paper => paper.id === match[1] || (paper.legacy_index !== undefined && String(paper.legacy_index) === match[1]))
  if (!target) return
  const index = target.globalIndex
  if (!filteredPapers.value.some(paper => paper.globalIndex === index)) resetFilters()
  highlightedIndex.value = index
  await nextTick()
  document.getElementById(`pub-${target.id}`)?.scrollIntoView({ block: 'start' })
  clearTimeout(highlightTimer)
  highlightTimer = setTimeout(() => { highlightedIndex.value = -1 }, 3000)
}
onMounted(() => { window.addEventListener('hashchange', handleHashChange); handleHashChange() })
onUnmounted(() => {
  window.removeEventListener('hashchange', handleHashChange)
  clearTimeout(highlightTimer)
  if (figureDialog.value?.open) figureDialog.value.close()
})
</script>

<style scoped>
.pub-toolbar { margin-bottom: 20px; }
.pub-search { display: flex; align-items: center; gap: .75rem; width: 100%; padding: 10px 12px; border: 1px solid var(--color-border); border-radius: 5px; background: transparent; color: var(--color-text-muted); }
.pub-search > svg { width: 20px; height: 20px; flex-shrink: 0; }
.pub-search input { width: 100%; min-width: 0; padding: 0; border: 0; outline: 0; background: transparent; color: var(--color-text-primary); font-size: var(--text-sm); }
.pub-search:focus-within { border-color: var(--color-accent); outline: 2px solid var(--color-accent-border); outline-offset: 2px; }
.pub-search input::placeholder { color: var(--color-text-muted); }
.pub-filter { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 12px; }
.pub-filter button { padding: .375rem .75rem; border: 1px solid var(--color-border); border-radius: 5px; color: var(--color-text-secondary); background: transparent; font-size: var(--text-meta); line-height: 1.6; }
.pub-filter button:hover { border-color: var(--color-border-hover); color: var(--color-accent); }
.pub-filter button.active { background: var(--color-accent-bg); border-color: var(--color-accent-border); color: var(--color-accent); }
.results-line { display: flex; align-items: center; justify-content: space-between; gap: 1rem; margin-top: 12px; font-size: var(--text-meta); color: var(--color-text-muted); }
.reset-button { display: inline-flex; align-items: center; gap: 6px; padding: .25rem 0; border: 0; background: transparent; color: var(--color-accent); font-size: var(--text-meta); }
.reset-button:hover { text-decoration: underline; text-underline-offset: 3px; }
.reset-button > svg { width: 16px; height: 16px; }
.pub-results { display: flex; flex-direction: column; gap: 20px; }
.pub-year-title { display: flex; align-items: baseline; gap: .75rem; margin-bottom: 4px; font-size: 1.25rem; font-weight: 600; line-height: 1.5; }
.pub-year-title span { color: var(--color-text-muted); font-size: var(--text-meta); font-weight: 400; }
.pub-empty { padding: 4rem 1rem; border-top: 1px solid var(--color-divider); text-align: center; }
.pub-empty h3 { font-size: var(--text-body); }
.pub-empty p { margin: .75rem 0; color: var(--color-text-muted); font-size: var(--text-sm); }
.figure-dialog { width: min(1100px, calc(100vw - 48px)); max-height: calc(100dvh - 48px); margin: auto; padding: 1.5rem; border: 1px solid var(--color-border); border-radius: 8px; background: var(--color-bg-card); color: var(--color-text-primary); box-shadow: var(--shadow-card-hover); }
.figure-dialog::backdrop { background: rgba(12, 12, 24, .72); backdrop-filter: blur(4px); }
.dialog-header { display: flex; align-items: start; justify-content: space-between; gap: 1.5rem; margin-bottom: 1.5rem; }
.dialog-header .eyebrow { margin-bottom: .625rem; }
.dialog-header h2 { max-width: 850px; font-family: var(--font-sans); font-size: 1.25rem; font-weight: 600; line-height: 1.6; }
.dialog-close { display: grid; place-items: center; flex-shrink: 0; width: 40px; height: 40px; padding: 0; border: 1px solid var(--color-border); border-radius: 50%; background: var(--color-bg-primary); color: var(--color-text-secondary); font-size: 1.5rem; line-height: 1; }
.dialog-close:hover { color: var(--color-accent); border-color: var(--color-accent); }
.dialog-close > svg { width: 20px; height: 20px; }
.dialog-image { width: 100%; height: auto; max-height: 65dvh; padding: 1rem; background: white; object-fit: contain; border-radius: 4px; }
.dialog-caption { display: flex; justify-content: space-between; flex-wrap: wrap; gap: .75rem; margin-top: 1rem; font-size: var(--text-meta); color: var(--color-text-muted); }
.dialog-caption > a { display: inline-flex; align-items: center; gap: 4px; }
@media (max-width: 600px) {
  .figure-hint { display: none; }
  .figure-dialog { width: calc(100vw - 24px); max-height: calc(100dvh - 24px); padding: 1rem; }
  .dialog-header { gap: .75rem; }
  .dialog-header h2 { font-size: var(--text-body); }
  .dialog-image { padding: .5rem; }
}
</style>
