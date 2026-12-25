<script setup lang="ts">
import StudioHeader from '@/components/StudioHeader.vue'
import StudioHero from '@/components/StudioHero.vue'
import StudioProcess from '@/components/StudioProcess.vue'
import AppGrid from '@/components/AppGrid.vue'
import StudioContacts from '@/components/StudioContacts.vue'

// Let the browser and Vue Router settle on the same anchor before enabling smooth scrolling.
const mounted = ref(false)
onMounted(() => {
  mounted.value = true
})
</script>

<template>
  <div id="top" class="studio" :class="{ 'studio--loading': !mounted }">
    <StudioHeader />
    <main>
      <StudioHero />
      <StudioProcess />
      <AppGrid />
    </main>
    <StudioContacts />
  </div>
</template>

<style scoped>
.studio {
  --block-gap: clamp(5rem, 9vw, 10rem);
  --title-gap: clamp(1.5rem, 3.1vw, 3.5rem);
  --section-title-size: clamp(2.25rem, 3.9vw, 4.5rem);
  --control-size: 3rem;

  color: var(--ink);
  background: var(--page-background);
  transition:
    background-color var(--motion-state),
    color var(--motion-state);
}

.studio :deep(.studio-wrap) {
  width: min(90%, 100rem);
  margin-inline: auto;
}

.studio :deep(.studio-section) {
  margin-block: var(--block-gap);
}

.studio :deep(:where(.studio-title)) {
  margin-bottom: var(--title-gap);
}

@media (max-width: 24rem) {
  .studio {
    --section-title-size: 9vw;
  }
}

@media (max-width: 75rem) {
  .studio {
    --control-size: 2.75rem;
  }
}
</style>
