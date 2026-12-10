<script setup lang="ts">
withDefaults(
  defineProps<{
    text?: string
  }>(),
  {
    text: 'K\u00a0&\u00a0D',
  },
)
</script>

<template>
  <div aria-hidden="true" class="atmosphere">
    <div class="atmosphere__wash" />
    <span class="atmosphere__monogram">{{ text }}</span>
  </div>
</template>

<style scoped>
.atmosphere {
  pointer-events: none;
  position: absolute;
  inset: 0;
  overflow: hidden;
}

.atmosphere__wash {
  position: absolute;
  inset: 0;
  background: radial-gradient(
    55% 45% at 50% 32%,
    rgba(232, 224, 210, 0.24),
    transparent 70%
  );
}

.atmosphere__monogram {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  user-select: none;
  white-space: nowrap;
  font-family: var(--font-serif);
  font-weight: 500;
  line-height: 1;
  color: var(--ink);
  opacity: 0.04;
  font-size: clamp(9rem, 34vw, 28rem);
}
</style>
