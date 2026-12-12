<script lang="ts" setup>
const mark = ref<HTMLElement | null>(null)
const stuck = ref(false)
let observer: IntersectionObserver | undefined

onMounted(() => {
  if (!mark.value || !('IntersectionObserver' in window))
    return
  observer = new IntersectionObserver(([entry]) => {
    stuck.value = !entry.isIntersecting && entry.boundingClientRect.top < 0
  })
  observer.observe(mark.value)
})

onBeforeUnmount(() => observer?.disconnect())
</script>

<template>
  <div class="top">
    <span class="pill print-hide">Clovis Kyndt</span>
    <ul class="contact">
      <li><a href="mailto:clovis.kyndt+pro@gmail.com">clovis.kyndt+pro@gmail.com</a></li>
      <li><a target="_blank" href="https://github.com/manawasp">github.com/manawasp</a></li>
      <li><a target="_blank" href="https://www.linkedin.com/in/cloviskyndt/">linkedin.com/in/cloviskyndt</a></li>
    </ul>
  </div>

  <Globe />

  <div ref="mark" class="mark" />
  <header class="head" :class="{ stuck }">
    <h1>Clovis Kyndt</h1>
    <p class="tag">
      Product Engineer, Paris
    </p>
  </header>
  <p class="label orgs">
    Numberly · geirs · Astr
  </p>
</template>

<style>
.top {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem 1.5rem;
  padding: 0.35rem 0.25rem 0.35rem 0;
}

.pill {
  padding: 0.5rem 0.7rem;
  background: var(--pill);
  border-radius: 4px;
  color: #16181b;
  font: 600 0.9375rem/1 var(--font-display);
}

.contact {
  display: flex;
  flex-wrap: wrap;
  gap: 0.2rem 1.25rem;
  color: var(--muted);
  font: 400 0.75rem/1.6 var(--font-label);
}

.mark {
  height: 0;
  margin-bottom: calc(-1 * var(--space));
}

.head {
  position: sticky;
  top: 0;
  z-index: 3;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
  margin-top: 1rem;
  padding: 0.8rem 0.25rem 0.7rem;
  background: var(--ground);
  --tag-size: 1.375rem;
}

/* The margin makes up for the height lost when the two lines become one, so the page does not jump. */
.head.stuck {
  flex-direction: row;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0 0.75rem;
  margin-bottom: calc(0.1rem + var(--tag-size) * 1.25);
}

h1 {
  font: 600 1.75rem/1.25 var(--font-display);
  letter-spacing: -0.01em;
}

.tag {
  color: var(--muted);
  font: 500 var(--tag-size)/1.25 var(--font-display);
}

.orgs {
  margin-top: calc(-1 * var(--space));
  padding: 0 0.25rem 0.75rem;
}

@media (max-width: 560px) {
  .top {
    flex-direction: column;
    align-items: flex-start;
  }

  .contact {
    flex-direction: column;
    gap: 0;
  }

  .contact a {
    display: inline-block;
    padding: 0.2rem 0;
    overflow-wrap: anywhere;
  }

  .head {
    --tag-size: clamp(0.875rem, 4.2vw, 1.125rem);
  }

  .head.stuck {
    flex-wrap: nowrap;
    gap: 0 0.5rem;
  }

  h1,
  .tag {
    white-space: nowrap;
  }

  h1 {
    font-size: clamp(1.125rem, 5.6vw, 1.5rem);
  }
}

@media print {
  .head {
    order: -3;
  }

  .orgs {
    order: -2;
  }

  .top {
    order: -1;
  }

  .mark {
    display: none;
  }

  .head,
  .head.stuck {
    position: static;
    flex-direction: column;
    margin: 0;
    padding: 0;
    --tag-size: 13pt;
  }

  h1 {
    font-size: 30pt;
    line-height: 1.1;
  }

  .orgs {
    margin: 4pt 0 0;
    padding: 0;
  }

  .top {
    padding: 8pt 0 0;
  }

  .contact {
    gap: 0 16pt;
    color: var(--ink);
    font-size: 8.5pt;
  }
}
</style>
