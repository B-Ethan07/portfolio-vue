<script setup lang="ts">
import { onMounted, onBeforeUnmount, ref } from 'vue'

interface Star { x: number; y: number; z: number; r: number; phase: number }
interface Ribbon {
    baseY: number    // position verticale de départ (0-1)
    amp: number      // amplitude de l'ondulation (0-1)
    speed: number    // vitesse
    height: number   // hauteur du rideau (0-1)
    phase: number
    hueDark: number  // teinte en mode nuit
    hueLight: number // teinte en mode clair
}

const starCanvas = ref<HTMLCanvasElement | null>(null)
const auroraCanvas = ref<HTMLCanvasElement | null>(null)

let sctx: CanvasRenderingContext2D | null = null
let actx: CanvasRenderingContext2D | null = null
let w = 0, h = 0          // taille écran
let aw = 0, ah = 0        // taille (réduite) du canvas aurore
let stars: Star[] = []
let raf = 0, lastAurora = 0
let isDark = true, reduceMotion = false
let observer: MutationObserver | null = null

// L'aurore est dessinée à 1/4 de la résolution : le CSS l'étire et la floute
const AURORA_SCALE = 0.25
const AURORA_FRAME_MS = 1000 / 30 // 30 fps suffisent pour un mouvement lent

// Rideaux ondulants, démarrant près de la nav (baseY bas = proche du haut de l'écran)
const ribbons: Ribbon[] = [
    { baseY: 0.08, amp: 0.06, speed: 0.25, height: 0.40, phase: 0.0, hueDark: 155, hueLight: 262 },
    { baseY: 0.14, amp: 0.08, speed: 0.18, height: 0.36, phase: 2.1, hueDark: 270, hueLight: 275 },
    { baseY: 0.04, amp: 0.05, speed: 0.30, height: 0.32, phase: 4.2, hueDark: 190, hueLight: 240 },
]

const wrap = (v: number, max: number) => ((v % max) + max) % max

function buildStars() {
    const n = Math.min(90, Math.floor((w * h) / 16000))
    stars = Array.from({ length: n }, () => ({
        x: Math.random(),
        y: Math.random(),
        z: 0.2 + Math.random() * 0.8,
        r: 0.3 + Math.random() * 0.7,
        phase: Math.random() * Math.PI * 2,
    }))
}

function resize() {
    const sc = starCanvas.value
    const ac = auroraCanvas.value
    if (!sc || !ac) return

    const dpr = Math.min(window.devicePixelRatio || 1, 2)
    w = window.innerWidth
    h = window.innerHeight

    sc.width = w * dpr
    sc.height = h * dpr
    sctx = sc.getContext('2d')
    sctx?.setTransform(dpr, 0, 0, dpr, 0, 0)

    aw = Math.ceil(w * AURORA_SCALE)
    ah = Math.ceil(h * AURORA_SCALE)
    ac.width = aw
    ac.height = ah
    actx = ac.getContext('2d')

    buildStars()
    if (reduceMotion) drawAll(0)
}

function drawStars(t: number) {
    if (!sctx) return
    sctx.clearRect(0, 0, w, h)
    const scroll = window.scrollY

    for (const s of stars) {
        // dérive quasi imperceptible + léger parallaxe au scroll
        const x = wrap(s.x * w + t * 1.2 * s.z, w)
        const y = wrap(s.y * h - scroll * 0.12 * s.z, h)
        // scintillement lent et peu marqué
        const twinkle = 0.75 + 0.25 * Math.sin(t * 0.6 + s.phase)

        sctx.fillStyle = isDark
            ? `rgba(244, 244, 240, ${twinkle * s.z * 0.45})`
            : `rgba(124, 58, 237, ${twinkle * s.z * 0.3})`
        sctx.beginPath()
        sctx.arc(x, y, s.r * s.z + 0.2, 0, Math.PI * 2)
        sctx.fill()
    }
}

