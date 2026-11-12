<template>
  <aside ref="container" class="page-navigation" @focusout="onFocusOut">
    <button ref="toggle" class="page-nav-toggle" type="button" :aria-expanded="isOpen" aria-controls="page-sections" aria-label="Toggle page navigation" @click="isOpen = !isOpen">
      <Icon name="list" /><span>On this page</span><Icon class="toggle-chevron" :class="{ expanded: isOpen }" name="chevron" />
    </button>
    <nav v-show="isWide || isOpen" id="page-sections" class="page-nav-panel" aria-label="On this page">
      <p class="page-nav-heading">On this page</p>
      <a v-for="item in items" :key="item.id" :href="'#' + item.id" :aria-current="activeId === item.id ? 'location' : undefined" @click="navigate($event, item.id)">
        <Icon :name="item.icon" /><span>{{ item.label }}</span>
      </a>
    </nav>
  </aside>
</template>
<script setup>
import { ref, nextTick, onMounted, onUnmounted } from 'vue'
import Icon from './Icon.vue'

const props = defineProps({
  items: { type: Array, required: true },
  prepareNavigation: { type: Function, default: null },
})
const activeId = ref(props.items[0]?.id)
const isOpen = ref(false)
const isWide = ref(false)
const container = ref(null)
const toggle = ref(null)
let mediaQuery
let resizeObserver
let scrollFrame

function updateActiveSection() {
  scrollFrame = null
  const sections = props.items.map(item => ({ id: item.id, element: document.getElementById(item.id) }))
    .filter(item => item.element).map(item => ({ id: item.id, top: item.element.getBoundingClientRect().top }))
  if (!sections.length) return
  if (window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 4 && sections.at(-1).top < window.innerHeight) {
    activeId.value = sections.at(-1).id
    return
  }
  const passed = sections.filter(item => item.top <= 100)
  const nearestTop = Math.max(...passed.map(item => item.top))
  const candidates = passed.filter(item => Math.abs(item.top - nearestTop) < 4)
  if (!candidates.some(item => item.id === activeId.value)) activeId.value = candidates[0]?.id || sections[0].id
}
function scheduleUpdate() {
  if (!scrollFrame) scrollFrame = requestAnimationFrame(updateActiveSection)
}
function syncViewport() {
  isWide.value = mediaQuery.matches
  isOpen.value = false
  scheduleUpdate()
}
async function navigate(event, id) {
  if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return
  event.preventDefault()
  await props.prepareNavigation?.(id)
  await nextTick()
  const target = document.getElementById(id)
  if (!target) return
  isOpen.value = false
  activeId.value = id
  if (window.location.hash !== '#' + id) window.history.pushState(null, '', '#' + id)
  target.setAttribute('tabindex', '-1')
  target.focus({ preventScroll: true })
  target.scrollIntoView({ block: 'start' })
}
function onPointerDown(event) {
  if (!container.value?.contains(event.target)) isOpen.value = false
}
function onKeyDown(event) {
  if (event.key !== 'Escape' || !isOpen.value) return
  isOpen.value = false
  toggle.value?.focus({ preventScroll: true })
}
function onFocusOut(event) {
  if (event.relatedTarget && !container.value?.contains(event.relatedTarget)) isOpen.value = false
}
onMounted(() => {
  mediaQuery = window.matchMedia('(min-width: 1400px) and (min-height: 520px)')
  mediaQuery.addEventListener('change', syncViewport)
  syncViewport()
  window.addEventListener('scroll', scheduleUpdate, { passive: true })
  window.addEventListener('resize', scheduleUpdate)
  document.addEventListener('pointerdown', onPointerDown)
  document.addEventListener('keydown', onKeyDown)
  resizeObserver = new ResizeObserver(scheduleUpdate)
  resizeObserver.observe(document.getElementById('wrapper'))
})
onUnmounted(() => {
  cancelAnimationFrame(scrollFrame)
  resizeObserver?.disconnect()
  mediaQuery?.removeEventListener('change', syncViewport)
  window.removeEventListener('scroll', scheduleUpdate)
  window.removeEventListener('resize', scheduleUpdate)
  document.removeEventListener('pointerdown', onPointerDown)
  document.removeEventListener('keydown', onKeyDown)
})
</script>
<style scoped>
.page-navigation { position: fixed; z-index: 30; top: 50%; right: max(20px, calc((100vw - 1460px) / 2)); width: 142px; transform: translateY(-50%); }
.page-nav-toggle { display: none; }
.page-nav-panel { padding: 12px 8px 8px; border: 1px solid var(--color-border); border-radius: 10px; background: rgba(255, 255, 255, .96); box-shadow: 0 4px 24px rgba(71, 25, 78, .04); backdrop-filter: blur(12px); }
.page-nav-heading { margin: 0 10px 8px; color: var(--color-text-muted); font-size: 10px; letter-spacing: .04em; }
.page-nav-panel > a { display: flex; align-items: center; gap: 9px; padding: 9px 10px; border-radius: 6px; color: var(--color-text-secondary); font-size: 11px; line-height: 1.5; }
.page-nav-panel > a > svg { width: 14px; height: 14px; color: var(--color-text-muted); }
.page-nav-panel > a:hover { color: var(--color-accent); background: var(--color-accent-bg); }
.page-nav-panel > a[aria-current] { color: var(--color-accent); background: var(--color-accent-bg); font-weight: 500; }
.page-nav-panel > a[aria-current] > svg { color: var(--color-accent); }
@media (max-width: 1399px), (max-height: 519px) {
  .page-navigation { top: auto; right: max(16px, env(safe-area-inset-right)); bottom: max(16px, env(safe-area-inset-bottom)); width: auto; transform: none; }
  .page-nav-toggle { display: flex; align-items: center; gap: 8px; min-height: 44px; padding: 10px 12px; border: 1px solid var(--color-accent); border-radius: 9px; background: var(--color-accent); color: white; box-shadow: 0 4px 18px rgba(71, 25, 78, .16); font-size: 12px; }
  .page-nav-toggle:hover { background: var(--color-link-hover); }
  .page-nav-toggle > svg { width: 16px; height: 16px; }
  .page-nav-toggle .toggle-chevron { width: 12px; height: 12px; transition: transform var(--transition-fast); }
  .toggle-chevron.expanded { transform: rotate(180deg); }
  .page-nav-panel { position: absolute; right: 0; bottom: calc(100% + 10px); width: 184px; max-height: calc(100dvh - 100px); overflow-y: auto; box-shadow: 0 8px 32px rgba(71, 25, 78, .1); }
  .page-nav-panel > a { min-height: 44px; font-size: 12px; }
}
</style>
