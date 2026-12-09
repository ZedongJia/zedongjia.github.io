<template>
  <NavBar page="publications" />
  <main id="wrapper">
    <header id="publication-overview" class="publications-header">
      <p class="eyebrow">Research / {{ firstYear }}–{{ lastYear }}</p>
      <h1>Publications <span>{{ pubs.length }}</span></h1>
      <p>Research on asset discovery, network and microservice operations, and security.</p>
    </header>
    <section id="pub" aria-label="Publication list"><Pub ref="publicationList" /></section>
    <SiteFooter />
  </main>
  <PageNavigation :items="pageSections" :prepare-navigation="prepareNavigation" />
</template>
<script setup>
import { ref } from 'vue'
import NavBar from './components/NavBar.vue'
import PageNavigation from './components/PageNavigation.vue'
import Pub from './components/Pub.vue'
import SiteFooter from './components/SiteFooter.vue'
import pubs from './data/pubs.yaml'
const firstYear = Math.min(...pubs.map(paper => paper.year))
const lastYear = Math.max(...pubs.map(paper => paper.year))
const publicationList = ref(null)
const pageSections = [
  { id: 'publication-overview', label: 'Overview', icon: 'book' },
  { id: 'pub', label: 'Search & topics', icon: 'search' },
  ...[...new Set(pubs.map(paper => paper.year))].sort((a, b) => b - a)
    .map(year => ({ id: 'pub-year-' + year, label: String(year), icon: 'calendar' })),
]
async function prepareNavigation(id) {
  await publicationList.value?.revealSection(id)
}
</script>
<style scoped>
.publications-header { margin-bottom: 20px; }
.publications-header .eyebrow { color: var(--color-accent); }
.publications-header h1 { display: flex; align-items: center; gap: 14px; margin: 10px 0 12px; font-size: 3rem; font-weight: 650; line-height: 1.2; letter-spacing: -.025em; }
.publications-header h1 > span { padding: 4px 8px; border-radius: 5px; color: var(--color-accent); background: var(--color-accent-bg); font-size: var(--text-body); font-weight: 500; letter-spacing: 0; }
.publications-header > p:last-child { max-width: 760px; color: var(--color-text-secondary); font-size: var(--text-body); line-height: 1.65; }
@media (max-width: 600px) { .publications-header h1 { font-size: 2.5rem; } }
</style>
