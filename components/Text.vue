<script lang="ts" setup>
interface Props {
  value: any
}

const props = withDefaults(defineProps<Props>(), {})
</script>

<template>
  <div class="copy">
    <p v-for="(text, idx) in props.value" :key="idx">
      {{ text }}
    </p>
  </div>
</template>

<style>
.copy {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
  max-width: 40rem;
  color: var(--muted);
}
</style>
