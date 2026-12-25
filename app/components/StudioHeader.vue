<script setup lang="ts">
import { Menu, X } from '@lucide/vue'
import SiteControls from './SiteControls.vue'
import StudioLogo from './StudioLogo.vue'
import TelegramLink from './TelegramLink.vue'

const open = ref(false)
const links = [
  { href: '#top', label: 'Студия' },
  { href: '#process', label: 'Как мы работаем' },
  { href: '#apps', label: 'Приложения' },
  { href: '#contacts', label: 'Контакты' }
]
const route = useRoute()
const current = ref('#top')
const trigger = useTemplateRef('trigger')
const header = useTemplateRef('header')
function closeOutside(event: FocusEvent | PointerEvent) {
  const target = event instanceof FocusEvent ? event.relatedTarget : event.target
  if (target instanceof Node && !header.value?.contains(target)) open.value = false
}
onMounted(() => {
  document.addEventListener('pointerdown', closeOutside)
  watchEffect(() => {
    current.value = route.hash || '#top'
  })
})
onBeforeUnmount(() => document.removeEventListener('pointerdown', closeOutside))

function dismiss() {
  if (!open.value) return
  open.value = false
  trigger.value?.focus()
}
</script>

<template>
  <header ref="header" class="studio-header" @keydown.esc="dismiss" @focusout="closeOutside">
    <div class="studio-header__inner studio-wrap">
      <StudioLogo @click="open = false" />
      <div class="studio-header__actions">
        <SiteControls class="studio-header__theme" />
        <TelegramLink class="studio-header__contact" aria-label="Написать нам в Telegram">
          <span>Написать нам</span>
        </TelegramLink>
        <button
          ref="trigger"
          class="studio-header__toggle"
          type="button"
          aria-controls="studio-nav"
          :aria-expanded="open"
          :aria-label="open ? 'Закрыть меню' : 'Открыть меню'"
          @click="open = !open"
        >
          <X v-if="open" aria-hidden="true" />
          <Menu v-else aria-hidden="true" />
        </button>
      </div>
      <nav
        id="studio-nav"
        class="studio-header__nav"
        :class="{ 'studio-header__nav--open': open }"
        aria-label="Далекие"
        @click="open = false"
      >
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
          :aria-current="link.href === current ? 'location' : undefined"
        >
          {{ link.label }}
        </a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.studio-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--page-bg);
  transition: background-color var(--motion-state);
}

.studio-header__inner {
  position: relative;
  display: grid;
  grid-template-columns: auto auto auto;
  gap: clamp(0.5rem, 2vw, 1.5rem);
  align-items: center;
  justify-content: space-between;
  min-height: var(--header-height);
}

.studio-header__nav {
  display: flex;
  gap: clamp(0.875rem, 2vw, 2rem);
  font-size: 1rem;
  font-weight: 450;
  letter-spacing: -0.02em;
}

.studio-header__nav a {
  display: inline-flex;
  align-items: center;
  min-height: 2.75rem;
  color: var(--ink);
  text-decoration: none;
  transition: color var(--motion-fast);
}

.studio-header__nav [aria-current],
.studio-header__nav a:hover,
.studio-header__nav a:focus-visible {
  color: var(--accent);
}

.studio-header__actions {
  display: flex;
  grid-area: 1 / 3;
  gap: 0.625rem;
  align-items: center;
  justify-self: end;
}

.studio-header .studio-header__theme {
  --site-controls-size: var(--control-size);
}

.studio-header__toggle {
  display: none;
}

@media (max-width: 960px) {
  .studio-header__inner {
    grid-template-columns: auto 1fr;
  }

  .studio-header__actions {
    grid-column: 2;
  }

  .studio-header__toggle {
    display: grid;
    place-items: center;
    width: var(--control-size);
    height: var(--control-size);
    padding: 0;
    color: var(--ink);
    cursor: pointer;
    background: var(--surface-soft);
    border: 0;
    border-radius: var(--control-radius);
  }

  .studio-header__nav {
    position: absolute;
    top: 100%;
    right: 0;
    display: none;
    flex-direction: column;
    gap: 0;
    width: min(100%, 20rem);
    padding: 0.625rem 1.25rem;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: var(--control-radius);
    box-shadow: 0 0.75rem 2rem #1419321f;
  }

  .studio-header__nav--open {
    display: flex;
  }
}

@media (max-width: 480px) {
  .studio-header__contact {
    display: none;
  }
}
</style>
