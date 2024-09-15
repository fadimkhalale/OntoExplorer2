<template>
    <div class="pagination-container">
      <n-pagination
        v-model:page="currentPage"
        :page-count="pageCount"
        :page-size="10"
        show-size-picker
        @update:page="onPageChange"
      />
    </div>
  </template>
  
  <script lang="ts">
  import { defineComponent } from 'vue'
  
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
    emits: ['pageChange'],
    data() {
      return {
        currentPage: this.page
      }
    },
    watch: {
      page(newValue) {
        this.currentPage = newValue
      }
    },
    methods: {
      onPageChange(newPage: number) {
        this.$emit('pageChange', newPage)
      }
    }
  })
  </script>
  
  <style scoped>
  .pagination-container {
    display: flex;
    justify-content: center;
    margin-top: 20px;
  }
  </style>
  