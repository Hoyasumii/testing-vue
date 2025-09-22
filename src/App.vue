<script setup lang="ts">
import { ref } from 'vue';
import { ScreenButton, DisplayableCard, RenderizableLIst, SwitchComponent } from "./components";

const count = ref<number>(0);

const action = () => {
  count.value++;
}

const names = ["Alan", "Antônio", "Kauã"];

</script>

<template>
  <div class="px-20 py-8 flex flex-col gap-2">
    <ScreenButton>

    </ScreenButton>
    <ScreenButton :click="action" class="w-fit">
      <template #children>Ocê tá pensando que eu sou Loki? {{ count }}</template>
    </ScreenButton>
    <DisplayableCard :theme="'dark'">
      <template #content></template>
    </DisplayableCard>
    <RenderizableLIst :content="names" />
    <SwitchComponent />
  </div>
</template>
