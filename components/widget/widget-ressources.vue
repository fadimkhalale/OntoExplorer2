<template>
  <div>
    <n-data-table
      :columns="columns"
      :data="pagedData"
<<<<<<<<< Temporary merge branch 1
      :pagination="false"
=========
      :pagination="false" 
>>>>>>>>> Temporary merge branch 2
      :bordered="false"
    />
    <Paginator :page="page" :pageCount="pageCount" @pageChange="onPageChange" />
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, computed, onMounted, h } from 'vue'
import type { DataTableColumns } from 'naive-ui'
import Paginator from '@/components/paginator.vue'

<<<<<<<<< Temporary merge branch 1
interface Instanz {
  [key: string]: { value: string } | undefined; // Dynamic attributes, including dynamic class
}

=========
>>>>>>>>> Temporary merge branch 2
export default defineComponent({
  components: {
    Paginator
  },
  setup() {
<<<<<<<<< Temporary merge branch 1
=========
    // Define variables for dynamic values
    const className = 'person' // Variable for the resource name
    const classUri = '<http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in>'
    const attributes = [
      { title: 'Person', key: 'person', predicate: null },
      { title: 'rdf-type', key: 'type', predicate: 'rdf:type' },
      { title: 'rdfs-label', key: 'label', predicate: 'rdfs:label' }
    ]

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

>>>>>>>>> Temporary merge branch 2
    const data = ref<Instanz[]>([]) // Data for the table
    const page = ref(1) // Current page
    const pageSize = 10 // Number of records per page

<<<<<<<<< Temporary merge branch 1
    const classItem = ref<string>(''); // Dynamic class name, initially empty
    const attributesArray = ref<string[]>([]); // Dynamic attributes array, initially empty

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
=========
    async function loadData() {
      // Construct SPARQL query dynamically
      const selectClause = attributes.map(attr => `?${attr.key}`).join(' ')
      const optionalClause = attributes
        .filter(attr => attr.predicate !== null)
        .map(attr => `OPTIONAL { ?${className} ${attr.predicate} ?${attr.key}. }`)
        .join(' ')
>>>>>>>>> Temporary merge branch 2

      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ${selectClause} WHERE {
<<<<<<<<< Temporary merge branch 1
          ?${classItem.value} a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
          ${optionalClauses}
        }
        LIMIT ${pageSize}
        OFFSET ${(page.value - 1) * pageSize}
      `;

      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql';
=========
          ?${className} a ${classUri} .
          ${optionalClause}
        }
        LIMIT 100
      `
      const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql'
>>>>>>>>> Temporary merge branch 2
      try {
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: new URLSearchParams({ query })
<<<<<<<<< Temporary merge branch 1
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
=========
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
      const start = (page.value - 1) * pageSize
      return data.value.slice(start, start + pageSize)
    })

    function onPageChange(newPage: number) {
      page.value = newPage
    }

    return {
      data,
      columns: createColumns(),
>>>>>>>>> Temporary merge branch 2
      page,
      pageCount,
      pagedData,
      onPageChange
<<<<<<<<< Temporary merge branch 1
    };
  }
});
=========
    }
  }
})
>>>>>>>>> Temporary merge branch 2
</script>
