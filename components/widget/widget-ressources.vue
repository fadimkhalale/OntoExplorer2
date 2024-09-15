<template>
  <div>
    <n-data-table
      :columns="columns"
      :data="pagedData"
      :pagination="false" 
      :bordered="false"
    />
    <Paginator :page="page" :pageCount="pageCount" @pageChange="onPageChange" />
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, computed, onMounted, h } from 'vue'
import type { DataTableColumns } from 'naive-ui'
import Paginator from '@/components/paginator.vue'

interface Instanz {
  person: { value: string };
  type?: { value: string };
  label?: { value: string };
}

export default defineComponent({
  components: {
    Paginator
  },
  setup() {
    const data = ref<Instanz[]>([]) // Daten für die Tabelle
    const page = ref(1) // Aktuelle Seite
    const pageSize = 10 // Anzahl der Datensätze pro Seite

    async function ladeDaten() {

      // Static attributes array for tests
      const attributesArray = ["rdfs:label", "rdf:type", "rdf:test"];

      // Construct OPTIONAL clauses for each attribute
      const optionalClauses = attributesArray.map(attr => {
        const variableName = attr.split(':').pop(); // Use the last part of the attribute as the variable name
        return `OPTIONAL { ?person <${attr}> ?${variableName}. }`;
      }).join('\n');

      // Construct SELECT clause to include the dynamic attributes
      const selectVariables = attributesArray.map(attr => `?${attr.split(':').pop()}`).join(' ');

      
      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ?person ${selectVariables} WHERE {
          ?person a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
          ${optionalClauses}
        }
        LIMIT ${pageSize}
        OFFSET ${(page.value - 1) * pageSize}
      `

      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql'
      try {
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams({ query })
        })

        if (!response.ok) {
          throw new Error('Netzwerkantwort war nicht ok')
        }

        const result = await response.json()
        data.value = (result.results.bindings as any[]).map((item: any) => ({
          person: { value: item.person.value },
          type: item.type ? { value: item.type.value } : undefined,
          label: item.label ? { value: item.label.value } : undefined
        }))
      } catch (error) {
        console.error('Fehler beim Laden der Daten:', error)
      }
    }

    onMounted(ladeDaten)

    const pageCount = computed(() => Math.ceil(data.value.length / pageSize))
    const pagedData = computed(() => {
      const start = (page.value - 1) * pageSize
      return data.value.slice(start, start + pageSize)
    })

    function onPageChange(newPage: number) {
      page.value = newPage
    }



    function createColumns(attributesArray: string[]): DataTableColumns<Instanz> {
      return [
        {
          title: 'Person',
          key: 'person',
          render(row) {
            return h('a', { href: row.person.value, target: '_blank' }, row.person.value)
          }
        },
        ...attributesArray.map(attr => {
          const key = String(attr.split(':').pop()); 
          return {
            title: key, 
            key: key,
            render(row: any) {
              return row[key] ? row[key].value : '-';
            }
          }
        })
      ];
    }

    const attributesArray = ["rdfs:label", "rdf:type", "rdf:test"]; // Example attributes array


    return {
      data,
      columns: createColumns(attributesArray), // Pass dynamic attributes array
      page,
      pageCount,
      pagedData,
      onPageChange
    }
  }
})
</script>

