<template>
  <NavBar />
  <main id="wrapper">
    <section id="bio" aria-label="About Zedong Jia"><Bio /></section>
    <section id="research" class="research-section" aria-labelledby="research-heading">
      <div class="research-heading">
        <h2 id="research-heading" class="eyebrow"><Icon name="research" />Research interests</h2>
        <a class="text-link" href="/publications.html">All publications <Icon name="external" /></a>
      </div>
      <Int />
    </section>
    <div class="details-grid home-section">
      <section id="experience">
        <SectionTitle title="Experience" eyebrow="Background" icon="briefcase" />
        <Edu />
      </section>
      <section id="events">
        <SectionTitle title="News & milestones" eyebrow="Updates" icon="news" />
        <Events />
      </section>
    </div>
    <section id="awards" class="home-section">
      <SectionTitle title="Honors & awards" eyebrow="Recognition" icon="award" />
      <Awards />
    </section>
    <section id="patents" class="home-section">
      <SectionTitle title="Patents" eyebrow="Intellectual property" icon="patent" />
      <Patents />
    </section>
    <SiteFooter />
  </main>
  <PageNavigation :items="pageSections" />
</template>
<script setup>
import NavBar from './components/NavBar.vue'
import PageNavigation from './components/PageNavigation.vue'
import Icon from './components/Icon.vue'
import SectionTitle from './components/SectionTitle.vue'
import Bio from './components/Bio.vue'
import Int from './components/Int.vue'
import Edu from './components/Edu.vue'
import Awards from './components/Awards.vue'
import Patents from './components/Patents.vue'
import Events from './components/Events.vue'
import SiteFooter from './components/SiteFooter.vue'
const pageSections = [
  { id: 'bio', label: 'About', icon: 'user' },
  { id: 'research', label: 'Research', icon: 'research' },
  { id: 'experience', label: 'Experience', icon: 'briefcase' },
  { id: 'events', label: 'News', icon: 'news' },
  { id: 'awards', label: 'Honors', icon: 'award' },
  { id: 'patents', label: 'Patents', icon: 'patent' },
]
</script>
<style scoped>
.home-section { margin-top: var(--space-section); }
.research-section { margin-top: 24px; padding: 16px 0; border-top: 1px solid var(--color-divider); border-bottom: 1px solid var(--color-divider); }
.research-heading { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px 16px; margin-bottom: 12px; }
.research-heading h2 { display: inline-flex; align-items: center; gap: 7px; font-weight: 500; line-height: 1.6; }
.research-heading h2 > svg { width: 18px; height: 18px; color: var(--color-accent); }
.details-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; }
@media (max-width: 850px) { .details-grid { grid-template-columns: 1fr; gap: var(--space-section); } }
@media (max-width: 600px) { .research-section { margin-top: 20px; } }
</style>
