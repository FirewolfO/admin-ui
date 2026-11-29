<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { isAxiosError } from 'axios'
import { CollectionTag, FolderOpened, Film, FullScreen, MagicStick, Operation, Star, UserFilled, VideoCamera } from '@element-plus/icons-vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { apiMessage } from '@/api/client'
import { isTaskPending, videos, type AudioReference, type ImageMode, type Portrait, type TaskSet, type VideoInput, type VideoModel, type VideoTask } from './api'
import AssetTray from './AssetTray.vue'
import AudioClip from './AudioClip.vue'
import StudioEntry from './StudioEntry.vue'
import TaskReview from './TaskReview.vue'
import PortraitPicker from './PortraitPicker.vue'

const props = defineProps<{ portraitLibrary?: boolean }>()
const router = useRouter()
const route = useRoute()
const sets = ref<TaskSet[]>([])
const setsError = ref('')
const routeSet = () => typeof route.query.set === 'string' ? route.query.set : ''
const setId = ref(routeSet())
const setQuery = computed(() => setId.value ? { set: setId.value } : {})
const knownSet = computed(() => !setId.value || sets.value.some(s => s.id === setId.value))

const models = ref<VideoModel[]>([])
const ratios = ref<string[]>([])
const modelId = ref('')
const model = computed(() => models.value.find(item => item.id === modelId.value))
const mode = ref<ImageMode | 'auto'>('auto')
const photos = ref<string[]>([])
const clips = ref<AudioReference[]>([])
const portraits = ref<Portrait[]>([])
const hasPortrait = computed(() => photos.value.some(url => url.startsWith('asset://')))
const assetTray = ref<InstanceType<typeof AssetTray>>()
const prompt = ref('')
const ratio = ref('adaptive')
const manualDuration = ref(5)
const preferAutoDuration = ref(true)
const autoDuration = computed({
  get: () => !!model.value?.durations.includes(-1) && preferAutoDuration.value,
  set: (value: boolean) => { preferAutoDuration.value = value },
})
const duration = computed(() => autoDuration.value ? -1 : manualDuration.value)
const seconds = computed(() => model.value?.durations.filter(value => value > 0) ?? [])
// Some custom endpoints offer only a few non-consecutive durations.
const consecutive = computed(() => seconds.value.every((value, index) => value === seconds.value[0] + index))
const sliderValue = computed({
  get: () => consecutive.value ? manualDuration.value : seconds.value.indexOf(manualDuration.value),
  set: (value: number) => { manualDuration.value = consecutive.value ? value : seconds.value[value] },
})
const resolution = ref('720p')
const draft = ref(false)
const audio = ref(true)
const batch = ref(1)
const expanded = ref(false)
const panel = ref<'ratio' | 'resolution' | 'duration' | 'advanced' | ''>('')
const publishing = ref(false)
const submitting = ref(false)
const progress = ref('')
const error = ref('')
const historyError = ref('')
const tasks = ref<VideoTask[]>([])
const reviewing = ref<VideoTask>()
const loadingHistory = ref(true)
const feed = ref<HTMLElement>()
const promptField = ref<HTMLTextAreaElement>()
const tools = ref<HTMLElement>()
const busy = computed(() => publishing.value || submitting.value)
const actualMode = computed<ImageMode>(() => {
  if (mode.value !== 'auto') return mode.value
  if (clips.value.length) return 'references'
  if (!photos.value.length) return 'text'
  return photos.value.length === 1 && !hasPortrait.value ? 'first' : 'references'
})
const limit = computed(() => {
  if (mode.value === 'frames') return 2
  if (mode.value === 'first') return 1
  return model.value?.maxReferences || 1
})
const frameLocked = computed(() => model.value?.adaptiveFramesOnly && ['first','frames'].includes(actualMode.value))
const taskRatio = computed(() => frameLocked.value ? 'adaptive' : ratio.value)
const invalid = computed(() => {
  if (clips.value.length) {
    const m = model.value
    if (!m?.maxAudioReferences) return '当前模型不支持参考音频，请切换模型或移除音频'
    if (actualMode.value !== 'references') return '参考音频需要智能视频或素材参考模式'
    if (clips.value.length > m.maxAudioReferences) return `当前模型最多支持 ${m.maxAudioReferences} 段参考音频`
    if (Number(clips.value.reduce((sum, c) => sum + c.duration, 0).toFixed(6)) > m.maxAudioSeconds) return `参考音频总时长须在 ${m.maxAudioSeconds} 秒以内`
    if (!photos.value.length && !m.audioOnlyReference) return '当前模型使用参考音频时，请同时添加至少一张图'
  }
  if (actualMode.value === 'text') return ''
  if (hasPortrait.value && (!model.value?.maxReferences || actualMode.value !== 'references')) return '预置虚拟人像需要选择支持参考图的模型，并使用素材参考模式'
  if (photos.value.length > limit.value) return `当前模式最多使用 ${limit.value} 张图，请移除多余素材或切换模式。`
  if (actualMode.value === 'frames' && photos.value.length !== 2) return '请依次添加首帧和尾帧图片'
  if (!photos.value.length && !clips.value.length) return actualMode.value === 'references' && model.value?.audioOnlyReference ? '请添加参考图片或音频' : '请添加图片素材'
  return ''
})
const ready = computed(() => knownSet.value && !!model.value && !busy.value && !invalid.value && (actualMode.value !== 'text' || !!prompt.value.trim()))
const oldestFirst = computed(() => tasks.value.slice().reverse())
const hasPending = computed(() => tasks.value.some(isTaskPending))
let timer = 0
let historyVersion = 0
let attempt: { signature: string; ids: string[]; next: number } | undefined

