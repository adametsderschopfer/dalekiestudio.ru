<script setup lang="ts">
import { ChevronDown } from '@lucide/vue'
import { stages } from '@/data/studioProcess'

const active = ref(0)
const buttons = useTemplateRef<HTMLButtonElement[]>('buttons')

function number(value: number) {
  return String(value).padStart(2, '0')
}

function navigate(index: number) {
  const next = (index + stages.length) % stages.length
  active.value = next
  buttons.value?.[next]?.focus({ preventScroll: true })
}
</script>

<template>
  <section id="process" class="process studio-section studio-wrap" aria-labelledby="process-title">
    <div class="process__intro">
      <h2 id="process-title" class="site-section-title studio-title">Как мы работаем</h2>
      <div class="process__progress" aria-hidden="true">
        <div class="process__counter">
          <span>{{ number(active + 1) }}</span> / {{ number(stages.length) }}
        </div>
        <div class="process__track">
          <span
            v-for="(stage, index) in stages"
            :key="stage.id"
            class="process__mark"
            :class="{ 'process__mark--filled': index <= active }"
          />
        </div>
      </div>
    </div>
    <ol class="process__list">
      <li
        v-for="(stage, index) in stages"
        :key="stage.id"
        class="process__step"
        :class="{ 'process__step--active': active === index }"
      >
        <h3 class="process__heading">
          <button
            :id="'stage-' + stage.id"
            ref="buttons"
            type="button"
            class="process__button"
            :aria-expanded="active === index"
            :aria-disabled="active === index"
            :aria-controls="'panel-' + stage.id"
            @click="active = index"
            @keydown.down.prevent="navigate(index + 1)"
            @keydown.up.prevent="navigate(index - 1)"
            @keydown.home.prevent="navigate(0)"
            @keydown.end.prevent="navigate(stages.length - 1)"
          >
            <span class="process__number" aria-hidden="true">{{ number(index + 1) }}</span>
            {{ stage.label }}
            <ChevronDown class="process__chevron" aria-hidden="true" />
          </button>
        </h3>
        <div
          :id="'panel-' + stage.id"
          class="process__panel"
          :aria-hidden="active !== index"
          :aria-labelledby="'stage-' + stage.id"
          role="region"
        >
          <div class="process__body">
            <p class="process__description">{{ stage.description }}</p>
          </div>
          <span class="process__art" :class="'process__art--' + stage.id" aria-hidden="true" />
        </div>
      </li>
    </ol>
  </section>
</template>

<style scoped>
.process {
  --row-height: clamp(3.75rem, 5.2vw, 5rem);
  --inset: clamp(1.25rem, 2vw, 2rem);
  --number-width: clamp(2.5rem, 3.2vw, 3.25rem);
  --art-width: clamp(7rem, 10.5vw, 11rem);
  --travel: calc(1.5 * var(--motion-state)) var(--ease-out);

  display: grid;
  grid-template-columns: 35% minmax(0, 1fr);
  gap: var(--title-gap);
  align-items: center;
  scroll-margin-top: var(--title-gap);
}

.process__progress {
  width: min(60%, 16rem);
}

.process__counter {
  margin-bottom: 0.6em;
  font: 640 clamp(1.5rem, 2.2vw, 2.25rem)/1 var(--font-display);
  font-variant-numeric: tabular-nums;
  color: var(--muted);
  letter-spacing: -0.04em;
  white-space: nowrap;
}

.process__counter span {
  color: var(--accent);
}

.process__track {
  display: flex;
  gap: 0.375rem;
}

.process__mark {
  flex: 1;
  height: 0.25rem;
  background: var(--line);
  border-radius: 1rem;
  transition: background-color var(--motion-state);
}

.process__mark--filled {
  background: var(--accent);
}

.process__list {
  padding: 0;
  margin: 0;
  overflow-anchor: none;
  list-style: none;
}

.process__step {
  position: relative;
  border-radius: var(--card-radius);
  transition: background-color var(--motion-state);
}

.process__step::after {
  position: absolute;
  inset: auto 0 0;
  height: 1px;
  content: '';
  background: var(--line);
  transition: opacity var(--motion-fast);
}

