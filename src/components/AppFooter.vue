<script setup>
import { ref } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const CONTACT_EMAIL = 'portfolio+ethan.boulard.dev@gmail.com'
const dialog = ref(null)

function openLegal() {
  dialog.value?.showModal()
  document.body.style.overflow = 'hidden'
}

function closeLegal() {
  dialog.value?.close()
}

function onClose() {
  document.body.style.overflow = ''
}

// Clic sur le fond (hors du contenu) = fermeture
function onBackdropClick(e) {
  if (e.target === dialog.value) closeLegal()
}
</script>

<template>
  <footer>
    <p class="footer-copy">
      {{ t('footer.copy') }} ·
      <button type="button" class="legal-link" @click="openLegal">
        {{ t('footer.legal') }}
      </button>
    </p>

    <p class="footer-built">
      {{ t('footer.madeWith') }}
      <a href="https://vuejs.org" target="_blank" rel="noopener noreferrer">Vue 3</a>
      · {{ t('footer.hostedOn') }}
      <a href="https://vercel.com" target="_blank" rel="noopener noreferrer">Vercel</a>
    </p>

    <dialog ref="dialog" class="legal-modal" aria-labelledby="legal-title" @close="onClose" @click="onBackdropClick">
      <div class="legal-content">
        <header class="legal-head">
          <h2 id="legal-title">{{ t('legal.title') }}</h2>
          <button type="button" class="legal-close" :aria-label="t('legal.close')" @click="closeLegal">
            <i class="fa-solid fa-xmark" aria-hidden="true"></i>
          </button>
        </header>

        <section>
          <h3>{{ t('legal.publisherTitle') }}</h3>
          <p>
            Ethan Boulard.<br />
            {{ t('legal.contact') }}
            <a :href="`mailto:${CONTACT_EMAIL}`">{{ CONTACT_EMAIL }}</a>
          </p>
        </section>

        <section>
          <h3>{{ t('legal.hostTitle') }}</h3>
          <p>
            Vercel Inc.<br />
            440 N Barranca Ave #4133, Covina, CA 91723, USA<br />
            <a href="https://vercel.com" target="_blank" rel="noopener noreferrer">vercel.com</a>
          </p>
        </section>

        <section>
          <h3>{{ t('legal.dataTitle') }}</h3>
          <p>{{ t('legal.dataText') }}</p>
          <p>{{ t('legal.emailText') }}</p>
        </section>

        <section>
          <h3>{{ t('legal.thirdTitle') }}</h3>
          <p>{{ t('legal.thirdText') }}</p>
        </section>

        <section>
          <h3>{{ t('legal.ipTitle') }}</h3>
          <p>{{ t('legal.ipText') }}</p>
        </section>
      </div>
    </dialog>
  </footer>
</template>

<style scoped>
footer {
  border-top: 1px solid var(--border);
  padding: 28px 48px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
}

.footer-copy,
.footer-built {
  margin: 0;
  font-family: var(--ff-mono);
  font-size: 0.72rem;
  color: var(--muted);
  letter-spacing: 0.05em;
}

.footer-built a,
.legal-link {
  color: var(--text);
  text-decoration: none;
  border-bottom: 1px solid var(--border-md);
  transition: color 0.2s, border-color 0.2s;
}

.legal-link {
  background: none;
  border-top: 0;
  border-left: 0;
  border-right: 0;
  padding: 0;
  font: inherit;
  letter-spacing: inherit;
  cursor: pointer;
}

.footer-built a:hover,
.footer-built a:focus-visible,
.legal-link:hover,
.legal-link:focus-visible {
  color: var(--accent);
  border-bottom-color: var(--accent);
}

/* ---------- Modal ---------- */
.legal-modal {
  width: min(640px, calc(100vw - 32px));
  max-height: min(80vh, 720px);
  margin: auto;
  padding: 0;
  border: 1px solid var(--border-md);
  border-radius: 6px;
  background: var(--bg, #111);
  color: var(--text);
  overflow: hidden;
}

.legal-modal::backdrop {
  background: rgba(0, 0, 0, 0.6);
}

.legal-modal[open] {
  animation: legal-in 0.18s ease-out;
}

@keyframes legal-in {
  from {
    opacity: 0;
    transform: translateY(8px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

.legal-content {
  max-height: min(80vh, 720px);
  overflow-y: auto;
  padding: 28px 32px 32px;
  font-size: 0.92rem;
  line-height: 1.65;
}

.legal-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  margin-bottom: 20px;
}

.legal-head h2 {
  margin: 0;
  font-size: 1.25rem;
}

.legal-close {
  background: none;
  border: 1px solid var(--border-md);
  border-radius: 4px;
  width: 36px;
  height: 36px;
  color: var(--text);
  cursor: pointer;
  transition: color 0.2s, border-color 0.2s;
}

.legal-close:hover,
.legal-close:focus-visible {
  color: var(--accent);
  border-color: var(--accent);
}

.legal-content section+section {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid var(--border);
}

.legal-content h3 {
  margin: 0 0 6px;
  font-size: 1rem;
}

.legal-content p {
  margin: 0 0 8px;
  color: var(--muted);
}

.legal-content a {
  color: var(--text);
  border-bottom: 1px solid var(--border-md);
  text-decoration: none;
}

.legal-content a:hover,
.legal-content a:focus-visible {
  color: var(--accent);
  border-bottom-color: var(--accent);
}

@media (prefers-reduced-motion: reduce) {
  .legal-modal[open] {
    animation: none;
  }
}

@media (max-width: 1024px) {
  footer {
    padding: 24px;
    flex-direction: column;
    gap: 8px;
    text-align: center;
  }

  .legal-content {
    padding: 20px;
  }
}
</style>