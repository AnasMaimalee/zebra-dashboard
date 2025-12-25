<template>
  <div class="flex min-h-screen items-center justify-center bg-gradient-to-br from-blue-50 to-indigo-100 p-4">
    <a-card title="YouTube Downloader" class="w-full max-w-4xl shadow-2xl rounded-2xl bg-white/95">
      <a-input
        v-model:value="url"
        placeholder="Paste YouTube URL here"
        allow-clear
        size="large"
        class="text-lg"
        @pressEnter="fetchFormats"
      />
        <div class="mb-3"></div>
      <a-button
        type="primary"
        size="large"
        block
        class="mt-8 h-14 text-xl"
        :loading="loadingFormats"
        :disabled="!url.trim()"
        @click="fetchFormats"
      >
        Get Formats
      </a-button>

      <a-alert
        v-if="status"
        :message="status"
        :type="statusType"
        show-icon
        closable
        class="mt-6"
      />

      <div v-if="videoInfo" class="mt-10">
        <div class="text-center mb-10">
          <img :src="videoInfo.thumbnail" class="mx-auto max-w-full rounded-2xl shadow-xl" />
          <h2 class="mt-6 text-3xl font-bold">{{ videoInfo.title }}</h2>
          <p class="mt-3 text-xl text-gray-600">{{ videoInfo.uploader }}</p>
        </div>

        <a-tabs v-model:activeKey="activeTab" type="card" size="large">
          <a-tab-pane key="video" tab="Video">
            <div v-if="videoFormats.length === 0" class="text-center py-12 text-gray-500 text-lg">
              No video formats found. This is likely an age-restricted video.<br>
              Add logged-in cookies to your backend to access full qualities.
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div
                v-for="format in videoFormats"
                :key="format.format_id"
                class="bg-white rounded-xl p-6 shadow-lg hover:shadow-xl border-2"
                :class="{ 'border-primary ring-4 ring-primary/30': selectedFormat?.format_id === format.format_id }"
                @click="selectFormat(format)"
              >
                <div class="flex justify-between items-center">
                  <div>
                    <div class="text-2xl font-bold">{{ format.resolution }}</div>
                    <div class="mt-2 text-gray-600">{{ format.ext.toUpperCase() }} • {{ formatSize(format.filesize) }}</div>
                    <div class="text-sm text-gray-500 mt-2">{{ format.format_note }}</div>
                  </div>
                  <a-button
                    type="primary"
                    size="large"
                    shape="round"
                    :loading="downloadingFormat === format.format_id"
                    @click.stop="downloadSelected(format)"
                  >
                    Download
                  </a-button>
                </div>
              </div>
            </div>
          </a-tab-pane>

          <a-tab-pane key="audio" tab="Audio Only">
            <div v-if="audioFormats.length === 0" class="text-center py-12 text-gray-500">
              No audio formats available
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div
                v-for="format in audioFormats"
                :key="format.format_id"
                class="bg-white rounded-xl p-6 shadow-lg hover:shadow-xl border-2"
                :class="{ 'border-primary ring-4 ring-primary/30': selectedFormat?.format_id === format.format_id }"
                @click="selectFormat(format)"
              >
                <div class="flex justify-between items-center">
                  <div>
                    <div class="text-2xl font-bold">{{ format.format_note }}</div>
                    <div class="mt-2 text-gray-600">{{ format.ext.toUpperCase() }} • {{ formatSize(format.filesize) }}</div>
                  </div>
                  <a-button
                    type="primary"
                    size="large"
                    shape="round"
                    :loading="downloadingFormat === format.format_id"
                    @click.stop="downloadSelected(format)"
                  >
                    Download
                  </a-button>
                </div>
              </div>
            </div>
          </a-tab-pane>
        </a-tabs>

        <div v-if="selectedFormat" class="mt-10 p-8 bg-blue-100 rounded-2xl text-center">
          <div class="text-3xl font-bold">
            {{ selectedFormat.resolution || selectedFormat.format_note }} ({{ formatSize(selectedFormat.filesize) }})
          </div>
        </div>
      </div>
    </a-card>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import api from '@/utils/api'

const url = ref('')
const loadingFormats = ref(false)
const downloadingFormat = ref<string | null>(null)
const status = ref('')
const statusType = ref<'info' | 'success' | 'error'>('info')
const activeTab = ref('video')

interface VideoInfo { title: string; uploader: string; thumbnail: string }
interface Format {
  format_id: string
  format_note: string
  ext: string
  resolution?: string
  filesize?: number
}

const videoInfo = ref<VideoInfo | null>(null)
const formats = ref<Format[]>([])
const selectedFormat = ref<Format | null>(null)

