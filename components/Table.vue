<script lang="ts" setup>
interface Props {
  value: any
}

const props = withDefaults(defineProps<Props>(), {})
</script>

<template>
  <div class="tiles">
    <dl v-for="(col, key) in props.value" :key="key" class="tile">
      <dt>{{ col.header }}</dt>
      <dd>
        <ul>
          <li v-for="(row, j) in col.rows" :key="j">
            {{ row }}
          </li>
        </ul>
      </dd>
    </dl>
  </div>
</template>

<style>
.tiles {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: var(--gap);
}

.tile {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
  padding: 1rem;
  background: var(--ground);
  border-radius: calc(var(--radius) - 2px);
}

.tile ul {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

@media (max-width: 900px) {
  .tiles {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 360px) {
  .tiles {
    grid-template-columns: minmax(0, 1fr);
  }
}

@media print {
  .tiles {
    grid-template-columns: repeat(5, minmax(0, 1fr));
    gap: 0 10pt;
  }

  .tile {
    gap: 3pt;
    padding: 0;
    border-radius: 0;
    break-inside: avoid;
  }

  .tile ul {
    gap: 0;
  }
}
</style>
