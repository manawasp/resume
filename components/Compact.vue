<script lang="ts" setup>
interface Props {
  value: any
}

const props = withDefaults(defineProps<Props>(), {})

function heading(item: any) {
  return item.suffix && !item.description ? `${item.title}, ${item.suffix}` : item.title
}

function detail(item: any) {
  return (item.description || item.extra).replace(' | ', ' · ')
}
</script>

<template>
  <div class="panel more">
    <div v-for="(section, idx) in props.value" :key="idx" :class="section.class">
      <p class="label">
        {{ section.title }}
      </p>
      <ul>
        <li v-for="(item, idj) in section.value" :key="idj">
          <a v-if="item.url" :href="item.url" target="_blank">{{ item.title }}</a>
          <template v-else>
            {{ heading(item) }}
          </template>
          <span class="sub">{{ detail(item) }}</span>
        </li>
      </ul>
    </div>
  </div>
</template>

<style>
.more {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 3rem;
  padding: 2rem 1.5rem 2.25rem;
}

.more > div {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.more ul {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.more li {
  font: 500 1.125rem/1.3 var(--font-display);
}

.more .sub {
  display: block;
  margin-top: 0.15rem;
  font: 400 0.9375rem/1.5 var(--font-body);
  color: var(--muted);
}

@media (max-width: 560px) {
  .more {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>
