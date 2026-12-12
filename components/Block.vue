<script lang="ts" setup>
interface Props {
  value: any
}

const props = withDefaults(defineProps<Props>(), {})
</script>

<template>
  <div class="jobs">
    <article v-for="(block, idx) in props.value" :key="idx" class="job">
      <p class="when">
        <template v-for="(part, idp) in block.extra.split(' | ')" :key="idp">
          <br v-if="idp">{{ part }}
        </template>
      </p>
      <div class="what">
        <h3>
          <a v-if="block.url" :href="block.url" target="_blank">{{ block.title }}</a>
          <template v-else>
            {{ block.title }}
          </template>
          <span>{{ block.suffix }}</span>
        </h3>
        <p>{{ block.description }}</p>
        <ul v-if="block.details">
          <li v-for="(detail, idj) in block.details" :key="idj">
            {{ detail }}
          </li>
        </ul>
      </div>
    </article>
  </div>
</template>

<style>
.jobs {
  display: flex;
  flex-direction: column;
}

.job {
  display: grid;
  grid-template-columns: 11.5rem minmax(0, 1fr);
  gap: 0.75rem 1.5rem;
  padding: 2.25rem 0;
  border-top: 1px solid var(--rule);
}

.job:last-child {
  padding-bottom: 0.75rem;
}

.when {
  padding-top: 0.45rem;
  font-variant-numeric: tabular-nums;
  letter-spacing: 0.02em;
  text-transform: none;
}

.what {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
  max-width: 40rem;
}

.job h3 {
  font: 600 1.5rem/1.2 var(--font-display);
}

.job h3 a {
  text-decoration: none;
}

.job h3 a:hover {
  text-decoration: underline;
  text-decoration-color: var(--accent);
}

.job h3 span {
  display: block;
  margin-top: 0.3rem;
  font: 400 1rem/1.4 var(--font-body);
  color: var(--muted);
}

.job ul {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  padding-left: 1.1rem;
  list-style: disc;
  color: var(--muted);
}

.job li::marker {
  color: var(--muted);
}

@media (max-width: 560px) {
  .job {
    grid-template-columns: minmax(0, 1fr);
    gap: 0.4rem;
    padding: 1.5rem 0;
  }

  .when {
    padding-top: 0;
  }

  .job h3 {
    font-size: 1.3125rem;
  }
}

@media print {
  .job {
    grid-template-columns: 40mm minmax(0, 1fr);
    gap: 0 12pt;
    padding: 8pt 0;
    break-inside: avoid;
  }

  .job:last-child {
    padding-bottom: 0;
  }

  .when {
    padding-top: 2pt;
    font-size: 7pt;
    letter-spacing: 0;
  }

  .what {
    gap: 4pt;
    max-width: none;
  }

  .job h3 {
    font-size: 13pt;
  }

  .job h3 span {
    margin-top: 1pt;
    font-size: 9.5pt;
  }

  .job ul {
    gap: 2pt;
    padding-left: 12pt;
  }
}
</style>