function drawAurora(t: number) {
    if (!actx) return
    actx.clearRect(0, 0, aw, ah)
    // Nuit : les couleurs s'additionnent. Jour : mélange classique.
    actx.globalCompositeOperation = isDark ? 'lighter' : 'source-over'

    const cols = Math.ceil(aw / 2)
    const colW = aw / cols
    // Intensité adoucie (avant : 0.5 nuit / 0.4 jour)
    const peak = isDark ? 0.36 : 0.3
    const lightness = isDark ? 58 : 60
    const sat = isDark ? 85 : 70

    for (const r of ribbons) {
        const hue = isDark ? r.hueDark : r.hueLight

        for (let i = 0; i < cols; i++) {
            const nx = i / cols
            const wave =
                Math.sin(nx * 5 + t * r.speed + r.phase) * 0.5 +
                Math.sin(nx * 11 - t * r.speed * 1.7 + r.phase) * 0.25
            const top = (r.baseY + wave * r.amp) * ah
            const len = r.height * ah * (0.7 + 0.3 * Math.sin(nx * 17 + t * r.speed * 3 + r.phase))

            // Haut transparent, bord bas lumineux, qui s'efface juste après
            const g = actx.createLinearGradient(0, top, 0, top + len)
            g.addColorStop(0, `hsla(${hue}, ${sat}%, ${lightness}%, 0)`)
            g.addColorStop(0.7, `hsla(${hue}, ${sat}%, ${lightness}%, ${peak * 0.45})`)
            g.addColorStop(0.94, `hsla(${hue}, ${sat + 5}%, ${lightness + 8}%, ${peak})`)
            g.addColorStop(1, `hsla(${hue}, ${sat + 5}%, ${lightness}%, 0)`)

            // stries : l'opacité de la colonne varie vite le long de x
            const ray = 0.55 + 0.45 * Math.sin(nx * 90 + t * r.speed * 2 + r.phase)
            actx.globalAlpha = ray
            actx.fillStyle = g
            actx.fillRect(i * colW, top, colW + 0.5, len)
        }
    }
}

function drawAll(t: number) {
    drawStars(t)
    drawAurora(t)
}

function frame(now: number) {
    const t = now / 1000
    drawStars(t)
    if (now - lastAurora >= AURORA_FRAME_MS) {
        drawAurora(t)
        lastAurora = now
    }
    raf = requestAnimationFrame(frame)
}

function start() {
    cancelAnimationFrame(raf)
    if (!reduceMotion) raf = requestAnimationFrame(frame)
}

function onVisibility() {
    if (document.hidden) cancelAnimationFrame(raf)
    else start()
}

// Avec prefers-reduced-motion, seules les étoiles suivent le scroll
function onScrollStatic() {
    drawStars(0)
}

const readTheme = () => {
    isDark = document.documentElement.getAttribute('data-theme') !== 'light'
}

onMounted(() => {
    reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
    readTheme()
    resize()
    window.addEventListener('resize', resize)
    document.addEventListener('visibilitychange', onVisibility)
    if (reduceMotion) window.addEventListener('scroll', onScrollStatic, { passive: true })

    observer = new MutationObserver(() => {
        readTheme()
        if (reduceMotion) drawAll(0)
    })
    observer.observe(document.documentElement, {
        attributes: true,
        attributeFilter: ['data-theme'],
    })
    start()
})

onBeforeUnmount(() => {
    cancelAnimationFrame(raf)
    observer?.disconnect()
    window.removeEventListener('resize', resize)
    window.removeEventListener('scroll', onScrollStatic)
    document.removeEventListener('visibilitychange', onVisibility)
})
</script>

<template>
    <!-- L'aurore est avant les étoiles dans le DOM : les étoiles restent au-dessus -->
    <canvas ref="auroraCanvas" class="aurora" aria-hidden="true"></canvas>
    <canvas ref="starCanvas" class="starfield" aria-hidden="true"></canvas>
</template>

<style scoped>
.starfield,
.aurora {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    pointer-events: none;
}

.aurora {
    /* Le canvas est petit : le blur lisse l'upscaling et donne l'aspect voile */
    filter: blur(12px);
    /* Intensité globale : c'est ici qu'on règle la visibilité */
    opacity: 0.5;
    /* Plein près de la nav, fondu vers le bas pour ne pas gêner le contenu */
    -webkit-mask-image: linear-gradient(to bottom, #000 0%, #000 45%, transparent 90%);
    mask-image: linear-gradient(to bottom, #000 0%, #000 45%, transparent 90%);
    transition: opacity 0.4s ease;
}

:global(:root[data-theme='light']) .aurora {
    opacity: 0.4;
}
</style>