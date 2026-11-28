<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Plus } from '@element-plus/icons-vue'
import { apiMessage } from '@/api/client'
import { useAuthStore } from '@/stores/auth'
import { videos, type TaskSet, type TaskSetFields } from './api'

const auth = useAuthStore()
const items = ref<TaskSet[]>([])
const ungrouped = ref(0)
const loading = ref(true)
const working = ref(false)
const error = ref('')
const editorOpen = ref(false)
const original = ref<TaskSetFields & { id: string }>()
const form = reactive<TaskSetFields>({ name: '', guidelines: '' })
const formError = ref('')

async function load() {
  loading.value = true
  try {
    const result = await videos.taskSets()
    items.value = result.items
    ungrouped.value = result.ungroupedCount
    error.value = ''
  } catch (e) { error.value = apiMessage(e, '加载任务集失败') }
  finally { loading.value = false }
}
onMounted(load)

async function edit(item?: TaskSet) {
  if (working.value) return
  working.value = true
  try {
    original.value = item ? await videos.taskSet(item.id) : undefined
    form.name = original.value?.name ?? ''
    form.guidelines = original.value?.guidelines ?? ''
    formError.value = ''
    editorOpen.value = true
  } catch (e) { ElMessage.error(apiMessage(e, '读取任务集失败')) }
  finally { working.value = false }
}

async function save() {
  const name = form.name.trim()
  if (!name || working.value) return
  working.value = true
  formError.value = ''
  try {
    if (original.value) {
      const changes: Partial<TaskSetFields> = {}
      if (name !== original.value.name) changes.name = name
      if (form.guidelines !== original.value.guidelines) changes.guidelines = form.guidelines
      if (Object.keys(changes).length) await videos.updateSet(original.value.id, changes)
    } else {
      await videos.createSet({ name, guidelines: form.guidelines })
    }
    editorOpen.value = false
    await load()
  } catch (e) { formError.value = apiMessage(e, '保存任务集失败') }
  finally { working.value = false }
}

async function remove(item: TaskSet) {
  const confirmed = await ElMessageBox.confirm(
    `删除「${item.name}」后，其中的任务和成片将移至「未分组」，正在执行的任务会继续。`,
    '删除任务集', { type: 'warning', confirmButtonText: '删除任务集', cancelButtonText: '保留' }
  ).then(() => true, () => false)
  if (!confirmed) return
  working.value = true
  try { await videos.deleteSet(item.id); await load() }
  catch (e) { ElMessage.error(apiMessage(e, '删除任务集失败')) }
  finally { working.value = false }
}
</script>

<template>
  <section class="task-sets" aria-label="任务集">
    <div class="toolbar">
      <el-button type="primary" :icon="Plus" :disabled="working" @click="edit()">新建任务集</el-button>
      <RouterLink v-if="auth.can('*')" :to="{ name: 'ai-video-cloud' }">方舟历史</RouterLink>
    </div>
    <div v-if="error" role="alert">{{ error }} <el-button text @click="load">重试</el-button></div>
    <p v-else-if="loading" role="status">正在加载任务集…</p>
    <ul v-else>
      <li v-for="item in items" :key="item.id">
        <RouterLink :to="{ name: 'ai-video-create', query: { set: item.id } }">
          <strong>{{ item.name }}</strong><small>{{ item.taskCount }} 个任务</small>
        </RouterLink>
        <el-button :disabled="working" @click="edit(item)">编辑</el-button>
        <el-button :disabled="working" @click="remove(item)">删除</el-button>
      </li>
      <li><RouterLink :to="{ name: 'ai-video-create' }">
        <strong>未分组</strong><small>{{ ungrouped }} 个任务</small>
      </RouterLink></li>
    </ul>
    <el-dialog v-model="editorOpen" :title="original ? '编辑任务集' : '新建任务集'" width="min(520px, 94vw)"
      destroy-on-close :show-close="!working" :close-on-click-modal="!working" :close-on-press-escape="!working">
      <form id="video-set-editor" class="editor" @submit.prevent="save">
        <label for="video-set-name">任务集名称</label>
        <el-input id="video-set-name" v-model="form.name" maxlength="80" :disabled="working" />
        <label for="video-set-guidelines">规范（选填）</label>
        <el-input id="video-set-guidelines" v-model="form.guidelines" type="textarea" :rows="6" maxlength="4000"
          show-word-limit :disabled="working" placeholder="例如画风、角色设定、镜头要求" />
        <small>提交时，规范会自动追加在脚本后。合并后的提示词最多 4000 字。</small>
        <p v-if="formError" role="alert">{{ formError }}</p>
      </form>
      <template #footer>
        <el-button :disabled="working" @click="editorOpen = false">取消</el-button>
        <el-button type="primary" native-type="submit" form="video-set-editor" :disabled="!form.name.trim()" :loading="working">保存</el-button>
      </template>
    </el-dialog>
  </section>
</template>

<style scoped>
.task-sets { max-width:900px; }
.toolbar, li { display:flex; align-items:center; gap:12px; }
.toolbar { justify-content:space-between; margin-bottom:16px; }
ul { display:grid; gap:8px; list-style:none; padding:0; }
li { padding:12px 16px; border:1px solid var(--el-border-color); border-radius:8px; }
li a { flex:1; min-width:0; display:grid; gap:4px; text-decoration:none; color:var(--el-text-color-primary); overflow-wrap:anywhere; }
a:hover strong, .toolbar a { color:var(--el-color-primary); }
small { color:var(--el-text-color-secondary); }
li .el-button { margin:0; }
.editor { display:grid; gap:8px; }
.editor label:not(:first-child) { margin-top:8px; }
.editor [role=alert] { color:var(--el-color-danger); margin:0; }
</style>
