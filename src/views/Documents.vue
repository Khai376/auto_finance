<script setup>
import {
  computed,
  onMounted,
  onUnmounted,
  ref
} from 'vue'

import { supabase } from '../supabase.js'
import { useContract } from '../composables/useContract.js'
import BottomNav from '../components/BottomNav.vue'
import teslaCar from '../assets/tesla-model-3.png'

const {
  contract,
  user,
  load
} = useContract()

const docs = ref([])
const name = ref('')
const file = ref(null)
const fileInputKey = ref(0)

const message = ref('')
const messageType = ref('info')

const loading = ref(false)
const saving = ref(false)

const showPreview = ref(false)
const previewUrl = ref('')
const previewDoc = ref(null)

const fileName = computed(() => {
  return file.value?.name || ''
})

const fileSize = computed(() => {
  return formatFileSize(file.value?.size)
})

/* =====================================================
   HELPERS
===================================================== */

function formatFileSize(bytes) {
  const size = Number(bytes || 0)

  if (!size) return ''

  if (size < 1024) {
    return `${size} B`
  }

  if (size < 1024 * 1024) {
    return `${(size / 1024).toFixed(1)} KB`
  }

  return `${(size / (1024 * 1024)).toFixed(1)} MB`
}

function fileIcon(doc) {
  const type =
    String(doc?.type || '').toLowerCase()

  if (type.includes('pdf')) {
    return 'PDF'
  }

  if (type.startsWith('image/')) {
    return 'IMG'
  }

  return 'DOC'
}

function documentType(doc) {
  return String(
    doc?.type || 'ไฟล์เอกสาร'
  )
    .replace('application/', '')
    .replace('image/', '')
    .toUpperCase()
}

function safeFileName(fileNameValue) {
  const rawExt =
    fileNameValue.includes('.')
      ? fileNameValue.split('.').pop()
      : 'bin'

  const ext =
    String(rawExt)
      .toLowerCase()
      .replace(/[^a-z0-9]/g, '') ||
    'bin'

  return `${crypto.randomUUID()}.${ext}`
}

function formatDate(value) {
  if (!value) return '-'

  const date = new Date(value)

  if (Number.isNaN(date.getTime())) {
    return '-'
  }

  return new Intl.DateTimeFormat(
    'th-TH',
    {
      dateStyle: 'medium',
      timeStyle: 'short'
    }
  ).format(date)
}

/* =====================================================
   LOAD DOCUMENTS
===================================================== */

async function loadDocuments() {
  if (!contract.value?.contract_no) {
    docs.value = []
    return
  }

  const {
    data,
    error
  } = await supabase
    .from('car_documents')
    .select('*')
    .eq(
      'contract_no',
      contract.value.contract_no
    )
    .order(
      'created_at',
      { ascending: false }
    )

  if (error) {
    throw error
  }

  docs.value = data || []
}

/* =====================================================
   INITIAL LOAD
===================================================== */

async function init() {
  loading.value = true

  message.value = ''

  try {
    /*
      โหลด Contract / User
      จาก composable เดิม
    */
    const ok = await load()

    if (!ok) {
      messageType.value = 'error'
      message.value =
        'ไม่สามารถโหลดข้อมูลสัญญาได้'
      return
    }

    /*
      โหลดรายการเอกสาร
    */
    await loadDocuments()
  } catch (error) {
    console.error(
      'Documents init:',
      error
    )

    messageType.value = 'error'

    message.value =
      error?.message ||
      'โหลดข้อมูลเอกสารไม่สำเร็จ'
  } finally {
    loading.value = false
  }
}

/* =====================================================
   FILE
===================================================== */

function onFileChange(event) {
  file.value =
    event.target.files?.[0] ||
    null

  message.value = ''
}

function clearForm() {
  name.value = ''
  file.value = null

  /*
    บังคับ reset <input type="file">
  */
  fileInputKey.value += 1
}

/* =====================================================
   ADD DOCUMENT
===================================================== */

async function addDocument() {
  message.value = ''

  if (!name.value.trim()) {
    messageType.value = 'error'
    message.value =
      'กรุณากรอกชื่อเอกสาร'
    return
  }

  if (!file.value) {
    messageType.value = 'error'
    message.value =
      'กรุณาเลือกไฟล์'
    return
  }

  if (
    !contract.value?.id ||
    !contract.value?.contract_no ||
    !user.value?.id
  ) {
    messageType.value = 'error'

    message.value =
      'ไม่พบข้อมูลสัญญาหรือผู้ใช้งาน'

    return
  }

  /*
    จำกัดขนาด 20 MB
  */
  if (
    file.value.size >
    20 * 1024 * 1024
  ) {
    messageType.value = 'error'

    message.value =
      'ไฟล์ต้องมีขนาดไม่เกิน 20 MB'

    return
  }

  saving.value = true

  let storagePath = null

  try {
    storagePath = [
      contract.value.id,
      user.value.id,
      safeFileName(file.value.name)
    ].join('/')

    /*
      STEP 1
      Upload Storage
    */
    const {
      error: uploadError
    } = await supabase.storage
      .from('car-documents')
      .upload(
        storagePath,
        file.value,
        {
          contentType:
            file.value.type ||
            undefined,

          upsert: false
        }
      )

    if (uploadError) {
      throw uploadError
    }

    /*
      STEP 2
      Insert DB
    */
    const {
      error: insertError
    } = await supabase
      .from('car_documents')
      .insert({
        contract_no:
          contract.value.contract_no,

        user_id:
          user.value.id,

        uploaded_by:
          user.value.id,

        name:
          name.value.trim(),

        type:
          file.value.type ||
          'application/octet-stream',

        file_path:
          storagePath
      })

    /*
      DB insert fail
      -> ลบไฟล์ Storage กลับ
    */
    if (insertError) {
      await supabase.storage
        .from('car-documents')
        .remove([storagePath])

      throw insertError
    }

    clearForm()

    messageType.value = 'success'
    message.value =
      'เพิ่มเอกสารเรียบร้อย'

    await loadDocuments()
  } catch (error) {
    console.error(
      'Add document:',
      error
    )

    messageType.value = 'error'

    message.value =
      error?.message ||
      'เพิ่มเอกสารไม่สำเร็จ'
  } finally {
    saving.value = false
  }
}

