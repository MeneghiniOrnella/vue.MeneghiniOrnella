<template>
	<nav class="nav" :class="{ 'is-open': isMenuOpen }" :aria-label="t('navLabel')">
		<button
			ref="toggleBtn"
			type="button"
			class="nav-toggle"
			:aria-expanded="isMenuOpen"
			aria-controls="nav-menu"
			:aria-label="isMenuOpen ? t('navClose') : t('navOpen')"
			@click="toggleMenu">
			<span class="nav-toggle__bar" aria-hidden="true"></span>
			<span class="nav-toggle__bar" aria-hidden="true"></span>
			<span class="nav-toggle__bar" aria-hidden="true"></span>
		</button>
		<div id="nav-menu" class="nav-menu">
			<router-link v-for="route in routes" :key="route.name" :to="route.to" class="nav-item" @click="closeMenu">
				{{ t(route.name) }}
			</router-link>
		</div>
		<div class="btns-group nav-actions">
			<button class="nav-action" @click="toggleLanguage">
				{{ locale === 'en' ? 'ES' : 'EN' }}
			</button>
			<button class="nav-action" @click="toggleTheme">
				{{ theme === 'light' ? '🌙' : '☀️' }}
			</button>
		</div>
	</nav>
</template>

<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { navigation } from '@/config/navigation'

const isMenuOpen = ref(false)
const isScrolled = ref(false)
const theme = ref('light')

const routes = navigation

const { locale, t } = useI18n()

const toggleMenu = () => {
	isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
	isMenuOpen.value = false
}

const toggleBtn = ref(null)

// Escape cierra el menú y devuelve el foco al botón
const handleKeydown = (event) => {
	if (event.key === 'Escape' && isMenuOpen.value) {
		closeMenu()
		toggleBtn.value?.focus()
	}
}

const toggleLanguage = () => {
	locale.value = locale.value === 'en' ? 'es' : 'en'
}

const applyTheme = (value) => {
	if (value === 'dark') {
		document.documentElement.setAttribute('data-theme', 'dark')
	} else {
		document.documentElement.removeAttribute('data-theme')
	}
}

const toggleTheme = () => {
	theme.value = theme.value === 'light' ? 'dark' : 'light'
	localStorage.setItem('theme', theme.value)
	applyTheme(theme.value)
}

onMounted(() => {
	const saved = localStorage.getItem('theme')

	if (saved) {
		theme.value = saved
	} else {
		const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
		theme.value = prefersDark ? 'dark' : 'light'
	}

	applyTheme(theme.value)
})


const handleScroll = () => {
	isScrolled.value = window.scrollY > 50
}

onMounted(() => {
	window.addEventListener('scroll', handleScroll)
	window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
	window.removeEventListener('scroll', handleScroll)
	window.removeEventListener('keydown', handleKeydown)
})

const currentRoute = useRoute()
watch(() => currentRoute.fullPath, closeMenu)
</script>