const videoFormats = computed(() => formats.value
  .filter(f => f.resolution && f.resolution.includes('x'))
  .sort((a, b) => {
    const ha = parseInt(a.resolution.split('x')[1] || '0')
    const hb = parseInt(b.resolution.split('x')[1] || '0')
    return hb - ha
  })
  .slice(0, 8)
)

const audioFormats = computed(() => formats.value
  .filter(f => !f.resolution || !f.resolution.includes('x'))
  .sort((a, b) => (b.filesize || 0) - (a.filesize || 0))
  .slice(0, 8)
)

const formatSize = (bytes?: number): string => {
  if (!bytes) return 'Unknown / Approx.'
  const units = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(1024))
  return `${(bytes / Math.pow(1024, i)).toFixed(1)} ${units[i]}`
}

const fetchFormats = async () => {
  if (!url.value.trim()) return

  loadingFormats.value = true
  status.value = 'Fetching formats...'
  formats.value = []
  videoInfo.value = null
  selectedFormat.value = null

  try {
    const res = await api.post('/youtube/formats', { url: url.value })
    const lines = res.data.raw.trim().split('\n')
    const startIdx = lines.findIndex(l => l.includes('format code') || l.includes('ID'))
    if (startIdx === -1) throw new Error('No format table found')
    const formatLines = lines.slice(startIdx + 3)

    const parsed: Format[] = []
    let title = 'Unknown Title'
    let uploader = 'Unknown Channel'
    let thumbnail = ''

    for (const line of lines) {
      if (line.includes('title:')) title = line.split('title:')[1]?.trim() || title
      if (line.includes('uploader:')) uploader = line.split('uploader:')[1]?.trim() || uploader
      if (line.includes('thumbnail:')) thumbnail = line.split('thumbnail:')[1]?.trim() || thumbnail
    }

    thumbnail = thumbnail || `https://i.ytimg.com/vi/${extractVideoId(url.value)}/maxresdefault.jpg`

    for (const line of formatLines) {
      if (!line.trim()) continue

      // Improved splitting for variable spacing
      const cols = line.trim().split(/\s{2,}/).filter(Boolean)

      if (cols.length < 4) continue
      if (cols[0].startsWith('sb') || cols[1] === 'mhtml') continue // Skip storyboards

      const filesizeStr = cols.slice(-3).find(s => /~?[\d.]+\s*[KMG]i?B/i.test(s)) || ''

      parsed.push({
        format_id: cols[0],
        ext: cols[1],
        format_note: cols[2],
        resolution: cols[3]?.includes('x') ? cols[3] : undefined,
        filesize: parseFilesize(filesizeStr),
      })
    }

    videoInfo.value = { title, uploader, thumbnail }
    formats.value = parsed
    status.value = 'Formats loaded! Select a quality.'
    statusType.value = 'success'
  } catch (e: any) {
    status.value = 'Error loading formats: ' + (e?.response?.data?.message || e.message || 'Unknown')
    statusType.value = 'error'
  } finally {
    loadingFormats.value = false
  }
}

const parseFilesize = (str: string): number | undefined => {
  if (!str) return undefined
  const match = str.match(/~?([\d.]+)\s*([KMG]i?B)/i)
  if (!match) return undefined
  const num = parseFloat(match[1])
  const unit = match[2].toUpperCase()
  if (unit.includes('G')) return num * 1024 * 1024 * 1024
  if (unit.includes('M')) return num * 1024 * 1024
  if (unit.includes('K')) return num * 1024
  return num
}

const extractVideoId = (url: string): string => {
  const match = url.match(/(?:v=|\/)([a-zA-Z0-9_-]{11})/)
  return match ? match[1] : ''
}

const selectFormat = (format: Format) => {
  selectedFormat.value = format
  activeTab.value = format.resolution ? 'video' : 'audio'
}

const downloadSelected = async (format: Format) => {
  if (!format) return
  downloadingFormat.value = format.format_id
  status.value = 'Download queued on server...'
  try {
    const res = await api.post('/youtube/download-format', {
      url: url.value,
      format_id: format.format_id,
    })
    const fileName = res.data.file
    const link = document.createElement('a')
    link.href = `/download-yt/${fileName}`
    link.download = fileName
    link.click()
    status.value = 'Download queued! Wait 30-90 seconds, then try again if needed.'
    statusType.value = 'success'
  } catch (e: any) {
    status.value = 'Failed: ' + (e?.response?.data?.message || 'Error')
    statusType.value = 'error'
  } finally {
    downloadingFormat.value = null
  }
}
</script>