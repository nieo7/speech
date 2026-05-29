<script setup>
import { ref, computed, onBeforeUnmount, onMounted, watch } from 'vue'

const SpeechRecognition =
  window.SpeechRecognition || window.webkitSpeechRecognition || null

const language = ref('zh-TW')
const finalText = ref('')
const interimText = ref('')
const isListening = ref(false)
const isPaused = ref(false)
const isEditing = ref(false)
const showTextModal = ref(false)
const modalTitle = ref('識別內容')
const modalText = ref('')
const modalFontSize = ref(24)
const deferredInstallPrompt = ref(null)
const editableText = ref('')
const notice = ref('')
const showHistory = ref(true)
const deleteMode = ref(false)
const selectedIds = ref(new Set())
const expandedIds = ref(new Set())
const recognition = ref(null)
let noticeTimer = null

const historyRecords = ref([])

const supportsSpeech = computed(() => Boolean(SpeechRecognition))
const hasOutput = computed(() => finalText.value.trim() || interimText.value.trim())
const displayText = computed(() => [finalText.value, interimText.value].filter(Boolean).join('\n'))

const languageOptions = [
  { label: '中文', value: 'zh-TW' },
  { label: 'English', value: 'en-US' },
]

const recordCount = computed(() => historyRecords.value.length)

watch(notice, (message) => {
  if (noticeTimer) window.clearTimeout(noticeTimer)
  if (!message) return

  noticeTimer = window.setTimeout(() => {
    if (notice.value === message) notice.value = ''
  }, 3000)
})

onMounted(() => {
  window.addEventListener('beforeinstallprompt', handleBeforeInstallPrompt)
  window.addEventListener('appinstalled', handleAppInstalled)

  try {
    const saved = localStorage.getItem('speech-history')
    if (saved) historyRecords.value = JSON.parse(saved)
  } catch {}
})

function handleBeforeInstallPrompt(event) {
  event.preventDefault()
  deferredInstallPrompt.value = event
}

function handleAppInstalled() {
  deferredInstallPrompt.value = null
  notice.value = '已加入桌面。'
}

async function installApp() {
  if (deferredInstallPrompt.value) {
    deferredInstallPrompt.value.prompt()
    await deferredInstallPrompt.value.userChoice
    deferredInstallPrompt.value = null
    return
  }

  const ua = navigator.userAgent
  if (/iphone|ipad|ipod/i.test(ua)) {
    notice.value = '請用 Safari 分享按鈕，選擇「加入主畫面」。'
  } else if (/android/i.test(ua)) {
    notice.value = '請用 Chrome 選單，選擇「加入主畫面」或「安裝應用程式」。'
  } else {
    notice.value = '請使用瀏覽器網址列或選單中的「安裝應用程式」。'
  }
}

function saveHistory() {
  try {
    localStorage.setItem('speech-history', JSON.stringify(historyRecords.value))
  } catch {}
}

let manualStop = false

function createRecognition() {
  if (!SpeechRecognition) return null

  const instance = new SpeechRecognition()
  instance.continuous = true
  instance.interimResults = true
  instance.lang = language.value

  instance.onstart = () => {
    isListening.value = true
    isPaused.value = false
    notice.value = '正在聆聽...'
  }

  instance.onresult = (event) => {
    let confirmed = ''
    let temporary = ''

    for (let index = event.resultIndex; index < event.results.length; index += 1) {
      const transcript = event.results[index][0].transcript
      if (event.results[index].isFinal) {
        confirmed += transcript
      } else {
        temporary += transcript
      }
    }

    if (confirmed) {
      const spacer = finalText.value && !finalText.value.endsWith('\n') ? '\n' : ''
      finalText.value += `${spacer}${confirmed.trim()}`
    }
    interimText.value = temporary.trim()
  }

  instance.onerror = (event) => {
    if (event.error === 'no-speech' && isListening.value) return
    const messages = {
      'not-allowed': '無法使用麥克風，請允許瀏覽器存取權限。',
      'no-speech': '沒有偵測到聲音，請再試一次。',
      network: '語音服務連線不穩，請檢查網路或改用 Chrome / Edge。',
    }
    notice.value = messages[event.error] || '辨識時發生問題，請重新開始。'
    isListening.value = false
    isPaused.value = false
  }

  instance.onend = () => {
    if (isPaused.value) {
      return
    }

    if (manualStop) {
      manualStop = false
      isListening.value = false
      isPaused.value = false
    } else if (isListening.value && !isPaused.value) {
      setTimeout(() => {
        try { instance.start() } catch {}
      }, 200)
    } else {
      isListening.value = false
    }
  }

  return instance
}

