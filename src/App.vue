<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import PaperTexture from './components/PaperTexture.vue'
import SectionAtmosphere from './components/SectionAtmosphere.vue'
import EditorialDivider from './components/EditorialDivider.vue'
import Ticket from './components/Ticket.vue'
import Itinerary from './components/Itinerary.vue'
import Map from './components/Map.vue'

type TabKey = 'ticket' | 'itinerary' | 'map'

const CODE_QUERY_PARAM = 'code'
const ACCESS_CODE = 'kd'

const tabs: { key: TabKey; label: string }[] = [
  { key: 'ticket', label: 'Boleto' },
  { key: 'itinerary', label: 'Itinerario' },
  { key: 'map', label: 'Asientos' },
]

function isValidAccessCode(value: string): boolean {
  return value.trim().toLowerCase() === ACCESS_CODE
}

function readUnlockedFromUrl(): boolean {
  const raw = new URLSearchParams(window.location.search).get(CODE_QUERY_PARAM) ?? ''
  return isValidAccessCode(raw)
}

function syncUnlockedToUrl(unlocked: boolean) {
  const url = new URL(window.location.href)
  if (unlocked) {
    url.searchParams.set(CODE_QUERY_PARAM, ACCESS_CODE)
  } else {
    url.searchParams.delete(CODE_QUERY_PARAM)
  }
  const nextUrl = `${url.pathname}${url.search}${url.hash}`
  const currentUrl = `${window.location.pathname}${window.location.search}${window.location.hash}`
  if (nextUrl !== currentUrl) {
    window.history.pushState(null, '', nextUrl)
  }
}

const activeTab = ref<TabKey>('ticket')
const codeInput = ref('')
const isUnlocked = ref(readUnlockedFromUrl())
const formError = ref('')

function handleSubmit() {
  const trimmed = codeInput.value.trim()
  if (!trimmed) {
    formError.value = 'Por favor escribe la clave de acceso.'
    return
  }
  if (!isValidAccessCode(trimmed)) {
    formError.value = 'Clave incorrecta. Intenta con las primeras letras de la novia y el novio.'
    return
  }
  formError.value = ''
  isUnlocked.value = true
  activeTab.value = 'ticket'
  syncUnlockedToUrl(true)
}

function handlePopState() {
  isUnlocked.value = readUnlockedFromUrl()
  formError.value = ''
}

onMounted(() => {
  window.addEventListener('popstate', handlePopState)
})

onBeforeUnmount(() => {
  window.removeEventListener('popstate', handlePopState)
})
</script>

<template>
  <PaperTexture />

  <!-- Pantalla de acceso -->
  <main v-if="!isUnlocked" class="gate-screen">
    <SectionAtmosphere />

    <div class="gate-container fade-up">
      <p class="gate-monogram">K &amp; D</p>
      <p class="eyebrow gate-eyebrow">Pase de invitado</p>
      <h1 class="gate-title">
        Kamila <span class="gate-amp">&amp;</span> David
      </h1>
      <p class="gate-meta">
        <span>12 de diciembre de 2026</span>
        <span aria-hidden="true" class="gate-dot" />
        <span>Cocoyoc, Morelos</span>
      </p>

      <EditorialDivider class="gate-divider" />

      <form class="editorial-card gate-card" novalidate @submit.prevent="handleSubmit">
        <label for="invite-code" class="gate-label">
          Clave de acceso
        </label>
        <p class="gate-hint">
          Primeras letras de los nombres de la novia y el novio
        </p>

        <input
          id="invite-code"
          v-model="codeInput"
          type="text"
          autocomplete="off"
          autocapitalize="characters"
          placeholder="••"
          required
          class="paper-input gate-input"
          :class="{ 'paper-input--error': formError }"
          :aria-invalid="Boolean(formError)"
          :aria-describedby="formError ? 'invite-code-error' : undefined"
          @input="formError = ''"
        />

        <p v-if="formError" id="invite-code-error" role="alert" class="gate-error">
          {{ formError }}
        </p>

        <button type="submit" class="paper-btn gate-submit">
          Ingresar
        </button>
      </form>
    </div>
  </main>

  <!-- Aplicación principal del pase (sin scroll, enfocada en móvil) -->
  <div v-else class="app-shell">
    <SectionAtmosphere />

    <main class="main-stage">
      <div v-show="activeTab === 'ticket'" class="stage-view fade-up">
        <Ticket />
      </div>
      <div v-show="activeTab === 'itinerary'" class="stage-view fade-up">
        <Itinerary />
      </div>
      <div v-show="activeTab === 'map'" class="stage-view fade-up">
        <Map />
      </div>
    </main>

    <!-- Menú flotante fijo en la parte inferior -->
    <nav aria-label="Navegación principal" class="bottom-dock">
      <div class="bottom-dock__pill" role="tablist" aria-label="Secciones del pase">
        <button
          v-for="tab in tabs"
          :key="tab.key"
          type="button"
          role="tab"
          :aria-selected="activeTab === tab.key"
          class="bottom-dock__btn"
          :class="{ 'is-active': activeTab === tab.key }"
          @click="activeTab = tab.key"
        >
          {{ tab.label }}
        </button>
      </div>
    </nav>
  </div>
