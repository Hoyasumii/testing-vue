<script setup lang="ts">
import { ref } from 'vue';
import { ScreenButton, DisplayableCard } from "./components";

const count = ref<number>(0);

const action = () => {
  count.value++;
}

</script>

<template>
  <ScreenButton :click="action">
    <template #children>Ocê tá pensando que eu sou Loki? {{ count }}</template>
  </ScreenButton>
  <DisplayableCard :theme="'dark'">
    <template #content></template>
  </DisplayableCard>
</template>