function startListening() {
  if (!supportsSpeech.value) {
    notice.value = '此瀏覽器不支援 Web Speech API，請使用 Chrome 或 Edge。'
    return
  }
  interimText.value = ''
  notice.value = ''
  manualStop = false
  recognition.value = createRecognition()
  try {
    recognition.value.start()
  } catch {
    notice.value = '語音辨識無法啟動，請重新整理頁面或改用 Chrome / Edge。'
    isListening.value = false
    isPaused.value = false
  }
}

function stopListening() {
  manualStop = true
  isPaused.value = false
  recognition.value?.stop()
}

function togglePause() {
  if (isPaused.value) {
    isPaused.value = false
    startListening()
  } else {
    isPaused.value = true
    manualStop = false
    recognition.value?.stop()
    notice.value = '暫停錄音。'
  }
}

function toggleListening() {
  if (isListening.value) {
    togglePause()
  } else {
    startListening()
  }
}

function finishAndSave() {
  stopListening()
  const text = finalText.value.trim()
  notice.value = '完成錄音。'
  if (!text) return
  const now = new Date()
  const ts = `${now.getFullYear()}/${now.getMonth() + 1}/${now.getDate()} ${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}:${now.getSeconds().toString().padStart(2, '0')}`
  historyRecords.value.unshift({
    id: Date.now(),
    text,
    timestamp: ts,
    language: language.value === 'zh-TW' ? '中文' : 'English',
  })
  saveHistory()
}

function changeLanguage(value) {
  language.value = value
  if (isListening.value) {
    stopListening()
    window.setTimeout(startListening, 250)
  }
}

function enterEdit() {
  isEditing.value = true
  editableText.value = finalText.value
}

function saveEdit() {
  finalText.value = editableText.value
  isEditing.value = false
}

function cancelEdit() {
  editableText.value = ''
  isEditing.value = false
}

function openTextModal() {
  if (!hasOutput.value) return
  modalTitle.value = '識別內容'
  modalText.value = displayText.value
  showTextModal.value = true
}

function openRecordModal(record) {
  modalTitle.value = record.timestamp
  modalText.value = record.text
  showTextModal.value = true
}

function closeTextModal() {
  showTextModal.value = false
}

function increaseModalFont() {
  modalFontSize.value = Math.min(44, modalFontSize.value + 2)
}

function decreaseModalFont() {
  modalFontSize.value = Math.max(16, modalFontSize.value - 2)
}

async function copyText(text) {
  const t = text || [finalText.value, interimText.value].filter(Boolean).join('\n')
  if (!t) {
    notice.value = '目前沒有可複製的文字。'
    return
  }
  await navigator.clipboard.writeText(t)
  notice.value = '文字已複製。'
}

function clearText() {
  finalText.value = ''
  interimText.value = ''
  notice.value = '文字已清除。'
}

function toggleDeleteMode() {
  deleteMode.value = !deleteMode.value
  if (!deleteMode.value) selectedIds.value = new Set()
}

function toggleSelect(id) {
  const s = new Set(selectedIds.value)
  if (s.has(id)) s.delete(id); else s.add(id)
  selectedIds.value = s
}

function toggleRecordExpanded(id) {
  const s = new Set(expandedIds.value)
  if (s.has(id)) s.delete(id); else s.add(id)
  expandedIds.value = s
}

function deleteSelected() {
  const removedIds = new Set(selectedIds.value)
  historyRecords.value = historyRecords.value.filter(r => !selectedIds.value.has(r.id))
  selectedIds.value = new Set()
  expandedIds.value = new Set([...expandedIds.value].filter(id => !removedIds.has(id)))
  saveHistory()
}

function clearAllHistory() {
  historyRecords.value = []
  expandedIds.value = new Set()
  saveHistory()
}

function deleteSingle(id) {
  historyRecords.value = historyRecords.value.filter(r => r.id !== id)
  const s = new Set(expandedIds.value)
  s.delete(id)
  expandedIds.value = s
  saveHistory()
}

