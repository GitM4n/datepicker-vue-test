<script setup lang="ts">
import { ref } from 'vue';

import VDatepicker from './components/VDatepicker.vue';

const date = ref<Date>(new Date('2024-05-06'));
</script>

<template>
  <VDatepicker v-model="date" />
</template>
