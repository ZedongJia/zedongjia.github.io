<template>
  <a class="skip-link" href="#wrapper">Skip to content</a>
  <header id="top" class="site-header">
    <nav class="navbar-inner" aria-label="Pages">
      <a class="navbar-brand" href="/">{{ profile.name }}<span aria-hidden="true">.</span></a>
      <div class="navbar-links">
        <a href="/" :aria-current="page === 'home' ? 'page' : undefined"><Icon name="home" />Home</a>
        <a href="/publications.html" :aria-current="page === 'publications' ? 'page' : undefined"><Icon name="book" />Publications</a>
      </div>
    </nav>
  </header>
</template>
<script setup>
import profile from '../data/profile.yaml'
import Icon from './Icon.vue'
defineProps({ page: { type: String, default: 'home' } })
</script>
<style scoped>
.site-header { border-bottom: 1px solid var(--color-divider); }
.navbar-inner { display: flex; align-items: center; justify-content: space-between; gap: 20px; width: min(100%, var(--max-width)); margin: 0 auto; padding: 16px var(--space-page); }
.navbar-brand { color: var(--color-text-primary); font-size: 1.375rem; font-weight: 650; letter-spacing: -.02em; white-space: nowrap; }
.navbar-brand > span { margin-left: 3px; color: var(--color-accent); }
.navbar-links { display: flex; align-items: center; gap: 8px; }
.navbar-links > a { display: inline-flex; align-items: center; gap: 7px; padding: 7px 11px; border-radius: 6px; color: var(--color-text-secondary); font-size: var(--text-sm); }
.navbar-links > a > svg { width: 16px; height: 16px; }
.navbar-links > a:hover { color: var(--color-accent); background: var(--color-accent-bg); }
.navbar-links > a[aria-current] { color: var(--color-accent); background: var(--color-accent-bg); font-weight: 500; }
@media (max-width: 600px) {
  .navbar-inner { padding-top: 14px; padding-bottom: 14px; }
  .navbar-brand { font-size: 1.25rem; }
  .navbar-inner { flex-wrap: wrap; gap: 8px 10px; }
  .navbar-links { gap: 2px; margin-left: auto; }
  .navbar-links > a { gap: 5px; padding: 6px 8px; font-size: var(--text-meta); }
}
</style>