/* =====================================================
   PREVIEW
===================================================== */

async function viewDocument(doc) {
  message.value = ''

  try {
    const {
      data,
      error
    } = await supabase.storage
      .from('car-documents')
      .createSignedUrl(
        doc.file_path,
        300
      )

    if (error) {
      throw error
    }

    if (!data?.signedUrl) {
      throw new Error(
        'ไม่พบ URL สำหรับเปิดเอกสาร'
      )
    }

    previewDoc.value = doc
    previewUrl.value =
      data.signedUrl

    showPreview.value = true

    document.body.style.overflow =
      'hidden'
  } catch (error) {
    console.error(
      'View document:',
      error
    )

    messageType.value = 'error'

    message.value =
      error?.message ||
      'เปิดเอกสารไม่สำเร็จ'
  }
}

function closePreview() {
  showPreview.value = false
  previewUrl.value = ''
  previewDoc.value = null

  document.body.style.overflow = ''
}

function openFullPreview() {
  if (!previewUrl.value) {
    return
  }

  window.open(
    previewUrl.value,
    '_blank',
    'noopener,noreferrer'
  )
}

/* =====================================================
   KEYBOARD
===================================================== */

function onKeydown(event) {
  if (
    event.key === 'Escape' &&
    showPreview.value
  ) {
    closePreview()
  }
}

/* =====================================================
   LIFECYCLE
===================================================== */

onMounted(() => {
  init()

  window.addEventListener(
    'keydown',
    onKeydown
  )
})

onUnmounted(() => {
  window.removeEventListener(
    'keydown',
    onKeydown
  )

  document.body.style.overflow = ''
})
</script>