watch(model, m => {
  if (!m) return
  panel.value = ''
  if (seconds.value.length && !seconds.value.includes(manualDuration.value)) {
    manualDuration.value = seconds.value.reduce((best, value) =>
      Math.abs(value - manualDuration.value) < Math.abs(best - manualDuration.value) ? value : best)
  }
  if (!m.resolutions.includes(resolution.value)) resolution.value = m.resolutions.includes('720p') ? '720p' : m.resolutions[0] || ''
  if (!m.supportsDraft) draft.value = false
  if (!m.maxReferences && ['frames','references'].includes(mode.value)) mode.value = 'auto'
})
function outside(e: PointerEvent) {
  const anchor = (e.target as Element).closest('.anchor')
  if (!anchor || !tools.value?.contains(anchor)) panel.value = ''
}
function closePanel() {
  const trigger = tools.value?.querySelector<HTMLButtonElement>('button[aria-expanded="true"]')
  panel.value = ''
  trigger?.focus()
}
async function loadSettings() {
  try {
    const result = await videos.settings()
    portraits.value = result.portraits ?? []
    models.value = result.models
    ratios.value = result.ratios
    modelId.value = result.model
    error.value = ''
  } catch (e) { error.value = apiMessage(e,'加载模型失败') }
}
function toBottom() { if (feed.value) feed.value.scrollTop = feed.value.scrollHeight }
async function loadSets() {
  try { sets.value = (await videos.taskSets()).items; setsError.value = '' }
  catch (e) { setsError.value = apiMessage(e, '加载任务集失败') }
}
function switchSet(event: Event) {
  const id = (event.target as HTMLSelectElement).value
  void router.push({ name: 'ai-video-create', query: id ? { set: id } : {} })
}
async function loadHistory(scroll = false) {
  const version = ++historyVersion
  loadingHistory.value = true
  try {
    const items = await videos.list(false, setId.value || 'ungrouped')
    if (version !== historyVersion) return
    tasks.value = items
    historyError.value = ''
    if (scroll) { await nextTick(); toBottom() }
  } catch (e) { if (version === historyVersion) historyError.value = apiMessage(e,'加载记录失败') }
  finally { if (version === historyVersion) loadingHistory.value = false }
}
function refreshPending() {
  if (!props.portraitLibrary && !document.hidden && !loadingHistory.value && (hasPending.value || historyError.value)) void loadHistory()
}
watch(() => [route.name, route.query.set], () => {
  if (route.name !== 'ai-video-create') return
  if (setId.value !== routeSet()) {
    setId.value = routeSet()
    tasks.value = []
    reviewing.value = undefined
  }
  void loadHistory(true)
})
onMounted(() => {
  void loadSettings()
  void loadSets()
  if (!props.portraitLibrary) void loadHistory(true)
  document.addEventListener('pointerdown',outside)
  document.addEventListener('visibilitychange', refreshPending)
  timer = window.setInterval(refreshPending, 8000)
})
onBeforeUnmount(() => {
  ++historyVersion
  clearInterval(timer)
  document.removeEventListener('pointerdown',outside)
  document.removeEventListener('visibilitychange', refreshPending)
})
function updateTask(task: VideoTask) {
  if ((task.setId || '') !== setId.value) return
  ++historyVersion
  loadingHistory.value = false
  if (tasks.value.some(item => item.id === task.id)) {
    tasks.value = tasks.value.map(item => item.id === task.id ? task : item)
  } else {
    tasks.value.unshift(task)
    nextTick(toBottom)
  }
}
function taskDeleted(id: string) {
  tasks.value = tasks.value.filter(task => task.id !== id)
  void loadHistory()
}
function addPortrait(portrait: Portrait) {
  const index = portraits.value.findIndex(item => item.id === portrait.id)
  if (index < 0) portraits.value.unshift(portrait)
  else portraits.value[index] = portrait
}
async function usePortrait(urls: string[]) {
  if (busy.value) {
    ElMessage.info('请等待当前操作完成后再选择人像')
    return
  }
  const targetModel = model.value?.maxReferences ? model.value : models.value.find(m => m.maxReferences > 0)
  if (!targetModel || photos.value.length + urls.length > targetModel.maxReferences) {
    ElMessage.warning(targetModel ? '已达到模型的参考图上限，请在创作页替换或移除素材' : '当前没有支持参考图的模型')
    return
  }
  modelId.value = targetModel.id
  mode.value = 'references'
  updatePhotos([...photos.value, ...urls])
  await router.push({ name: 'ai-video-create', query: setQuery.value })
  promptField.value?.focus()
}
function updatePhotos(urls: string[]) {
  photos.value = urls
  if (hasPortrait.value && ['first', 'frames'].includes(mode.value)) mode.value = 'references'
  if (mode.value === 'text' && urls.length) mode.value = 'auto'
}
function addAudio(added: AudioReference[]) {
  if (mode.value === 'text') photos.value = []
  clips.value.push(...added)
  if (mode.value !== 'auto') mode.value = 'references'
}
function taskMode(t: VideoTask): ImageMode {
  if (t.audioReferences?.length) return 'references'
  if (!t.materials.length) return 'text'
  if (t.materials[0].role === 'reference_image') return 'references'
  return t.materials.length === 2 ? 'frames' : 'first'
}
function loadTask(t: VideoTask) {
  if (!models.value.some(m => m.id === t.model)) { ElMessage.warning('该历史模型当前不可用'); return false }
  modelId.value = t.model
  photos.value = t.materials.map(m => m.url)
  clips.value = [...(t.audioReferences ?? [])]
  mode.value = taskMode(t)
  prompt.value = t.prompt
  autoDuration.value = t.duration <= 0
  if (t.duration > 0) manualDuration.value = t.duration
  else if (!autoDuration.value) manualDuration.value = 5
  ratio.value = t.ratio || 'adaptive'
  resolution.value = t.options.resolution || '720p'
  draft.value = !!t.options.draft
  audio.value = t.options.generate_audio ?? true
  batch.value = 1
  panel.value = ''
  error.value = ''
  nextTick(() => promptField.value?.focus())
  return true
}
async function regenerate(t: VideoTask) {
  if (busy.value || !loadTask(t)) return
  await nextTick()
  await submit(t.status === 'unknown')
}
function reviewed() {
  reviewing.value = undefined
  void loadHistory()
}
function hasUnconfirmedMatch(input: Omit<VideoInput, 'requestId'>) {
  return tasks.value.some(t => ['pending_submission', 'submitting', 'unknown'].includes(t.status) &&
    t.model === input.model && t.prompt.trim() === input.prompt.trim() && t.ratio === input.ratio && t.duration === input.duration &&
    taskMode(t) === input.mode && t.materials.length === input.images.length &&
    t.materials.every((m, i) => m.url === input.images[i]) &&
    (t.audioReferences?.length ?? 0) === (input.audioIds?.length ?? 0) &&
    (t.audioReferences ?? []).every((clip, i) => clip.id === input.audioIds?.[i]) &&
    (t.options.resolution ?? input.resolution) === input.resolution &&
    (t.options.draft ?? false) === (input.draft ?? false) &&
    (t.options.generate_audio ?? true) === (input.audio ?? true))
}
function newRequestId() {
  return Array.from(crypto.getRandomValues(new Uint8Array(16)), byte => byte.toString(16).padStart(2, '0')).join('')
}
async function submit(newFromUnknown = false) {
  if (!ready.value || !model.value) return
  const input = {
    setId: setId.value || null,
    prompt:prompt.value, model:modelId.value, mode:actualMode.value, images:actualMode.value === 'text' ? [] : [...photos.value],
    ...(clips.value.length ? { audioIds: clips.value.map(clip => clip.id) } : {}),
    ratio:taskRatio.value, duration:duration.value,
    ...(model.value.resolutions.length ? {resolution:draft.value ? '480p' : resolution.value, audio:audio.value, draft:draft.value} : {}),
  }
  const signature = JSON.stringify([input,batch.value])
  submitting.value = true
  panel.value = ''
  error.value = ''
  try {
    if (newFromUnknown || attempt?.signature !== signature) {
      if (newFromUnknown || hasUnconfirmedMatch(input)) {
        const confirmed = await ElMessageBox.confirm(
          `相同设置的任务仍在等待确认。另建 ${batch.value} 个视频会单独提交，若方舟也受理了原任务，可能分别计费。`,
          '按原设置新建视频', { confirmButtonText: '确认新建', cancelButtonText: '返回', type: 'warning' }
        ).then(() => true, () => false)
        if (!confirmed) return
      }
      attempt = {signature, ids: Array.from({length:batch.value}, newRequestId), next:0}
    }
    let needsReview = false
    while (attempt.next < attempt.ids.length) {
      const index = attempt.next
      progress.value = attempt.ids.length === 1 ? '提交中' : `提交 ${index + 1}/${attempt.ids.length}`
      const task = await videos.create({...input,requestId:attempt.ids[index]})
      updateTask(task)
      if (task.status === 'failed' || task.status === 'closed') {
        attempt.ids[index] = newRequestId()
        throw new Error(task.message || '方舟未受理生成任务')
      }
      if (task.status === 'unknown') needsReview = true
      attempt.next++
    }
    if (needsReview) ElMessage.warning('任务已记录，其中有提交待核对。你可以继续新建视频。')
    else ElMessage.success(`已记录 ${batch.value} 个生成任务，可继续创作`)
    attempt = undefined
  } catch (e) {
    if (attempt && isAxiosError(e) && e.response?.status === 410) attempt.ids[attempt.next] = newRequestId()
    error.value = (attempt?.next ? `已提交 ${attempt.next} 个任务。` : '') + apiMessage(e,'提交失败，请重试')
  }
  finally {
    submitting.value = false
    progress.value = ''
    await loadHistory(true)
  }
}
</script>
<template>
  <section v-if="portraitLibrary" class="portrait-library">
    <RouterLink :to="{ name: 'ai-video-create', query: setQuery }">返回视频创作</RouterLink>
    <PortraitPicker v-if="models.length" class="catalog" :portraits="portraits" @added="addPortrait" @choose="usePortrait" />
    <p v-else-if="error" role="alert">{{ error }} <el-button @click="loadSettings">重试</el-button></p>
    <p v-else role="status">正在加载人像…</p>
  </section>
  <section v-show="!portraitLibrary" class="studio" aria-label="视频创作工作区">
    <header class="studio-top">
      <label class="set-selector">当前任务集
        <select :value="setId" :disabled="busy" @change="switchSet">
          <option value="">未分组</option>
          <option v-if="!knownSet" :value="setId" disabled>任务集待确认</option>
          <option v-for="item in sets" :key="item.id" :value="item.id">{{ item.name }}</option>
        </select>
      </label>
      <RouterLink :to="{name:'ai-video-task-sets'}"><el-icon><CollectionTag /></el-icon>任务集</RouterLink>
      <RouterLink to="/ai-video/assets"><el-icon><FolderOpened /></el-icon>素材库</RouterLink>
      <RouterLink :to="{name:'ai-video-portraits', query:setQuery}"><el-icon><UserFilled /></el-icon>预置虚拟人像</RouterLink>
      <RouterLink to="/ai-video/favorites"><el-icon><Star /></el-icon>我的收藏</RouterLink></header>
    <div v-if="setsError" class="notice" role="alert">{{ setsError }} <button @click="loadSets">重试</button></div>
    <section ref="feed" class="feed" aria-label="生成记录">
      <div v-if="historyError" class="notice">{{ historyError }} <button type="button" @click="loadHistory()">重试</button></div>
      <StudioEntry v-for="task in oldestFirst" :key="task.id" :task="task" :busy="busy || !model"
        :model-label="models.find(m => m.id === task.model)?.label || task.model" @updated="updateTask" @deleted="taskDeleted" @refresh="loadHistory()" @edit="loadTask" @regenerate="regenerate" @review="reviewing = $event" />
      <div v-if="!tasks.length && !historyError" class="empty"><el-icon><Film /></el-icon><p>{{ loadingHistory ? '正在加载生成记录…' : '暂无生成记录' }}</p></div>
    </section>
    <TaskReview v-if="reviewing" :task="reviewing" @close="reviewing = undefined" @resolved="reviewed" />
    <form class="composer" @paste="assetTray?.paste($event)" :class="{ enlarged: expanded }" @submit.prevent="submit()" @keydown.esc="panel ? closePanel() : expanded = false">
      <div v-if="error" class="notice" role="alert">{{ error }} <button v-if="!model" type="button" @click="loadSettings">重试</button></div>
      <div class="writing">
        <AssetTray ref="assetTray" :urls="mode === 'text' ? [] : photos" :mode="mode" :limit="limit" :portraits="portraits" :model="model" :clips="clips" :disabled="busy || !model"
          @added="addPortrait" @change="updatePhotos" @audio-added="addAudio" @publishing="publishing = $event" />
        <textarea ref="promptField" v-model="prompt" :disabled="busy" maxlength="4000" aria-label="画面描述"
          placeholder="输入脚本。第一行作为标题，可留空。" @keydown.ctrl.enter.prevent="submit()" @keydown.meta.enter.prevent="submit()" />
        <button type="button" class="expand" :aria-expanded="expanded" :aria-label="expanded ? '收起输入框' : '展开输入框'" @click="expanded = !expanded"><el-icon><FullScreen /></el-icon></button>
      </div>
      <div v-if="clips.length" class="audio-list" aria-label="参考音频">
        <AudioClip v-for="(clip, index) in clips" :key="clip.id + ':' + index" :clip="clip" :index="index" :disabled="busy" @remove="clips.splice(index, 1)" />
      </div>
      <div v-if="invalid" role="status" class="notice">{{ invalid }}</div>
      <div ref="tools" class="controls">
        <label class="pill"><el-icon><VideoCamera /></el-icon><select v-model="mode" aria-label="生成方式" :disabled="busy">
          <option value="auto">智能视频</option><option value="text">纯文本</option><option value="first">单张首帧</option>
          <option v-if="model?.maxReferences" value="frames">首尾帧</option><option v-if="model?.maxReferences" value="references">素材参考</option>
        </select></label>
        <label class="pill model"><select v-model="modelId" aria-label="生成模型" :disabled="busy">
          <option v-for="m in models" :key="m.id" :value="m.id">{{ m.label }}</option></select></label>
        <div class="anchor">
          <button class="pill parameter" type="button" aria-label="选择画幅" :aria-expanded="panel === 'ratio'"
            :disabled="busy || !model || frameLocked" :title="frameLocked ? '画幅跟随首帧' : '选择画幅'"
            @click="panel = panel === 'ratio' ? '' : 'ratio'">
            {{ frameLocked ? '跟随首帧' : ratio === 'adaptive' ? '自动匹配' : ratio }}
          </button>
          <div v-if="panel === 'ratio' && !frameLocked" class="popup" role="group" aria-label="画幅选项">
            <strong>画幅</strong>
            <div class="choices">
              <button v-for="r in ratios" :key="r" type="button" :aria-pressed="ratio === r"
                @click="ratio = r; closePanel()">{{ r === 'adaptive' ? '自动匹配' : r }}</button>
            </div>
          </div>
        </div>
        <div v-if="model?.resolutions.length" class="anchor">
          <button class="pill parameter" type="button" aria-label="选择分辨率" :aria-expanded="panel === 'resolution'"
            :disabled="busy || draft" :title="draft ? '草稿模式固定为 480p' : '选择分辨率'"
            @click="panel = panel === 'resolution' ? '' : 'resolution'">{{ draft ? '480p' : resolution }}</button>
          <div v-if="panel === 'resolution' && !draft" class="popup" role="group" aria-label="分辨率选项">
            <strong>分辨率</strong>
            <div class="choices">
              <button v-for="r in model.resolutions" :key="r" type="button" :aria-pressed="resolution === r"
                @click="resolution = r; closePanel()">{{ r }}</button>
            </div>
          </div>
        </div>
        <div class="anchor">
          <button class="pill parameter" type="button" aria-label="调整视频时长" title="调整视频时长"
            :disabled="busy || !seconds.length" :aria-expanded="panel === 'duration'"
            @click="panel = panel === 'duration' ? '' : 'duration'">{{ autoDuration ? '智能时长' : duration + 's' }}</button>
          <div v-if="panel === 'duration' && seconds.length" class="popup duration-popup" role="group" aria-label="时长设置">
            <label for="video-seconds"><strong>视频时长</strong><output for="video-seconds">{{ autoDuration ? '智能' : duration + ' 秒' }}</output></label>
            <input id="video-seconds" v-model.number="sliderValue" type="range" :disabled="autoDuration || busy"
              :min="consecutive ? seconds[0] : 0" :max="consecutive ? seconds[seconds.length - 1] : seconds.length - 1"
              step="1" :aria-valuetext="manualDuration + ' 秒'" />
            <div class="bounds" aria-hidden="true"><span>{{ seconds[0] }} 秒</span><span>{{ seconds[seconds.length - 1] }} 秒</span></div>
            <label v-if="model?.durations.includes(-1)" class="auto-duration">智能时长<input v-model="autoDuration" type="checkbox" /></label>
          </div>
        </div>
        <div v-if="model?.resolutions.length" class="anchor">
          <button class="pill icon" aria-label="高级参数" type="button" :disabled="busy" :aria-expanded="panel === 'advanced'" @click="panel = panel === 'advanced' ? '' : 'advanced'"><el-icon><Operation /></el-icon></button>
          <div v-if="panel === 'advanced'" class="popup"><label>生成同步声音<input v-model="audio" type="checkbox" /></label></div>
        </div>
        <label v-if="model?.supportsDraft" class="pill toggle">草稿模式<input v-model="draft" type="checkbox" :disabled="busy" /></label>
        <label class="pill">批量<select v-model="batch" aria-label="批量数量" :disabled="busy"><option v-for="n in 4" :key="n" :value="n">{{ n }}</option></select></label>
        <button class="generate" type="submit" :disabled="!ready"><el-icon><MagicStick /></el-icon>{{ progress || (batch > 1 ? '生成 ' + batch + ' 个视频' : '立即生成') }}</button>
      </div>
    </form>
  </section>
