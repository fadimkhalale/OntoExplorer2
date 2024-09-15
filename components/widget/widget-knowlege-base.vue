<script setup lang="ts">
import { h, ref } from 'vue'
import { NDataTable } from 'naive-ui'
import ButtonAction from '@/components/button-action.vue' // Stelle sicher, dass der Pfad korrekt ist
import type { DataTableColumns } from 'naive-ui'

// Typen richtig setzen
interface DataRow {
  name: string;
}

const columns: DataTableColumns<DataRow> = [
  {
    type: 'selection',
  },
  {
    key: 'name',
    title: 'Name',
    ellipsis: {
      tooltip: true,
    },
  },
  {
    key: 'actions',
    width: 50,
    render: () => {
      return h(ButtonAction, { size: 'tiny' })
    },
  },
]

const selected = ref([])
const data = ref([
  { name: 'Test Data 1' },
  { name: 'Test Data 2' },
  { name: 'Test Data 3' },
  { name: 'Test Data 4' },
])
</script>

<template>
  <CardBaseWidget title="Wissensbasis">
    <NDataTable 
      v-model:checked-row-keys="selected" 
      size="small" 
      :columns="columns" 
      :bordered="false" 
      :flex-height="true" 
      class="h-full" 
      :data="data" 
      :row-key="(row) => row.name" 
    />
  </CardBaseWidget>
</template>