async function copyRecord(record) {
  await navigator.clipboard.writeText(record.text)
  notice.value = '已複製紀錄。'
}

function downloadRecord(record) {
  const blob = new Blob([record.text], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `語音轉文字_${record.timestamp.replace(/[/: ]/g, '_')}.txt`
  a.click()
  URL.revokeObjectURL(url)
  notice.value = '已下載紀錄。'
}

onBeforeUnmount(() => {
  if (noticeTimer) window.clearTimeout(noticeTimer)
  window.removeEventListener('beforeinstallprompt', handleBeforeInstallPrompt)
  window.removeEventListener('appinstalled', handleAppInstalled)
  recognition.value?.abort()
})
</script>

<template>
  <main class="app">
    <div class="container">
      <header class="app-header">
        <h1 class="page-title">語音轉文字</h1>
        <button class="install-btn" type="button" title="加入桌面" @click="installApp">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12 3a1 1 0 0 1 1 1v8.59l2.3-2.3a1 1 0 1 1 1.4 1.42l-4 4a1 1 0 0 1-1.4 0l-4-4a1 1 0 1 1 1.4-1.42l2.3 2.3V4a1 1 0 0 1 1-1ZM5 19a1 1 0 0 1 1-1h12a1 1 0 1 1 0 2H6a1 1 0 0 1-1-1Z"/>
          </svg>
          <span>加入桌面</span>
        </button>
      </header>

      <div class="recording-card" :class="{ active: isListening }">
        <button
          class="mic-btn"
          :class="{ listening: isListening && !isPaused }"
          :disabled="!supportsSpeech"
          @click="toggleListening"
        >
          <span class="pulse-ring" v-if="isListening && !isPaused"></span>
          <svg viewBox="0 0 24 24" class="mic-icon" aria-hidden="true">
            <path d="M12 14c1.66 0 3-1.34 3-3V5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3z"/>
            <path d="M17 11c0 2.76-2.24 5-5 5s-5-2.24-5-5H5c0 3.53 2.61 6.43 6 6.92V21h2v-3.08c3.39-.49 6-3.39 6-6.92h-2z"/>
          </svg>
        </button>
        <div class="recording-info">
          <p class="recording-hint">{{ isListening ? (isPaused ? '錄音已暫停' : '正在聆聽...') : '點擊麥克風開始錄音' }}</p>
          <div class="language-switch">
            <button
              v-for="opt in languageOptions"
              :key="opt.value"
              :class="{ active: language === opt.value }"
              @click="changeLanguage(opt.value)"
            >{{ opt.label }}</button>
          </div>
        </div>
        <div class="recording-actions" :class="{ visible: isListening }" :aria-hidden="!isListening">
          <button
            v-show="isListening"
            class="recording-action-btn"
            :title="isPaused ? '繼續錄音' : '暫停錄音'"
            :aria-label="isPaused ? '繼續錄音' : '暫停錄音'"
            @click="togglePause"
          >
            <svg v-if="isPaused" viewBox="0 0 24 24" aria-hidden="true">
              <path d="M8 5v14l11-7z" />
            </svg>
            <svg v-else viewBox="0 0 24 24" aria-hidden="true">
              <path d="M7 5h4v14H7zM13 5h4v14h-4z" />
            </svg>
          </button>
          <button
            v-show="isListening"
            class="recording-action-btn stop"
            title="停止並完成"
            aria-label="停止並完成"
            @click="finishAndSave"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M7 7h10v10H7z" />
            </svg>
          </button>
        </div>
      </div>

      <div class="content-card">
        <div class="content-toolbar">
          <span class="toolbar-title">識別內容</span>
          <div class="toolbar-actions">
            <button class="btn-icon" title="放大檢視" @click="openTextModal" :disabled="!hasOutput">
              <svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                <path d="M5 5h6V3H3v8h2V5zm8-2v2h6v6h2V3h-8zM5 13H3v8h8v-2H5v-6zm14 6h-6v2h8v-8h-2v6z"/>
              </svg>
            </button>
            <button class="btn-icon" title="複製" @click="copyText()" :disabled="!hasOutput">
              <svg viewBox="0 0 24 24" width="18" height="18"><path d="M16 1H4c-1.1 0-2 .9-2 2v14h2V3h12V1zm3 4H8c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h11c1.1 0 2-.9 2-2V7c0-1.1-.9-2-2-2zm0 16H8V7h11v14z"/></svg>
            </button>
            <button class="btn-icon" title="編輯" @click="enterEdit" :disabled="!hasOutput || isListening">
              <svg viewBox="0 0 24 24" width="18" height="18"><path d="M3 17.25V21h3.75L17.81 9.94l-3.75-3.75L3 17.25zM20.71 7.04c.39-.39.39-1.02 0-1.41l-2.34-2.34c-.39-.39-1.02-.39-1.41 0l-1.83 1.83 3.75 3.75 1.83-1.83z"/></svg>
            </button>
            <button class="btn-icon" title="清除" @click="clearText" :disabled="!hasOutput">
              <svg viewBox="0 0 24 24" width="18" height="18"><path d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"/></svg>
            </button>
          </div>
        </div>
        <div class="content-body">
          <textarea
            v-if="isEditing"
            v-model="editableText"
            class="content-textarea"
            ref="editArea"
          ></textarea>
          <div v-else class="content-text">
            <p v-if="finalText" class="final-text">{{ finalText }}</p>
            <p v-if="interimText" class="interim-text">{{ interimText }}</p>
            <p v-if="!hasOutput" class="placeholder">語音辨識結果會出現在這裡。</p>
          </div>
          <div class="edit-actions" v-if="isEditing">
            <button class="btn btn-sm" @click="cancelEdit">取消</button>
            <button class="btn btn-sm btn-primary" @click="saveEdit">儲存</button>
          </div>
        </div>
      </div>

      <div class="history-section">
        <div class="history-header">
          <div class="history-header-left">
            <button class="btn-icon" @click="showHistory = !showHistory">
              <svg :class="{ rotated: showHistory }" viewBox="0 0 24 24" width="18" height="18"><path d="M7.41 8.59L12 13.17l4.59-4.58L18 10l-6 6-6-6 1.41-1.41z"/></svg>
            </button>
            <span class="history-title">歷史紀錄({{ recordCount }})</span>
            <button
              class="btn btn-sm delete-mode-btn"
              :class="{ active: deleteMode }"
              @click="toggleDeleteMode"
              v-if="recordCount > 0"
            >{{ deleteMode ? '取消' : '刪除' }}</button>
            <button
              class="btn btn-sm btn-danger"
              v-if="deleteMode && selectedIds.size > 0"
              @click="deleteSelected"
            >刪除({{ selectedIds.size }})</button>
          </div>
          <button class="btn btn-sm" v-if="recordCount > 0" @click="clearAllHistory">全部清除</button>
        </div>

        <TransitionGroup name="list" tag="div" class="history-list" v-if="showHistory">
          <div
            v-for="record in historyRecords"
            :key="record.id"
            class="history-card"
            :class="{ selected: selectedIds.has(record.id), expanded: expandedIds.has(record.id) }"
          >
            <div
              class="history-summary"
              role="button"
              tabindex="0"
              :aria-expanded="expandedIds.has(record.id)"
              @click="toggleRecordExpanded(record.id)"
              @keydown.enter.prevent="toggleRecordExpanded(record.id)"
              @keydown.space.prevent="toggleRecordExpanded(record.id)"
            >
              <label class="history-check" v-if="deleteMode" @click.stop>
                <input type="checkbox" :checked="selectedIds.has(record.id)" @change="toggleSelect(record.id)" />
              </label>
              <span class="history-left">
                <span class="history-time">{{ record.timestamp }}</span>
                <span class="history-lang">{{ record.language }}</span>
              </span>
              <span class="history-right" @click.stop>
                <button class="btn-icon" title="複製" @click="copyRecord(record)">
                  <svg viewBox="0 0 24 24" width="16" height="16"><path d="M16 1H4c-1.1 0-2 .9-2 2v14h2V3h12V1zm3 4H8c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h11c1.1 0 2-.9 2-2V7c0-1.1-.9-2-2-2zm0 16H8V7h11v14z"/></svg>
                </button>
                <button class="btn-icon" title="下載" @click="downloadRecord(record)">
                  <svg viewBox="0 0 24 24" width="16" height="16"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
                </button>
                <button class="btn-icon" title="刪除" @click="deleteSingle(record.id)">
                  <svg viewBox="0 0 24 24" width="16" height="16"><path d="M6 19c0 1.1.9 2 2 2h8c1.1 0 2-.9 2-2V7H6v12zM19 4h-3.5l-1-1h-5l-1 1H5v2h14V4z"/></svg>
                </button>
              </span>
            </div>
            <div v-if="expandedIds.has(record.id)" class="history-detail">
              <div class="history-detail-text">{{ record.text }}</div>
              <button class="history-modal-btn" type="button" @click="openRecordModal(record)">
                <svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
                  <path d="M5 5h6V3H3v8h2V5zm8-2v2h6v6h2V3h-8zM5 13H3v8h8v-2H5v-6zm14 6h-6v2h8v-8h-2v6z"/>
                </svg>
                放大檢視
              </button>
            </div>
          </div>
          <p v-if="recordCount === 0" key="empty" class="history-empty">尚無錄音紀錄</p>
        </TransitionGroup>
      </div>

      <Transition name="fade">
        <div v-if="notice" class="toast">{{ notice }}</div>
      </Transition>

      <Teleport to="body">
        <Transition name="fade">
          <div
            v-if="showTextModal"
            class="modal-backdrop"
            role="dialog"
            aria-modal="true"
            aria-labelledby="modal-title"
            @click.self="closeTextModal"
          >
            <section class="text-modal">
              <header class="modal-header">
                <h2 id="modal-title">{{ modalTitle }}</h2>
                <div class="modal-actions">
                  <button class="modal-tool" type="button" title="縮小字體" @click="decreaseModalFont">-</button>
                  <span class="font-size-label">{{ modalFontSize }}px</span>
                  <button class="modal-tool" type="button" title="放大字體" @click="increaseModalFont">+</button>
                  <button class="modal-tool close" type="button" title="關閉" @click="closeTextModal">
                    <svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                      <path d="M18.3 5.71 12 12l6.3 6.29-1.41 1.41L10.59 13.41 4.29 19.71 2.88 18.3 9.17 12 2.88 5.71 4.29 4.29l6.3 6.3 6.29-6.3z"/>
                    </svg>
                  </button>
                </div>
              </header>
              <div class="modal-text" :style="{ fontSize: `${modalFontSize}px` }">{{ modalText }}</div>
            </section>
          </div>
        </Transition>
      </Teleport>

      <footer class="app-version">v 26.05.08</footer>
    </div>
  </main>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: #f0f4f8;
  padding: 24px 16px;
}

