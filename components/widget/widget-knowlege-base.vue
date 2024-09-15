<script setup lang="ts">
import { ref, h } from 'vue'
import ButtonAction from '../button-action.vue'

// Definiert die Spalten für die Datentabelle
const columns = [{
  type: 'selection', // Auswahlspalte
}, {
  key: 'name',  // Definiert die Spalte mit dem Schlüssel 'name'
  title: 'Name',  // Titel der Spalte
  ellipsis: {
    tooltip: true,  // Zeigt einen Tooltip an, wenn der Text zu lang ist
  },
}, {
  key: 'actions', // Spalte für Aktionen
  width: 50,  // Breite der Aktionsspalte
  render: () => {
    return h(ButtonAction, { size: 'tiny' })  // Rendert den ButtonAction in der Aktionsspalte
  },
}]

// Reaktive Daten für die Tabelle
const selected = ref([])  // Speichert die ausgewählten Zeilen
const data = ref([
  { name: 'Meine Test Data 1' },
  { name: 'Meine Test Data 2' },
  { name: 'Meine Test Data 3' },
  { name: 'Meine Test Data 4' },
  { name: 'Meine Test Data 5' },
  { name: 'Meine Test Data 6' },
  { name: 'Meine Test Data 7' },
  { name: 'Meine Test Data 8' },
])
</script>

<template>
  <!-- Container für die Wissensbasis -->
  <CardBaseWidget title="Wissensbasis">
    <!-- Tabelle, die die Daten anzeigt -->
    <!NDataTable 
      v-model:checked-row-keys="selected"  <! -- Bietet eine Möglichkeit, Zeilen auszuwählen -->
      size="small"
      :columns="columns"  <!-- Spaltenkonfiguration -->
      :bordered="false"
      :flex-height="true"
      class="h-full"
      :data="data"  <!-- Daten für die Tabelle -->
      :row-key="(row) => row.name"  <!-- Ein eindeutiger Schlüssel für jede Zeile -->
    />
  </CardBaseWidget>
</template>
