<script setup lang="ts">
import { ElContainer, ElMain } from 'element-plus'
</script>

<template>
  <ElContainer direction="vertical">
    <Header />

    <ElMain>
      <NuxtPage />
    </ElMain>
  </ElContainer>
</template>