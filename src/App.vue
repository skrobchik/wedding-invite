<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import PaperTexture from './components/PaperTexture.vue'
import SectionAtmosphere from './components/SectionAtmosphere.vue'
import EditorialDivider from './components/EditorialDivider.vue'
import Ticket from './components/Ticket.vue'
import Itinerary from './components/Itinerary.vue'
import Map from './components/Map.vue'

type TabKey = 'ticket' | 'itinerary' | 'map'

const ACCESS_CODE_ENABLED = false
const TICKET_SCREEN_ENABLED = false

const CODE_QUERY_PARAM = 'code'
const ACCESS_CODE = 'kd'
const COMPACT_HEIGHT_THRESHOLD = 580
const KEYBOARD_OPEN_DELTA = 120

const allTabs: { key: TabKey; label: string }[] = [
  { key: 'ticket', label: 'Boleto' },
  { key: 'itinerary', label: 'Itinerario' },
  { key: 'map', label: 'Asientos' },
]

const tabs = allTabs.filter((tab) => TICKET_SCREEN_ENABLED || tab.key !== 'ticket')
const defaultTab: TabKey = TICKET_SCREEN_ENABLED ? 'ticket' : 'itinerary'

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

const activeTab = ref<TabKey>(defaultTab)
const codeInput = ref('')
const isUnlocked = ref(!ACCESS_CODE_ENABLED || readUnlockedFromUrl())
const formError = ref('')

const gateScrollRef = ref<HTMLElement | null>(null)
const codeInputRef = ref<HTMLInputElement | null>(null)
const submitBtnRef = ref<HTMLButtonElement | null>(null)
const isGateCompact = ref(false)
const gateViewportHeight = ref<number | null>(null)
const gateViewportOffsetTop = ref(0)

const gateScreenStyle = computed(() => {
  if (gateViewportHeight.value === null) return undefined
  return {
    height: `${gateViewportHeight.value}px`,
    top: `${gateViewportOffsetTop.value}px`,
  }
})

let lastViewportWidth = 0
let baselineViewportHeight = 0
let expandCompactTimer: number | undefined
let ensureVisibleTimer: number | undefined

function clearGateTimers() {
  if (expandCompactTimer !== undefined) {
    window.clearTimeout(expandCompactTimer)
    expandCompactTimer = undefined
  }
  if (ensureVisibleTimer !== undefined) {
    window.clearTimeout(ensureVisibleTimer)
    ensureVisibleTimer = undefined
  }
}

function ensureGateControlsVisible() {
  const scrollEl = gateScrollRef.value
  const submitEl = submitBtnRef.value
  if (!scrollEl || !submitEl) return
  if (scrollEl.scrollHeight <= scrollEl.clientHeight) return

  const scrollRect = scrollEl.getBoundingClientRect()
  const submitRect = submitEl.getBoundingClientRect()
  const bottomPadding = 12
  const overflowBottom = submitRect.bottom - (scrollRect.bottom - bottomPadding)

  if (overflowBottom > 0) {
    let targetScrollTop = scrollEl.scrollTop + overflowBottom
    const inputEl = codeInputRef.value
    if (inputEl) {
      const inputRect = inputEl.getBoundingClientRect()
      const maxScrollToKeepInputVisible =
        scrollEl.scrollTop + (inputRect.top - (scrollRect.top + 8))
      targetScrollTop = Math.min(targetScrollTop, Math.max(0, maxScrollToKeepInputVisible))
    }
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
    scrollEl.scrollTo({
      top: targetScrollTop,
      behavior: reducedMotion ? 'auto' : 'smooth',
    })
  }
}

function scheduleEnsureGateControlsVisible() {
  if (ensureVisibleTimer !== undefined) {
    window.clearTimeout(ensureVisibleTimer)
    ensureVisibleTimer = undefined
  }
  void nextTick(() => {
    ensureGateControlsVisible()
  })
  ensureVisibleTimer = window.setTimeout(() => {
    ensureVisibleTimer = undefined
    ensureGateControlsVisible()
  }, 260)
}

