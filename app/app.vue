<script setup lang="ts">
import {
  NConfigProvider,
  NLayout,
  NLayoutContent,
  NGlobalStyle
} from 'naive-ui'
</script>

<template>
  <NConfigProvider>
    <NGlobalStyle />

    <NLayout>
      <Header />

      <NLayoutContent content-style="padding: 24px;">
        <NuxtPage />
      </NLayoutContent>
    </NLayout>
  </NConfigProvider>
</template>