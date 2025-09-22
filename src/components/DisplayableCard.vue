<script setup lang="ts">
import { defineProps, defineSlots } from 'vue';

type Props = {
  theme?: "dark" | "light";
};

defineProps<Props>();

type Slots = {
  content?: string;
};

const slots = defineSlots<Slots>();
</script>

<template>
  <div :data-theme="theme ?? 'dark'"
    class="p-4 border bg-slate-100 border-slate-300 w-fit rounded-lg shadow dark:bg-stone-800 dark:text-stone-300 dark:border-stone-950"
    v-if="slots.content">
    <slot name="content">Xuxu Belaza</slot>
  </div>
</template>