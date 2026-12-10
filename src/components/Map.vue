<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import Panzoom, { type PanzoomObject } from '@panzoom/panzoom'
import mapSvg from '../assets/map.svg'
import EditorialDivider from './EditorialDivider.vue'

const viewportRef = ref<HTMLElement | null>(null)
const canvasRef = ref<HTMLElement | null>(null)
let panzoomInstance: PanzoomObject | null = null

function handleWheel(event: WheelEvent) {
  panzoomInstance?.zoomWithWheel(event)
}

onMounted(() => {
  if (!canvasRef.value) return
  panzoomInstance = Panzoom(canvasRef.value, {
    maxScale: 5,
    minScale: 1,
    contain: 'outside',
  })
  viewportRef.value?.addEventListener('wheel', handleWheel, { passive: false })
})

onBeforeUnmount(() => {
  viewportRef.value?.removeEventListener('wheel', handleWheel)
  panzoomInstance?.destroy()
  panzoomInstance = null
})
</script>

<template>
  <section class="map-section">
    <header class="section-intro">
      <p class="eyebrow">Distribución del salón</p>
      <h1 class="section-heading">Mapa de asientos</h1>
      <p class="section-subtitle">
        Pellizca y desliza para ubicar tu mesa.
      </p>
      <EditorialDivider class="section-divider" />
    </header>

    <div class="editorial-card map-card">
      <div ref="viewportRef" class="map-viewport">
        <div ref="canvasRef" class="map-canvas">
          <img
            :src="mapSvg"
            alt="Mapa de distribución de mesas y asientos"
            class="map-image"
            draggable="false"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.map-section {
  height: 100%;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.section-intro {
  flex: none;
  text-align: center;
}

.section-heading {
  margin-top: 0.35rem;
  font-size: clamp(1.75rem, 6vw, 2.25rem);
}

.section-subtitle {
  margin-top: 0.35rem;
  font-size: 0.8125rem;
  color: rgba(74, 67, 61, 0.65);
}

.section-divider {
  margin-top: 0.75rem;
}

.map-card {
  flex: 1 1 auto;
  min-height: 0;
  margin-top: 1rem;
  padding: 0.65rem;
  display: flex;
}

.map-viewport {
  position: relative;
  flex: 1 1 auto;
  min-height: 0;
  width: 100%;
  overflow: hidden;
  border-radius: 1rem;
  border: 1px solid var(--line);
  background-color: var(--ivory);
  touch-action: none;
}

.map-canvas {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

.map-image {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  user-select: none;
  pointer-events: none;
}
</style>
