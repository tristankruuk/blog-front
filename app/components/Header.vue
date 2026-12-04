<script setup lang="ts">
import { h } from 'vue'
import { NLayoutHeader, NMenu } from 'naive-ui'
import type { MenuOption } from 'naive-ui'
import { NuxtLink } from '#components'

const route = useRoute()

const items = [
  { label: 'Home', to: '/' },
  { label: 'Cats', to: '/cats' },
  { label: 'Kittens', to: '/kittens' },
  { label: 'Ruudi', to: '/kittens/ruudi' }
]

const menuOptions: MenuOption[] = items.map(item => ({
  key: item.to,
  label: () => h(
    NuxtLink,
    { to: item.to },
    { default: () => item.label }
  )
}))
</script>

<template>
  <NLayoutHeader bordered class="header">
    <NuxtLink to="/" class="logo-link">
      <Logo class="logo" />
    </NuxtLink>

    <NMenu
      mode="horizontal"
      :options="menuOptions"
      :value="route.path"
    />
  </NLayoutHeader>
</template>

<style scoped>
.card-tabs .n-tabs-nav--bar-type {
  padding-left: 4px;
}
</style>