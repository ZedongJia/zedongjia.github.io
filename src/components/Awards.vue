<template>
  <ol class="awards-list">
    <li v-for="award in sortedAwards" :key="`${award.date}-${award.title}`" class="award-item">
      <time :datetime="award.date">{{ formatDate(award.date) }}</time>
      <div>
        <h3><a v-if="award.url" :href="award.url" target="_blank" rel="noopener noreferrer">{{ award.title }}</a><template v-else>{{ award.title }}</template></h3>
      </div>
    </li>
  </ol>
</template>

<script setup>
import awards from '../data/awards.yaml'

const sortedAwards = [...awards].sort((a, b) => b.date.localeCompare(a.date))

function formatDate(date) {
  const [year, month, day] = date.split('-').map(Number)
  return new Intl.DateTimeFormat('en', {
    year: 'numeric', month: 'short', ...(day ? { day: 'numeric' } : {}), timeZone: 'UTC',
  }).format(new Date(Date.UTC(year, month - 1, day || 1)))
}
</script>

<style scoped>
.award-item { display: grid; grid-template-columns: 7.25rem minmax(0, 1fr); gap: 16px; padding: 10px 0; border-top: 1px solid var(--color-divider); }
.award-item:first-child { padding-top: 0; border-top: 0; }
.award-item:first-child h3 { font-size: var(--text-body); font-weight: 600; line-height: 1.6; }
.award-item:first-child time { color: var(--color-accent); }
.award-item time { padding-top: .125rem; color: var(--color-text-muted); font-size: var(--text-meta); white-space: nowrap; }
.award-item h3 { font-size: var(--text-sm); font-weight: 500; line-height: 1.6; }
.award-item h3 a { color: inherit; }
.award-item h3 a:hover { color: var(--color-accent); }

@media (max-width: 600px) { .award-item { grid-template-columns: 1fr; gap: 2px; } }
</style>
