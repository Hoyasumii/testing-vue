<script setup lang="ts">
import { defineProps, ref } from 'vue';

const active = ref<boolean>(false);

type Props = {
  name?: string;
};

defineProps<Props>();

const handleClick = () => {
  active.value = !active.value;
}

</script>

<template>
  <button v-on:click="handleClick" :data-active="active"
    class="min-w-16 max-w-fit min-h-8 rounded-full bg-slate-100 border-[.5px] border-slate-300 duration-300 transition-all flex p-1 justify-start data-[active=true]:justify-end">
    <div class="rounded-full min-w-6 min-h-6 bg-blue-500 border border-blue-600"></div>
  </button>
</template>
