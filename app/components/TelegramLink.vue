<template>
  <a
    class="telegram-link site-button"
    href="https://t.me/adametsderschopfer"
    target="_blank"
    rel="noopener noreferrer"
  >
    <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
      <path
        d="M2.2 10.7c5.9-2.6 12.3-5.3 17.6-7.4 2-.8 2.7 0 2.4 2.1-.8 5.4-1.6 9.2-2.5 14.2-.3 1.7-1.5 2.2-2.9 1.3l-6.4-4.4c-1.2-.8-1.3-1.3-.3-2.3l6.5-6.1c.5-.5.2-.8-.4-.4l-8.5 5.6c-.8.5-1.3.6-2.2.4L2.1 12.6c-1.8-.6-1.6-1.2.1-1.9Z"
      />
    </svg>
    <slot>Написать нам</slot>
  </a>
</template>

<style scoped>
.telegram-link {
  --button-ink: var(--page-bg);
  --button-background: var(--ink);
  --button-hover: var(--accent);

  min-height: var(--control-size);
  padding-inline: 1.2em;
  font-size: clamp(0.9375rem, 1.15vw, 1rem);
  font-weight: 500;
  letter-spacing: -0.02em;
}
</style>