.container {
  max-width: 720px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.app-version {
  color: #8a9eb2;
  font-size: 12px;
  text-align: center;
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.page-title {
  font-size: 28px;
  font-weight: 700;
  color: #1a2a3d;
  margin: 0;
  letter-spacing: 1px;
}

.install-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-height: 36px;
  padding: 0 12px;
  border: 1px solid #d0d9e2;
  border-radius: 8px;
  color: #3d5670;
  background: #fff;
  font-size: 13px;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(26,42,61,0.06);
  transition: all 0.2s;
}

.install-btn:hover {
  border-color: #3b6fa0;
  color: #1a2a3d;
  transform: translateY(-1px);
}

.install-btn svg {
  width: 17px;
  height: 17px;
  fill: currentColor;
}

.recording-card {
  min-height: 104px;
  display: grid;
  grid-template-columns: 76px minmax(0, 1fr) 108px;
  align-items: center;
  gap: 18px;
  background: #fff;
  border-radius: 16px;
  padding: 18px 22px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
}

.mic-btn {
  position: relative;
  flex-shrink: 0;
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 2px solid #d0d9e2;
  background: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.25s;
}

.mic-btn:hover:not(:disabled) {
  border-color: #3b6fa0;
  transform: scale(1.05);
}

.mic-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.mic-btn.listening {
  border-color: #3b6fa0;
  background: #eef4fa;
}

.mic-icon {
  width: 28px;
  height: 28px;
  fill: #6f8299;
  position: relative;
  z-index: 1;
}

.mic-btn.listening .mic-icon {
  fill: #3b6fa0;
}

.pulse-ring {
  position: absolute;
  inset: -8px;
  border-radius: 50%;
  border: 2px solid #3b6fa0;
  animation: pulse 1.5s ease-out infinite;
}

@keyframes pulse {
  0% { transform: scale(1); opacity: 0.5; }
  100% { transform: scale(1.35); opacity: 0; }
}

.recording-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 12px;
  min-width: 0;
}

