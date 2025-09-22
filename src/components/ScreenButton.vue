<script setup lang="ts">
import { defineProps, defineSlots } from 'vue';
import { twMerge } from 'tailwind-merge';

type Props = {
  click?: () => void | Promise<void>;
  class?: string;
}

const props = defineProps<Props>();

type Slots = {
  children: string;
}

defineSlots<Slots>();

</script>

<template>
  <button @click="click" :class="twMerge('px-3 py-2 rounded-lg bg-slate-100 border border-slate-300', props.class)">
    <slot name="children">Será que eu vou morrer de dor?</slot>
  </button>
</template>