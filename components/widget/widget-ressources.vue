<template>
  <CardBaseWidget title="Ressourcen">
    <n-data-table
        flex-height
        class="h-full"
      :columns="columns"
      :data="pagedData"
      :pagination="true"
      :bordered="false"
        :row-props="rowProps"
    />
<!--    <Paginator :page="page" :pageCount="pageCount" @pageChange="onPageChange" />-->
  </CardBaseWidget>
</template>

<script lang="ts">
import { defineComponent, ref, computed, onMounted, h } from 'vue'
import type { DataTableColumns } from 'naive-ui'
import Paginator from '@/components/paginator.vue'

export default defineComponent({
  components: {
    Paginator
  },
  emits: ['clickRow'],
  setup(ctx, { emit }) {
    // Define variables for dynamic values
    const className = 'person' // Variable for the resource name
    const classUri = '<http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in>'
    const attributes = [
      { title: 'Person', key: 'person', predicate: null },
      { title: 'rdf-type', key: 'type', predicate: 'rdf:type' },
      { title: 'rdfs-label', key: 'label', predicate: 'rdfs:label' }
    ]

    const rowProps = (row)=>({
      onClick: ()=> {
        emit('clickRow', row)
      },
      style: 'cursor: pointer'
    })

    // Define dynamic Instanz interface
    interface Instanz {
      [key: string]: { value: string } | undefined;
    }

    function createColumns(): DataTableColumns<Instanz> {
      return attributes.map(attr => ({
        title: attr.title,
        key: attr.key,
        render(row) {
          if (attr.predicate === null) {
            return h('a', { href: row[className]?.value, target: '_blank' }, row[className]?.value)
          } else {
            return row[attr.key]?.value ?? '-'
          }
        }
      }))
    }

    const data = ref<Instanz[]>([]) // Data for the table
    const page = ref(1) // Current page
    const pageSize = 10 // Number of records per page

    async function loadData() {
      // Construct SPARQL query dynamically
      const selectClause = attributes.map(attr => `?${attr.key}`).join(' ')
      const optionalClause = attributes
        .filter(attr => attr.predicate !== null)
        .map(attr => `OPTIONAL { ?${className} ${attr.predicate} ?${attr.key}. }`)
        .join(' ')

      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ${selectClause} WHERE {
          ?${className} a ${classUri} .
          ${optionalClause}
        }
        LIMIT 100
      `
      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql'
      try {
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams({ query })
        })

        if (!response.ok) {
          throw new Error('Network response was not ok')
        }

        const result = await response.json()
        data.value = (result.results.bindings as any[]).map((item: any) => {
          const entry: Instanz = {}
          attributes.forEach(attr => {
            if (attr.predicate === null) {
              entry[attr.key] = { value: item[className].value }
            } else {
              entry[attr.key] = item[attr.key] ? { value: item[attr.key].value } : undefined
            }
          })
          return entry
        })
      } catch (error) {
        console.error('Error loading data:', error)
      }
    }

    onMounted(loadData)

    const pageCount = computed(() => Math.ceil(data.value.length / pageSize))
    const pagedData = computed(() => {
      return data.value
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
      onPageChange,
      rowProps
    }
  }
})
</script>