.recording-hint {
  margin: 0;
  font-size: 15px;
  color: #3d5670;
  font-weight: 500;
}

.language-switch {
  display: flex;
  gap: 4px;
}

.language-switch button {
  padding: 3px 12px;
  border-radius: 12px;
  border: 1px solid #d0d9e2;
  background: transparent;
  font-size: 12px;
  color: #6f8299;
  cursor: pointer;
  transition: all 0.2s;
}

.language-switch button.active {
  background: #3b6fa0;
  color: #fff;
  border-color: #3b6fa0;
}

.recording-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.18s ease;
}

.recording-actions.visible {
  opacity: 1;
  pointer-events: auto;
}

.recording-action-btn {
  width: 44px;
  height: 52px;
  display: grid;
  place-items: center;
  border: 1px solid #d0d9e2;
  border-radius: 8px;
  color: #3d5670;
  background: #fff;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(26,42,61,0.08);
  transition:
    background-color 0.2s,
    border-color 0.2s,
    color 0.2s,
    transform 0.2s;
}

.recording-action-btn:hover {
  border-color: #3b6fa0;
  color: #1a2a3d;
  transform: translateY(-1px);
}

.recording-action-btn.stop {
  border-color: #3b6fa0;
  color: #fff;
  background: #3b6fa0;
}

