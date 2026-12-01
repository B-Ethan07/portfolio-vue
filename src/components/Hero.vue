<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { useProjects } from '@/composables/useProject'
import { useMessages } from '@/composables/useMessages'
import { useReveal } from '@/composables/useReveal'
import SkillsTerminal from '@/components/SkillsTerminal.vue'
import ShipScreen from '@/components/ShipScreen.vue'

const { t } = useI18n()
const { raw, str } = useMessages()
useReveal()

const showScrollCue = ref(true)
let cueObserver = null

const skills = computed(() =>
    raw('hero.skills').map(s => ({ title: str(s.title), detail: str(s.detail) })),
)

// ── Aperçu des projets ──
const { heroProjects: projects, typeLabel } = useProjects()
const current = ref(0)
const DELAY = 4500
let timer = null
const paused = ref(true)
const cycle = ref(0)

const label = p => typeLabel(p)
const isMobile = p => p.type === 'mobile'

function cover(p) {
    if (!p.images?.[0]) return { background: p.color }
    return {
        backgroundImage: `url(${p.images[0]})`,
        backgroundSize: isMobile(p) ? 'contain' : 'cover',
        backgroundPosition: 'center',
        backgroundRepeat: 'no-repeat',
        backgroundColor: isMobile(p) ? '#000' : undefined,
    }
}

function goTo(i) {
    const n = projects.value.length
    if (!n) return
    current.value = (i + n) % n
}

function stop() {
    clearInterval(timer)
    paused.value = true
}

function start() {
    clearInterval(timer)
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
        paused.value = true
        return
    }
    paused.value = false
    cycle.value++
    timer = setInterval(() => goTo(current.value + 1), DELAY)
}

function pick(i) {
    goTo(i)
    start()
}

function scrollToTerminal() {
    const terminal = document.getElementById('terminal')
    if (!terminal) return

    terminal.scrollIntoView({
        behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth',
        block: 'center',
    })
}

const REVIEW_BASES = [
    {
        id: 'adonis',
        name: 'Adonis P',
        source: 'LinkedIn',
        url: 'https://www.linkedin.com/in/adonis-pesic-15694b236/',
    },
    {
        id: 'prescillia',
        name: 'Prescillia G',
        source: 'LinkedIn',
        url: 'https://www.linkedin.com/in/prescillia-grah/',
    },
]

const reviews = computed(() =>
    REVIEW_BASES.map(base => {
        const m = raw(`reviews.${base.id}`)
        return {
            ...base,
            status: str(m.status),
            excerpt: str(m.excerpt),
            text: str(m.text),
        }
    }),
)

const rev = ref(0)
const review = computed(() => reviews.value[rev.value])
const initials = n => n.split(' ').map(w => w[0]).join('').slice(0, 2).toUpperCase()
const goRev = i => {
    const n = reviews.value.length
    rev.value = (i + n) % n
}

const shownText = computed(() => review.value.excerpt || review.value.text)
const hasMore = computed(() => !!review.value.excerpt || review.value.text.length > 220)

const open = ref(false)
function onKey(e) {
    if (e.key === 'Escape') open.value = false
}

watch(open, v => {
    document.body.style.overflow = v ? 'hidden' : ''
    if (v) window.addEventListener('keydown', onKey)
    else window.removeEventListener('keydown', onKey)
})

onMounted(() => {
    start()
    const terminal = document.getElementById('terminal')
    if (!terminal) return

    cueObserver = new IntersectionObserver(([entry]) => {
        showScrollCue.value = !entry.isIntersecting
    })
    cueObserver.observe(terminal)
})
onUnmounted(() => {
    stop()
    cueObserver?.disconnect()
    document.body.style.overflow = ''
    window.removeEventListener('keydown', onKey)
})
</script>

