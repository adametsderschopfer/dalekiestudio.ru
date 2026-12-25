<script setup lang="ts">
import { Check, Copy } from '@lucide/vue'
import StudioLogo from './StudioLogo.vue'
import TelegramLink from './TelegramLink.vue'

const messages = { copied: 'Скопировано', failed: 'Не удалось скопировать' }
const { email, copyStatus, copyEmail } = useEmailCopy()
</script>

<template>
  <footer id="contacts" class="contacts">
    <div class="studio-wrap">
      <div class="contacts__invite">
        <h2 class="studio-title site-section-title">Напишите нам</h2>
        <p>Задайте вопрос о наших приложениях или предложите новую функцию.</p>
        <TelegramLink>Написать в Telegram</TelegramLink>
        <button
          class="contacts__email"
          type="button"
          title="Скопировать почту"
          :aria-label="`Скопировать почту — ${email}`"
          @click="copyEmail"
        >
          <span :class="{ contacts__selectable: copyStatus === 'failed' }">{{ email }}</span>
          <Check v-if="copyStatus === 'copied'" :size="18" aria-hidden="true" />
          <Copy v-else :size="18" aria-hidden="true" />
        </button>
        <span class="contacts__status" role="status">
          {{ copyStatus ? messages[copyStatus] : '' }}
        </span>
      </div>
      <div class="contacts__base">
        <StudioLogo />
        <a href="https://vamez.ru/">На сайт Vamez</a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.contacts {
  --title-gap: 1.25rem;

  color: var(--ink);
  text-align: center;
  background: var(--surface-soft);
  border-radius: var(--card-radius) var(--card-radius) 0 0;
  transition:
    background-color var(--motion-state),
    color var(--motion-state);
}

.contacts__invite {
  position: relative;
  padding: clamp(4rem, 7vw, 6rem) 0;
}

.contacts__invite p {
  margin: 0 auto 2rem;
  font-size: clamp(1.0625rem, 1.6vw, 1.25rem);
  text-wrap: balance;
}

.contacts__email {
  display: flex;
  gap: 0.5rem;
  align-items: center;
  width: fit-content;
  min-height: 2.75rem;
  padding: 0;
  margin: 1rem auto 0;
  font-size: clamp(0.875rem, 3.8vw, 1rem);
  color: inherit;
  cursor: pointer;
  background: none;
  border: none;
  transition: color var(--motion-fast);
}

.contacts__selectable {
  user-select: all;
}

.contacts__email:hover,
.contacts__status {
  color: var(--accent);
}

.contacts__status {
  position: absolute;
  inset-inline: 0;
  font-size: 0.875rem;
}

.contacts__base {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-block: 2rem;
  border-top: 1px solid var(--line);
}

.contacts__base a:last-child {
  color: inherit;
}

@media (max-width: 960px) {
  .contacts__base {
    font-size: 0.875rem;
  }
}
</style>