<template>
  <main class="documents-page">

    <!-- ================================================
         FULL SCREEN LOADING
    ================================================= -->

    <Transition name="loading-fade">
      <section
        v-if="loading"
        class="loading-screen"
        aria-live="polite"
        aria-label="กำลังโหลดเอกสาร"
      >
        <div class="loading-decor decor-one"></div>
        <div class="loading-decor decor-two"></div>

        <div class="loading-content">

          <!-- Mitsubishi Logo -->

          <div
            class="mitsubishi-logo logo-large"
            aria-hidden="true"
          >
            <span class="diamond diamond-top"></span>
            <span class="diamond diamond-left"></span>
            <span class="diamond diamond-right"></span>
          </div>

          <div class="loading-brand">
            <strong>Auto</strong>
            <span>Finance</span>
          </div>

          <div class="loading-caption">
            MY CAR PAYMENT
          </div>

          <div class="loading-info">

            <span class="loading-spinner"></span>

            <div>
              <strong>
                กำลังโหลดเอกสาร
              </strong>

              <small>
                กรุณารอสักครู่...
              </small>
            </div>

          </div>

        </div>
      </section>
    </Transition>


    <!-- ================================================
         CONTENT
    ================================================= -->

    <template v-if="!loading">

      <div class="page-content">

        <!-- ==========================================
             BRAND
        =========================================== -->

        <header class="brand-header">

          <div class="brand-row">

            <div
              class="mitsubishi-logo logo-small"
              aria-hidden="true"
            >
              <span class="diamond diamond-top"></span>
              <span class="diamond diamond-left"></span>
              <span class="diamond diamond-right"></span>
            </div>

            <div class="brand-name">
              <strong>Auto</strong>
              <span>Finance</span>
            </div>

          </div>

        </header>


        <!-- ==========================================
             PAGE HEADER
        =========================================== -->

        <header class="page-header">

          <RouterLink
            to="/dashboard"
            class="back-button"
            aria-label="กลับหน้าหลัก"
          >
            ‹
          </RouterLink>

          <div class="page-title">

            <div class="eyebrow">
              CAR DOCUMENTS
            </div>

            <h1>
              เอกสารรถ
            </h1>

            <p>
              จัดเก็บเอกสารสำคัญของรถและสัญญา
            </p>

          </div>

          <div class="document-header-icon">

            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              aria-hidden="true"
            >
              <path
                d="M6 2h8l4 4v16H6z"
              />

              <path
                d="M14 2v5h5"
              />

              <path
                d="M9 12h6"
              />

              <path
                d="M9 16h6"
              />
            </svg>

          </div>

        </header>


        <!-- ==========================================
             MESSAGE
        =========================================== -->

        <Transition name="message">

          <div
            v-if="message"
            :class="[
              'message-box',
              messageType
            ]"
            role="status"
          >

            <span class="message-icon">
              {{
                messageType === 'success'
                  ? '✓'
                  : '!'
              }}
            </span>

            <p>
              {{ message }}
            </p>

          </div>

        </Transition>


        <!-- ==========================================
             VEHICLE
        =========================================== -->

        <section
          v-if="contract"
          class="vehicle-card"
        >

          <div class="vehicle-copy">

            <span class="section-label">
              เอกสารสำหรับ
            </span>

            <h2>
              {{
                contract.car_name ||
                'รถในสัญญา'
              }}
            </h2>

            <p>
              สัญญา
              {{
                contract.contract_no ||
                '-'
              }}
            </p>

            <span class="document-count">

              <i></i>

              {{ docs.length }} ไฟล์

            </span>

          </div>


          <div class="vehicle-visual">

            <div class="vehicle-glow"></div>

            <img
              :src="teslaCar"
              :alt="
                contract.car_name ||
                'รถในสัญญา'
              "
              draggable="false"
            >

          </div>

        </section>


        <!-- ==========================================
             ADD DOCUMENT
        =========================================== -->

        <section class="card add-card">

          <div class="section-heading">

            <div>

              <span class="section-eyebrow">
                NEW DOCUMENT
              </span>

              <h2>
                เพิ่มเอกสาร
              </h2>

            </div>


            <div class="plus-icon">
              +
            </div>

          </div>


          <!-- NAME -->

          <label class="field">

            <span>
              ชื่อเอกสาร
            </span>

            <div class="input-shell">

              <div class="input-icon">

                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.8"
                >
                  <path
                    d="M4 7V4h16v3"
                  />

                  <path
                    d="M12 4v16"
                  />

                  <path
                    d="M8 20h8"
                  />
                </svg>

              </div>

              <input
                v-model="name"
                type="text"
                maxlength="120"
                placeholder="เช่น พ.ร.บ. / ประกัน / สำเนาทะเบียนรถ"
                :disabled="saving"
              >

            </div>

          </label>


          <!-- UPLOAD -->

          <label
            class="upload-area"
            :class="{
              selected: !!file
            }"
          >

            <input
              :key="fileInputKey"
              type="file"
              accept="image/jpeg,image/png,image/webp,application/pdf"
              :disabled="saving"
              @change="onFileChange"
            >


            <template v-if="!file">

              <div class="upload-icon">

                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path
                    d="M12 16V4"
                  />

                  <path
                    d="m7 9 5-5 5 5"
                  />

                  <path
                    d="M5 20h14"
                  />
                </svg>

              </div>

              <strong>
                เลือกไฟล์เอกสาร
              </strong>

              <small>
                JPG, PNG, WEBP หรือ PDF
              </small>

              <small>
                ขนาดสูงสุด 20 MB
              </small>

            </template>


            <template v-else>

              <div class="selected-check">
                ✓
              </div>

              <div class="selected-info">

                <strong>
                  {{ fileName }}
                </strong>

                <small>
                  {{ fileSize }}
                </small>

                <span>
                  แตะเพื่อเลือกไฟล์ใหม่
                </span>

              </div>

            </template>

          </label>


          <!-- BUTTON -->

          <button
            type="button"
            class="primary-button"
            :disabled="saving"
            @click="addDocument"
          >

            <span
              v-if="saving"
              class="button-spinner"
            ></span>

            <template v-if="saving">
              กำลังเพิ่มเอกสาร...
            </template>

            <template v-else>
              <span>
                เพิ่มเอกสาร
              </span>

              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path
                  d="M12 5v14"
                />

                <path
                  d="M5 12h14"
                />
              </svg>
            </template>

          </button>

        </section>


        <!-- ==========================================
             DOCUMENT LIST
        =========================================== -->

        <section class="documents-section">

          <div class="list-heading">

            <div>

              <span class="section-eyebrow">
                MY DOCUMENTS
              </span>

              <h2>
                รายการเอกสาร
              </h2>

            </div>

            <span class="count-badge">
              {{ docs.length }}
            </span>

          </div>


          <!-- EMPTY -->

          <div
            v-if="!docs.length"
            class="card empty-card"
          >

            <div class="empty-icon">

              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
              >
                <path
                  d="M6 2h8l4 4v16H6z"
                />

                <path
                  d="M14 2v5h5"
                />
              </svg>

            </div>

            <h3>
              ยังไม่มีเอกสาร
            </h3>

            <p>
              เอกสารที่เพิ่มจะแสดงอยู่ในรายการนี้
            </p>

          </div>


          <!-- DOCUMENTS -->

          <div
            v-else
            class="card documents-card"
          >

            <article
              v-for="doc in docs"
              :key="doc.id"
              class="document-row"
            >

              <div
                :class="[
                  'file-type',
                  {
                    pdf:
                      String(
                        doc.type || ''
                      ).includes('pdf')
                  }
                ]"
              >
                {{ fileIcon(doc) }}
              </div>


              <div class="document-info">

                <strong>
                  {{ doc.name }}
                </strong>

                <span>
                  {{ formatDate(doc.created_at) }}
                </span>

                <small>
                  {{ documentType(doc) }}
                </small>

              </div>


              <button
                type="button"
                class="open-button"
                @click="viewDocument(doc)"
              >

                <span>
                  เปิด
                </span>

                <b>
                  ›
                </b>

              </button>

            </article>

          </div>

        </section>

      </div>


      <BottomNav />

    </template>


    <!-- ================================================
         PREVIEW
    ================================================= -->

    <Teleport to="body">

      <Transition name="preview">

        <div
          v-if="showPreview"
          class="preview-overlay"
          @click.self="closePreview"
        >

          <section
            class="preview-modal"
            role="dialog"
            aria-modal="true"
            :aria-label="
              previewDoc?.name ||
              'ตัวอย่างเอกสาร'
            "
          >

            <!-- HEAD -->

            <header class="preview-head">

              <div>

                <span>
                  DOCUMENT PREVIEW
                </span>

                <h3>
                  {{
                    previewDoc?.name ||
                    'เอกสาร'
                  }}
                </h3>

              </div>

              <button
                type="button"
                class="close-preview"
                aria-label="ปิด"
                @click="closePreview"
              >
                ×
              </button>

            </header>


            <!-- BODY -->

            <div class="preview-body">

              <img
                v-if="
                  String(
                    previewDoc?.type || ''
                  ).startsWith('image/')
                "
                :src="previewUrl"
                :alt="
                  previewDoc?.name ||
                  'เอกสาร'
                "
                class="preview-image"
              >


              <iframe
                v-else-if="
                  String(
                    previewDoc?.type || ''
                  ).includes('pdf')
                "
                :src="previewUrl"
                class="preview-pdf"
                title="ตัวอย่างเอกสาร PDF"
              ></iframe>


              <div
                v-else
                class="unsupported-preview"
              >

                <div>
                  DOC
                </div>

                <strong>
                  ไม่รองรับการแสดงตัวอย่างไฟล์ชนิดนี้
                </strong>

              </div>

            </div>


            <!-- ACTIONS -->

            <footer class="preview-actions">

              <button
                type="button"
                class="preview-secondary"
                @click="closePreview"
              >
                ปิด
              </button>

              <button
                type="button"
                class="preview-primary"
                @click="openFullPreview"
              >
                เปิดเต็มหน้าจอ
              </button>

            </footer>

          </section>

        </div>

      </Transition>

    </Teleport>

  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