<template>
    <div id="hero-section-outer">
        <!-- Écran 1 : qui je suis + avis + aperçu des projets -->
        <section id="hero" class="page-section">
            <div class="hero-left">
                <p class="hero-tag">{{ t('hero.tag') }}</p>

                <h1 class="hero-name">Ethan Boulard</h1>
                <p class="hero-pitch">{{ t('hero.pitch') }}</p>

                <!-- Avis compact -->
                <section v-if="review" class="reviews" :aria-label="t('hero.reviewsAria')">
                    <Transition name="fade" mode="out-in">
                        <figure :key="rev" class="review">
                            <blockquote class="review-text">{{ shownText }}</blockquote>

                            <figcaption class="review-who">
                                <span class="review-avatar" aria-hidden="true">{{ initials(review.name) }}</span>
                                <span class="review-id">
                                    <strong>{{ review.name }}</strong>
                                    <span class="review-status">{{ review.status }}</span>
                                </span>

                                <button v-if="hasMore" type="button" class="review-more" @click="open = true">
                                    {{ t('hero.readFull') }}
                                </button>

                                <component :is="review.url ? 'a' : 'span'" class="review-source"
                                    :href="review.url || undefined" :target="review.url ? '_blank' : undefined"
                                    :rel="review.url ? 'noopener noreferrer' : undefined">
                                    <i v-if="review.source === 'LinkedIn'" class="fa-brands fa-linkedin"
                                        aria-hidden="true"></i>
                                    {{ review.source }}
                                </component>

                                <div v-if="reviews.length > 1" class="review-nav">
                                    <button type="button" :aria-label="t('hero.prev')" @click="goRev(rev - 1)">
                                        <i class="fa-solid fa-chevron-left" aria-hidden="true"></i>
                                    </button>
                                    <span>{{ rev + 1 }}/{{ reviews.length }}</span>
                                    <button type="button" :aria-label="t('hero.next')" @click="goRev(rev + 1)">
                                        <i class="fa-solid fa-chevron-right" aria-hidden="true"></i>
                                    </button>
                                </div>
                            </figcaption>
                        </figure>
                    </Transition>
                </section>

                <div class="hero-cta force-dark">
                    <RouterLink to="/projects" class="btn-ghost">
                        {{ t('hero.ctaProjects') }} <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
                    </RouterLink>
                    <RouterLink to="/contact" class="btn-ghost">
                        <i class="fa-regular fa-envelope" aria-hidden="true"></i> {{ t('hero.ctaContact') }}
                    </RouterLink>
                </div>
            </div>

            <div class="preview">
                <ShipScreen v-if="projects.length" :projects="projects" :current="current"
                    :label="label(projects[current])" :year="projects[current].year" :title="projects[current].title"
                    :paused="paused" :cycle="cycle" :delay="DELAY" :pick-label="t('hero.pickProject')" @pick="pick"
                    @mouseenter="stop" @mouseleave="start" @focusin="stop" @focusout="start">
                    <Transition name="fade" mode="out-in">
                        <RouterLink :key="projects[current].id" :to="`/projects/${projects[current].id}`"
                            class="preview-card" :aria-label="projects[current].title">
                            <div class="preview-img" :style="cover(projects[current])"></div>
                        </RouterLink>
                    </Transition>
                </ShipScreen>
            </div>
            <a class="scroll-cue" :class="{ 'is-hidden': !showScrollCue }" :aria-hidden="!showScrollCue"
                href="#terminal" @click.prevent="scrollToTerminal">
                <span>{{ t('hero.scrollPrompt') }}</span>
                <i class="fa-solid fa-chevron-down" aria-hidden="true"></i>
            </a>
        </section>

        <!-- Écran 2 (au scroll) : terminal et présentation -->
        <section id="hero-more" class="page-section">
            <aside class="terminal-intro">
                <h2>{{ t('terminal.introTitle') }}</h2>
                <p>{{ t('terminal.introText') }}</p>
                <div class="terminal-cta force-dark">
                    <RouterLink to="/projects" class="btn-ghost" :aria-label="t('hero.ctaProjects')"
                        :title="t('hero.ctaProjects')">
                        <i class="fa-solid fa-folder-open" aria-hidden="true"></i>
                    </RouterLink>
                    <RouterLink to="/contact" class="btn-ghost" :aria-label="t('hero.ctaContact')"
                        :title="t('hero.ctaContact')">
                        <i class="fa-regular fa-envelope" aria-hidden="true"></i>
                    </RouterLink>
                </div>
            </aside>
            <div id="terminal" class="more-skills reveal">
                <SkillsTerminal :skills="skills" />
            </div>
        </section>
    </div>

    <!-- Fenêtre : avis complet -->
    <Teleport to="body">
        <div v-if="open && review" class="modal" @click.self="open = false">
            <div class="modal-box" role="dialog" aria-modal="true"
                :aria-label="t('hero.modalAria', { name: review.name })">
                <button type="button" class="modal-close" :aria-label="t('hero.close')" @click="open = false">
                    <i class="fa-solid fa-xmark" aria-hidden="true"></i>
                </button>

                <div class="modal-scroll">
                    <p class="modal-text">{{ review.text }}</p>

                    <p class="modal-who">
                        <strong>{{ review.name }}</strong> · {{ review.status }}
                        <a v-if="review.url" :href="review.url" target="_blank" rel="noopener noreferrer">
                            {{ t('hero.seeOn', { source: review.source }) }}
                        </a>
                    </p>
                </div>
            </div>
        </div>
    </Teleport>
