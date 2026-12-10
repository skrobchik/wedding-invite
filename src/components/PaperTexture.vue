<script setup lang="ts">
const grainUrl =
  "url(\"data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.82' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E\")"
</script>

<template>
  <div
    aria-hidden="true"
    class="paper-texture"
    :style="{ backgroundImage: grainUrl }"
  />
</template>

<style scoped>
.paper-texture {
  pointer-events: none;
  position: fixed;
  inset: 0;
  z-index: 60;
  opacity: 0.04;
  mix-blend-mode: multiply;
  background-size: 180px 180px;
}
</style>