button,
input {
  font: inherit;
}

button {
  -webkit-tap-highlight-color: transparent;
}

/* =====================================================
   PAGE
===================================================== */

.documents-page {
  --blue: #176cf5;
  --red: #ed1c24;
  --black: #111318;
  --text: #1b2838;
  --muted: #7a899c;
  --border: #e3e8ef;

  min-height: 100dvh;

  color: var(--text);

  background:
    linear-gradient(
      180deg,
      #ffffff,
      #f7f9fc 270px,
      #f3f6f9
    );

  font-family:
    "Noto Sans Thai",
    "Sarabun",
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}

.page-content {
  width: min(100%, 520px);

  margin: 0 auto;

  padding:
    max(25px, env(safe-area-inset-top))
    17px
    calc(115px + env(safe-area-inset-bottom));
}

/* =====================================================
   MITSUBISHI
===================================================== */

.mitsubishi-logo {
  position: relative;

  flex: 0 0 auto;
}

.diamond {
  position: absolute;

  display: block;

  background:
    linear-gradient(
      145deg,
      #f5222a,
      #d80f17
    );

  clip-path:
    polygon(
      50% 0,
      100% 50%,
      50% 100%,
      0 50%
    );
}

.logo-large {
  width: 104px;
  height: 92px;
}

.logo-large .diamond {
  width: 47px;
  height: 47px;
}

.logo-large .diamond-top {
  top: 0;
  left: 28.5px;
}

.logo-large .diamond-left {
  top: 40px;
  left: 4px;

  transform: rotate(60deg);
}

.logo-large .diamond-right {
  top: 40px;
  right: 4px;

  transform: rotate(-60deg);
}

.logo-small {
  width: 37px;
  height: 33px;
}

.logo-small .diamond {
  width: 16px;
  height: 16px;
}

.logo-small .diamond-top {
  top: 0;
  left: 10.5px;
}

.logo-small .diamond-left {
  top: 14px;
  left: 2px;

  transform: rotate(60deg);
}

.logo-small .diamond-right {
  top: 14px;
  right: 2px;

  transform: rotate(-60deg);
}

/* =====================================================
   LOADING
===================================================== */

.loading-screen {
  position: fixed;
  inset: 0;

  z-index: 99999;

  display: grid;
  place-items: center;

  overflow: hidden;

  background:
    linear-gradient(
      145deg,
      #ffffff,
      #f7f9fc 55%,
      #f1f5f9
    );
}

.loading-decor {
  position: absolute;

  width: 650px;
  height: 650px;

  border:
    1px solid
    rgba(100, 125, 155, .08);

  border-radius: 46%;
}

.decor-one {
  top: -470px;
  right: -390px;

  transform: rotate(25deg);
}

.decor-two {
  left: -410px;
  bottom: -490px;

  transform: rotate(-25deg);
}

.loading-content {
  position: relative;
  z-index: 2;

  display: flex;
  flex-direction: column;
  align-items: center;

  animation:
    loadingIn .5s ease;
}

@keyframes loadingIn {
  from {
    opacity: 0;

    transform:
      translateY(10px)
      scale(.96);
  }

  to {
    opacity: 1;

    transform:
      translateY(0)
      scale(1);
  }
}

.loading-brand {
  display: flex;
  align-items: baseline;

  margin-top: 21px;

  color: var(--black);

  font-size: 38px;

  letter-spacing: -1.8px;
}

.loading-brand strong {
  font-weight: 850;
}

.loading-brand span {
  font-weight: 400;
}

.loading-caption {
  margin-top: 7px;

  color: #8794a5;

  font-size: 8px;
  font-weight: 700;

  letter-spacing: 5px;
}

.loading-info {
  display: flex;
  align-items: center;

  gap: 13px;

  margin-top: 52px;

  padding: 11px 18px;

  background:
    rgba(255, 255, 255, .9);

  border: 1px solid #e1e7ee;
  border-radius: 999px;

  box-shadow:
    0 12px 35px
    rgba(31, 48, 69, .07);
}

.loading-info > div {
  min-width: 120px;
}

.loading-info strong {
  display: block;

  color: #263648;

  font-size: 12px;
}

.loading-info small {
  display: block;

  margin-top: 2px;

  color: #929dac;

  font-size: 9px;
}

.loading-spinner {
  width: 29px;
  height: 29px;

  flex: 0 0 29px;

  border:
    3px solid #dce3eb;

  border-top-color: var(--blue);

  border-radius: 50%;

  animation:
    loadingSpin .7s linear infinite;
}

@keyframes loadingSpin {
  to {
    transform: rotate(360deg);
  }
}