</template>

<style scoped>
#hero-section-outer {
    background: var(--bg);
    border-bottom: 1px solid var(--border);
}

/* ─── Écran 1 : identité + avis + projets ───────── */
#hero {
    position: relative;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 96px;
    max-width: 1280px;
    min-height: 100vh;
    min-height: 100svh;
    margin: 0 auto;
    padding: 140px 48px 80px;
    background: var(--bg);
}

.hero-left {
    display: flex;
    flex-direction: column;
}

.hero-tag {
    align-self: flex-start;
    margin-bottom: 28px;
    padding: 6px 14px;
    font-family: var(--ff-mono);
    font-size: 0.78rem;
    color: var(--accent);
    border-radius: 100px;
    background: rgba(30, 16, 64, 0.35);
    backdrop-filter: blur(14px);
    border: 1px solid rgba(167, 139, 250, 0.18);
}

.hero-name {
    margin-bottom: 20px;
    font-family: var(--ff-head);
    font-size: clamp(2.2rem, 4.5vw, 3.5rem);
    font-weight: 800;
    line-height: 1;
    letter-spacing: -0.04em;
    color: var(--hero-name-color);
}

.hero-pitch {
    margin-bottom: 28px;
    font-size: clamp(1.05rem, 1.5vw, 1.3rem);
    line-height: 1.6;
    color: var(--muted);
}

.hero-cta {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    width: 100%;
}

.hero-cta .btn-primary-custom,
.hero-cta .btn-ghost {
    justify-content: center;
    padding: 14px 18px;
    font-family: var(--ff-mono);
    font-size: 0.78rem;
    font-weight: 500;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    border-radius: 16px;
}

.hero-cta .btn-primary-custom {
    background: var(--surface);
    color: var(--accent);
    border: 1px solid var(--accent);
}

.hero-cta .btn-primary-custom:hover {
    background: var(--surface);
    color: var(--accent);
    box-shadow: none;
}

.hero-cta .btn-ghost {
    background: var(--surface);
    border-color: var(--border-md);
}

.hero-cta .btn-ghost:hover {
    border-color: var(--accent);
    color: var(--accent);
}

.preview {
    width: 100%;
}

.preview-card {
    display: block;
    text-decoration: none;
}

.preview-card:hover .preview-img,
.preview-card:focus-visible .preview-img {
    filter: brightness(1.08);
}

/* Format 16:10 conservé : les captures sont prévues pour ce ratio */
.preview-img {
    position: relative;
    aspect-ratio: 16 / 10;
    background-color: var(--surface2);
    transition: filter 0.2s;
}

