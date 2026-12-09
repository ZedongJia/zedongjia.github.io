<template>
  <div>
    <ol id="milestone-list" class="event-list">
      <li v-for="event in visibleEvents" :key="`${event.date}-${event.title}`" class="event-item">
        <time class="event-date" :datetime="event.date">{{ formatDate(event.date) }}</time>
        <div class="event-content">
          <span class="event-type">{{ formatType(event.type) }}</span>
          <a v-if="eventHref(event)" :href="eventHref(event)" :target="event.url ? '_blank' : undefined" :rel="event.url ? 'noopener noreferrer' : undefined">{{ event.title }}</a>
          <span v-else>{{ event.title }}</span>
        </div>
      </li>
    </ol>
    <button v-if="sortedEvents.length > initialCount" class="events-toggle" type="button" :aria-expanded="expanded" aria-controls="milestone-list" @click="expanded = !expanded">{{ expanded ? 'Show recent updates' : 'View all milestones' }} <span aria-hidden="true">{{ expanded ? '−' : '+' }}</span></button>
  </div>
</template>
<script setup>
import { computed, ref } from 'vue'
import events from '../data/events.yaml'
import pubs from '../data/pubs.yaml'
const initialCount = 4
const expanded = ref(false)
const sortedEvents = [...events].sort((a, b) => b.date.localeCompare(a.date))
const visibleEvents = computed(() => expanded.value ? sortedEvents : sortedEvents.slice(0, initialCount))
function eventHref(event) {
  if (event.url) return event.url
  if (event.type !== 'publication') return ''
  const paper = event.publication_id
    ? pubs.find(paper => paper.id === event.publication_id)
    : pubs.find(paper => event.title.startsWith(paper.title))
  return paper ? `/publications.html#pub-${paper.id}` : ''
}
function formatDate(date) {
  const [year, month, day] = date.split('-').map(Number)
  return new Intl.DateTimeFormat('en', {
    year: 'numeric', month: 'short', ...(day ? { day: 'numeric' } : {}), timeZone: 'UTC',
  }).format(new Date(Date.UTC(year, month - 1, day || 1)))
}
function formatType(type) {
  return { publication: 'Paper', talk: 'Talk', news: 'News', project: 'Project', research: 'Research', service: 'Service' }[type] || 'Event'
}
</script>
<style scoped>
.event-list { display: flex; flex-direction: column; gap: 14px; }
.event-item { display: grid; grid-template-columns: 6rem minmax(0, 1fr); gap: 12px; }
.event-date { padding-top: .125rem; color: var(--color-text-muted); font-size: var(--text-meta); white-space: nowrap; }
.event-content { min-width: 0; color: var(--color-text-secondary); font-size: var(--text-sm); line-height: 1.65; }
.event-type { display: block; margin-bottom: 2px; color: var(--color-accent); font-size: var(--text-meta); font-weight: 600; letter-spacing: .06em; text-transform: uppercase; }
.event-content a { color: inherit; }
.event-content a:hover { color: var(--color-accent); }
.events-toggle { display: inline-flex; align-items: center; gap: .75rem; margin-top: 14px; padding: .375rem 0; border: 0; background: transparent; color: var(--color-accent); font-size: var(--text-meta); }
.events-toggle:hover { text-decoration: underline; text-underline-offset: 3px; }
@media (max-width: 600px) {
  .event-item { grid-template-columns: max-content minmax(0, 1fr); gap: 4px 12px; }
  .event-date { grid-column: 1; grid-row: 1; padding-top: 0; }
  .event-content { display: contents; }
  .event-type { grid-column: 2; grid-row: 1; align-self: center; margin-bottom: 0; }
  .event-content > a, .event-content > span:not(.event-type) { grid-column: 1 / -1; grid-row: 2; }
}
</style>