.loading-fade-enter-active,
.loading-fade-leave-active {
  transition: opacity .22s ease;
}

.loading-fade-enter-from,
.loading-fade-leave-to {
  opacity: 0;
}

/* =====================================================
   BRAND
===================================================== */

.brand-header {
  margin-bottom: 28px;
}

.brand-row {
  display: flex;
  align-items: center;

  gap: 10px;
}

.brand-name {
  display: flex;
  align-items: baseline;

  color: var(--black);

  font-size: 21px;

  letter-spacing: -.8px;
}

.brand-name strong {
  font-weight: 850;
}

.brand-name span {
  font-weight: 400;
}

/* =====================================================
   PAGE HEADER
===================================================== */

.page-header {
  display: grid;

  grid-template-columns:
    44px
    minmax(0, 1fr)
    44px;

  align-items: center;

  gap: 13px;

  margin-bottom: 20px;
}

.back-button,
.document-header-icon {
  width: 44px;
  height: 44px;

  display: grid;
  place-items: center;

  color: #43566c;
  background: #eef2f6;

  border-radius: 14px;

  text-decoration: none;
}

.back-button {
  font-size: 31px;
  line-height: 1;
}

.document-header-icon {
  color: var(--blue);
}

.document-header-icon svg {
  width: 22px;
  height: 22px;
}

.eyebrow {
  margin-bottom: 4px;

  color: var(--blue);

  font-size: 8px;
  font-weight: 850;

  letter-spacing: 2.5px;
}

.page-title h1 {
  margin: 0;

  color: var(--black);

  font-size: 27px;
  font-weight: 850;

  letter-spacing: -.8px;
}

.page-title p {
  margin: 3px 0 0;

  color: var(--muted);

  font-size: 10px;
}

/* =====================================================
   MESSAGE
===================================================== */

.message-box {
  display: flex;
  align-items: center;

  gap: 10px;

  margin-bottom: 14px;
  padding: 12px 14px;

  border-radius: 15px;

  font-size: 11px;
  font-weight: 700;
}

.message-icon {
  width: 25px;
  height: 25px;

  flex: 0 0 25px;

  display: grid;
  place-items: center;

  color: #fff;

  border-radius: 50%;

  font-weight: 900;
}

.message-box p {
  margin: 0;
}

.message-box.success {
  color: #177244;
  background: #e7f8ef;
}

.message-box.success .message-icon {
  background: #22a965;
}

.message-box.error,
.message-box.info {
  color: #a33c3c;
  background: #ffeded;
}

.message-box.error .message-icon,
.message-box.info .message-icon {
  background: #df5555;
}

.message-enter-active,
.message-leave-active {
  transition: .2s ease;
}

.message-enter-from,
.message-leave-to {
  opacity: 0;

  transform: translateY(-5px);
}

/* =====================================================
   VEHICLE
===================================================== */

.vehicle-card {
  position: relative;

  min-height: 170px;

  margin-bottom: 14px;
  padding: 20px;

  overflow: hidden;

  background: #fff;

  border: 1px solid var(--border);
  border-radius: 23px;

  box-shadow:
    0 10px 30px
    rgba(31, 48, 69, .055);
}

.vehicle-copy {
  position: relative;
  z-index: 3;

  width: 59%;
}

.section-label {
  color: #728196;

  font-size: 10px;
  font-weight: 700;
}

.vehicle-copy h2 {
  margin: 6px 0 0;

  color: var(--black);

  font-size: 20px;
  font-weight: 850;

  line-height: 1.2;
}

.vehicle-copy p {
  margin: 5px 0 0;

  color: #758498;

  font-size: 9px;
}

.document-count {
  display: inline-flex;
  align-items: center;

  gap: 6px;

  margin-top: 14px;
  padding: 6px 10px;

  color: #16854d;
  background: #ddf8e9;

  border-radius: 999px;

  font-size: 9px;
  font-weight: 800;
}

.document-count i {
  width: 6px;
  height: 6px;

  background: #19a95e;

  border-radius: 50%;
}

.vehicle-visual {
  position: absolute;

  right: -42px;
  bottom: -5px;

  width: 68%;
  height: 90%;

  display: flex;
  align-items: flex-end;
}

.vehicle-visual img {
  position: relative;
  z-index: 2;

  width: 130%;
  max-height: 100%;

  object-fit: contain;

  filter:
    drop-shadow(
      0 15px 12px
      rgba(20, 32, 48, .15)
    );

  pointer-events: none;
}

.vehicle-glow {
  position: absolute;

  inset: 13%;

  background:
    radial-gradient(
      circle,
      rgba(23, 108, 245, .11),
      transparent 70%
    );

  filter: blur(15px);
}

/* =====================================================
   CARD
===================================================== */

.card {
  background: #fff;

  border: 1px solid var(--border);
  border-radius: 23px;

  box-shadow:
    0 10px 30px
    rgba(31, 48, 69, .055);
}

.add-card {
  margin-bottom: 27px;

  padding: 19px;
}

.section-heading,
.list-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin-bottom: 17px;
}

.section-eyebrow {
  display: block;

  color: var(--blue);

  font-size: 8px;
  font-weight: 850;

  letter-spacing: 1.5px;
}

.section-heading h2,
.list-heading h2 {
  margin: 3px 0 0;

  color: var(--black);

  font-size: 18px;
  font-weight: 850;
}

.plus-icon {
  width: 39px;
  height: 39px;

  display: grid;
  place-items: center;

  color: var(--blue);
  background: #edf4ff;

  border-radius: 13px;

  font-size: 25px;
}

/* =====================================================
   FIELD
===================================================== */

.field {
  display: block;

  margin-bottom: 13px;
}

