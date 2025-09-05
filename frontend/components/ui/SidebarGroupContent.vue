<template>
  <div
    data-sidebar="group-content"
    :class="cn(
      'w-full min-w-0',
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
