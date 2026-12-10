<script setup lang="ts">
import EditorialDivider from './EditorialDivider.vue'

interface ScheduleItem {
  time: string
  title: string
  text: string
  icon: string
}

const items: ScheduleItem[] = [
  {
    time: '1:00 p.m.',
    title: 'Ceremonia cristiana',
    text: 'Nuestro pacto matrimonial delante de Dios.',
    icon: 'M9 14a4.5 4.5 0 1 0 0-9 4.5 4.5 0 0 0 0 9Zm6 5a4.5 4.5 0 1 0 0-9 4.5 4.5 0 0 0 0 9ZM9.5 5 8 2.5h2.5L12 5',
  },
  {
    time: '2:00 p.m.',
    title: 'Recepción y bienvenida',
    text: 'Saludos, abrazos y comienzo de la tarde.',
    icon: 'M7 3 5 9a3 3 0 0 0 6 0L9 3H7Zm1 9v8m-3 0h6M17 3l-2 6a3 3 0 0 0 6 0l-2-6h-2Zm1 9v8m-3 0h6',
  },
  {
    time: '2:30 p.m.',
    title: 'Comida',
    text: 'Compartir juntos la mesa y la conversación.',
    icon: 'M7 3v7a2 2 0 0 0 2 2v9M7 3v5m4-5v7a2 2 0 0 1-2 2M11 3v5m6-5c-1.5 1-2.5 3-2.5 5.5 0 2 1 3 2.5 3V21V3Z',
  },
  {
    time: '4:00 p.m.',
    title: 'Fotos y momentos especiales',
    text: 'Recuerdos con familia y amigos.',
    icon: 'M4 8h3l2-2.5h6L17 8h3a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V9a1 1 0 0 1 1-1Zm8 9.5a4 4 0 1 0 0-8 4 4 0 0 0 0 8Z',
  },
  {
    time: '5:00 p.m.',
    title: 'Celebración',
    text: 'Música, convivencia y gratitud.',
    icon: 'M9 18.5a2.5 2.5 0 1 1-5 0 2.5 2.5 0 0 1 5 0Zm0 0V5l11-2v13.5m0 0a2.5 2.5 0 1 1-5 0 2.5 2.5 0 0 1 5 0ZM9 9l11-2',
  },
  {
    time: '8:00 p.m.',
    title: 'Cierre',
    text: 'Gracias por acompañarnos este día.',
    icon: 'M12 20.5S4 15 4 9.5A4.5 4.5 0 0 1 12 7a4.5 4.5 0 0 1 8 2.5c0 5.5-8 11-8 11Z',
  },
]
</script>

<template>
  <section class="itinerary-section">
    <header class="section-intro">
      <p class="eyebrow">12 de diciembre de 2026</p>
      <h1 class="section-heading">Programa del día</h1>
      <EditorialDivider class="section-divider" />
    </header>

    <ol class="timeline">
      <li aria-hidden="true" class="timeline__rail" />

      <li
        v-for="item in items"
        :key="item.time"
        class="timeline__item"
      >
        <div class="timeline__node" aria-hidden="true">
          <svg
            viewBox="0 0 24 24"
            class="timeline__icon"
            fill="none"
            stroke="currentColor"
            stroke-width="1.4"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path :d="item.icon" />
          </svg>
        </div>

        <div class="editorial-card timeline__card">
          <div class="timeline__row">
            <h2 class="timeline__title">{{ item.title }}</h2>
            <p class="timeline__time">{{ item.time }}</p>
          </div>
          <p class="timeline__text">{{ item.text }}</p>
        </div>
      </li>
    </ol>
  </section>
</template>

<style scoped>
.itinerary-section {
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

.section-divider {
  margin-top: 0.75rem;
}

.timeline {
  position: relative;
  flex: 1 1 auto;
  min-height: 0;
  margin: 0.9rem 0 0;
  padding: 0;
  list-style: none;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 0.45rem;
}

.timeline__rail {
  position: absolute;
  top: 0.75rem;
  bottom: 0.75rem;
  left: 19px;
  width: 1px;
  background: linear-gradient(to bottom, transparent, var(--line), transparent);
}

.timeline__item {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-height: 0;
}

.timeline__node {
  position: relative;
  z-index: 10;
  display: flex;
  height: 2.4rem;
  width: 2.4rem;
  flex: none;
  align-items: center;
  justify-content: center;
  border-radius: 9999px;
  border: 1px solid var(--line);
  background-color: var(--ivory);
  box-shadow: var(--shadow-soft);
}

.timeline__icon {
  height: 1.05rem;
  width: 1.05rem;
  color: var(--stone);
}

.timeline__card {
  flex: 1 1 auto;
  min-width: 0;
  border-radius: 1rem;
  padding: 0.55rem 0.9rem;
}

.timeline__row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.5rem;
}

.timeline__title {
  font-family: var(--font-serif);
  font-size: 1.0625rem;
  font-weight: 500;
  line-height: 1.15;
  color: var(--ink);
}

.timeline__time {
  flex: none;
  font-family: var(--font-serif);
  font-size: 0.9375rem;
  font-style: italic;
  color: var(--stone);
}

.timeline__text {
  margin-top: 0.15rem;
  font-size: 0.75rem;
  line-height: 1.35;
  color: rgba(74, 67, 61, 0.72);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
</style>