.scroll-cue {
    position: absolute;
    bottom: 20px;
    left: 50%;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    color: var(--muted);
    font-family: var(--ff-mono);
    font-size: 0.72rem;
    letter-spacing: 0.04em;
    text-decoration: none;
    transform: translateX(-50%);
    animation: scroll-cue-bob 1.8s ease-in-out infinite;
    transition: opacity 0.25s ease, visibility 0s;
}

.scroll-cue.is-hidden {
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    animation-play-state: paused;
    transition: opacity 0.25s ease, visibility 0s linear 0.25s;
}

.scroll-cue:hover,
.scroll-cue:focus-visible {
    color: var(--accent);
}

@keyframes scroll-cue-bob {
    50% {
        transform: translate(-50%, 4px);
    }
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.25s;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}

/* ─── Écran 2 : terminal et présentation ─ */
#hero-more {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
    justify-content: center;
    align-items: center;
    gap: clamp(24px, 4vw, 48px);
    max-width: 1280px;
    margin: 0 auto;
    padding: 48px 48px 200px;
    background: var(--bg);
    scroll-margin-top: 80px;
}

.more-skills {
    width: min(760px, 100%);
    scroll-margin: 80px 0;
}

.terminal-intro h2 {
    margin-bottom: 14px;
    font-family: var(--ff-head);
    font-size: clamp(1.5rem, 3vw, 2rem);
    color: var(--text);
}

.terminal-intro p {
    color: var(--muted);
    line-height: 1.7;
}

.terminal-cta {
    display: flex;
    align-items: center;
    gap: 12px;
    width: auto;
    margin-top: 24px;
}

.terminal-cta .btn-ghost {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 44px;
    height: 44px;
    padding: 0;
    color: var(--accent);
    background: rgba(30, 16, 64, 0.35);
    border: 1px solid rgba(167, 139, 250, 0.18);
    border-radius: 50%;
    font-size: 1rem;
    letter-spacing: 0;
    text-decoration: none;
    text-transform: none;
    transition: color 0.2s, background 0.2s, border-color 0.2s, transform 0.2s;
}

.terminal-cta .btn-ghost:hover,
.terminal-cta .btn-ghost:focus-visible {
    color: var(--accent);
    background: var(--accent-subtle);
    border-color: var(--accent);
    transform: translateY(-2px);
}

/* ─── Avis compact ───────────────────────── */
.reviews {
    margin: 0 0 32px;
    padding: 10px 18px;
    border-radius: 14px;
    background: rgba(30, 16, 64, 0.35);
    backdrop-filter: blur(14px);
    border: 1px solid rgba(167, 139, 250, 0.18);
}

.review {
    margin: 0;
}

/* Hauteur fixe = 3 lignes × line-height : la card garde toujours la même taille.
   Si tu changes line-height, ajuste height (3 × line-height). */