</template>

<style scoped>
/* === Pantalla de código de invitación === */
.gate-screen {
  position: relative;
  height: 100%;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: max(1rem, env(safe-area-inset-top)) 1.25rem max(1.25rem, env(safe-area-inset-bottom));
}

.gate-container {
  position: relative;
  z-index: 10;
  width: 100%;
  max-width: 26rem;
  text-align: center;
}

.gate-monogram {
  font-family: var(--font-serif);
  font-size: 0.9375rem;
  letter-spacing: 0.45em;
  color: var(--stone);
}

.gate-eyebrow {
  margin-top: 0.8rem;
}

.gate-title {
  margin-top: 0.5rem;
  font-size: clamp(2.5rem, 11vw, 3.5rem);
  font-weight: 500;
  line-height: 1.02;
  letter-spacing: -0.015em;
  color: var(--ink);
}

.gate-amp {
  font-weight: 400;
  font-style: italic;
  color: var(--stone);
}

.gate-meta {
  margin-top: 0.75rem;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.55rem;
  font-family: var(--font-serif);
  font-size: 1rem;
  color: rgba(74, 67, 61, 0.88);
}

.gate-dot {
  height: 0.25rem;
  width: 0.25rem;
  border-radius: 9999px;
  background-color: rgba(125, 116, 107, 0.45);
}

.gate-divider {
  margin-top: 1.25rem;
}

.gate-card {
  margin-top: 1.35rem;
  padding: 1.5rem 1.35rem;
  text-align: left;
}

.gate-label {
  display: block;
  font-size: 0.875rem;
  font-weight: 500;
  color: rgba(74, 67, 61, 0.85);
}

.gate-hint {
  margin-top: 0.3rem;
  font-size: 0.8125rem;
  line-height: 1.5;
  color: var(--stone);
}

.gate-input {
  margin-top: 0.9rem;
  text-align: center;
  font-family: var(--font-serif);
  font-size: 1.25rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.gate-error {
  margin-top: 0.5rem;
  font-size: 0.75rem;
  font-weight: 500;
  color: var(--clay);
}

.gate-submit {
  margin-top: 1rem;
  width: 100%;
}

/* === App Shell sin scroll === */
.app-shell {
  position: relative;
  height: 100%;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* === Escenario principal (altura fija al viewport, sin scroll) === */
.main-stage {
  position: relative;
  z-index: 10;
  flex: 1 1 auto;
  min-height: 0;
  overflow: hidden;
  width: 100%;
  max-width: 28rem;
  margin-inline: auto;
  padding: max(1.1rem, env(safe-area-inset-top)) 1rem calc(5.25rem + env(safe-area-inset-bottom));
  display: flex;
  flex-direction: column;
}

.stage-view {
  height: 100%;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

/* === Menú inferior flotante === */
.bottom-dock {
  position: fixed;
  inset-inline: 0;
  bottom: max(1rem, env(safe-area-inset-bottom));
  z-index: 45;
  display: flex;
  justify-content: center;
  padding-inline: 1rem;
  pointer-events: none;
}

.bottom-dock__pill {
  pointer-events: auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  width: 100%;
  max-width: 22rem;
  gap: 0.25rem;
  border-radius: 9999px;
  border: 1px solid var(--paper-line);
  background-color: rgba(250, 248, 242, 0.92);
  padding: 0.3rem;
  box-shadow: var(--shadow-lift);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
}

.bottom-dock__btn {
  cursor: pointer;
  border: none;
  background: transparent;
  border-radius: 9999px;
  padding: 0.6rem 0.5rem;
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--stone);
  transition:
    background-color 0.3s var(--ease-editorial),
    color 0.3s var(--ease-editorial);
}

.bottom-dock__btn.is-active {
  background-color: var(--paper);
  color: var(--ink);
}
</style>
