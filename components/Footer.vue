<script lang="ts" setup>
const runtimeConfig = useRuntimeConfig()
</script>

<template>
  <footer>
    <span>Last updated on {{ runtimeConfig.public.BUILD_TIME }}</span>
    <a href="/clovis-kyndt-cv-en.pdf" download>Download PDF</a>
  </footer>
</template>

<style>
footer {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.5rem 2rem;
  padding: 0.75rem 1rem 0;
}
</style>
