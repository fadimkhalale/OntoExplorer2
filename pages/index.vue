<script setup lang="ts">
import WidgetKnowlegeBase from '@/components/widget/widget-knowlege-base.vue';
import WidgetClassHierarchy from '@/components/widget/widget-class-hierarchy.vue';
import WidgetAttributes from '@/components/widget/widget-attributes.vue';
import WidgetRessources from '@/components/widget/widget-ressources.vue';
</script>

<template>
  <div class="lg:grid grid-cols-[400px_1fr] grid-rows-12 gap-4 flex flex-col h-full">
    <section class="row-span-4 col-start-1 lg:min-h-0 min-h-64">
      <WidgetKnowlegeBase />
    </section>
    <section class="row-span-5 col-start-1 lg:min-h-0 min-h-64">
      <WidgetClassHierarchy />
    </section>
    <section class="row-span-3 col-start-1 lg:min-h-0 min-h-32">
      <WidgetAttributes />
    </section>
    <section class="col-start-2 row-start-1 row-span-full lg:min-h-0 min-h-128">
      <WidgetRessources />
    </section>
  </div>
</template>
