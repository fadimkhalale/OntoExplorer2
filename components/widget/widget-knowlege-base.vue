<script setup lang="ts">
import { ButtonAction } from '#components'

const columns = [{
  type: 'selection',
}, {
  key: 'name',
  title: 'Name',
  ellipsis: {
    tooltip: true,
  },
}, {
  key: 'actions',
  width: 50,
  render: () => {
    return h(ButtonAction, { size: 'tiny' })
  },
}]

const selected = ref([])
const data = ref([
  { name: 'Vokabular' },
  { name: 'Pfarrerbuch Sachsen' },
  { name: 'Kirchenprovinz Sachsen' },
  { name: 'Pfarrerbuch Brandenburg' },
 
])
</script>

<template>
  <CardBaseWidget title="Wissensbasis">
    <NDataTable v-model:checked-row-keys="selected" size="small" :columns="columns" :bordered="false" :flex-height="true" class="h-full" :data="data" :row-key="(row) => row.name" />
  </CardBaseWidget>
</template>
