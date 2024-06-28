<script setup lang="ts">
import { useMessage } from 'naive-ui';
import { defineProps } from 'vue';

const props = defineProps({
    triple: {
        type: Array,
        required: false,
    },
});

const message = useMessage();

const del_triple = () => {
    delete(message.info('Delete'));
    console.log(props.triple);
}

</script>

<template>
    <NButton v-on:click="del_triple()" size='tiny' color='red' >Delete</NButton>
</template>
