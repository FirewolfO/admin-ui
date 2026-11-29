<script setup lang="ts">
import { nextTick, onBeforeUnmount, ref } from 'vue'
import { Close, Headset } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import { videos, type AudioReference } from './api'

const props = defineProps<{ clip: AudioReference; index: number; disabled: boolean }>()
defineEmits<{ remove: [] }>()
const source = ref('')
const player = ref<HTMLAudioElement>()
const loading = ref(false)
let disposed = false

async function preview() {
  if (loading.value) return
  loading.value = true
  try {
    const file = await videos.previewAudio(props.clip.id)
    if (disposed) return
    source.value = URL.createObjectURL(file)
    await nextTick()
    await player.value?.play().catch(() => {})
  } catch {
    if (!disposed) ElMessage.error('音频读取失败，请重试')
  } finally { loading.value = false }
}
onBeforeUnmount(() => {
  disposed = true
  if (source.value) URL.revokeObjectURL(source.value)
})
</script>

<template>
  <div class="clip">
    <span class="label" :title="clip.name">音频 {{ index + 1 }} · {{ clip.name }}</span>
    <small>{{ Number(clip.duration.toFixed(2)) }} 秒</small>
    <button v-if="!source" type="button" :disabled="loading" :aria-label="'试听 ' + clip.name" @click="preview">
      <el-icon><Headset /></el-icon>{{ loading ? '读取中' : '试听' }}
    </button>
    <button type="button" :disabled="disabled" :aria-label="'移除音频 ' + clip.name" @click="$emit('remove')"><el-icon><Close /></el-icon></button>
    <audio v-if="source" ref="player" controls :src="source" :aria-label="clip.name" />
  </div>
</template>

<style scoped>
.clip { max-width:100%; display:flex; align-items:center; flex-wrap:wrap; gap:6px; padding:5px 8px; border:1px solid #4b4b53; border-radius:8px; }
.label { min-width:0; max-width:16em; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-size:14px; }
small { color:#b9b9c1; }
button { display:inline-flex; align-items:center; gap:4px; padding:4px; border:0; background:transparent; color:inherit; cursor:pointer; }
audio { max-width:100%; height:32px; }
</style>
