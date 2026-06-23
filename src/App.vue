<template>
  <div id="app">
    <header class="header">
      <div class="header-inner">
        <h1>AI Knowledge Assistant</h1>
        <p>Upload a PDF and ask questions about its content</p>
      </div>
    </header>

    <main class="container">
      <!-- Upload Panel -->
      <aside class="panel upload-panel">
        <h2>Document</h2>

        <div
          class="drop-zone"
          :class="{ dragging: isDragging, success: uploadedFileName }"
          @dragover.prevent="isDragging = true"
          @dragleave.prevent="isDragging = false"
          @drop.prevent="onDrop"
          @click="triggerInput"
        >
          <input
            ref="fileInput"
            type="file"
            accept=".pdf"
            style="display: none"
            @change="onFileChange"
          />

          <template v-if="uploading">
            <div class="spinner"></div>
            <p>Processing document…</p>
          </template>

          <template v-else-if="uploadedFileName">
            <svg class="icon success-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="20 6 9 17 4 12"/>
            </svg>
            <p class="filename">{{ uploadedFileName }}</p>
            <small>{{ uploadStatus }}</small>
          </template>

          <template v-else>
            <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
              <polyline points="17 8 12 3 7 8"/>
              <line x1="12" y1="3" x2="12" y2="15"/>
            </svg>
            <p>Drop PDF here or <span class="link">click to upload</span></p>
          </template>
        </div>

        <p v-if="uploadError" class="error-msg">{{ uploadError }}</p>

        <button
          v-if="uploadedFileName"
          class="btn-secondary"
          @click="resetUpload"
        >
          Upload a different file
        </button>
      </aside>

      <!-- Chat Panel -->
      <section class="panel chat-panel">
        <h2>Chat</h2>

        <div class="messages" ref="messages">
          <div v-if="messages.length === 0" class="empty-state">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
            </svg>
            <p>{{ uploadedFileName ? 'Ask anything about your document' : 'Upload a document to start chatting' }}</p>
          </div>

          <div
            v-for="(msg, i) in messages"
            :key="i"
            class="message"
            :class="msg.role"
          >
            <div class="bubble">{{ msg.content }}</div>
          </div>

          <div v-if="loading" class="message assistant">
            <div class="bubble typing">
              <span></span><span></span><span></span>
            </div>
          </div>
        </div>

        <form class="input-row" @submit.prevent="send">
          <input
            v-model="question"
            type="text"
            class="chat-input"
            placeholder="Ask a question about your document…"
            :disabled="!uploadedFileName || loading"
          />
          <button
            type="submit"
            class="btn-send"
            :disabled="!uploadedFileName || loading || !question.trim()"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="22" y1="2" x2="11" y2="13"/>
              <polygon points="22 2 15 22 11 13 2 9 22 2"/>
            </svg>
          </button>
        </form>
      </section>
    </main>
  </div>
</template>

<script>
const API = import.meta.env.VITE_API_URL || 'http://localhost:3000'

export default {
  name: 'App',
  data() {
    return {
      isDragging: false,
      uploading: false,
      uploadedFileName: null,
      uploadStatus: null,
      uploadError: null,
      question: '',
      messages: [],
      loading: false
    }
  },
  methods: {
    triggerInput() {
      this.$refs.fileInput.click()
    },
    onDrop(e) {
      this.isDragging = false
      const file = e.dataTransfer.files[0]
      if (file) this.upload(file)
    },
    onFileChange(e) {
      const file = e.target.files[0]
      if (file) this.upload(file)
      e.target.value = ''
    },
    async upload(file) {
      if (!file.name.toLowerCase().endsWith('.pdf')) {
        this.uploadError = 'Only PDF files are supported.'
        return
      }
      this.uploading = true
      this.uploadError = null

      const form = new FormData()
      form.append('file', file)

      try {
        const res = await fetch(`${API}/upload`, { method: 'POST', body: form })
        if (!res.ok) throw new Error()
        const data = await res.json()
        this.uploadedFileName = file.name
        this.uploadStatus = data.message
        this.messages = []
      } catch {
        this.uploadError = 'Upload failed. Make sure the backend is running on port 3000.'
      } finally {
        this.uploading = false
      }
    },
    resetUpload() {
      this.uploadedFileName = null
      this.uploadStatus = null
      this.uploadError = null
      this.messages = []
    },
    async send() {
      const q = this.question.trim()
      if (!q || this.loading) return

      this.messages.push({ role: 'user', content: q })
      this.question = ''
      this.loading = true
      this.scrollBottom()

      try {
        const res = await fetch(`${API}/chat`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ question: q })
        })
        if (!res.ok) throw new Error()
        const data = await res.json()
        this.messages.push({ role: 'assistant', content: data.answer })
      } catch {
        this.messages.push({
          role: 'assistant',
          content: 'Something went wrong. Please try again.'
        })
      } finally {
        this.loading = false
        this.scrollBottom()
      }
    },
    scrollBottom() {
      this.$nextTick(() => {
        const el = this.$refs.messages
        if (el) el.scrollTop = el.scrollHeight
      })
    }
  }
}
</script>

