<script setup lang="ts">
import StudioPlanet from './StudioPlanet.vue'
</script>

<template>
  <a class="studio-logo" href="#top" aria-label="Далекие, главная студии">
    <StudioPlanet class="studio-logo__planet" />
    Далекие
  </a>
</template>

<style scoped>
.studio-logo {
  display: inline-flex;
  gap: 0.5rem;
  align-items: center;
  font-size: clamp(1.5rem, 2.6vw, 2rem);
  font-weight: 770;
  line-height: 1;
  color: var(--accent);
  letter-spacing: -0.06em;
  text-decoration: none;
}

.studio-logo__planet {
  width: 1.5em;
  height: auto;
}
</style>