.field > span {
  display: block;

  margin:
    0
    0
    7px
    2px;

  color: #53657a;

  font-size: 10px;
  font-weight: 800;
}

.input-shell {
  display: flex;
  align-items: center;

  gap: 10px;

  padding: 0 13px;

  background: #f5f8fc;

  border:
    1.5px solid
    #e0e7ef;

  border-radius: 15px;

  transition: .2s;
}

.input-shell:focus-within {
  background: #fff;

  border-color:
    rgba(23, 108, 245, .5);

  box-shadow:
    0 0 0 4px
    rgba(23, 108, 245, .08);
}

.input-icon {
  width: 19px;
  height: 19px;

  color: #7f8ea2;
}

.input-icon svg {
  width: 100%;
  height: 100%;
}

.input-shell input {
  width: 100%;
  height: 52px;

  padding: 0;

  color: #203047;
  background: transparent;

  border: 0;
  outline: 0;

  font-size: 12px;
}

.input-shell input::placeholder {
  color: #9ca8b6;
}

/* =====================================================
   UPLOAD
===================================================== */

.upload-area {
  position: relative;

  min-height: 145px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  padding: 16px;

  color: #32516f;
  background: #f5f9ff;

  border:
    1.5px dashed
    #a9c9ef;

  border-radius: 18px;

  text-align: center;

  cursor: pointer;

  transition: .2s;
}

.upload-area:hover {
  border-color: var(--blue);

  background: #f0f6ff;
}

.upload-area.selected {
  border-style: solid;

  border-color: #a8e0c1;

  background: #f3fcf7;
}

.upload-area input {
  position: absolute;

  width: 1px;
  height: 1px;

  opacity: 0;

  pointer-events: none;
}

.upload-icon {
  width: 48px;
  height: 48px;

  display: grid;
  place-items: center;

  margin-bottom: 9px;

  color: #fff;
  background: var(--blue);

  border-radius: 15px;

  box-shadow:
    0 9px 20px
    rgba(23, 108, 245, .2);
}

.upload-icon svg {
  width: 22px;
  height: 22px;
}

.upload-area > strong {
  font-size: 11px;
  font-weight: 850;
}

.upload-area > small {
  margin-top: 3px;

  color: #8796a8;

  font-size: 8px;
}

.selected-check {
  width: 45px;
  height: 45px;

  display: grid;
  place-items: center;

  margin-bottom: 9px;

  color: #fff;
  background: #20a966;

  border-radius: 50%;

  font-size: 18px;
  font-weight: 900;
}

.selected-info {
  max-width: 100%;
}

