<script setup lang="ts">
import EditorialDivider from './EditorialDivider.vue'

interface ScheduleItem {
  time: string
  title: string
  icon: string
  important?: boolean
}

const ALERT_ICON =
  'M10.3 3.9 2.8 17a2 2 0 0 0 1.7 3h15a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0ZM12 9v4M12 16.5h.01'

const items: ScheduleItem[] = [
  {
    time: '1:00 p.m.',
    title: 'Recepción',
    icon: 'M4 20h16M7 20V9a5 5 0 0 1 10 0v11M14 14h.01',
  },
  {
    time: '1:45 p.m.',
    title: 'Cierre de puertas',
    icon: ALERT_ICON,
    important: true,
  },
  {
    time: '2:00 p.m.',
    title: 'Ceremonia religiosa',
    icon: 'M9 14a4.5 4.5 0 1 0 0-9 4.5 4.5 0 0 0 0 9Zm6 5a4.5 4.5 0 1 0 0-9 4.5 4.5 0 0 0 0 9ZM9.5 5 8 2.5h2.5L12 5',
  },
  {
    time: '3:00 p.m.',
    title: 'Cóctel de bienvenida',
    icon: 'M5 5h14l-7 7.5V20M8.5 20h7M15.5 5l2.5-2.5',
  },
  {
    time: '4:00 p.m.',
    title: 'Banquete',
    icon: 'M7 3v7a2 2 0 0 0 2 2v9M7 3v5m4-5v7a2 2 0 0 1-2 2M11 3v5m6-5c-1.5 1-2.5 3-2.5 5.5 0 2 1 3 2.5 3V21V3Z',
  },
  {
    time: '5:00 p.m.',
    title: 'Brindis y vals',
    icon: 'M7 3 5 9a3 3 0 0 0 6 0L9 3H7Zm1 9v8m-3 0h6M17 3l-2 6a3 3 0 0 0 6 0l-2-6h-2Zm1 9v8m-3 0h6',
  },
  {
    time: '6:00 p.m.',
    title: 'Corte de pastel',
    icon: 'M3 20h18M5 20v-5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v5M8 13v-3a1.5 1.5 0 0 1 1.5-1.5h5A1.5 1.5 0 0 1 16 10v3M12 8.5V6M12 3.5c.8 1 .8 1.8 0 2.3-.8-.5-.8-1.3 0-2.3Z',
  },
  {
    time: '7:00 p.m.',
    title: 'Barra de esquites',
    icon: 'M6 10h12M7 10l1.2 9.5a1 1 0 0 0 1 .9h5.6a1 1 0 0 0 1-.9L17 10M14.5 10 17 5M9.5 7c0-1 .8-1.5.8-2.5M12.5 7c0-1 .8-1.5.8-2.5',
  },
  {
    time: '8:00 p.m.',
    title: 'Despedida',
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

    <div class="timeline-scroll">
      <ol class="timeline">
        <li aria-hidden="true" class="timeline__rail" />

        <li
          v-for="item in items"
          :key="item.time"
          class="timeline__item"
        >
          <div
            class="timeline__node"
            :class="{ 'timeline__node--alert': item.important }"
            aria-hidden="true"
          >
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

          <div
            class="editorial-card timeline__card"
            :class="{ 'timeline__card--alert': item.important }"
          >
            <div class="timeline__row">
              <h2 class="timeline__title">
                <svg
                  v-if="item.important"
                  viewBox="0 0 24 24"
                  class="timeline__alert-badge"
                  aria-hidden="true"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.75"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path :d="ALERT_ICON" />
                </svg>
                <span>{{ item.title }}</span>
              </h2>
              <p class="timeline__time">{{ item.time }}</p>
            </div>
          </div>
        </li>
      </ol>
    </div>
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
  margin-top: 0.7rem;
}

.timeline-scroll {
  flex: 1 1 auto;
  min-height: 0;
  margin-top: 0.85rem;
  overflow-y: auto;
  overscroll-behavior: contain;
  -webkit-overflow-scrolling: touch;
}

.timeline {
  --node-size: clamp(1.9rem, 4.3vh, 2.2rem);
  position: relative;
  min-height: 100%;
  margin: 0;
  padding: 0.1rem 0;
  list-style: none;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 0.35rem;
}

.timeline__rail {
  position: absolute;
  top: calc(var(--node-size) / 2);
  bottom: calc(var(--node-size) / 2);
  left: calc(var(--node-size) / 2);
  width: 1px;
  background: linear-gradient(to bottom, transparent, var(--line), transparent);
}

.timeline__item {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.65rem;
  min-height: 0;
}

.timeline__node {
  position: relative;
  z-index: 10;
  display: flex;
  height: var(--node-size);
  width: var(--node-size);
  flex: none;
  align-items: center;
  justify-content: center;
  border-radius: 9999px;
  border: 1px solid var(--line);
  background-color: var(--ivory);
  box-shadow: var(--shadow-soft);
}

.timeline__node--alert {
  border-color: rgba(176, 105, 79, 0.55);
  background-color: var(--chamomile-soft);
  box-shadow: 0 4px 16px -6px rgba(176, 105, 79, 0.35);
}

.timeline__icon {
  height: 0.95rem;
  width: 0.95rem;
  color: var(--stone);
}

.timeline__node--alert .timeline__icon {
  color: var(--clay);
}

.timeline__card {
  flex: 1 1 auto;
  min-width: 0;
  border-radius: 0.95rem;
  padding: clamp(0.4rem, 1vh, 0.58rem) 0.85rem;
}

.timeline__card--alert {
  border-color: rgba(176, 105, 79, 0.45);
  background-color: rgba(250, 240, 212, 0.58);
  box-shadow: 0 6px 22px -12px rgba(176, 105, 79, 0.28);
}

.timeline__row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.timeline__title {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  min-width: 0;
  font-family: var(--font-serif);
  font-size: clamp(0.98rem, 4.1vw, 1.08rem);
  font-weight: 500;
  line-height: 1.2;
  color: var(--ink);
}

.timeline__card--alert .timeline__title {
  color: var(--clay);
  font-weight: 600;
}

.timeline__alert-badge {
  flex: none;
  height: 0.85rem;
  width: 0.85rem;
  color: var(--clay);
}

.timeline__time {
  flex: none;
  font-family: var(--font-serif);
  font-size: clamp(0.875rem, 3.6vw, 0.95rem);
  font-style: italic;
  color: var(--stone);
}

.timeline__card--alert .timeline__time {
  color: var(--clay);
  font-weight: 600;
}
</style>
