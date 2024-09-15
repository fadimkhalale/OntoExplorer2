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
  [key: string]: { value: string } | undefined; // Dynamic attributes, including dynamic class
}

export default defineComponent({
  components: {
    Paginator
  },
  setup() {
    const data = ref<Instanz[]>([]) // Data for the table
    const page = ref(1) // Current page
    const pageSize = 10 // Number of records per page

    const classItem = "person"; // Dynamic class name

    async function ladeDaten() {
      // Static attributes array for tests
      const attributesArray = ["rdfs:label", "rdf:type", "rdf:test"];

      // Construct OPTIONAL clauses for each attribute
      const optionalClauses = attributesArray.map(attr => {
        const variableName = attr.split(':').pop(); // Use the last part of the attribute as the variable name
        return `OPTIONAL { ?${classItem} <${attr}> ?${variableName}. }`;
      }).join('\n');

      // Construct SELECT clause for dynamic attributes and class
      const selectClause = [
        `?${classItem}`, // Dynamic class variable
        ...attributesArray.map(attr => `?${attr.split(':').pop()}`)
      ].join(' ');

      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ${selectClause} WHERE {
          ?${classItem} a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
          ${optionalClauses}
        }
        LIMIT ${pageSize}
        OFFSET ${(page.value - 1) * pageSize}
      `;

      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql';
      try {
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams({ query })
        });

        if (!response.ok) {
          throw new Error('Network response was not ok');
        }

        const result = await response.json();
        data.value = (result.results.bindings as any[]).map((item: any) => {
          // Create a dynamic object for each row of data
          const dynamicClass: Instanz = { [classItem]: { value: item[classItem].value } };

          // Dynamically set the attributes from the attributesArray
          attributesArray.forEach(attr => {
            const key = attr.split(':').pop(); // Extract the last part
            if (key) {
              dynamicClass[key] = item[key] ? { value: item[key].value } : undefined;
            }
          });

          return dynamicClass;
        });
      } catch (error) {
        console.error('Error loading data:', error);
      }
    }

    onMounted(ladeDaten);

    const pageCount = computed(() => Math.ceil(data.value.length / pageSize));
    const pagedData = computed(() => {
      const start = (page.value - 1) * pageSize;
      return data.value.slice(start, start + pageSize);
    });

    function onPageChange(newPage: number) {
      page.value = newPage;
    }

    function createColumns(classItem: string, attributesArray: string[]): DataTableColumns<Instanz> {
      return [
        // Handle the dynamic class (e.g., "person")
        {
          title: classItem, // Dynamic class column title
          key: classItem,
          render(row: Instanz) {
            const classValue = row[classItem];
            return h('a', { href: classValue?.value ?? '#', target: '_blank' }, classValue?.value ?? '-');
          }
        },
        // Handle dynamic attributes
        ...attributesArray.map(attr => {
          const key = attr.split(':').pop() ?? ''; // Extract the attribute name
          return {
            title: key, 
            key: key,
            render(row: Instanz) {
              return row[key] ? row[key]!.value : '-';
            }
          };
        })
      ];
    }

    const attributesArray = ["rdfs:label", "rdf:type", "rdf:test"]; // Example attributes array

    return {
      data,
      columns: createColumns(classItem, attributesArray), // Pass the dynamic class and attributes
      page,
      pageCount,
      pagedData,
      onPageChange
    };
  }
});
</script>