.recording-action-btn.stop:hover {
  background: #2f5a83;
}

.recording-action-btn svg {
  width: 22px;
  height: 22px;
  fill: currentColor;
}

.btn {
  padding: 6px 16px;
  border-radius: 8px;
  border: 1px solid #d0d9e2;
  background: #fff;
  font-size: 13px;
  color: #3d5670;
  cursor: pointer;
  transition: all 0.2s;
}

.btn:hover {
  background: #f5f7fa;
}

.btn-sm {
  padding: 4px 12px;
  font-size: 12px;
}

.btn-primary {
  background: #3b6fa0;
  color: #fff;
  border-color: #3b6fa0;
}

.btn-primary:hover {
  background: #2f5a83;
}

.btn-danger {
  color: #c0392b;
  border-color: #e8b4b0;
}

.btn-danger:hover {
  background: #fde8e8;
}

.content-card {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  overflow: hidden;
}

.content-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 20px;
  border-bottom: 1px solid #eef2f6;
}

.toolbar-title {
  font-size: 14px;
  font-weight: 600;
  color: #1a2a3d;
}

.toolbar-actions {
  display: flex;
  gap: 2px;
}

.btn-icon {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  border: none;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  fill: #7b8fa3;
  transition: all 0.2s;
}

.btn-icon:hover:not(:disabled) {
  background: #f0f4f8;
  fill: #1a2a3d;
}

.btn-icon:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}

.content-body {
  padding: 16px 20px;
  min-height: 140px;
}

.content-text {
  min-height: 100px;
}

.final-text {
  margin: 0;
  font-size: 16px;
  line-height: 1.8;
  color: #1a2a3d;
  white-space: pre-wrap;
  word-wrap: break-word;
}

.interim-text {
  margin: 6px 0 0;
  font-size: 15px;
  color: #8a9eb2;
  opacity: 0.75;
}

.placeholder {
  margin: 0;
  color: #a0b3c6;
  text-align: center;
  padding: 40px 0;
  font-size: 14px;
}

.content-textarea {
  width: 100%;
  min-height: 120px;
  border: 1px solid #d0d9e2;
  border-radius: 8px;
  padding: 12px;
  font-size: 16px;
  line-height: 1.8;
  color: #1a2a3d;
  resize: vertical;
  font-family: inherit;
}

.edit-actions {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  margin-top: 10px;
}

.history-section {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  overflow: hidden;
}

.history-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 20px;
  border-bottom: 1px solid #eef2f6;
}

.history-header-left {
  display: flex;
  align-items: center;
  gap: 8px;
}

.history-header-left .btn-icon svg {
  transition: transform 0.25s;
}

.history-header-left .btn-icon svg.rotated {
  transform: rotate(180deg);
}

.history-title {
  font-size: 14px;
  font-weight: 600;
  color: #1a2a3d;
}

