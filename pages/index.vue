<script lang="ts" setup>
import * as data from '../locales/en.json'

const sections = data.default.resume.filter(el => el.type !== 'compact')
const compact = data.default.resume.filter(el => el.type === 'compact')
</script>

<template>
  <main>
    <template v-for="(el, idx) in sections" :key="idx">
      <Feature v-if="el.type === 'feature'" :value="el" :class="el.class" />
      <section v-else class="panel section" :class="el.class">
        <div class="lede">
          <p class="label">
            {{ el.title }}
          </p>
          <h2>{{ el.statement }}</h2>
        </div>
        <Text v-if="el.type === 'text'" :value="el.value" />
        <Table v-if="el.type === 'table'" :value="el.value" />
        <Block v-if="el.type === 'block'" :value="el.value" />
      </section>
    </template>
    <Compact :value="compact" />
  </main>
</template>

<style>
/* Sections must be direct children of .page so they share its gap and the sticky header spans them. */
main {
  display: contents;
}

.section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.lede {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

h2 {
  max-width: 24ch;
  font: 500 clamp(1.5rem, 3.2vw, 2.25rem)/1.15 var(--font-display);
  letter-spacing: -0.015em;
  text-wrap: balance;
}

@media print {
  .section {
    gap: 8pt;
    margin-top: 12pt;
    padding-top: 10pt;
    border-top: 0.5pt solid var(--ink);
  }

  .lede {
    gap: 2pt;
    break-after: avoid;
  }

  h2 {
    max-width: none;
    font-size: 15pt;
    line-height: 1.2;
  }
}
</style>
