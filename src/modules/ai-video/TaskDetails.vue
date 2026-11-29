<script setup lang="ts">
import { taskTitle } from './api'

defineProps<{ prompt: string }>()
</script>

<template>
  <details class="task-details">
    <summary>{{ taskTitle(prompt) }}</summary>
    <p v-if="prompt" class="prompt">{{ prompt }}</p>
    <slot />
  </details>
</template>

<style scoped>
.task-details { min-width:0; }
summary { width:fit-content; max-width:100%; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;
  cursor:pointer; list-style-position:inside; font-weight:600; line-height:1.6; }
summary:focus-visible { outline:2px solid currentColor; outline-offset:2px; }
.prompt { margin:8px 0; white-space:pre-wrap; overflow-wrap:anywhere; line-height:1.6; }
</style>