.selected-info strong {
  display: block;

  max-width: 270px;

  overflow: hidden;

  color: #28533f;

  font-size: 11px;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.selected-info small {
  display: block;

  margin-top: 3px;

  color: #6f8b7c;

  font-size: 9px;
}

.selected-info span {
  display: block;

  margin-top: 6px;

  color: #23865b;

  font-size: 8px;
}

/* =====================================================
   ADD BUTTON
===================================================== */

.primary-button {
  position: relative;

  width: 100%;
  min-height: 57px;

  display: flex;
  align-items: center;
  justify-content: center;

  gap: 9px;

  margin-top: 15px;

  color: #fff;

  background:
    linear-gradient(
      135deg,
      #2177ff,
      #1761eb
    );

  border: 0;
  border-radius: 999px;

  box-shadow:
    0 13px 28px
    rgba(23, 108, 245, .22);

  font-size: 13px;
  font-weight: 800;

  cursor: pointer;
}

.primary-button:disabled {
  opacity: .6;

  cursor: not-allowed;
}

.primary-button svg {
  width: 19px;
  height: 19px;
}

.button-spinner {
  width: 19px;
  height: 19px;

  border:
    2.5px solid
    rgba(255, 255, 255, .36);

  border-top-color: #fff;

  border-radius: 50%;

  animation:
    loadingSpin .7s linear infinite;
}

/* =====================================================
   LIST
===================================================== */

.documents-section {
  margin-top: 4px;
}

.count-badge {
  min-width: 33px;
  height: 29px;

  display: grid;
  place-items: center;

  padding: 0 8px;

  color: var(--blue);
  background: #eaf2ff;

  border-radius: 10px;

  font-size: 11px;
  font-weight: 850;
}

.documents-card {
  overflow: hidden;
}

.document-row {
  min-height: 75px;

  display: grid;

  grid-template-columns:
    48px
    minmax(0, 1fr)
    auto;

  align-items: center;

  gap: 11px;

  padding: 11px 15px;

  border-bottom:
    1px solid #edf0f4;
}

.document-row:last-child {
  border-bottom: 0;
}

.file-type {
  width: 46px;
  height: 46px;

  display: grid;
  place-items: center;

  color: #2172c3;
  background: #e8f3ff;

  border-radius: 14px;

  font-size: 9px;
  font-weight: 900;
}

.file-type.pdf {
  color: #ce4545;
  background: #ffeded;
}

.document-info {
  min-width: 0;
}

.document-info strong {
  display: block;

  overflow: hidden;

  color: #25364a;

  font-size: 11px;
  font-weight: 850;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.document-info span {
  display: block;

  margin-top: 3px;

  color: #8190a1;

  font-size: 8px;
}

.document-info small {
  display: inline-block;

  margin-top: 5px;
  padding: 3px 6px;

  color: #6c7d90;
  background: #f0f3f6;

  border-radius: 6px;

  font-size: 7px;
}

.open-button {
  display: flex;
  align-items: center;

  gap: 5px;

  padding: 7px 9px;

  color: var(--blue);
  background: #edf4ff;

  border: 0;
  border-radius: 10px;

  font-size: 9px;
  font-weight: 800;

  cursor: pointer;
}

.open-button b {
  font-size: 17px;
  font-weight: 400;
}

/* =====================================================
   EMPTY
===================================================== */

.empty-card {
  padding: 30px 15px;

  text-align: center;
}

.empty-icon {
  width: 58px;
  height: 58px;

  display: grid;
  place-items: center;

  margin: 0 auto 11px;

  color: var(--blue);
  background: #eaf3ff;

  border-radius: 18px;
}

.empty-icon svg {
  width: 27px;
  height: 27px;
}

.empty-card h3 {
  margin: 0;

  color: #25384d;

  font-size: 14px;
}

.empty-card p {
  margin: 5px 0 0;

  color: #8492a2;

  font-size: 9px;
}

/* =====================================================
   PREVIEW
===================================================== */

.preview-overlay {
  position: fixed;
  inset: 0;

  z-index: 999999;

  display: flex;
  align-items: center;
  justify-content: center;

  padding: 16px;

  background:
    rgba(8, 18, 31, .72);

  backdrop-filter: blur(9px);
}

.preview-modal {
  width:
    min(720px, 100%);

  max-height: 90dvh;

  display: flex;
  flex-direction: column;

  overflow: hidden;

  background: #fff;

  border:
    1px solid
    rgba(255, 255, 255, .3);

  border-radius: 24px;

  box-shadow:
    0 30px 90px
    rgba(0, 16, 35, .4);
}

.preview-head {
  display: flex;
  align-items: center;
  justify-content: space-between;

  gap: 15px;

  padding: 15px 17px;

  border-bottom:
    1px solid #e7ecf1;
}

.preview-head span {
  color: var(--blue);

  font-size: 8px;
  font-weight: 850;

  letter-spacing: 1px;
}

.preview-head h3 {
  max-width: 520px;

  margin: 3px 0 0;

  overflow: hidden;

  color: #1a2c40;

  font-size: 15px;
  font-weight: 850;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.close-preview {
  width: 39px;
  height: 39px;

  flex: 0 0 39px;

  display: grid;
  place-items: center;

  color: #53657a;
  background: #eef2f5;

  border: 0;
  border-radius: 12px;

  font-size: 25px;

  cursor: pointer;
}

.preview-body {
  min-height: 260px;

  flex: 1;

  overflow: auto;

  background: #e8edf2;
}

.preview-image {
  display: block;

  width: 100%;
  height: auto;

  max-height: 68dvh;

  margin: auto;

  object-fit: contain;

  background: #162331;
}

.preview-pdf {
  display: block;

  width: 100%;
  height: 68dvh;

  border: 0;

  background: #fff;
}

.unsupported-preview {
  min-height: 330px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  gap: 10px;

  color: #627489;

  text-align: center;
}

.unsupported-preview div {
  width: 66px;
  height: 66px;

  display: grid;
  place-items: center;

  color: #fff;
  background: var(--blue);

  border-radius: 18px;

  font-size: 13px;
  font-weight: 900;
}

.unsupported-preview strong {
  font-size: 11px;
}

.preview-actions {
  display: grid;

  grid-template-columns:
    1fr
    1.4fr;

  gap: 9px;

  padding: 12px 15px;

  background: #fff;

  border-top:
    1px solid #e7ecf1;
}

.preview-actions button {
  min-height: 45px;

  border: 0;
  border-radius: 13px;

  font-size: 11px;
  font-weight: 850;

  cursor: pointer;
}

.preview-secondary {
  color: #405b75;
  background: #edf2f6;
}

.preview-primary {
  color: #fff;

  background:
    linear-gradient(
      135deg,
      #2177ff,
      #1761eb
    );
}

.preview-enter-active,
.preview-leave-active {
  transition: opacity .2s ease;
}

.preview-enter-from,
.preview-leave-to {
  opacity: 0;
}

/* =====================================================
   MOBILE
===================================================== */

@media (max-width: 400px) {
  .page-content {
    padding-right: 13px;
    padding-left: 13px;
  }

  .brand-header {
    margin-bottom: 23px;
  }

  .vehicle-card {
    min-height: 158px;

    padding: 17px;
  }

  .vehicle-copy h2 {
    font-size: 18px;
  }

  .vehicle-visual {
    right: -49px;

    width: 72%;
  }

  .add-card {
    padding: 16px;
  }

  .document-row {
    grid-template-columns:
      43px
      minmax(0, 1fr)
      auto;

    padding-right: 12px;
    padding-left: 12px;
  }

  .file-type {
    width: 42px;
    height: 42px;
  }
}

@media (max-width: 350px) {
  .open-button span {
    display: none;
  }

  .open-button {
    width: 32px;

    justify-content: center;

    padding-right: 0;
    padding-left: 0;
  }

  .vehicle-copy {
    width: 63%;
  }
}
/* =====================================================
   READABILITY UPDATE
   Documents.vue
===================================================== */

/* Brand */
.brand-name {
  font-size: 23px;
}

/* =====================================================
   PAGE HEADER
===================================================== */

.eyebrow {
  font-size: 10px;
}

.page-title h1 {
  font-size: 30px;
}

.page-title p {
  margin-top: 5px;
  font-size: 12px;
  line-height: 1.5;
}

/* =====================================================
   VEHICLE CARD
===================================================== */

.section-label {
  font-size: 11px;
}

.vehicle-copy h2 {
  margin-top: 7px;
  font-size: 22px;
}

.vehicle-copy p {
  margin-top: 6px;
  font-size: 11px;
}

.document-count {
  padding: 7px 11px;
  font-size: 10px;
}

/* =====================================================
   SECTION HEADING
===================================================== */

.section-eyebrow {
  font-size: 10px;
}

.section-heading h2,
.list-heading h2 {
  margin-top: 4px;
  font-size: 20px;
}

/* จำนวนเอกสาร */
.count-badge {
  min-width: 36px;
  height: 31px;
  font-size: 12px;
}

/* =====================================================
   FORM LABEL
===================================================== */

.field > span {
  margin-bottom: 8px;
  font-size: 12px;
}

/* =====================================================
   INPUT
===================================================== */

.input-shell {
  border-radius: 16px;
}

.input-shell input {
  height: 55px;
  font-size: 14px;
}

.input-shell input::placeholder {
  font-size: 13px;
}

.input-icon {
  width: 21px;
  height: 21px;
}

/* =====================================================
   UPLOAD AREA
===================================================== */

.upload-area {
  min-height: 155px;
}

.upload-area > strong {
  font-size: 13px;
}

.upload-area > small {
  margin-top: 5px;
  font-size: 10px;
  line-height: 1.4;
}

.upload-icon {
  width: 52px;
  height: 52px;
  margin-bottom: 10px;
}

/* =====================================================
   SELECTED FILE
===================================================== */

.selected-info strong {
  max-width: 300px;
  font-size: 12px;
}

.selected-info small {
  margin-top: 4px;
  font-size: 10px;
}

.selected-info span {
  margin-top: 7px;
  font-size: 10px;
}

/* =====================================================
   ADD DOCUMENT BUTTON
===================================================== */

.primary-button {
  min-height: 59px;
  margin-top: 17px;
  font-size: 13px;
}

/* =====================================================
   MESSAGE
===================================================== */

.message-box {
  padding: 13px 14px;
  font-size: 12px;
  line-height: 1.5;
}

/* =====================================================
   DOCUMENT LIST
===================================================== */

.document-row {
  min-height: 82px;
}

.document-info strong {
  font-size: 13px;
}

.document-info span {
  margin-top: 4px;
  font-size: 10px;
}

.document-info small {
  margin-top: 5px;
  padding: 3px 7px;
  font-size: 9px;
}

/* PDF / IMG icon */
.file-type {
  width: 48px;
  height: 48px;
  font-size: 10px;
}

/* ปุ่มเปิด */
.open-button {
  min-height: 36px;
  padding: 8px 10px;
  font-size: 11px;
}

.open-button b {
  font-size: 18px;
}

/* =====================================================
   EMPTY STATE
===================================================== */

.empty-card {
  padding-top: 34px;
  padding-bottom: 34px;
}

.empty-card h3 {
  font-size: 16px;
}

.empty-card p {
  margin-top: 6px;
  font-size: 11px;
  line-height: 1.5;
}

/* =====================================================
   LOADING SCREEN
===================================================== */

.loading-brand {
  font-size: 40px;
}

.loading-caption {
  font-size: 9px;
}

.loading-info strong {
  font-size: 13px;
}

.loading-info small {
  margin-top: 3px;
  font-size: 10px;
}

/* =====================================================
   DOCUMENT PREVIEW
===================================================== */

.preview-head span {
  font-size: 9px;
}

.preview-head h3 {
  margin-top: 4px;
  font-size: 17px;
}

.unsupported-preview strong {
  font-size: 13px;
}

.preview-actions button {
  min-height: 49px;
  font-size: 12px;
}

/* =====================================================
   TABLET / NORMAL PHONE
===================================================== */

@media (max-width: 520px) {

  .page-title h1 {
    font-size: 29px;
  }

  .section-heading h2,
  .list-heading h2 {
    font-size: 19px;
  }

  .document-info strong {
    font-size: 12px;
  }

  .document-info span {
    font-size: 10px;
  }
}

/* =====================================================
   SMALL PHONE
   รักษาตัวหนังสือไม่ให้เล็กเกินไป
===================================================== */

@media (max-width: 400px) {

  .page-content {
    padding-left: 13px;
    padding-right: 13px;
  }

  .page-title h1 {
    font-size: 27px;
  }

  .page-title p {
    font-size: 11px;
  }

  .vehicle-copy h2 {
    font-size: 20px;
  }

  .vehicle-copy p {
    font-size: 10px;
  }

  .section-heading h2,
  .list-heading h2 {
    font-size: 18px;
  }

  .section-eyebrow {
    font-size: 9px;
  }

  .field > span {
    font-size: 11px;
  }

  .input-shell input {
    font-size: 13px;
  }

  .upload-area > strong {
    font-size: 12px;
  }

  .upload-area > small {
    font-size: 9px;
  }

  .primary-button {
    font-size: 12px;
  }

  .document-info strong {
    font-size: 12px;
  }

  .document-info span {
    font-size: 9px;
  }

  .document-info small {
    font-size: 8.5px;
  }
}

/* =====================================================
   VERY SMALL PHONE
===================================================== */

@media (max-width: 350px) {

  .page-content {
    padding-left: 11px;
    padding-right: 11px;
  }

  .page-header {
    grid-template-columns:
      40px
      minmax(0, 1fr)
      40px;

    gap: 9px;
  }

  .back-button,
  .document-header-icon {
    width: 40px;
    height: 40px;
  }

  .page-title h1 {
    font-size: 25px;
  }

  .page-title p {
    font-size: 10px;
  }

  .vehicle-copy h2 {
    font-size: 19px;
  }

  .document-row {
    grid-template-columns:
      43px
      minmax(0, 1fr)
      34px;

    gap: 8px;
  }

  .file-type {
    width: 43px;
    height: 43px;
  }

  .document-info strong {
    font-size: 11px;
  }

  .document-info span {
    font-size: 9px;
  }

  .open-button {
    width: 34px;
    padding: 0;
    justify-content: center;
  }

  .open-button span {
    display: none;
  }
}
</style>