</template>
<style scoped>
.portrait-library { max-width:900px; display:grid; gap:16px; }
.portrait-library > a { justify-self:start; color:var(--el-color-primary); }
.studio { height:100%; min-height:0; display:flex; flex-direction:column; color:#f2f2f5; background:#09090b; color-scheme:dark; }
.studio-top { display:flex; flex-wrap:wrap; align-items:center; justify-content:flex-end; gap:8px; padding:12px clamp(14px,2vw,30px); border-bottom:1px solid #232326; }
.studio-top a,.generate,.pill { display:inline-flex; align-items:center; gap:7px; }
.set-selector { display:flex; align-items:center; gap:8px; margin-right:auto; min-width:0; font-size:14px; }
.set-selector select { max-width:min(46vw,240px); border:1px solid #505058; border-radius:7px; padding:6px; color:inherit; background:#222225; }

.studio-top a { font-size:14px; text-decoration:none; color:#dedee3; background:#222225; padding:7px 13px; border-radius:20px; }
.feed { flex:1; min-height:0; overflow-y:auto; overscroll-behavior:contain; padding:24px clamp(16px,2.4vw,36px) 0; scrollbar-color:#404046 transparent; }
.empty { height:100%; min-height:60px; display:grid; align-content:center; justify-items:center; color:#9c9ca4; }
.empty .el-icon { font-size:32px; }.empty p { margin:9px 0; font-size:14px; }
.composer { position:relative; container-type:inline-size; margin:10px clamp(10px,2vw,28px) 16px; padding:13px; border:1px solid #414147; border-radius:16px; background:#19191c; box-shadow:0 12px 42px #0005; }
.writing { display:grid; grid-template-columns:96px minmax(0,1fr) 24px; min-height:103px; align-items:start; margin-bottom:10px; }
.writing :deep(.asset-zone) { grid-area:1/1; z-index:1; }
.writing :deep(.asset-zone.spread) { grid-column:1/3; min-height:98px; background:#19191c; }
.writing textarea { grid-area:1/2; width:100%; height:96px; border:0; resize:none; background:transparent; color:inherit; font:inherit; line-height:1.6; padding:7px 10px; }
.enlarged .writing textarea { height: min(35dvh,320px); }
.writing textarea::placeholder { color:#aaaab1; }
.expand { grid-area:1/3; border:0; background:none; color:#c7c7cf; padding:5px; font-size:15px; }
.controls { display:flex; align-items:center; flex-wrap:wrap; gap:6px; }
.audio-list { display:flex; flex-wrap:wrap; gap:6px; max-height:22dvh; overflow:auto; margin-bottom:10px; }
button,select { cursor:pointer; }
button:disabled,select:disabled { cursor:default; opacity:.5; }
.pill,.generate { border:1px solid #414146; border-radius:22px; font:inherit; font-size:14px; min-height:36px; padding:6px 11px; }
.pill { background:#1c1c1f; color:#ededf2; white-space:nowrap; }.pill.model { background:#2a2a2f; }
.pill select { border:0; font:inherit; color:inherit; background:transparent; max-width:100%; }
select option { color:#eee; background:#27272b; }.pill input,.popup input { accent-color:#c3cde2; }
.generate { margin-left:auto; background:#dce3f0; color:#10141a; font-weight:650; gap:6px; }
.generate:disabled { opacity:.48; }.expand:hover,.pill:hover { color:white; }.generate:not(:disabled):hover { background:white; }
.anchor { position:relative; }.popup { position:absolute; bottom:calc(100% + 8px); left:0; z-index:4; display:grid; gap:12px; min-width:205px; background:#28282d; border:1px solid #505058; padding:15px; border-radius:12px; box-shadow:0 4px 25px #0007; }
.popup label { display:flex; align-items:center; justify-content:space-between; gap:14px; font-size:14px; }
.parameter { min-width:46px; justify-content:center; }
.parameter[aria-expanded=true] { background:#34343a; border-color:#787883; }
.choices { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:6px; }
.choices button { border:1px solid #52525a; border-radius:7px; background:#202024; color:inherit; padding:7px; font:inherit; font-size:14px; }
.choices button[aria-pressed=true] { background:#dce3f0; color:#17181c; }
.duration-popup { min-width:220px; gap:4px; }
.duration-popup output { font-variant-numeric:tabular-nums; }
.duration-popup input[type=range] { width:100%; height:28px; margin:2px 0 0; cursor:pointer; }
.duration-popup input[type=range]:disabled { cursor:default; opacity:.45; }
.bounds { display:flex; justify-content:space-between; color:#b9b9c2; font-size:12px; }
.auto-duration { border-top:1px solid #45454c; margin-top:7px; padding-top:10px; }
.notice { padding:4px 3px 10px; color:#f5c5af; font-size:13px; }
.notice button { color:inherit; background:none; border:0; text-decoration:underline; }
.studio :focus-visible { outline:2px solid #b3c7f3; outline-offset:1px; }
@container (max-width:820px) {
  .controls { position:relative; }
  .anchor { position:static; }
  .popup { left:auto; right:0; }
}
@media(max-width:760px) {
  .composer { margin:6px 8px max(8px,env(safe-area-inset-bottom)); padding:10px; }.studio-top { padding:9px 14px; }
  .writing { grid-template-columns:90px minmax(0,1fr) 22px; }.writing textarea { font-size:16px; padding:4px; }
  .pill,.generate { font-size:13px; padding:5px 8px; }.controls { gap:5px; position:relative; }
  .anchor { position:static; }.popup { left:0; right:0; bottom:calc(100% + 8px); }
}
@media(max-height:560px) { .studio-top { display:none; }.composer { margin-bottom:4px; }.enlarged .writing textarea { height:24dvh; } }
</style>
