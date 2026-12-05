<script setup lang="ts">
/**
 * NextLevelSuggestions：结果页「下一步练什么」。
 * 目前按本关的易混对与下一关在本地生成推荐（AC03 的 mock 阶段），
 * 等后端推荐接口就绪后换成接口数据即可。
 */
import { computed, onMounted } from 'vue'
import { useLevelsStore } from '@/stores/levels'
import type { LevelSummary } from '@/api'
import AppIcon from '@/components/ui/AppIcon.vue'

const props = defineProps<{
  levelId: string
  headingLevel?: 'h2' | 'h3'
}>()

const levelsStore = useLevelsStore()

onMounted(() => {
  if (!levelsStore.loaded) void levelsStore.refresh()
})

const CONFAUSABLE: Record<string, string> = {
  b: 'p',
  p: 'b',
  d: 't',
  t: 'd',
  n: 'l',
  l: 'n',
  g: 'k',
  k: 'g',
  j: 'q',
  q: 'j',
  z: 'zh',
  zh: 'z',
  c: 'ch',
  ch: 'c',
  s: 'sh',
  sh: 's',
  u: 'ü',
  ü: 'u',
  an: 'ang',
  ang: 'an',
  en: 'eng',
  eng: 'en',
}

interface Suggestion {
  level: LevelSummary
  reason: string
}

const suggestions = computed<Suggestion[]>(() => {
  const all = levelsStore.levels
  const current = all.find((item) => item.id === props.levelId)
  if (!current) return []

  const result: Suggestion[] = []
  const partnerPinyin = CONFAUSABLE[current.pinyin]
  if (partnerPinyin) {
    const partner = all.find(
      (item) => item.pinyin === partnerPinyin && item.id !== current.id,
    )
    if (partner) {
      result.push({ level: partner, reason: '容易混的音，建议并排比较' })
    }
  }

  const nextByOrder = all
    .filter((item) => item.order > current.order && item.id !== current.id)
    .sort((a, b) => a.order - b.order)[0]
  if (nextByOrder && !result.some((item) => item.level.id === nextByOrder.id)) {
    result.push({ level: nextByOrder, reason: '下一关，接着往上走' })
  }

  return result.slice(0, 2)
})
</script>

<template>
  <section v-if="suggestions.length > 0" class="next-levels vs-card" aria-label="下一步练什么">
    <component :is="headingLevel ?? 'h2'">下一步练什么</component>
    <div class="next-grid">
      <RouterLink
        v-for="item in suggestions"
        :key="item.level.id"
        :to="`/learn/${item.level.id}`"
        class="next-item"
      >
        <span class="next-pinyin">{{ item.level.pinyin }}</span>
        <span class="next-text">
          <b>{{ item.level.title }}</b>
          <small>{{ item.reason }}</small>
        </span>
        <AppIcon name="arrow" size="sm" />
      </RouterLink>
    </div>
  </section>
</template>

<style scoped lang="sass">
.next-levels
  padding: 20px

.next-levels h2,
.next-levels h3
  font-size: 20px
  font-weight: 900
  letter-spacing: -0.3px
  margin: 0 0 12px

.next-grid
  display: grid
  gap: 10px

.next-item
  display: flex
  align-items: center
  gap: 12px
  padding: 12px 14px
  border: 1px solid var(--vs-line)
  border-radius: var(--vs-r-md)
  background: #fff
  color: var(--vs-ink)
  text-decoration: none
  transition: border-color 0.2s var(--vs-ease), box-shadow 0.2s var(--vs-ease)

.next-item:hover
  border-color: var(--vs-brand-line)
  box-shadow: var(--vs-sh-1)

.next-pinyin
  flex: none
  min-width: 44px
  font-size: 20px
  font-weight: 900
  color: var(--vs-brand-d)

.next-text
  flex: 1
  min-width: 0
  display: flex
  flex-direction: column
  gap: 2px

.next-text b
  font-size: 14px

.next-text small
  font-size: 12.5px
  color: var(--vs-sub)

.next-item .vs-ico
  color: var(--vs-mute)
</style>
