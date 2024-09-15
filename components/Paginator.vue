<template>
    <div class="paginator">
      <button @click="prevPage" :disabled="page <= 1">Vorherige</button>
      <span>{{ page }} / {{ pageCount }}</span>
      <button @click="nextPage" :disabled="page >= pageCount">Nächste</button>
    </div>
  </template>
  
  <script setup lang="ts">
  import { defineProps, defineEmits } from 'vue'
  
  const props = defineProps({
    page: {
      type: Number,
      required: true,
    },
    pageCount: {
      type: Number,
      required: true,
    },
  })
  
  const emit = defineEmits(['pageChange'])
  
  function prevPage() {
    if (props.page > 1) {
      emit('pageChange', props.page - 1)
    }
  }
  
  function nextPage() {
    if (props.page < props.pageCount) {
      emit('pageChange', props.page + 1)
    }
  }
  </script>
  
  <style scoped>
  .paginator {
    display: flex;
    justify-content: center;
    gap: 10px;
  }
  </style>
  