<script lang="ts" setup>
useHead({
  title: 'Clovis Kyndt - Resume',
  link: [
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,600&family=IBM+Plex+Mono:wght@400;500&family=Instrument+Sans:wght@400;500&display=swap' },
  ],
  meta: [
    { name: 'description', content: 'Clovis Kyndt, product engineer in Paris. Resume.' },
  ],
})
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<style>
:root {
  color-scheme: light;
  --ground: #e9e7e2;
  --panel: #f8f7f4;
  --ink: #16181b;
  --muted: #5d6167;
  --rule: #d3d0c9;
  --accent: #cf3f1c;
  --pill: #ff6a45;
  --feature-left: #ec5229;
  --feature-right: #2f55d4;
  --font-display: "Bricolage Grotesque", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Instrument Sans", "Helvetica Neue", Arial, sans-serif;
  --font-label: "IBM Plex Mono", ui-monospace, Menlo, monospace;
  --gap: 0.375rem;
  --space: 1.25rem;
  --radius: 0.5rem;
}

@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --ground: #0b0c0d;
    --panel: #151719;
    --ink: #eeeeea;
    --muted: #9a9ea4;
    --rule: #2a2d31;
    --accent: #ff6a45;
    --feature-left: #ff6a45;
    --feature-right: #86a2ff;
  }
}

* {
  box-sizing: border-box;
}

html {
  -webkit-text-size-adjust: 100%;
}

body {
  margin: 0;
  background: var(--ground);
  color: var(--ink);
  font: 400 1rem/1.55 var(--font-body);
}

p,
h1,
h2,
h3,
ul,
dl,
dd {
  margin: 0;
}

ul {
  padding: 0;
  list-style: none;
}

a {
  color: inherit;
  text-decoration: underline;
  text-decoration-color: var(--accent);
  text-underline-offset: 0.2em;
}

a:hover {
  color: var(--accent);
}

a:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
  border-radius: 2px;
}

.label,
.when,
.tile dt,
footer {
  color: var(--muted);
  font: 500 0.6875rem/1.6 var(--font-label);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.page {
  display: flex;
  flex-direction: column;
  gap: var(--space);
  max-width: 76rem;
  margin: 0 auto;
  padding: var(--gap) max(var(--gap), 1rem) 2rem;
}

.panel {
  padding: 1.5rem;
  background: var(--panel);
  border-radius: var(--radius);
}

@media print {
  :root {
    --ground: #fff;
    --panel: #fff;
    --ink: #000;
    --muted: #444;
    --rule: #ccc;
    --accent: #000;
  }

  body {
    font-size: 10pt;
  }

  .page {
    gap: 0;
    max-width: none;
    padding: 0;
  }

  .panel {
    padding: 0.6rem 0;
  }

  .print-hide {
    display: none;
  }
}
</style>
