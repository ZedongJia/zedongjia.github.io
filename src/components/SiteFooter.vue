<template>
  <footer class="site-footer">
    <div v-if="profile.email"><p class="eyebrow">Get in touch</p><a :href="`mailto:${profile.email}`"><Icon name="mail" /><span>{{ profile.email }}</span><Icon name="external" /></a></div>
    <p>© {{ year }} {{ profile.name }}<span v-if="lastUpdated"> · Updated {{ lastUpdated }}</span></p>
  </footer>
</template>
<script setup>
import profile from '../data/profile.yaml'
import Icon from './Icon.vue'
const year = new Date().getFullYear()
const lastUpdated = __LAST_UPDATED__
</script>
<style scoped>
.site-footer { display: flex; align-items: end; justify-content: space-between; flex-wrap: wrap; gap: 14px; margin-top: var(--space-section); padding: 18px 0 22px; border-top: 1px solid var(--color-divider); }
.eyebrow { margin-bottom: 6px; }
.site-footer > div { min-width: 0; max-width: 100%; }
.site-footer > div > a { display: inline-flex; align-items: center; gap: 8px; max-width: 100%; font-size: 1.25rem; }
.site-footer > div > a > span { min-width: 0; overflow-wrap: anywhere; }
.site-footer > div > a > svg { width: 18px; height: 18px; }
.site-footer > p { color: var(--color-text-muted); font-size: var(--text-meta); }
@media (max-width: 600px) { .site-footer { align-items: start; flex-direction: column; } .site-footer > div > a { font-size: var(--text-sm); } }
</style>
