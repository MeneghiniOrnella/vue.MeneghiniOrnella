<template>
	<section class="tools" aria-labelledby="tools-title">
		<h3 id="tools-title">{{ $t("hTools") }}</h3>
		<p class="tools-subtitle">{{ $t("toolsSubtitle") }}</p>

		<div class="tools-marquee" :class="{ 'is-paused': paused }">
			<div class="tools-marquee__viewport">
				<div class="tools-marquee__track">
					<ul
						v-for="copy in 2"
						:key="copy"
						class="tools-marquee__list"
						:aria-label="copy === 1 ? $t('toolsMain') : undefined"
						:aria-hidden="copy === 2 ? 'true' : undefined">
						<li v-for="tool in marquee" :key="tool.title" class="tools-marquee__item">
							<img :src="`/tools/${tool.img}`" alt="" width="48" height="48" loading="lazy" />
							<span class="tools-marquee__name">{{ tool.title }}</span>
						</li>
					</ul>
				</div>
			</div>
			<button type="button" class="tools-marquee__toggle" @click="paused = !paused">
				{{ paused ? $t("toolsPlay") : $t("toolsPause") }}
			</button>
		</div>

		<button
			type="button"
			class="tools-expand"
			:aria-expanded="expanded"
			aria-controls="tools-all"
			@click="expanded = !expanded">
			{{ expanded ? $t("toolsHideAll") : $t("toolsShowAll", { count: tools.length }) }}
			<svg class="tools-expand__icon" viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
				<path d="M3 6l5 5 5-5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
			</svg>
		</button>

		<div id="tools-all" class="tools-panel" :class="{ 'is-expanded': expanded }" :inert="!expanded || undefined">
			<div class="tools-panel__inner">
				<section
					v-for="(group, index) in groups"
					:key="group.key"
					class="tools-row"
					:style="{ '--i': index }"
					:aria-labelledby="`tools-group-${group.key}`">
					<h4 :id="`tools-group-${group.key}`">
						{{ $t(`toolsGroups.${group.key}`) }}
					</h4>
					<ul class="tools-row__list skills">
						<li
							v-for="tool in group.items"
							:key="tool.title"
							class="skill"
							:style="{ backgroundColor: skillColors[tool.title] || '#e5e7eb' }">
							{{ tool.title }}
						</li>
					</ul>
				</section>
			</div>
		</div>
	</section>
</template>

<script setup>
import { ref } from "vue";
import tools from "@/data/tools.json";
import { skillColors } from "@/config/skillColors";

const GROUPS = [
	{ key: "languages", categories: ["language"] },
	{ key: "frameworks", categories: ["framework", "library"] },
	{ key: "tools", categories: ["tool", "platform", "database"] },
	{ key: "ai", categories: ["ai"] },
	{ key: "other", categories: ["other"] },
];

const marquee = tools.filter((tool) => tool.default && tool.img);

// Principales primero dentro de cada grupo
const groups = GROUPS.map((group) => ({
	key: group.key,
	items: tools
		.filter((tool) => group.categories.includes(tool.category))
		.sort((a, b) => Number(b.default) - Number(a.default)),
}));

const paused = ref(false);
const expanded = ref(false);
</script>