<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #f1f5f9;
  color: #1e293b;
  min-height: 100vh;
}

#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* Header */
.header {
  background: #0f172a;
  color: #f8fafc;
  padding: 18px 32px;
  box-shadow: 0 1px 4px rgba(0,0,0,.3);
}
.header h1 { font-size: 1.4rem; font-weight: 700; letter-spacing: -0.3px; }
.header p  { font-size: .85rem; color: #94a3b8; margin-top: 2px; }

/* Layout */
.container {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 20px;
  padding: 24px;
  flex: 1;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  align-items: start;
}

.panel {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(0,0,0,.08);
}
.panel h2 {
  font-size: .85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: .8px;
  color: #64748b;
  margin-bottom: 16px;
}

/* Drop zone */
.drop-zone {
  border: 2px dashed #cbd5e1;
  border-radius: 10px;
  padding: 32px 20px;
  text-align: center;
  cursor: pointer;
  transition: border-color .2s, background .2s, color .2s;
  color: #64748b;
  font-size: .9rem;
}
.drop-zone:hover,
.drop-zone.dragging  { border-color: #6366f1; background: #eef2ff; color: #4f46e5; }
.drop-zone.success   { border-color: #10b981; background: #f0fdf4; color: #059669; cursor: default; }

.icon {
  width: 40px; height: 40px;
  margin: 0 auto 12px;
  display: block;
}
.success-icon { stroke: #10b981; }
.drop-zone p  { line-height: 1.5; }
.drop-zone small { display: block; margin-top: 4px; font-size: .8rem; opacity: .8; }
.filename { font-weight: 600; word-break: break-all; }
.link { color: #6366f1; text-decoration: underline; }

/* Spinner */
.spinner {
  width: 36px; height: 36px;
  border: 3px solid #e2e8f0;
  border-top-color: #6366f1;
  border-radius: 50%;
  animation: spin .7s linear infinite;
  margin: 0 auto 12px;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* Buttons */
.btn-secondary {
  display: block;
  width: 100%;
  margin-top: 12px;
  padding: 8px;
  background: none;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  color: #475569;
  font-size: .85rem;
  cursor: pointer;
  transition: background .15s;
}
.btn-secondary:hover { background: #f8fafc; }

.error-msg {
  color: #ef4444;
  font-size: .82rem;
  margin-top: 10px;
}

/* Chat panel */
.chat-panel {
  display: flex;
  flex-direction: column;
  min-height: calc(100vh - 160px);
}

.messages {
  flex: 1;
  overflow-y: auto;
  margin-bottom: 16px;
  padding-right: 4px;
}

/* Empty state */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 260px;
  color: #94a3b8;
  gap: 12px;
  text-align: center;
  font-size: .9rem;
}
.empty-state svg { width: 40px; height: 40px; stroke: #cbd5e1; }

/* Messages */
.message { display: flex; margin-bottom: 12px; }
.message.user      { justify-content: flex-end; }
.message.assistant { justify-content: flex-start; }

.bubble {
  max-width: 72%;
  padding: 10px 16px;
  border-radius: 18px;
  font-size: .9rem;
  line-height: 1.55;
  white-space: pre-wrap;
  word-break: break-word;
}
.message.user .bubble {
  background: #6366f1;
  color: #fff;
  border-bottom-right-radius: 4px;
}
.message.assistant .bubble {
  background: #f1f5f9;
  color: #1e293b;
  border-bottom-left-radius: 4px;
}

/* Typing dots */
.bubble.typing {
  display: flex;
  align-items: center;
  gap: 5px;
  padding: 14px 18px;
}
.bubble.typing span {
  width: 7px; height: 7px;
  background: #94a3b8;
  border-radius: 50%;
  animation: dot 1.2s infinite;
}
.bubble.typing span:nth-child(2) { animation-delay: .2s; }
.bubble.typing span:nth-child(3) { animation-delay: .4s; }
@keyframes dot {
  0%, 60%, 100% { transform: translateY(0); opacity: .6; }
  30%           { transform: translateY(-7px); opacity: 1; }
}

/* Input row */
.input-row {
  display: flex;
  gap: 8px;
  align-items: center;
}
.chat-input {
  flex: 1;
  padding: 10px 18px;
  border: 1.5px solid #e2e8f0;
  border-radius: 999px;
  font-size: .9rem;
  outline: none;
  transition: border-color .2s;
  background: #f8fafc;
}
.chat-input:focus { border-color: #6366f1; background: #fff; }
.chat-input:disabled { opacity: .5; cursor: not-allowed; }

.btn-send {
  flex-shrink: 0;
  width: 42px; height: 42px;
  background: #6366f1;
  border: none;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer;
  transition: background .2s;
}
.btn-send svg { width: 18px; height: 18px; stroke: #fff; }
.btn-send:hover:not(:disabled) { background: #4f46e5; }
.btn-send:disabled { opacity: .4; cursor: not-allowed; }

/* Responsive */
@media (max-width: 700px) {
  .container { grid-template-columns: 1fr; }
  .chat-panel { min-height: 60vh; }
}
</style>
