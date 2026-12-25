<script setup lang="ts">
import AppPlaceholder from './AppPlaceholder.vue'

const placeholderCount = 12
</script>

<template>
  <section id="apps" class="app-grid studio-section studio-wrap" aria-labelledby="mobile">
    <h2 id="mobile" class="app-grid__title studio-title site-section-title">Наши приложения</h2>
    <ul class="app-grid__list" aria-label="Наши приложения скоро появятся">
      <AppPlaceholder v-for="index in placeholderCount" :key="index" />
    </ul>
  </section>
</template>

<style scoped>
.app-grid {
  --columns: 6;
  --icon-size: clamp(5.5rem, 8vw, 7rem);

  text-align: center;
  scroll-margin-top: var(--title-gap);
}

.app-grid__title {
  max-width: 14em;
  margin-inline: auto;
  scroll-margin-top: inherit;
}

.app-grid__list {
  display: grid;
  grid-template-columns: repeat(var(--columns), minmax(0, 1fr));
  row-gap: clamp(1rem, 2.5vw, 2.5rem);
  justify-items: center;
  max-width: 75rem;
  padding: 1rem 0 0;
  margin: 0 auto;
  list-style: none;
}

@media (max-width: 960px) {
  .app-grid {
    --columns: 4;
    --icon-size: clamp(5rem, 13vw, 6.5rem);
  }
}

@media (max-width: 560px) {
  .app-grid {
    --columns: 3;
    --icon-size: clamp(4rem, 20vw, 5.5rem);
  }
}
</style>
