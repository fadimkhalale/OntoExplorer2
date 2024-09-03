<template>
    <n-pagination v-model:page="localPage" :page-count="pageCount" @update:page="updatePage" />
  </template>
  
  <script lang="ts">
  import { defineComponent, ref, watch } from 'vue'
  
  export default defineComponent({
    props: {
      page: {
        type: Number,
        required: true
      },
      pageCount: {
        type: Number,
        required: true
      }
    },
    setup(props, { emit }) {
      const localPage = ref(props.page)
  
      watch(localPage, (newPage) => {
        emit('update:page', newPage)
      })
  
      function updatePage(newPage: number) {
        localPage.value = newPage
      }
  
      return {
        localPage,
        updatePage
      }
    }
  })
  </script>
  