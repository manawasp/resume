<script lang="ts" setup>
interface Props {
  value: any
}

const props = withDefaults(defineProps<Props>(), {})
const canvas = ref<HTMLCanvasElement | null>(null)
let stop = () => {}

onMounted(() => {
  const el = canvas.value
  if (!el)
    return

  const rings = props.value.pattern === 'rings'
  const fromLeft = props.value.align === 'right'
  const step = 18
  const rowStep = rings ? step * 0.866 : step

  function draw() {
    const w = el!.clientWidth
    const h = el!.clientHeight
    if (!w || !h)
      return
    const ctx = fitCanvas(el!, w, h)
    ctx.clearRect(0, 0, w, h)
    ctx.strokeStyle = cssToken('--muted')
    ctx.lineWidth = 1

    let row = 0
    for (let y = rowStep / 2; y < h; y += rowStep, row++) {
      for (let x = rings && row % 2 ? step : step / 2; x < w; x += step) {
        const along = fromLeft ? 1 - x / w : x / w
        const fade = Math.max(0, (along - 0.3) / 0.7)
        if (!fade)
          continue
        ctx.globalAlpha = 0.6 * fade ** 1.6
        ctx.beginPath()
        if (rings) {
          ctx.arc(x, y, 2.5, 0, Math.PI * 2)
        }
        else {
          ctx.moveTo(x - 3, y)
          ctx.lineTo(x + 3, y)
          ctx.moveTo(x, y - 3)
          ctx.lineTo(x, y + 3)
        }
        ctx.stroke()
      }
    }
  }

  const scheme = window.matchMedia('(prefers-color-scheme: dark)')
  draw()
  window.addEventListener('resize', draw)
  scheme.addEventListener('change', draw)
  stop = () => {
    window.removeEventListener('resize', draw)
    scheme.removeEventListener('change', draw)
  }
})

onBeforeUnmount(() => stop())
</script>

<template>
  <a class="feature" :class="`feature-${props.value.align}`" :href="props.value.url" target="_blank">
    <canvas ref="canvas" aria-hidden="true" />
    <span class="label">{{ props.value.label }}</span>
    <span class="name">{{ props.value.title }}</span>
    <span class="line">{{ props.value.description }}</span>
  </a>
</template>

<style>
.feature {
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 1.5rem;
  min-height: 14rem;
  padding: 1.5rem;
  background: var(--panel);
  border-radius: var(--radius);
  color: var(--ink);
  text-decoration: none;
}

.feature:hover {
  color: var(--ink);
}

.feature canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.feature > span {
  position: relative;
}

.feature .name {
  font: 500 clamp(3.25rem, 9vw, 6.75rem)/0.95 var(--font-label);
  letter-spacing: -0.06em;
  color: var(--feature-left);
}

.feature:hover .name {
  text-decoration: underline;
  text-decoration-thickness: 0.04em;
  text-underline-offset: 0.08em;
}

.feature .line {
  max-width: 26rem;
  font-size: 1.0625rem;
  color: var(--muted);
}

@media (max-width: 560px) {
  .feature {
    min-height: 12rem;
    padding: 1.25rem;
  }

  .feature canvas {
    opacity: 0.5;
  }
}

.feature-right {
  align-items: flex-end;
  text-align: right;
}

.feature-right .name {
  color: var(--feature-right);
}
</style>
