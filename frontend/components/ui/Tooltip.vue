<template>
  <TooltipProvider>
    <TooltipRoot v-bind="$attrs">
      <slot />
    </TooltipRoot>
  </TooltipProvider>
</template>

<script setup lang="ts">
import { TooltipProvider, TooltipRoot } from 'radix-vue'
</script>
