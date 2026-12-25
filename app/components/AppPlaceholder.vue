<template>
  <li class="app-placeholder" aria-hidden="true">
    <span class="app-placeholder__icon" />
    <span class="app-placeholder__caption">Скоро</span>
  </li>
</template>

<style scoped>
.app-placeholder {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  align-items: center;
  font-size: clamp(0.875rem, 1.1vw, 1rem);
  font-weight: 480;
  line-height: 1.35;
  color: var(--muted);
  letter-spacing: -0.02em;
  user-select: none;
}

.app-placeholder__icon {
  width: var(--icon-size);
  aspect-ratio: 1;
  overflow: hidden;
  background: linear-gradient(155deg, var(--page-bg), var(--surface-soft));
  border: 1px solid var(--line);
  border-radius: 23%;
  box-shadow: 0 0.4rem 0.9rem -0.45rem #10193426;
  transition: transform var(--motion-state) var(--ease-out);
}

.app-placeholder__icon::before {
  display: block;
  height: 100%;
  content: '';
  background: color-mix(in srgb, currentColor 50%, var(--line));
  mask: url('@/assets/images/placeholder.svg') center / contain no-repeat;
}

.app-placeholder__caption {
  opacity: 0;
  transform: translateY(-0.5rem);
  transition:
    opacity var(--motion-fast),
    transform var(--motion-state) var(--ease-out);
}

@media (hover: hover) {
  .app-placeholder:hover .app-placeholder__caption {
    opacity: 1;
    transform: none;
  }

  .app-placeholder:hover .app-placeholder__icon {
    transform: translateY(-0.25rem);
  }
}

@media (hover: none) {
  .app-placeholder:active .app-placeholder__caption {
    opacity: 1;
    transform: none;
    transition: none;
  }

  .app-placeholder__caption {
    transition-delay: 0.9s;
  }
}
</style>
