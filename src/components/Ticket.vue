<script setup lang="ts">
import { useQRCode } from '@vueuse/integrations/useQRCode'
import EditorialDivider from './EditorialDivider.vue'

const qrcode = useQRCode('Hello World!', {
  margin: 1,
  width: 240,
  color: {
    dark: '#4A433D',
    light: '#FAF8F2',
  },
})
</script>

<template>
  <section class="ticket-section">
    <header class="section-intro">
      <p class="eyebrow">Pase de acceso</p>
      <h1 class="section-heading">Tu boleto</h1>
      <EditorialDivider class="section-divider" />
    </header>

    <article class="editorial-card ticket-card">
      <div class="ticket-top">
        <p class="ticket-monogram">K &amp; D</p>
        <h2 class="ticket-couple">
          Kamila <span class="ticket-amp">&amp;</span> David
        </h2>
        <p class="ticket-meta">12 de diciembre de 2026 · Cocoyoc, Morelos</p>
      </div>

      <div class="ticket-perforation" aria-hidden="true">
        <span class="ticket-notch ticket-notch--left" />
        <span class="ticket-dash" />
        <span class="ticket-diamond" />
        <span class="ticket-dash" />
        <span class="ticket-notch ticket-notch--right" />
      </div>

      <div class="ticket-bottom">
        <div class="qr-frame">
          <img
            v-if="qrcode"
            :src="qrcode"
            alt="Código QR de acceso"
            class="qr-image"
          />
          <div v-else class="qr-placeholder" aria-hidden="true" />
        </div>

        <p class="ticket-note">
          Presenta este código QR en la recepción para registrar tu llegada.
        </p>
      </div>
    </article>
  </section>
</template>

<style scoped>
.ticket-section {
  height: 100%;
  min-height: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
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

.ticket-card {
  position: relative;
  width: 100%;
  overflow: hidden;
  text-align: center;
}

.ticket-top {
  padding: clamp(1.15rem, 2.6vh, 1.75rem) 1.25rem clamp(0.9rem, 2vh, 1.35rem);
}

.ticket-monogram {
  font-family: var(--font-serif);
  font-size: 0.8125rem;
  letter-spacing: 0.42em;
  color: var(--stone);
}

.ticket-couple {
  margin-top: 0.35rem;
  font-family: var(--font-serif);
  font-size: clamp(1.75rem, 6.5vw, 2.1rem);
  font-weight: 500;
  line-height: 1.08;
  color: var(--ink);
}

.ticket-amp {
  font-weight: 400;
  font-style: italic;
  color: var(--stone);
}

.ticket-meta {
  margin-top: 0.45rem;
  font-family: var(--font-serif);
  font-size: 0.9375rem;
  color: var(--stone);
}

.ticket-perforation {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  padding-inline: 1.25rem;
  height: 1.25rem;
}

.ticket-notch {
  position: absolute;
  top: 50%;
  width: 1.15rem;
  height: 1.15rem;
  transform: translateY(-50%);
  border-radius: 9999px;
  background-color: var(--ivory);
  border: 1px solid var(--line);
}

.ticket-notch--left {
  left: -0.6rem;
}

.ticket-notch--right {
  right: -0.6rem;
}

.ticket-dash {
  flex: 1 1 auto;
  height: 1px;
  border-top: 1px dashed var(--paper-line);
}

.ticket-diamond {
  width: 0.28rem;
  height: 0.28rem;
  transform: rotate(45deg);
  background-color: rgba(125, 116, 107, 0.45);
}

.ticket-bottom {
  padding: clamp(0.9rem, 2vh, 1.35rem) 1.25rem clamp(1.2rem, 2.8vh, 1.75rem);
}

.qr-frame {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.75rem;
  border-radius: 1.15rem;
  border: 1px solid var(--line);
  background-color: var(--ivory);
  box-shadow: var(--shadow-soft);
}

.qr-image,
.qr-placeholder {
  display: block;
  width: clamp(9rem, 24vh, 12rem);
  height: clamp(9rem, 24vh, 12rem);
  border-radius: 0.5rem;
}

.ticket-note {
  margin: 1rem auto 0;
  max-width: 16.5rem;
  font-size: 0.75rem;
  line-height: 1.5;
  color: var(--stone);
}
</style>