.process__step--active {
  background: var(--surface-soft);
}

.process__step--active::after,
.process__step:has(+ .process__step--active)::after {
  opacity: 0;
}

.process__heading {
  margin: 0;
}

.process__button {
  display: grid;
  grid-template-columns: var(--number-width) 1fr auto;
  align-items: center;
  width: 100%;
  min-height: var(--row-height);
  padding: 0.5rem var(--inset);
  font: 620 clamp(1.125rem, 1.7vw, 1.625rem)/1.2 var(--font-display);
  color: var(--muted);
  text-align: left;
  letter-spacing: -0.035em;
  cursor: pointer;
  background: none;
  border: none;
  border-radius: var(--card-radius);
  transition: color var(--motion-state);
}

.process__button:hover,
.process__button[aria-expanded='true'] {
  color: var(--accent);
}

.process__button[aria-expanded='true'] {
  padding-right: calc(var(--inset) + var(--art-width));
  cursor: default;
}

.process__number {
  font-size: 0.72em;
  font-variant-numeric: tabular-nums;
}

.process__chevron {
  width: 0.85em;
  height: 0.85em;
  transition:
    opacity var(--motion-fast),
    transform var(--travel);
}

.process__step--active .process__chevron {
  opacity: 0;
  transform: rotate(180deg);
}

.process__panel {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  transition:
    grid-template-rows var(--travel),
    opacity var(--motion-state);
}

.process__step--active .process__panel {
  grid-template-rows: 1fr;
  opacity: 1;
}

.process__body {
  overflow: hidden;
}

.process__description {
  min-height: calc(var(--art-width) + var(--inset) - var(--row-height));
  padding: 0 calc(var(--art-width) + 2 * var(--inset)) var(--inset)
    calc(var(--inset) + var(--number-width));
  margin: 0;
  font-size: clamp(1rem, 1.28vw, 1.1875rem);
  line-height: 1.48;
  color: var(--muted);
  letter-spacing: -0.015em;
  text-wrap: pretty;
}

.process__art {
  position: absolute;
  top: 50%;
  right: var(--inset);
  width: var(--art-width);
  aspect-ratio: 1;
  pointer-events: none;
  background: url('@/assets/images/process.webp') no-repeat 0 0 / 300% 200%;
  opacity: 0;
  transform: translateY(-45%) scale(0.75) rotate(-8deg);
  transition:
    opacity var(--motion-fast),
    transform var(--travel);
}

.process__step--active .process__art {
  opacity: 1;
  transform: translateY(-50%);
  transition-delay: var(--motion-fast);
}

.process__art--design {
  background-position: 50% 0;
}

.process__art--code {
  background-position: 100% 0;
}

.process__art--test {
  background-position: 0 100%;
}

.process__art--release {
  background-position: 50% 100%;
}

.process__art--growth {
  background-position: 100% 100%;
}

@media (max-width: 59.99rem) {
  .process {
    grid-template-columns: minmax(0, 1fr);
  }

  .process__intro {
    --title-gap: 0;

    display: flex;
    gap: 1rem;
    align-items: center;
    justify-content: space-between;
  }

  .process__progress {
    width: 25%;
  }
}

@media (max-width: 38rem) {
  .process {
    --inset: 1rem;
    --number-width: 2rem;
    --art-width: 3.25rem;
    --row-height: 4.25rem;
    --card-radius: 1.125rem;
  }

  .process__intro {
    --section-title-size: clamp(1.5rem, 6.8vw, 2.25rem);
  }

  .process__progress {
    width: auto;
  }

  .process__counter {
    margin: 0;
    font-size: clamp(1rem, 4.5vw, 1.25rem);
  }

  .process__track {
    display: none;
  }

  .process__button {
    font-size: clamp(1rem, 4.5vw, 1.25rem);
  }

  .process__description {
    padding-inline: var(--inset);
    padding-bottom: 1.25rem;
  }

  .process__art {
    top: calc(var(--row-height) / 2);
  }

  .process__step--active .process__chevron {
    display: none;
  }
}
</style>
