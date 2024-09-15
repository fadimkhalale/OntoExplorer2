<template>
  <div>
    <n-data-table
      :columns="columns"
      :data="pagedData"
      :pagination="false" 
      :bordered="false"
    />
    <Paginator :page="page" :page-count="pageCount" @page-change="onPageChange" />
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

interface SparqlBinding {
  person: { value: string };
  type?: { value: string };
  label?: { value: string };
}

interface SparqlResponse {
  results: {
    bindings: SparqlBinding[];
  };
}

function createColumns(): DataTableColumns<Instanz> {
  return [
    {
      title: 'Person',
      key: 'person',
      render(row) {
        return h('a', { href: row.person.value, target: '_blank' }, row.person.value)
      }
    },
    {
      title: 'rdf-type',
      key: 'type',
      render(row) {
        return row.type ? row.type.value : '-'
      }
    },
    {
      title: 'rdfs-label',
      key: 'label',
      render(row) {
        return row.label ? row.label.value : '-'
      }
    }
  ]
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
      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ?person ?type ?label WHERE {
          ?person a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
          OPTIONAL { ?person rdf:type ?type. }
          OPTIONAL { ?person rdfs:label ?label. }
        }
        LIMIT 100
      `
      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql'

      try {
        const response = await $fetch<SparqlResponse>(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams({ query })
        })

        data.value = response.results.bindings.map((item) => ({
          person: { value: item.person.value },
          type: item.type ? { value: item.type.value } : undefined,
          label: item.label ? { value: item.label.value } : undefined,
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

    return {
      data,
      columns: createColumns(),
      page,
      pageCount,
      pagedData,
      onPageChange
    }
  }
})
</script>