function updateGateViewport() {
  if (isUnlocked.value) {
    clearGateTimers()
    gateViewportHeight.value = null
    gateViewportOffsetTop.value = 0
    isGateCompact.value = false
    return
  }

  const vv = window.visualViewport
  const scale = vv?.scale ?? 1
  if (scale > 1.02) {
    gateViewportHeight.value = null
    gateViewportOffsetTop.value = 0
    return
  }

  const width = vv ? vv.width : window.innerWidth
  const height = vv ? vv.height : window.innerHeight
  const offsetTop = vv ? vv.offsetTop : 0

  if (lastViewportWidth === 0 || Math.abs(width - lastViewportWidth) > 20) {
    lastViewportWidth = width
    baselineViewportHeight = Math.max(window.innerHeight, height)
  } else if (height > baselineViewportHeight) {
    baselineViewportHeight = height
  }

  const keyboardOpen = baselineViewportHeight - height > KEYBOARD_OPEN_DELTA
  const shouldBeCompact = height < COMPACT_HEIGHT_THRESHOLD || (keyboardOpen && height < 660)

  if (vv && (Math.abs(height - window.innerHeight) > 1 || offsetTop > 1)) {
    gateViewportHeight.value = Math.round(height)
    gateViewportOffsetTop.value = Math.max(0, Math.round(offsetTop))
  } else {
    gateViewportHeight.value = null
    gateViewportOffsetTop.value = 0
  }

  if (shouldBeCompact) {
    if (expandCompactTimer !== undefined) {
      window.clearTimeout(expandCompactTimer)
      expandCompactTimer = undefined
    }
    isGateCompact.value = true
    scheduleEnsureGateControlsVisible()
  } else if (isGateCompact.value && expandCompactTimer === undefined) {
    // Retrasar ligeramente la expansión evita que el botón se mueva al tocar "Ingresar"
    expandCompactTimer = window.setTimeout(() => {
      expandCompactTimer = undefined
      isGateCompact.value = false
      if (window.scrollY !== 0) {
        window.scrollTo(0, 0)
      }
    }, 140)
  }
}

function handleCodeInputFocus() {
  updateGateViewport()
  scheduleEnsureGateControlsVisible()
}

function handleSubmit() {
  const trimmed = codeInput.value.trim()
  if (!trimmed) {
    formError.value = 'Por favor escribe la clave de acceso.'
    scheduleEnsureGateControlsVisible()
    return
  }
  if (!isValidAccessCode(trimmed)) {
    formError.value = 'Clave incorrecta. Intenta con las primeras letras de la novia y el novio.'
    scheduleEnsureGateControlsVisible()
    return
  }
  codeInputRef.value?.blur()
  formError.value = ''
  isUnlocked.value = true
  activeTab.value = defaultTab
  syncUnlockedToUrl(true)
  window.scrollTo(0, 0)
}

function handlePopState() {
  isUnlocked.value = !ACCESS_CODE_ENABLED || readUnlockedFromUrl()
  formError.value = ''
}

watch(isUnlocked, (unlocked) => {
  if (!unlocked) {
    lastViewportWidth = 0
    void nextTick(() => {
      updateGateViewport()
    })
  } else {
    clearGateTimers()
    gateViewportHeight.value = null
    gateViewportOffsetTop.value = 0
    isGateCompact.value = false
  }
})

onMounted(() => {
  window.addEventListener('popstate', handlePopState)
  window.addEventListener('resize', updateGateViewport)
  window.visualViewport?.addEventListener('resize', updateGateViewport)
  window.visualViewport?.addEventListener('scroll', updateGateViewport)
  updateGateViewport()
})

onBeforeUnmount(() => {
  clearGateTimers()
  window.removeEventListener('popstate', handlePopState)
  window.removeEventListener('resize', updateGateViewport)
  window.visualViewport?.removeEventListener('resize', updateGateViewport)
  window.visualViewport?.removeEventListener('scroll', updateGateViewport)
})
</script>

