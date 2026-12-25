<script setup lang="ts">
import { ArrowDown, ArrowUpRight } from '@lucide/vue'
</script>

<template>
  <section class="launch studio-wrap">
    <h1 class="launch__title">
      Создаём&nbsp;и развиваем<br />
      <span class="launch__accent">цифровые</span> продукты
    </h1>
    <p class="launch__description">
      Придумываем, разрабатываем и&nbsp;выпускаем свои мобильные приложения.
    </p>
    <div class="launch__actions">
      <a href="#process" class="launch__link launch__steps">
        Как мы работаем <ArrowDown :size="17" aria-hidden="true" />
      </a>
      <a href="#contacts" class="launch__link launch__action">
        Связаться с нами <ArrowUpRight :size="19" aria-hidden="true" />
      </a>
    </div>
  </section>
</template>

<style scoped>
.launch {
  padding-block: clamp(4rem, 12svh, 9rem) clamp(2rem, 2.4vw, 3rem);
  text-align: center;
}

.launch__title {
  margin: 0 auto;
  font: 700 clamp(3rem, 5.6vw, 6.25rem) / 1.3 var(--font-display);
  letter-spacing: -0.04em;
}

.launch__accent {
  display: inline-block;
  padding: 0 0.3em 0.1em 0.26em;
  line-height: 1.2;
  color: #fff;
  background: var(--highlight);
  border-radius: 0.5em;
}

.launch__description {
  max-width: 22em;
  margin: 1.625rem auto 0;
  font-size: clamp(1.125rem, 1.4vw, 1.25rem);
  line-height: 1.45;
  color: var(--muted);
  letter-spacing: -0.02em;
  text-wrap: balance;
}

.launch__actions {
  display: inline-grid;
  grid-template-columns: repeat(2, 1fr);
  max-width: 100%;
  padding: 2px;
  margin-top: clamp(1.5rem, 2.6vw, 3rem);
  font-size: clamp(1rem, 1.25vw, 1.125rem);
  font-weight: 500;
  letter-spacing: -0.02em;
  background: var(--ink);
  border-radius: 2em;
}

.launch__link {
  display: flex;
  gap: 0.65em;
  align-items: center;
  justify-content: center;
  min-height: 2.85em;
  padding-inline: 1.35em;
  color: var(--page-bg);
  text-decoration: none;
  border-radius: inherit;
  transition:
    background-color var(--motion-state),
    color var(--motion-state);
}

.launch__steps {
  color: var(--ink);
  background: var(--page-bg);
}

.launch__link:hover,
.launch__link:focus-visible {
  color: #fff;
  background: var(--highlight);
}

.launch__actions svg {
  transition: transform var(--motion-state) var(--ease-out);
}

.launch__action:hover svg {
  transform: translate(2px, -2px);
}

.launch__steps:hover svg {
  transform: translateY(3px);
}

@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(1.25rem);
  }
}

@media (prefers-reduced-motion: no-preference) {
  .launch__title,
  .launch__description,
  .launch__actions {
    animation: rise var(--motion-entrance) var(--ease-out) backwards;
  }

  .launch__description {
    animation-delay: 90ms;
  }

  .launch__actions {
    animation-delay: 160ms;
  }
}

@media (max-width: 44rem) {
  .launch__title {
    max-width: 6em;
    font-size: min(13.5vw, 4rem);
    line-height: 1.1;
  }

  .launch__accent {
    margin-block: 0.1em;
  }

  .launch__actions {
    width: min(100%, 26rem);
    margin-top: 2.5rem;
    font-size: clamp(0.875rem, 4vw, 1rem);
  }

  .launch__link {
    min-height: 3rem;
    padding-inline: 0.25rem;
  }
}

@media (max-width: 30rem) {
  .launch__link svg {
    display: none;
  }
}
</style>
