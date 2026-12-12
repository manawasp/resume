<script lang="ts" setup>
const MERIDIANS = 64
const POINTS = 120
const TAIL = 0.3

const canvas = ref<HTMLCanvasElement | null>(null)
let stop = () => {}

onMounted(() => {
  const el = canvas.value
  if (!el)
    return

  const still = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const rand = seededRandom('Clovis Kyndt')
  const lines = Array.from({ length: MERIDIANS }, () => ({
    offset: rand() * 2,
    speed: 0.07 + rand() * 0.14,
    tone: rand(),
  }))
  const tiltZ = [Math.cos(-0.6), Math.sin(-0.6)]
  const tiltX = [Math.cos(0.32), Math.sin(0.32)]
  let raf = 0

  function draw(ms: number) {
    const w = el!.clientWidth
    if (!w)
      return
    const t = ms / 1000
    const h = Math.max(250, Math.min(460, w * 0.42))
    el!.style.height = `${h}px`
    const ctx = fitCanvas(el!, w, h)
    const ink = cssToken('--ink')
    const muted = cssToken('--muted')

    ctx.globalAlpha = 1
    ctx.fillStyle = cssToken('--panel')
    ctx.fillRect(0, 0, w, h)

    const radius = Math.min(w * 0.34, h * 0.74)
    const cx = w / 2
    const cy = h

    ctx.fillStyle = muted
    for (let x = cx % 14; x < w; x += 14) {
      for (let y = h % 14; y < h; y += 14) {
        const d = Math.hypot(x - cx, y - cy)
        if (d > radius + 8 && d < radius * 1.6) {
          ctx.globalAlpha = 0.5 * (1 - (d - radius) / (radius * 0.6))
          ctx.fillRect(x, y, 1.5, 1.5)
        }
      }
    }

    const spin = t * 0.07
    lines.forEach((line, m) => {
      const lam = m / MERIDIANS * Math.PI * 2 + spin
      const head = ((t * line.speed + line.offset) % 1.4) - 0.1
      const colour = line.tone < 0.1
        ? MARK_COLOURS[0]
        : line.tone < 0.18
          ? MARK_COLOURS[1]
          : line.tone < 0.24 ? MARK_COLOURS[2] : ink

      for (let j = 0; j <= POINTS; j++) {
        const u = j / POINTS
        const phi = (u - 0.5) * Math.PI
        const x = Math.cos(phi) * Math.sin(lam)
        const y = Math.sin(phi)
        const z = Math.cos(phi) * Math.cos(lam)
        const x2 = x * tiltZ[0] - y * tiltZ[1]
        const y2 = x * tiltZ[1] + y * tiltZ[0]
        const y3 = y2 * tiltX[0] - z * tiltX[1]
        const z3 = y2 * tiltX[1] + z * tiltX[0]
        const sy = cy - y3 * radius
        if (z3 <= 0 || sy > h)
          continue

        const behind = head - u
        let size = 1.5
        if (behind >= 0 && behind < TAIL) {
          ctx.globalAlpha = 1 - behind / TAIL
          ctx.fillStyle = colour
          size = 2.6
        }
        else {
          ctx.globalAlpha = 0.3 + 0.5 * z3
          ctx.fillStyle = muted
        }
        ctx.fillRect(cx + x2 * radius - size / 2, sy - size / 2, size, size)
      }
    })
  }

  function loop(ms: number) {
    draw(ms)
    if (!document.hidden)
      raf = requestAnimationFrame(loop)
  }
  function resume() {
    cancelAnimationFrame(raf)
    if (!still && !document.hidden)
      raf = requestAnimationFrame(loop)
  }
  function redrawStill() {
    if (still)
      draw(4000)
  }

  redrawStill()
  resume()
  window.addEventListener('resize', redrawStill)
  document.addEventListener('visibilitychange', resume)
  stop = () => {
    cancelAnimationFrame(raf)
    window.removeEventListener('resize', redrawStill)
    document.removeEventListener('visibilitychange', resume)
  }
})

onBeforeUnmount(() => stop())
</script>

<template>
  <canvas
    ref="canvas"
    class="globe print-hide"
    role="img"
    aria-label="Animated dotted half globe with streaks running along its lines"
  />
</template>

<style>
.globe {
  display: block;
  width: 100%;
  border-radius: var(--radius);
}
</style>
