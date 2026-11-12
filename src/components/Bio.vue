<template>
  <div class="hero">
    <div class="hero-content">
      <p class="hero-role">{{ profile.title }} <span>· Tsinghua University</span></p>
      <h1 class="hero-name">{{ profile.given_name }} {{ profile.family_name }}</h1>
      <p class="hero-bio">{{ profile.bio }}</p>
      <div class="hero-details">
        <p v-if="profile.advisor_name || profile.leader_name">
          <template v-if="profile.advisor_name">Advised by <a v-if="profile.advisor_url" :href="profile.advisor_url" target="_blank" rel="noopener noreferrer">{{ profile.advisor_name }}</a><span v-else>{{ profile.advisor_name }}</span></template><template v-if="profile.advisor_name && profile.leader_name">, and </template><template v-if="profile.leader_name">under the leadership of <a v-if="profile.leader_url" :href="profile.leader_url" target="_blank" rel="noopener noreferrer">{{ profile.leader_name }}</a><span v-else>{{ profile.leader_name }}</span></template>.
        </p>
        <p v-if="profile.lab_name">Also with <a v-if="profile.lab_url" :href="profile.lab_url" target="_blank" rel="noopener noreferrer">{{ profile.lab_name }}</a><span v-else>{{ profile.lab_name }}</span><template v-if="profile.lab_description">, a {{ profile.lab_description }} lab</template>.</p>
        <p v-if="profile.availability">{{ profile.availability }}</p>
      </div>
      <div class="hero-links" aria-label="Contact and profiles">
        <a v-if="profile.email" :href="`mailto:${profile.email}`"><Icon name="mail" />Email<Icon class="profile-arrow" name="external" /></a>
        <a v-for="link in socialLinks" :key="link.label" :href="link.url" target="_blank" rel="noopener noreferrer"><Icon :name="link.icon" />{{ link.label }}<Icon class="profile-arrow" name="external" /></a>
      </div>
    </div>
    <img v-if="profile.avatar" class="hero-portrait" :src="profile.avatar" :alt="`${profile.name}'s portrait`" width="156" height="224" fetchpriority="high">
  </div>
</template>
<script setup>
import profile from '../data/profile.yaml'
import Icon from './Icon.vue'
const socialLinks = [
  { label: 'GitHub', icon: 'github', url: profile.github },
  { label: 'CV', icon: 'paper', url: profile.cv },
  { label: 'Google Scholar', icon: 'scholar', url: profile.scholar },
  { label: 'ORCID', icon: 'orcid', url: profile.orcid },
  { label: 'DBLP', icon: 'globe', url: profile.dblp },
].filter(link => link.url)
</script>
<style scoped>
.hero { display: grid; grid-template-columns: minmax(0, 1fr) 156px; align-items: center; gap: 36px; }
.hero-content { min-width: 0; }
.hero-role { color: var(--color-accent); font-size: 12px; font-weight: 500; line-height: 1.7; }
.hero-role > span { white-space: nowrap; }
.hero-name { margin: 10px 0 14px; font-size: 44px; line-height: 1.15; font-weight: 650; letter-spacing: -.025em; }
.hero-bio { max-width: 650px; font-size: 16px; line-height: 1.7; }
.hero-details { max-width: 650px; margin-top: 10px; color: var(--color-text-secondary); font-size: 13px; line-height: 1.7; }
.hero-details p + p { margin-top: 6px; }
.hero-details a { text-decoration: underline; text-decoration-color: var(--color-accent-border); text-underline-offset: 3px; }
.hero-links { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
.hero-links > a { display: inline-flex; align-items: center; gap: 7px; padding: 6px 10px; border: 1px solid var(--color-border); border-radius: 5px; color: var(--color-text-primary); font-size: 12px; }
.hero-links > a:hover { border-color: var(--color-accent-border); background: var(--color-accent-bg); }
.hero-links > a:first-child { color: var(--color-accent); border-color: var(--color-accent-border); background: var(--color-accent-bg); }
.hero-links > a > svg { width: 14px; height: 14px; }
.hero-links > a > .profile-arrow { width: 12px; height: 12px; margin-left: 5px; color: var(--color-accent); }
.hero-portrait { width: 156px; height: 224px; object-fit: cover; border: 1px solid var(--color-border); border-radius: 9px; }
@media (max-width: 850px) { .hero { grid-template-columns: minmax(0, 1fr) 140px; gap: 24px; } .hero-portrait { width: 140px; height: 200px; } .hero-name { font-size: 38px; } }
@media (max-width: 600px) {
  .hero { display: grid; grid-template-columns: minmax(0, 1fr) 80px; align-items: start; gap: 12px 16px; }
  .hero-content { display: contents; }
  .hero-portrait { grid-column: 2; grid-row: 1 / span 2; width: 80px; height: 114px; }
  .hero-role { grid-column: 1; grid-row: 1; font-size: 11px; }
  .hero-name { grid-column: 1; grid-row: 2; align-self: start; margin: 0; font-size: clamp(28px, 8vw, 34px); }
  .hero-bio, .hero-details, .hero-links { grid-column: 1 / -1; }
  .hero-bio { font-size: 15px; }
  .hero-details { margin-top: 0; font-size: 12px; }
  .hero-links { margin-top: 2px; }
}
</style>