.delete-mode-btn.active {
  background: #fde8e8;
  color: #c0392b;
  border-color: #e8b4b0;
}

.history-list {
  padding: 8px 0;
}

.history-card {
  display: block;
  transition: background 0.2s;
}

.history-card:hover {
  background: #f8fafc;
}

.history-card.selected {
  background: #eef4fa;
}

.history-card.expanded {
  background: #fbfdff;
}

.history-summary {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 12px 20px;
  color: inherit;
  cursor: pointer;
  outline: none;
}

.history-summary:focus-visible {
  box-shadow: inset 0 0 0 2px #3b6fa0;
}

.history-check {
  display: flex;
  cursor: pointer;
}

.history-left {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.history-time {
  font-size: 13px;
  color: #3d5670;
  font-weight: 500;
}

.history-lang {
  font-size: 11px;
  color: #8a9eb2;
}

.history-right {
  display: flex;
  gap: 2px;
}

.history-right .btn-icon {
  width: 28px;
  height: 28px;
}

.history-detail {
  margin: 0 20px 12px 56px;
  padding: 12px 14px;
  border-left: 3px solid #d8e4ef;
  border-radius: 8px;
  color: #1a2a3d;
  background: #f6f9fc;
  font-size: 14px;
  line-height: 1.7;
  white-space: pre-wrap;
  word-break: break-word;
}

.history-detail-text {
  white-space: pre-wrap;
}

.history-modal-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-top: 12px;
  padding: 6px 10px;
  border: 1px solid #d0d9e2;
  border-radius: 8px;
  color: #3d5670;
  background: #fff;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
}

.history-modal-btn:hover {
  border-color: #3b6fa0;
  color: #1a2a3d;
  background: #f5f8fb;
}

.history-modal-btn svg {
  fill: currentColor;
}

.history-empty {
  text-align: center;
  color: #a0b3c6;
  font-size: 13px;
  padding: 32px 0;
  margin: 0;
}

.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  background: #1a2a3d;
  color: #fff;
  padding: 10px 20px;
  border-radius: 10px;
  font-size: 13px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  z-index: 100;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 200;
  display: grid;
  place-items: center;
  padding: 24px;
  background: rgba(26,42,61,0.42);
}

.text-modal {
  width: min(760px, 100%);
  max-height: min(78vh, 720px);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 20px 60px rgba(0,0,0,0.24);
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 14px 18px;
  border-bottom: 1px solid #e6edf4;
}

.modal-header h2 {
  margin: 0;
  color: #1a2a3d;
  font-size: 16px;
}

.modal-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.modal-tool {
  min-width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  border: 1px solid #d0d9e2;
  border-radius: 8px;
  color: #3d5670;
  background: #fff;
  font-size: 18px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s;
}

.modal-tool:hover {
  border-color: #3b6fa0;
  color: #1a2a3d;
  background: #f5f8fb;
}

.modal-tool.close svg {
  fill: currentColor;
}

.font-size-label {
  min-width: 42px;
  color: #6f8299;
  font-size: 12px;
  text-align: center;
}

.modal-text {
  flex: 1;
  overflow: auto;
  padding: 24px;
  color: #10243a;
  line-height: 1.8;
  white-space: pre-wrap;
  word-break: break-word;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.list-enter-active, .list-leave-active {
  transition: all 0.3s;
}
.list-enter-from { opacity: 0; transform: translateX(-20px); }
.list-leave-to { opacity: 0; transform: translateX(20px); }

@media (max-width: 480px) {
  .install-btn span {
    display: none;
  }
  .install-btn {
    width: 38px;
    padding: 0;
    justify-content: center;
  }
  .recording-card {
    grid-template-columns: 64px minmax(0, 1fr) 94px;
    gap: 10px;
    padding: 16px;
  }
  .recording-action-btn {
    width: 40px;
    height: 48px;
  }
  .content-body {
    padding: 12px 16px;
  }
  .history-summary {
    padding: 10px 16px;
  }
  .history-detail {
    margin: 0 16px 10px 48px;
  }
  .modal-backdrop {
    padding: 12px;
  }
  .modal-header {
    align-items: flex-start;
    flex-direction: column;
  }
  .modal-actions {
    width: 100%;
    justify-content: flex-end;
  }
}
</style>