<template>
  <PaperTexture />

  <!-- Pantalla de acceso -->
  <main
    v-if="ACCESS_CODE_ENABLED && !isUnlocked"
    class="gate-screen"
    :class="{ 'gate-screen--compact': isGateCompact }"
    :style="gateScreenStyle"
  >
    <SectionAtmosphere />

    <div ref="gateScrollRef" class="gate-scroll">
      <div class="gate-container fade-up">
        <header class="gate-header">
          <div class="gate-header-extra">
            <div class="gate-header-extra__inner">
              <p class="gate-monogram">K &amp; D</p>
              <p class="eyebrow gate-eyebrow">Pase de invitado</p>
            </div>
          </div>

          <h1 class="gate-title">
            Kamila <span class="gate-amp">&amp;</span> David
          </h1>

          <div class="gate-header-extra">
            <div class="gate-header-extra__inner">
              <p class="gate-meta">
                <span>12 de diciembre de 2026</span>
                <span aria-hidden="true" class="gate-dot" />
                <span>Cocoyoc, Morelos</span>
              </p>

              <EditorialDivider class="gate-divider" />
            </div>
          </div>
        </header>

        <form class="editorial-card gate-card" novalidate @submit.prevent="handleSubmit">
          <label for="invite-code" class="gate-label">
            Clave de acceso
          </label>
          <p class="gate-hint">
            Primeras letras de los nombres de la novia y el novio
          </p>

          <input
            ref="codeInputRef"
            id="invite-code"
            v-model="codeInput"
            type="text"
            autocomplete="off"
            autocorrect="off"
            autocapitalize="characters"
            spellcheck="false"
            enterkeyhint="go"
            placeholder="••"
            required
            class="paper-input gate-input"
            :class="{ 'paper-input--error': formError }"
            :aria-invalid="Boolean(formError)"
            :aria-describedby="formError ? 'invite-code-error' : undefined"
            @focus="handleCodeInputFocus"
            @input="formError = ''"
          />

          <p v-if="formError" id="invite-code-error" role="alert" class="gate-error">
            {{ formError }}
          </p>

          <button ref="submitBtnRef" type="submit" class="paper-btn gate-submit">
            Ingresar
          </button>
        </form>
      </div>
    </div>
  </main>

  <!-- Aplicación principal del pase (sin scroll, enfocada en móvil) -->
  <div v-else class="app-shell">
    <SectionAtmosphere />

    <main class="main-stage">
      <div v-if="TICKET_SCREEN_ENABLED" v-show="activeTab === 'ticket'" class="stage-view fade-up">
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
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 100%;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.gate-scroll {
  position: relative;
  z-index: 10;
  flex: 1 1 auto;
  min-height: 0;
  width: 100%;
  overflow-y: auto;
  overscroll-behavior: contain;
  -webkit-overflow-scrolling: touch;
  display: flex;
  flex-direction: column;
  padding: max(1rem, env(safe-area-inset-top)) 1.25rem max(1.25rem, env(safe-area-inset-bottom));
  transition: padding 0.24s var(--ease-editorial);
}

.gate-container {
  width: 100%;
  max-width: 26rem;
  margin: auto;
  text-align: center;
}

.gate-header-extra {
  display: grid;
  grid-template-rows: 1fr;
  opacity: 1;
  transition:
    grid-template-rows 0.24s var(--ease-editorial),
    opacity 0.2s var(--ease-editorial);
}

.gate-header-extra__inner {
  min-height: 0;
  overflow: hidden;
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
  transition:
    margin-top 0.24s var(--ease-editorial),
    font-size 0.24s var(--ease-editorial);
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
  transition:
    margin-top 0.24s var(--ease-editorial),
    padding 0.24s var(--ease-editorial);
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

/* Modo compacto al abrir el teclado o en pantallas bajas para mantener visible el botón */
.gate-screen--compact .gate-scroll {
  padding: max(0.5rem, env(safe-area-inset-top)) 1rem 0.75rem;
}

.gate-screen--compact .gate-header-extra {
  grid-template-rows: 0fr;
  opacity: 0;
  pointer-events: none;
}

.gate-screen--compact .gate-title {
  margin-top: 0;
  font-size: clamp(1.5rem, 6.5vw, 2.1rem);
  line-height: 1.05;
}

.gate-screen--compact .gate-card {
  margin-top: 0.65rem;
  padding: 0.9rem 1.1rem;
}

.gate-screen--compact .gate-label {
  font-size: 0.8125rem;
  line-height: 1.3;
}

.gate-screen--compact .gate-hint {
  margin-top: 0.15rem;
  font-size: 0.75rem;
  line-height: 1.35;
}

.gate-screen--compact .gate-input {
  margin-top: 0.55rem;
  padding: 0.55rem 0.9rem;
  font-size: 1.15rem;
}

.gate-screen--compact .gate-error {
  margin-top: 0.35rem;
  line-height: 1.35;
}

.gate-screen--compact .gate-submit {
  margin-top: 0.65rem;
  padding: 0.65rem 1.5rem;
}

@media (max-height: 580px) {
  .gate-scroll {
    padding: max(0.5rem, env(safe-area-inset-top)) 1rem 0.75rem;
  }

  .gate-header-extra {
    grid-template-rows: 0fr;
    opacity: 0;
    pointer-events: none;
  }

  .gate-title {
    margin-top: 0;
    font-size: clamp(1.5rem, 6.5vw, 2.1rem);
    line-height: 1.05;
  }

  .gate-card {
    margin-top: 0.65rem;
    padding: 0.9rem 1.1rem;
  }

  .gate-label {
    font-size: 0.8125rem;
    line-height: 1.3;
  }

  .gate-hint {
    margin-top: 0.15rem;
    font-size: 0.75rem;
    line-height: 1.35;
  }

  .gate-input {
    margin-top: 0.55rem;
    padding: 0.55rem 0.9rem;
    font-size: 1.15rem;
  }

  .gate-error {
    margin-top: 0.35rem;
    line-height: 1.35;
  }

  .gate-submit {
    margin-top: 0.65rem;
    padding: 0.65rem 1.5rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .gate-scroll,
  .gate-header-extra,
  .gate-title,
  .gate-card {
    transition: none;
  }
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
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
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
