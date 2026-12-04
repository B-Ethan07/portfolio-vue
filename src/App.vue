<script setup lang="ts">
import { watchEffect } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from 'vue-i18n'
import Navbar from './components/Navbar.vue'
import AppFooter from './components/AppFooter.vue'
import AuroraBackground from './components/AuroraBackground.vue'
import { useProjects } from '@/composables/useProject'

const SITE_URL = 'https://ethanb-portfolio.vercel.app'
const route = useRoute()
const { t, locale } = useI18n()
const { getProject } = useProjects()

function setMeta(attribute: 'name' | 'property', key: string, content: string) {
  let element = document.head.querySelector<HTMLMetaElement>(`meta[${attribute}="${key}"]`)
  if (!element) {
    element = document.createElement('meta')
    element.setAttribute(attribute, key)
    document.head.appendChild(element)
  }
  element.content = content
}

watchEffect(() => {
  const project = route.name === 'project-detail'
    ? getProject(String(route.params.id))
    : undefined
  let title = t('seo.homeTitle')
  let description = t('seo.homeDescription')

  switch (route.name) {
    case 'experience':
      title = t('seo.experienceTitle')
      description = t('seo.experienceDescription')
      break
    case 'projects':
      title = t('seo.projectsTitle')
      description = t('seo.projectsDescription')
      break
    case 'project-detail':
      if (project) {
        title = t('seo.projectTitle', { name: project.title })
        description = project.description
      }
      break
    case 'contact':
      title = t('seo.contactTitle')
      description = t('seo.contactDescription')
      break
    case 'not-found':
      title = t('seo.notFoundTitle')
      description = t('seo.notFoundDescription')
      break
  }

  document.title = title
  document.documentElement.lang = locale.value
  setMeta('name', 'description', description)
  setMeta('property', 'og:title', title)
  setMeta('property', 'og:description', description)
  setMeta('property', 'og:url', new URL(route.path, SITE_URL).href)
  setMeta('property', 'og:site_name', 'Ethan Boulard')
  setMeta('name', 'twitter:title', title)
  setMeta('name', 'twitter:description', description)
  setMeta('name', 'twitter:card', 'summary')

  let canonical = document.head.querySelector<HTMLLinkElement>('link[rel="canonical"]')
  if (route.name === 'not-found') {
    canonical?.remove()
  } else {
    if (!canonical) {
      canonical = document.createElement('link')
      canonical.rel = 'canonical'
      document.head.appendChild(canonical)
    }
    canonical.href = new URL(route.path, SITE_URL).href
  }

  const robots = document.head.querySelector<HTMLMetaElement>('meta[name="robots"]')
  if (route.name === 'not-found') {
    setMeta('name', 'robots', 'noindex, nofollow')
  } else {
    robots?.remove()
  }
})
</script>

<template>
  <AuroraBackground />
  <Navbar />
  <div class="app-content">
    <RouterView />
  </div>
  <AppFooter />
</template>

<style scoped>
.app-content {
  width: 100%;
  max-width: 100%;
  min-height: calc(100vh - 120px);
}
</style>