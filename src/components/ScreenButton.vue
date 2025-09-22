<script setup lang="ts">
import { defineProps, defineSlots } from 'vue';

type Props = {
  click?: () => void | Promise<void>;
}

defineProps<Props>();

type Slots = {
  children: string;
}

defineSlots<Slots>();
</script>

<template>
  <button @click="click" class="px-3 py-2 rounded-lg bg-slate-100 border border-slate-300">
    <slot name="children">Será que eu vou morrer de dor?</slot>
  </button>
</template>