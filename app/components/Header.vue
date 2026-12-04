<script setup lang="ts">
import { ElHeader, ElTabs, ElTabPane } from 'element-plus'
import type { TabPaneName } from 'element-plus'

const route = useRoute()

const items = [
  { label: 'Home', to: '/' },
  { label: 'Cats', to: '/cats' },
  { label: 'Kittens', to: '/kittens' },
  { label: 'Ruudi', to: '/kittens/ruudi' }
]

const activeName = computed({
  get: () => route.path,
  set: (path: TabPaneName) => {
    navigateTo(String(path))
  }
})
</script>

<template>
  <ElHeader class="header">
    <NuxtLink to="/">
      <Logo class="logo" />
    </NuxtLink>

    <ElTabs v-model="activeName" class="nav-tabs">
      <ElTabPane
        v-for="item in items"
        :key="item.to"
        :label="item.label"
        :name="item.to"
      />
    </ElTabs>
  </ElHeader>
</template>

<style>
.demo-tabs > .el-tabs__content {
  padding: 32px;
  color: #6b778c;
  font-size: 32px;
  font-weight: 600;
}
</style>