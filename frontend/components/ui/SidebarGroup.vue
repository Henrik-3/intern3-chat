<template>
  <div
    data-sidebar="group"
    :class="cn(
      'relative flex w-full min-w-0 flex-col p-2',
      $attrs.class
    )"
    v-bind="$attrs"
  >
    <slot />
  </div>
</template>

<script setup lang="ts">
import { cn } from '@/lib/utils'
</script>
