<script setup lang="ts">
/**
 * NextLevelSuggestions：结果页「下一步练什么」（AC03 的 mock 阶段）。
 *
 * 三种验收态（都在前端本地算，后端推荐接口就绪后只换数据源）：
 *   1) 本次有错   → 推荐「错的那个音」对应的关
 *   2) 无练习记录 → 回第一关 L01
 *   3) 只练过一次 → 推荐同音易混关
 *   4) 其余情况   → 按顺序给下一关
 *
 * 数据来源：本次结果走 /recordings/:id 读一次（只读不轮询，页面已拉过，这里只取判定所需字段）；
 * 练习次数走 /me/recordings?levelId=xx，未登录按 0 次处理。
 */
import { computed, onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import {
  archiveApi,
  detectionApi,
  type AssessmentResult,
  type LevelSummary,
} from '@/api'
import { useLevelsStore } from '@/stores/levels'
import { useContextStore } from '@/stores/context'
import { splitPinyinSyllable, stripToneMarks } from '@/phonology/mandarin'
import AppIcon from '@/components/ui/AppIcon.vue'

const props = defineProps<{
  levelId: string
  headingLevel?: 'h2' | 'h3'
}>()

const route = useRoute()
const levelsStore = useLevelsStore()
const contextStore = useContextStore()

/** 同音易混对（声母/韵母各一对，双向） */
const CONFUSABLE: Record<string, string> = {
  b: 'p', p: 'b',
  d: 't', t: 'd',
  n: 'l', l: 'n',
  g: 'k', k: 'g',
  j: 'q', q: 'j',
  z: 'zh', zh: 'z',
  c: 'ch', ch: 'c',
  s: 'sh', sh: 's',
  u: 'ü', ü: 'u',
  an: 'ang', ang: 'an',
  en: 'eng', eng: 'en',
  in: 'ing', ing: 'in',
}

interface Suggestion {
  level: LevelSummary
  reason: string
}

const attempts = ref<number | null>(null)
const attempt = ref<AssessmentResult | null>(null)
const loading = ref(true)

const openLevels = computed(() =>
  levelsStore.levels
    .filter((item) => item.availability === 'open')
    .sort((a, b) => a.order - b.order),
)

const current = computed<LevelSummary | null>(
  () => levelsStore.levels.find((item) => item.id === props.levelId) ?? null,
)

/** 本次最低分的那一项（用来决定推荐哪个音） */
const weakest = computed<'initial' | 'final' | 'tone' | null>(() => {
  const score = attempt.value?.score
  if (!score) return null
  const items: Array<['initial' | 'final' | 'tone', number | null | undefined]> = [
    ['initial', score.initial],
    ['final', score.final],
    ['tone', score.tone],
  ]
  const scored = items.filter((item): item is ['initial' | 'final' | 'tone', number] =>
    typeof item[1] === 'number',
  )
  if (scored.length === 0) return null
  const lowest = scored.reduce((acc, item) => (item[1] < acc[1] ? item : acc))
  return lowest[1] < 80 ? lowest[0] : null
})

/** 合格线：总分低于 80 视为这一关没发对（phenomena 里的提示性现象不参与判定） */
const PASS_LINE = 80

const hasError = computed(() => {
  const score = attempt.value?.score
  if (score && typeof score.overall === 'number') return score.overall < PASS_LINE
  return (attempt.value?.phenomena?.length ?? 0) > 0
})

type Scenario = 'fresh' | 'error' | 'first' | 'next'

const scenario = computed<Scenario>(() => {
  if (attempts.value === 0) return 'fresh'
  if (hasError.value) return 'error'
  if (attempts.value === 1) return 'first'
  return 'next'
})

function bySound(sound: string): LevelSummary | undefined {
  return openLevels.value.find((item) => item.targetSound === sound)
}

/** 本关对应的音素键：声母/韵母关直接用，拼读关拆出声母与韵母 */
function soundsOf(level: LevelSummary): { initial: string | null; final: string | null } {
  if (level.layer === 'initial') return { initial: level.targetSound, final: null }
  if (level.layer === 'vowel') return { initial: null, final: level.targetSound }
  const split = splitPinyinSyllable(stripToneMarks(level.pinyin))
  return { initial: split?.initial ?? null, final: split?.final ?? null }
}

/** 易混关：同音的对比音对应的关 */
function confusableOf(level: LevelSummary): { level: LevelSummary; sound: string } | null {
  const { initial, final } = soundsOf(level)
  for (const sound of [initial, final]) {
    if (!sound) continue
    const partner = CONFUSABLE[sound]
    if (!partner) continue
    const target = bySound(partner) ?? bySound(partner.replace('ü', 'v'))
    if (target && target.id !== level.id) return { level: target, sound: partner }
  }
  return null
}

/** 错音对应的关：按错在声母 / 韵母 / 声调分别找 */
function errorTarget(level: LevelSummary): { level: LevelSummary; reason: string } | null {
  const part = weakest.value
  const { initial, final } = soundsOf(level)

  if (part === 'initial' && initial) {
    const target = bySound(initial)
    if (target && target.id !== level.id) {
      return { level: target, reason: `本次声母「${initial}」没发准，回去把这个音单独练一遍` }
    }
    // 声母关没有「别的同音关」可去，换成同音易混关做对比
    const partner = confusableOf(level)
    if (partner) {
      return {
        level: partner.level,
        reason: `本次「${initial}」没发稳，先和容易混的「${partner.sound}」并排比一比`,
      }
    }
    if (target) {
      return { level: target, reason: `本次声母「${initial}」没发准，回本关把这个音单独再练一遍` }
    }
  }
  if (part === 'final' && final) {
    // 复韵母/鼻韵母回落到主元音关（ai → a，ang → a）
    const core = final.replace(/^(i|u|ü)/, '').replace(/(ng|n|i|u|o)$/, '') || final
    const target = bySound(final) ?? bySound(core)
    if (target) {
      return { level: target, reason: `本次韵母「${final}」偏了，先把「${target.targetSound}」的口型练稳` }
    }
  }
  if (part === 'tone') {
    const base = stripToneMarks(level.pinyin)
    const target = openLevels.value.find(
      (item) => item.id !== level.id && stripToneMarks(item.pinyin) === base && item.pinyin !== level.pinyin,
    )
    if (target) {
      return { level: target, reason: '本次声调没走准，换一个声调对照着练更容易听出来' }
    }
  }

  const confusable = confusableOf(level)
  if (confusable) {
    const currentSound = initial ?? final ?? level.targetSound
    return {
      level: confusable.level,
      reason: `本次「${currentSound}」没发稳，先和容易混的「${confusable.sound}」并排比一比`,
    }
  }
  return null
}

function firstLevel(): LevelSummary | undefined {
  return openLevels.value.find((item) => item.id === 'L01') ?? openLevels.value[0]
}

function nextLevel(level: LevelSummary): LevelSummary | undefined {
  return openLevels.value.find((item) => item.order > level.order)
}

const suggestion = computed<Suggestion | null>(() => {
  const level = current.value
  if (!level) return null

  if (scenario.value === 'fresh') {
    const target = firstLevel()
    if (!target) return null
    return {
      level: target,
      reason:
        target.id === level.id
          ? '还没有其他练习记录，先把这一关练稳'
          : '还没有练习记录，建议从第一关开始',
    }
  }

  if (scenario.value === 'error') {
    const hit = errorTarget(level)
    if (hit) return hit
    const confusable = confusableOf(level)
    if (confusable) {
      return {
        level: confusable.level,
        reason: `本次「${level.targetSound}」没发稳，先和容易混的「${confusable.sound}」并排比一比`,
      }
    }
    return null
  }

  if (scenario.value === 'first') {
    const confusable = confusableOf(level)
    if (confusable) {
      return {
        level: confusable.level,
        reason: `这是第一次练这一关，和易混音「${confusable.sound}」对照着练更容易分清`,
      }
    }
    const next = nextLevel(level)
    if (next) return { level: next, reason: '第一次练就能过，可以接着往下走' }
    return null
  }

  const next = nextLevel(level)
  if (next) return { level: next, reason: '下一关，接着往上走' }
  const confusable = confusableOf(level)
  if (confusable) {
    return { level: confusable.level, reason: `已经练到最后一关，可以回头把易混音「${confusable.sound}」再对一遍` }
  }
  const first = firstLevel()
  if (first) return { level: first, reason: '已经练到最后一关，回第一关把基础音再走一遍' }
  return null
})

/** 读本次结果（只取判定所需字段，不重复轮询） */
async function loadAttempt(): Promise<void> {
  const id = String(route.params.id ?? '')
  if (!id) return
  try {
    const res = await detectionApi.getRecording(id)
    if (res.status === 200) attempt.value = res.data.result ?? null
  } catch {
    attempt.value = null
  }
}

/** 读本关练习次数；未登录按 0 次算 */
async function loadAttempts(): Promise<void> {
  if (!contextStore.isAuthenticated) {
    attempts.value = 0
    return
  }
  try {
    const res = await archiveApi.listMine(props.levelId)
    // mock 与部分实现会忽略 levelId 过滤，这里再按 levelId 兜一次
    attempts.value = (res.data.recordings ?? []).filter(
      (item) => item.levelId === props.levelId,
    ).length
  } catch {
    attempts.value = null
  }
}

onMounted(async () => {
  if (!levelsStore.loaded) void levelsStore.refresh()
  await Promise.all([loadAttempt(), loadAttempts()])
  loading.value = false
})
</script>

<template>
  <section v-if="!loading && suggestion" class="next-levels vs-card" aria-label="下一步练什么">
    <component :is="headingLevel ?? 'h2'">下一步练什么</component>
    <div class="next-grid">
      <RouterLink :to="`/learn/${suggestion.level.id}`" class="next-item">
        <span class="next-pinyin">{{ suggestion.level.pinyin }}</span>
        <span class="next-text">
          <b>{{ suggestion.level.title }}</b>
          <small>{{ suggestion.reason }}</small>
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
