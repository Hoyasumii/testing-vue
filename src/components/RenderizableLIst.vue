<script setup lang="ts">
import { defineProps } from 'vue';

type Props = {
  content: Array<string>;
}

defineProps<Props>();
</script>

<template>
  <div class="flex flex-col gap-2" v-for="(item, index) in content" :key="index">
    <div class="bg-slate-100 px-4 py-1 rounded-lg border border-slate-300">{{ item }}</div>
  </div>
</template>
