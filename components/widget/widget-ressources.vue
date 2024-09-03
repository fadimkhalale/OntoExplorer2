<template>
  <div>
    <!-- Data Table -->
    <n-data-table
      :columns="columns"
      :data="pagedData"
      :bordered="false"
    />

    <!-- Pagination -->
    <n-pagination
      v-model:page="page"
      v-model:page-size="itemsPerPage"
      :page-count="totalPages"
      :show-size-picker="true"
      :page-size-options="[10, 20, 30, 50]"
      :show-quick-jumper="true"
      @update:page="handlePageChange"
      @update:page-size="handlePageSizeChange"
    />
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, computed, onMounted, h } from 'vue';
import { NDataTable, NPagination, NButton, useMessage } from 'naive-ui';
import type { DataTableColumns } from 'naive-ui';

interface Instanz {
  person: { value: string };
  type?: { value: string };  
  label?: { value: string }; 
}

interface Binding {
  person: { value: string };
  type?: { value: string };  
  label?: { value: string }; 
}

const itemsPerPage = ref(10);
const page = ref(1);

function createColumns({
  play
}: {
  play: (row: Instanz) => void
}): DataTableColumns<Instanz> {
  return [
    {
      title: 'Person',
      key: 'person',
      render(row) {
        return row.person.value;
      }
    },
    {
      title: 'Label',
      key: 'label',
      render(row) {
        return row.label?.value ?? '-';
      }
    },
    {
      title: 'Type',
      key: 'type',
      render(row) {
        return row.type?.value ?? '-';
      }
    },
    {
      title: 'Action',
      key: 'actions',
      render(row) {
        return h(
          NButton,
          {
            strong: true,
            tertiary: true,
            size: 'small',
            onClick: () => play(row)
          },
          { default: () => 'Details' }
        );
      }
    }
  ];
}

export default defineComponent({
  components: {
    NDataTable,
    NPagination,
    NButton
  },
  setup() {
    const message = useMessage();
    const instanzen = ref<Instanz[]>([]);

    const totalPages = computed(() => Math.ceil(instanzen.value.length / itemsPerPage.value));

    const pagedData = computed(() => {
      const start = (page.value - 1) * itemsPerPage.value;
      const end = start + itemsPerPage.value;
      return instanzen.value.slice(start, end);
    });

    function handlePageChange(newPage: number) {
      page.value = newPage;
    }

    function handlePageSizeChange(newSize: number) {
      itemsPerPage.value = newSize;
      page.value = 1; // Zurück zur ersten Seite bei Änderung der Seitengröße
    }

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
      `;
      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql';
      try {
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams({ query })
        });
        const result = await response.json();

        instanzen.value = (result.results.bindings as Binding[]).map((item) => ({
          person: { value: item.person.value },
          type: item.type ? { value: item.type.value } : undefined, 
          label: item.label ? { value: item.label.value } : undefined 
        }));

      } catch (error) {
        console.error('Fehler beim Laden der Daten:', error);
      }
    }

    onMounted(ladeDaten);

    return {
      pagedData,
      columns: createColumns({
        play(row: Instanz) {
          message.info(`Details for ${row.person.value}`);
        }
      }),
      totalPages,
      page,
      itemsPerPage,
      handlePageChange,
      handlePageSizeChange
    };
  }
});
</script>
