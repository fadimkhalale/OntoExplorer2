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

    const classItem = ref<string>('person'); // Dynamic class name, initially empty
    const attributesArray = ref<string[]>(['rdf:type', 'rdfs:label']); // Dynamic attributes array, initially empty

  // Fetch the dynamic classItem
  async function fetchClassItem(): Promise<string> {
    // Simulate an API call for fetching the classItem
    const response = await fetch('/api/class-item-endpoint'); // Example API endpoint
    if (!response.ok) {
      throw new Error('Failed to fetch class item');
    }
    const result = await response.json();
    return result.classItem; 
  }

  // Fetch the dynamic attributes array
  async function fetchAttributesArray(): Promise<string[]> {
    // Simulate an API call for fetching attributes
    const response = await fetch('/api/attributes-endpoint'); // Example API endpoint
    if (!response.ok) {
      throw new Error('Failed to fetch attributes array');
    }
    const result = await response.json();
    return result.attributes; 
  }


    // Load data based on dynamic classItem and attributesArray
    async function ladeDaten() {
      if (!classItem.value || attributesArray.value.length === 0) return;

      // Construct OPTIONAL clauses for each attribute
      const optionalClauses = attributesArray.value.map(attr => {
        const variableName = attr.split(':').pop(); // Use the last part of the attribute as the variable name
        return `OPTIONAL { ?${classItem.value} <${attr}> ?${variableName}. }`;
      }).join('\n');

      // Construct SELECT clause for dynamic attributes and class
      const selectClause = [
        `?${classItem.value}`, // Dynamic class variable
        ...attributesArray.value.map(attr => `?${attr.split(':').pop()}`)
      ].join(' ');

      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ${selectClause} WHERE {
          ?${classItem.value} a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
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
          const dynamicClass: Instanz = { [classItem.value]: { value: item[classItem.value].value } };

          // Dynamically set the attributes from the attributesArray
          attributesArray.value.forEach(attr => {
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

    onMounted(async () => {
      try {
        // Fetch the dynamic classItem and attributesArray
        classItem.value = await fetchClassItem();
        attributesArray.value = await fetchAttributesArray();

        ladeDaten();
      } catch (error) {
        console.error('Error fetching data:', error);
      }
    });


    const pageCount = computed(() => Math.ceil(data.value.length / pageSize));
    const pagedData = computed(() => {
      const start = (page.value - 1) * pageSize;
      return data.value.slice(start, start + pageSize);
    });

    function onPageChange(newPage: number) {
      page.value = newPage;
      ladeDaten(); // Reload data for the new page
    }

    function createColumns(classItem: string, attributesArray: string[]): DataTableColumns<Instanz> {
      return [
        // Handle the dynamic class 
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

    const columns = computed(() => createColumns(classItem.value, attributesArray.value));

    return {
      data,
      columns, 
      page,
      pageCount,
      pagedData,
      onPageChange
    };
  }
});
</script>
