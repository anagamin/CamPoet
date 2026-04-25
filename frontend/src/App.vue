<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const API_BASE = import.meta.env.VITE_API_BASE ?? 'http://localhost:8000'

const screen = ref('setup') // setup | running
const style = ref('')

const videoEl = ref(null)
const canvasEl = ref(null)
const mediaStream = ref(null)

const sessionId = ref(null)
const poem = ref('')
const isStarting = ref(false)
const lastFrameAtMs = ref(0)

let frameTimer = null
let events = null

const canStart = computed(() => style.value.trim().length > 0 && !isStarting.value)

function stopAll() {
  if (frameTimer) {
    clearInterval(frameTimer)
    frameTimer = null
  }

  if (events) {
    events.close()
    events = null
  }

  if (mediaStream.value) {
    for (const track of mediaStream.value.getTracks()) track.stop()
    mediaStream.value = null
  }

  sessionId.value = null
  poem.value = ''
  lastFrameAtMs.value = 0
  screen.value = 'setup'
}

async function startCamera() {
  mediaStream.value = await navigator.mediaDevices.getUserMedia({
    video: { facingMode: 'environment' },
    audio: false,
  })

  if (videoEl.value) {
    videoEl.value.srcObject = mediaStream.value
    await videoEl.value.play()
  }
}

function captureFrameDataUrl() {
  const video = videoEl.value
  const canvas = canvasEl.value
  if (!video || !canvas) return null

  const w = video.videoWidth
  const h = video.videoHeight
  if (!w || !h) return null

  const maxW = 640
  const scale = Math.min(1, maxW / w)

  canvas.width = Math.round(w * scale)
  canvas.height = Math.round(h * scale)

  const ctx = canvas.getContext('2d', { alpha: false })
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height)
  return canvas.toDataURL('image/jpeg', 0.75)
}

async function apiJson(path, body) {
  const res = await fetch(`${API_BASE}${path}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  })

  if (!res.ok) {
    const text = await res.text().catch(() => '')
    throw new Error(`API ${res.status}: ${text || res.statusText}`)
  }

  return res.json()
}

async function createSession() {
  const data = await apiJson('/api/sessions', { style: style.value.trim() })
  sessionId.value = data.id
}

function openEvents() {
  events = new EventSource(`${API_BASE}/api/sessions/${sessionId.value}/events`)
  events.onmessage = (ev) => {
    try {
      const payload = JSON.parse(ev.data)
      if (typeof payload.poem === 'string') poem.value = payload.poem
    } catch {
      // ignore
    }
  }
}

async function sendFrameDebounced() {
  const now = Date.now()
  if (now - lastFrameAtMs.value < 5000) return
  lastFrameAtMs.value = now

  const dataUrl = captureFrameDataUrl()
  if (!dataUrl) return

  try {
    await apiJson(`/api/sessions/${sessionId.value}/frames`, { image_data_url: dataUrl })
  } catch (e) {
    // If backend is down, keep UI alive.
    console.error(e)
  }
}

async function start() {
  if (!canStart.value) return
  isStarting.value = true

  try {
    await startCamera()
    await createSession()
    openEvents()

    screen.value = 'running'
    frameTimer = setInterval(sendFrameDebounced, 1000)
    await sendFrameDebounced()
  } finally {
    isStarting.value = false
  }
}

function downloadPoem() {
  const blob = new Blob([poem.value || ''], { type: 'text/plain;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'poem.txt'
  a.click()
  URL.revokeObjectURL(url)
}

onMounted(() => {
  // Attempt to prewarm permissions as early as possible.
  if (screen.value === 'setup') {
    // no-op
  }
})

onBeforeUnmount(() => stopAll())

watch(screen, (v) => {
  if (v !== 'running') return
  // Mobile browsers can pause playback; keep it alive.
  const video = videoEl.value
  if (video) video.playsInline = true
})
</script>

<template>
  <div class="min-h-full bg-zinc-950 text-zinc-100">
    <div class="mx-auto flex min-h-full max-w-md flex-col px-4 py-6">
      <header class="mb-4">
        <h1 class="text-lg font-semibold tracking-tight">CamPoet</h1>
        <p class="text-sm text-zinc-400">Стихи из камеры в реальном времени</p>
      </header>

      <main class="flex-1">
        <section v-if="screen === 'setup'" class="space-y-4">
          <div class="space-y-2">
            <label class="text-sm font-medium text-zinc-200">Опиши стиль стихотворения</label>
            <input
              v-model="style"
              class="w-full rounded-xl border border-zinc-800 bg-zinc-900 px-4 py-3 text-base outline-none placeholder:text-zinc-500 focus:border-zinc-600"
              type="text"
              placeholder="например: в стиле Пушкина, хокку, смешной стих"
              autocomplete="off"
            />
          </div>

          <button
            class="w-full rounded-xl bg-white px-4 py-3 text-base font-semibold text-zinc-950 disabled:opacity-50"
            :disabled="!canStart"
            @click="start"
          >
            Начать
          </button>

          <p class="text-xs text-zinc-500">
            Камера используется только для извлечения описания сцены. Кадры отправляются на сервер раз в 5 секунд.
          </p>
        </section>

        <section v-else class="flex h-full flex-col gap-4">
          <div class="flex items-center justify-between">
            <div class="text-xs text-zinc-400">Сессия: {{ sessionId }}</div>
            <div class="text-xs text-zinc-400">Debounce: 5s</div>
          </div>

          <div class="overflow-hidden rounded-xl border border-zinc-800 bg-zinc-900">
            <video ref="videoEl" class="aspect-video w-full object-cover" muted playsinline autoplay></video>
            <canvas ref="canvasEl" class="hidden"></canvas>
          </div>

          <div class="flex-1">
            <div class="h-full rounded-xl border border-zinc-800 bg-zinc-900 p-4">
              <textarea
                class="h-full w-full resize-none bg-transparent text-base leading-relaxed outline-none placeholder:text-zinc-600"
                :value="poem"
                readonly
                placeholder="Здесь появится стих…"
              ></textarea>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <button
              class="rounded-xl border border-zinc-700 bg-zinc-950 px-4 py-3 text-base font-semibold text-zinc-100"
              @click="stopAll"
            >
              Стоп
            </button>
            <button
              class="rounded-xl bg-white px-4 py-3 text-base font-semibold text-zinc-950 disabled:opacity-50"
              :disabled="!poem"
              @click="downloadPoem"
            >
              Скачать стих
            </button>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>