.review-text {
    height: 4.8em;
    margin: 0 0 14px;
    font-size: 0.85rem;
    line-height: 1.6;
    color: var(--text);
    display: -webkit-box;
    -webkit-line-clamp: 3;
    line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.review-who {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
}

.review-avatar {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 30px;
    height: 30px;
    font-family: var(--ff-mono);
    font-size: 0.68rem;
    color: var(--accent);
    background: var(--accent-subtle);
    border: 1px solid var(--border-md);
    border-radius: 50%;
}

.review-id {
    display: flex;
    flex-direction: column;
    gap: 2px;
    min-width: 0;
    font-size: 0.8rem;
    line-height: 1.3;
}

.review-id strong {
    font-weight: 600;
    color: var(--text);
}

.review-status {
    font-family: var(--ff-mono);
    font-size: 0.66rem;
    color: var(--accent);
}

/* Pousse « lire l'avis », la source et la navigation à droite */
.review-more {
    margin-left: auto;
    padding: 0;
    font-family: var(--ff-mono);
    font-size: 0.68rem;
    color: var(--accent);
    background: none;
    border: none;
    border-bottom: 1px solid transparent;
    cursor: pointer;
    transition: border-color 0.2s;
}

.review-more:hover {
    border-bottom-color: var(--accent);
}

.review-source {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 2px 8px;
    font-family: var(--ff-mono);
    font-size: 0.66rem;
    color: var(--muted);
    text-decoration: none;
    border: 1px solid var(--border-md);
    border-radius: 100px;
    transition: color 0.2s, border-color 0.2s;
}

/* Si « lire l'avis » est absent, c'est la source qui passe à droite */
.review-who>.review-id+.review-source {
    margin-left: auto;
}

a.review-source:hover,
a.review-source:focus-visible {
    color: var(--accent);
    border-color: var(--accent);
}

.review-nav {
    display: flex;
    flex-shrink: 0;
    align-items: center;
    gap: 6px;
    font-family: var(--ff-mono);
    font-size: 0.68rem;
    color: var(--muted);
}

.review-nav button {
    width: 24px;
    height: 24px;
    color: var(--muted);
    background: transparent;
    border: 1px solid var(--border-md);
    border-radius: 50%;
    cursor: pointer;
    transition: color 0.2s, border-color 0.2s;
}

.review-nav button:hover {
    color: var(--accent);
    border-color: var(--accent);
}

/* ─── Fenêtre avis complet ───────────────── */
.modal {
    position: fixed;
    inset: 0;
    z-index: 500;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    background: rgba(7, 3, 16, 0.72);
    backdrop-filter: blur(4px);
}

.modal-box {
    position: relative;
    width: min(620px, 100%);
    overflow: hidden;
    background: var(--modal-bg);
    border: 1px solid var(--border-md);
    border-radius: 16px;
}

.modal-scroll {
    max-height: calc(85vh - 2px);
    overflow-y: auto;
    padding: 36px 32px 28px;
}

.modal-close {
    position: absolute;
    top: 12px;
    right: 12px;
    z-index: 1;
    width: 32px;
    height: 32px;
    color: var(--muted);
    background: transparent;
    border: 1px solid var(--border-md);
    border-radius: 50%;
    cursor: pointer;
}

.modal-close:hover {
    color: var(--accent);
    border-color: var(--accent);
}

.modal-text {
    margin-bottom: 20px;
    font-size: 0.95rem;
    line-height: 1.7;
    color: var(--text);
}

.modal-who {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    font-size: 0.85rem;
    color: var(--muted);
}

.modal-who strong {
    color: var(--text);
}

.modal-who a {
    margin-left: auto;
    font-family: var(--ff-mono);
    font-size: 0.72rem;
    color: var(--accent);
}

/* ─── Responsive ─────────────────────────── */
@media (max-width: 1024px) {
    #hero {
        grid-template-columns: 1fr;
        align-items: start;
        gap: 56px;
        min-height: auto;
        padding: 150px 32px 72px;
    }

    #hero-more {
        padding: 40px 32px 160px;
    }
}

@media (max-width: 1120px) {
    #hero-more {
        grid-template-columns: minmax(0, 760px);
        gap: 28px;
    }

    .terminal-intro {
        width: min(760px, 100%);
        margin: 0 auto;
    }
}

@media (max-width: 600px) {
    #hero {
        padding: 128px 18px 56px;
    }

    #hero-more {
        padding: 24px 18px 120px;
    }

    .hero-pitch {
        margin-bottom: 24px;
    }

    .reviews {
        margin-bottom: 24px;
        padding: 14px 14px 12px;
    }

    .hero-cta {
        grid-template-columns: 1fr;
    }

    .review-more,
    .review-who>.review-id+.review-source {
        margin-left: 0;
    }

    .modal-scroll {
        padding: 36px 20px 22px;
    }
}

:global(html) {
    scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
    :global(html) {
        scroll-behavior: auto;
    }

    .scroll-cue {
        animation: none;
        transition: none;
    }

    .more-skills.reveal {
        opacity: 1;
        transform: none;
        transition: none;
    }
}
</style>