<template>
  <li
    data-sidebar="menu-item"
    :class="cn(
      'group/menu-item relative',
      $attrs.class
    )"
    v-bind="$attrs"
  >
    <slot />
  </li>
</template>

<script setup lang="ts">
import { cn } from '@/lib/utils'
</script>
