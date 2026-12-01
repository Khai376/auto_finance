<script setup>
import {
  computed,
  onBeforeUnmount,
  onMounted,
  ref
} from 'vue'

import {
  useRoute,
  useRouter
} from 'vue-router'

import { supabase } from '../supabase.js'
import { useContract } from '../composables/useContract.js'
import BottomNav from '../components/BottomNav.vue'
import teslaCar from '../assets/tesla-model-3.png'

const route = useRoute()
const router = useRouter()

const {
  loading: contractLoading,
  error: contractError,
  user,
  contract,
  role,
  memberNo,
  installments,
  load: loadContract
} = useContract()

const SLIP_BUCKET = 'payment-slips'

/* =====================================================
   PAYMENT STATE
===================================================== */

const loading = ref(true)
const submitting = ref(false)

const errorMessage = ref('')
const successMessage = ref('')

const installment = ref(null)
const existingSlip = ref(null)

const selectedFile = ref(null)
const previewUrl = ref('')
const existingSlipUrl = ref('')

const note = ref('')
const fileInput = ref(null)

/* =====================================================
   ADDITIONAL DOCUMENT STATE
===================================================== */

const documents = ref([])

const documentFile = ref(null)
const documentName = ref('')
const documentType = ref('receipt')

const documentSaving = ref(false)
const documentInputKey = ref(0)

const documentTypes = [
  {
    value: 'receipt',
    label: 'ใบเสร็จรับเงิน'
  },
  {
    value: 'tax_invoice',
    label: 'ใบกำกับภาษี'
  },
  {
    value: 'certificate',
    label: 'หนังสือรับรอง'
  },
  {
    value: 'other',
    label: 'เอกสารอื่น'
  }
]

/* =====================================================
   COMPUTED
===================================================== */

const installmentId = computed(() =>
  String(route.params.id || '').trim()
)

const paymentAmount = computed(() =>
  Number(installment.value?.amount || 0)
)

const hasSlip = computed(() =>
  Boolean(existingSlip.value?.id)
)

const isOwner = computed(() =>
  role.value === 'owner'
)

const canSubmit = computed(() =>
  Boolean(installment.value?.id) &&
  Boolean(selectedFile.value) &&
  !hasSlip.value &&
  !submitting.value
)

const statusText = computed(() =>
  ({
    pending: 'รอชำระ',
    partial: 'ชำระบางส่วน',
    submitted: 'รอตรวจสอบ',
    paid: 'ชำระแล้ว',
    rejected: 'ไม่อนุมัติ'
  })[installment.value?.status] ||
  installment.value?.status ||
  '-'
)

const documentFileName = computed(() =>
  documentFile.value?.name || ''
)

const documentFileSize = computed(() =>
  formatFileSize(documentFile.value?.size)
)

/* =====================================================
   FORMAT
===================================================== */

const money = (value) =>
  new Intl.NumberFormat('th-TH', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  }).format(Number(value || 0))

const formatFileSize = (bytes) => {
  const size = Number(bytes || 0)

  if (!size) return '-'

  if (size < 1024) {
    return `${size} B`
  }

  if (size < 1024 * 1024) {
    return `${(size / 1024).toFixed(1)} KB`
  }

  return `${(
    size /
    (1024 * 1024)
  ).toFixed(1)} MB`
}

const formatDate = (value) => {
  if (!value) return '-'

  const date = new Date(
    `${value}T00:00:00`
  )

  if (Number.isNaN(date.getTime())) {
    return value
  }

  return new Intl.DateTimeFormat(
    'th-TH',
    {
      day: 'numeric',
      month: 'short',
      year: 'numeric'
    }
  ).format(date)
}

const formatDateTime = (value) => {
  if (!value) return '-'

  const date = new Date(value)

  if (Number.isNaN(date.getTime())) {
    return value
  }

  return new Intl.DateTimeFormat(
    'th-TH',
    {
      dateStyle: 'medium',
      timeStyle: 'short'
    }
  ).format(date)
}

const documentTypeText = (type) =>
  documentTypes.find(
    (item) => item.value === type
  )?.label || 'เอกสาร'

const documentIcon = (doc) => {
  const mime = String(
    doc?.mime_type || ''
  ).toLowerCase()

  if (mime.includes('pdf')) {
    return 'PDF'
  }

  if (mime.startsWith('image/')) {
    return 'IMG'
  }

  return 'DOC'
}

/* =====================================================
   MESSAGES
===================================================== */

const clearMessages = () => {
  errorMessage.value = ''
  successMessage.value = ''
}

/* =====================================================
   PREVIEW
===================================================== */

const revokePreview = () => {
  if (!previewUrl.value) return

  URL.revokeObjectURL(
    previewUrl.value
  )

  previewUrl.value = ''
}

/* =====================================================
   INSTALLMENT
===================================================== */

const loadInstallment = () => {
  const found =
    installments.value.find(
      (item) =>
        String(item.id) ===
        installmentId.value
    )

  if (!found) {
    throw new Error(
      'ไม่พบข้อมูลงวดที่ต้องการชำระ'
    )
  }

  installment.value = found
}

/* =====================================================
   SIGNED URL
===================================================== */

const createSignedUrl = async (
  storagePath,
  expires = 3600
) => {
  if (!storagePath) return ''

  const {
    data,
    error
  } = await supabase.storage
    .from(SLIP_BUCKET)
    .createSignedUrl(
      storagePath,
      expires
    )

  if (error) {
    throw error
  }

  return data?.signedUrl || ''
}

const createSlipUrl = async (
  storagePath
) => {
  if (!storagePath) {
    existingSlipUrl.value = ''
    return
  }

  try {
    existingSlipUrl.value =
      await createSignedUrl(
        storagePath
      )
  } catch (error) {
    console.error(
      'createSlipUrl:',
      error
    )

    existingSlipUrl.value = ''
  }
}

/* =====================================================
   EXISTING SLIP
===================================================== */

const loadExistingSlip = async () => {
  existingSlip.value = null
  existingSlipUrl.value = ''

  const {
    data,
    error
  } = await supabase
    .from('installment_slips')
    .select(`
      id,
      installment_id,
      uploaded_by,
      amount,
      storage_path,
      file_name,
      mime_type,
      file_size,
      note,
      created_at
    `)
    .eq(
      'installment_id',
      installmentId.value
    )
    .maybeSingle()

  if (error) {
    throw error
  }

  existingSlip.value =
    data || null

  if (data?.storage_path) {
    await createSlipUrl(
      data.storage_path
    )
  }
}

/* =====================================================
   ADDITIONAL DOCUMENTS
===================================================== */

const loadDocuments = async () => {
  if (!installment.value?.id) {
    documents.value = []
    return
  }

  const {
    data,
    error
  } = await supabase
    .from('installment_documents')
    .select(`
      id,
      installment_id,
      uploaded_by,
      name,
      document_type,
      storage_path,
      file_name,
      mime_type,
      file_size,
      created_at
    `)
    .eq(
      'installment_id',
      installment.value.id
    )
    .order(
      'created_at',
      {
        ascending: false
      }
    )

  if (error) {
    throw error
  }

  documents.value = data || []
}

/* =====================================================
   LOAD PAGE
===================================================== */

const loadPage = async () => {
  loading.value = true
  clearMessages()

  try {
    const ok =
      await loadContract()

    if (!ok) {
      throw new Error(
        contractError.value ||
        'ไม่สามารถโหลดข้อมูลสัญญาได้'
      )
    }

    loadInstallment()

    /*
      โหลดสลิป + เอกสารพร้อมกัน
    */
    await Promise.all([
      loadExistingSlip(),
      loadDocuments()
    ])
  } catch (error) {
    console.error(
      'Payment.loadPage:',
      error
    )

    errorMessage.value =
      error?.message ||
      'โหลดข้อมูลไม่สำเร็จ'
  } finally {
    loading.value = false
  }
}

/* =====================================================
   SLIP FILE
===================================================== */

const handleFileChange = (
  event
) => {
  clearMessages()
  revokePreview()

  const file =
    event.target.files?.[0]

  if (!file) {
    selectedFile.value = null
    return
  }

  const allowedTypes = [
    'image/jpeg',
    'image/png',
    'image/webp'
  ]

  if (
    !allowedTypes.includes(
      file.type
    )
  ) {
    selectedFile.value = null
    event.target.value = ''

    errorMessage.value =
      'รองรับเฉพาะไฟล์ JPG, PNG และ WEBP'

    return
  }

  if (
    file.size >
    10 * 1024 * 1024
  ) {
    selectedFile.value = null
    event.target.value = ''

    errorMessage.value =
      'ไฟล์ต้องมีขนาดไม่เกิน 10 MB'

    return
  }

  selectedFile.value = file

  previewUrl.value =
    URL.createObjectURL(file)
}

const removeSelectedFile = () => {
  selectedFile.value = null

  revokePreview()

  if (fileInput.value) {
    fileInput.value.value = ''
  }
}

/* =====================================================
   DOCUMENT FILE
===================================================== */

const handleDocumentFile = (
  event
) => {
  clearMessages()

  const selected =
    event.target.files?.[0]

  if (!selected) {
    documentFile.value = null
    return
  }

  const allowedTypes = [
    'image/jpeg',
    'image/png',
    'image/webp',
    'application/pdf'
  ]

  if (
    !allowedTypes.includes(
      selected.type
    )
  ) {
    documentFile.value = null
    event.target.value = ''

    errorMessage.value =
      'เอกสารรองรับ JPG, PNG, WEBP และ PDF'

    return
  }

  if (
    selected.size >
    20 * 1024 * 1024
  ) {
    documentFile.value = null
    event.target.value = ''

    errorMessage.value =
      'เอกสารต้องมีขนาดไม่เกิน 20 MB'

    return
  }

  documentFile.value = selected
}

const resetDocumentForm = () => {
  documentFile.value = null
  documentName.value = ''
  documentType.value = 'receipt'

  documentInputKey.value += 1
}

/* =====================================================
   STORAGE PATH
===================================================== */

const getContractId = () => {
  return String(
    installment.value?.contract_id ||
    contract.value?.id ||
    ''
  ).trim()
}

const buildStoragePath = (
  file
) => {
  const extension =
    file.name
      .split('.')
      .pop()
      ?.toLowerCase()
      .replace(
        /[^a-z0-9]/g,
        ''
      ) || 'jpg'

  const contractId =
    getContractId()

  const userId =
    String(
      user.value?.id || ''
    ).trim()

  if (!contractId) {
    throw new Error(
      'ไม่พบ Contract ID'
    )
  }

  if (!userId) {
    throw new Error(
      'ไม่พบ User ID'
    )
  }

  return `${contractId}/${installmentId.value}/${userId}_${Date.now()}.${extension}`
}

const buildDocumentPath = (
  file
) => {
  const extension =
    file.name
      .split('.')
      .pop()
      ?.toLowerCase()
      .replace(
        /[^a-z0-9]/g,
        ''
      ) || 'bin'

  const contractId =
    getContractId()

  const userId =
    String(
      user.value?.id || ''
    ).trim()

  if (!contractId) {
    throw new Error(
      'ไม่พบ Contract ID'
    )
  }

  if (!userId) {
    throw new Error(
      'ไม่พบ User ID'
    )
  }

  return `${contractId}/${installmentId.value}/documents/${userId}_${Date.now()}.${extension}`
}

const removeStorageFile =
  async (path) => {
    if (!path) return

    const {
      error
    } = await supabase.storage
      .from(SLIP_BUCKET)
      .remove([path])

    if (error) {
      console.error(
        'removeStorageFile:',
        error
      )
    }
  }

/* =====================================================
   ADD DOCUMENT
===================================================== */

const addInstallmentDocument =
  async () => {
    clearMessages()

    if (
      !documentName.value.trim()
    ) {
      errorMessage.value =
        'กรุณาระบุชื่อเอกสาร'

      return
    }

    if (!documentFile.value) {
      errorMessage.value =
        'กรุณาเลือกไฟล์เอกสาร'

      return
    }

    if (
      !installment.value?.id ||
      !user.value?.id
    ) {
      errorMessage.value =
        'ไม่พบข้อมูลงวดหรือผู้ใช้งาน'

      return
    }

    documentSaving.value = true

    let uploadedPath = ''

    try {
      uploadedPath =
        buildDocumentPath(
          documentFile.value
        )

      const {
        error: uploadError
      } = await supabase.storage
        .from(SLIP_BUCKET)
        .upload(
          uploadedPath,
          documentFile.value,
          {
            cacheControl:
              '3600',

            upsert: false,

            contentType:
              documentFile
                .value
                .type ||
              undefined
          }
        )

      if (uploadError) {
        throw uploadError
      }

      const {
        error: insertError
      } = await supabase
        .from(
          'installment_documents'
        )
        .insert({
          installment_id:
            installment.value.id,

          uploaded_by:
            user.value.id,

          name:
            documentName.value.trim(),

          document_type:
            documentType.value,

          storage_path:
            uploadedPath,

          file_name:
            documentFile.value.name,

          mime_type:
            documentFile.value.type ||
            'application/octet-stream',

          file_size:
            documentFile.value.size
        })

      if (insertError) {
        await removeStorageFile(
          uploadedPath
        )

        throw insertError
      }

      resetDocumentForm()

      await loadDocuments()

      successMessage.value =
        'เพิ่มเอกสารเรียบร้อยแล้ว'
    } catch (error) {
      console.error(
        'Payment.addInstallmentDocument:',
        error
      )

      errorMessage.value =
        error?.message ||
        'เพิ่มเอกสารไม่สำเร็จ'
    } finally {
      documentSaving.value = false
    }
  }

/* =====================================================
   OPEN DOCUMENT
===================================================== */

const openDocument = async (
  doc
) => {
  clearMessages()

  try {
    const signedUrl =
      await createSignedUrl(
        doc.storage_path
      )

    if (!signedUrl) {
      throw new Error(
        'ไม่พบ URL เอกสาร'
      )
    }

    window.open(
      signedUrl,
      '_blank',
      'noopener,noreferrer'
    )
  } catch (error) {
    console.error(
      'Payment.openDocument:',
      error
    )

    errorMessage.value =
      error?.message ||
      'ไม่สามารถเปิดเอกสารได้'
  }
}

/* =====================================================
   OWNER APPROVE
===================================================== */

const approvePayment =
  async () => {
    if (
      !isOwner.value ||
      !existingSlip.value?.id ||
      installment.value?.status !==
        'submitted'
    ) {
      return
    }

    submitting.value = true
    clearMessages()

    try {
      const {
        error
      } = await supabase
        .from('installments')
        .update({
          status: 'paid',

          verified_at:
            new Date()
              .toISOString(),

          owner_note:
            'อนุมัติการชำระโดยผู้ผ่อนคนที่ 2'
        })
        .eq(
          'id',
          installment.value.id
        )
        .eq(
          'status',
          'submitted'
        )

      if (error) {
        throw error
      }

      await loadContract()

      loadInstallment()

      successMessage.value =
        'อนุมัติการชำระเรียบร้อยแล้ว'
    } catch (error) {
      console.error(
        'Payment.approvePayment:',
        error
      )

      errorMessage.value =
        error?.message ||
        'ไม่สามารถอนุมัติการชำระได้'
    } finally {
      submitting.value = false
    }
  }

/* =====================================================
   OWNER REJECT
===================================================== */

const rejectPayment =
  async () => {
    if (
      !isOwner.value ||
      !existingSlip.value?.id ||
      installment.value?.status !==
        'submitted'
    ) {
      return
    }

    submitting.value = true
    clearMessages()

    try {
      const {
        error
      } = await supabase
        .from('installments')
        .update({
          status: 'rejected',

          verified_at:
            new Date()
              .toISOString(),

          owner_note:
            'ไม่อนุมัติหลักฐานการชำระโดยผู้ผ่อนคนที่ 2'
        })
        .eq(
          'id',
          installment.value.id
        )
        .eq(
          'status',
          'submitted'
        )

      if (error) {
        throw error
      }

      await loadContract()
      loadInstallment()

      successMessage.value =
        'บันทึกผลไม่อนุมัติเรียบร้อยแล้ว'
    } catch (error) {
      console.error(
        'Payment.rejectPayment:',
        error
      )

      errorMessage.value =
        error?.message ||
        'ไม่สามารถบันทึกผลการตรวจสอบได้'
    } finally {
      submitting.value = false
    }
  }

/* =====================================================
   SUBMIT SLIP
===================================================== */

const submitPayment =
  async () => {
    if (submitting.value) {
      return
    }

    clearMessages()

    if (hasSlip.value) {
      errorMessage.value =
        'งวดนี้มีการแนบสลิปเรียบร้อยแล้ว'

      return
    }

    if (!selectedFile.value) {
      errorMessage.value =
        'กรุณาเลือกภาพสลิปก่อนบันทึก'

      return
    }

    if (
      !installment.value?.id
    ) {
      errorMessage.value =
        'ไม่พบข้อมูลงวดที่ต้องการชำระ'

      return
    }

    submitting.value = true

    let uploadedPath = ''

    try {
      /*
        กันการแนบซ้ำ
      */
      const {
        data: latestSlip,
        error: checkError
      } = await supabase
        .from('installment_slips')
        .select('id')
        .eq(
          'installment_id',
          installment.value.id
        )
        .maybeSingle()

      if (checkError) {
        throw checkError
      }

      if (latestSlip?.id) {
        await loadExistingSlip()

        throw new Error(
          'งวดนี้มีการแนบสลิปเรียบร้อยแล้ว'
        )
      }

      uploadedPath =
        buildStoragePath(
          selectedFile.value
        )

      const {
        error: uploadError
      } = await supabase.storage
        .from(SLIP_BUCKET)
        .upload(
          uploadedPath,
          selectedFile.value,
          {
            cacheControl: '3600',
            upsert: false,
            contentType:
              selectedFile.value.type
          }
        )

      if (uploadError) {
        throw uploadError
      }

      const {
        data: savedSlip,
        error: insertError
      } = await supabase
        .from('installment_slips')
        .insert({
          installment_id:
            installment.value.id,

          amount:
            paymentAmount.value,

          storage_path:
            uploadedPath,

          file_name:
            selectedFile.value.name,

          mime_type:
            selectedFile.value.type,

          file_size:
            selectedFile.value.size,

          note:
            note.value.trim() ||
            null
        })
        .select(`
          id,
          installment_id,
          uploaded_by,
          amount,
          storage_path,
          file_name,
          mime_type,
          file_size,
          note,
          created_at
        `)
        .single()

      if (insertError) {
        if (
          insertError.code ===
          '23505'
        ) {
          await removeStorageFile(
            uploadedPath
          )

          uploadedPath = ''

          await loadExistingSlip()

          throw new Error(
            'งวดนี้มีการแนบสลิปเรียบร้อยแล้ว ไม่สามารถแนบซ้ำได้'
          )
        }

        throw insertError
      }

      existingSlip.value =
        savedSlip

      await createSlipUrl(
        savedSlip.storage_path
      )

      removeSelectedFile()
      note.value = ''

      await loadContract()
      loadInstallment()

      successMessage.value =
        'แนบสลิปเรียบร้อยแล้ว รอตรวจสอบการชำระ'
    } catch (error) {
      console.error(
        'Payment.submitPayment:',
        error
      )

      if (
        uploadedPath &&
        !existingSlip.value?.id
      ) {
        await removeStorageFile(
          uploadedPath
        )
      }

      errorMessage.value =
        error?.code === '23505'
          ? 'งวดนี้มีการแนบสลิปเรียบร้อยแล้ว ไม่สามารถแนบซ้ำได้'
          : error?.message ||
            'ไม่สามารถแนบสลิปได้'

      if (
        error?.code === '23505'
      ) {
        await loadExistingSlip()
      }
    } finally {
      submitting.value = false
    }
  }

/* =====================================================
   ROUTER / LIFECYCLE
===================================================== */

const goBack = () => {
  router.back()
}

onMounted(() => {
  loadPage()
})

onBeforeUnmount(() => {
  revokePreview()
})
</script>

<template>
  <main class="payment-page">

    <!-- ================================================
         LOADING
    ================================================= -->

    <section
      v-if="loading || contractLoading"
      class="loading-screen"
      aria-live="polite"
    >
      <div class="loading-decor decor-one"></div>
      <div class="loading-decor decor-two"></div>

      <div class="loading-content">

        <div class="mitsubishi-logo logo-large">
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
              กำลังโหลดข้อมูลการชำระ
            </strong>

            <small>
              กรุณารอสักครู่...
            </small>
          </div>

        </div>

      </div>
    </section>


    <!-- ================================================
         ERROR PAGE
    ================================================= -->

    <section
      v-else-if="!installment"
      class="state-page"
    >
      <div class="state-card">

        <div class="error-icon">
          !
        </div>

        <h2>
          ไม่สามารถโหลดข้อมูลได้
        </h2>

        <p>
          {{
            errorMessage ||
            contractError ||
            'ไม่พบข้อมูลค่างวด'
          }}
        </p>

        <button
          type="button"
          class="retry-button"
          @click="loadPage"
        >
          ลองโหลดอีกครั้ง
        </button>

      </div>
    </section>


    <!-- ================================================
         CONTENT
    ================================================= -->

    <template v-else>

      <div class="page-content">

        <!-- BRAND -->

        <header class="brand-header">

          <div class="brand-row">

            <div class="mitsubishi-logo logo-small">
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


        <!-- PAGE HEADER -->

        <header class="page-header">

          <button
            type="button"
            class="back-button"
            @click="goBack"
          >
            ‹
          </button>

          <div>

            <div class="eyebrow">
              PAYMENT
            </div>

            <h1>
              ชำระค่างวด
            </h1>

            <p>
              แนบหลักฐานและเอกสารการชำระ
            </p>

          </div>

          <div class="header-icon">
            ▱
          </div>

        </header>


        <!-- VEHICLE -->

        <section
          v-if="contract"
          class="vehicle-card"
        >

          <div class="vehicle-copy">

            <span>
              รถในสัญญา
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

          </div>

          <img
            :src="teslaCar"
            class="vehicle-image"
            alt="รถในสัญญา"
            draggable="false"
          >

        </section>


        <!-- INSTALLMENT -->

        <section class="card installment-card">

          <div class="installment-top">

            <span>
              งวดปัจจุบัน
            </span>

            <em
              :class="[
                'status-pill',
                installment.status
              ]"
            >
              {{ statusText }}
            </em>

          </div>


          <div class="installment-main">

            <div class="installment-box">

              <small>
                งวดที่
              </small>

              <strong>
                {{
                  installment.installment_no
                }}
              </strong>

            </div>

            <div class="amount-info">

              <span>
                ยอดที่ต้องชำระ
              </span>

              <h2>
                {{
                  money(
                    installment.amount
                  )
                }}
                <small>บาท</small>
              </h2>

              <p>
                กำหนดชำระ
                {{
                  formatDate(
                    installment.due_date
                  )
                }}
              </p>

            </div>

          </div>

        </section>


        <!-- SUCCESS -->

        <div
          v-if="successMessage"
          class="message success-message"
        >
          <span>✓</span>

          <div>
            {{ successMessage }}
          </div>
        </div>


        <!-- ERROR -->

        <div
          v-if="errorMessage"
          class="message error-message"
        >
          <span>!</span>

          <div>
            {{ errorMessage }}
          </div>
        </div>


        <!-- ==========================================
             EXISTING SLIP
        =========================================== -->

        <section
          v-if="hasSlip"
          class="card slip-card"
        >

          <div class="slip-header">

            <div class="success-circle">
              ✓
            </div>

            <div>

              <span>
                PAYMENT SLIP
              </span>

              <h2>
                แนบสลิปแล้ว
              </h2>

              <p>
                มีหลักฐานการชำระของงวดนี้แล้ว
              </p>

            </div>

          </div>


          <a
            v-if="existingSlipUrl"
            :href="existingSlipUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="slip-preview"
          >

            <img
              v-if="
                existingSlip
                  ?.mime_type
                  ?.startsWith(
                    'image/'
                  )
              "
              :src="existingSlipUrl"
              alt="หลักฐานการชำระ"
            >

            <div
              v-else
              class="file-view"
            >
              <strong>
                {{
                  existingSlip.file_name
                }}
              </strong>
            </div>

          </a>


          <div class="slip-info">

            <div>
              <span>
                ยอดชำระ
              </span>

              <strong>
                {{
                  money(
                    existingSlip.amount
                  )
                }}
                บาท
              </strong>
            </div>

            <div>
              <span>
                วันที่แนบ
              </span>

              <strong>
                {{
                  formatDateTime(
                    existingSlip.created_at
                  )
                }}
              </strong>
            </div>

            <div>
              <span>
                ชื่อไฟล์
              </span>

              <strong>
                {{
                  existingSlip.file_name
                }}
              </strong>
            </div>

            <div>
              <span>
                ขนาด
              </span>

              <strong>
                {{
                  formatFileSize(
                    existingSlip.file_size
                  )
                }}
              </strong>
            </div>

          </div>


          <div
            v-if="existingSlip.note"
            class="existing-note"
          >
            <span>
              หมายเหตุ
            </span>

            <p>
              {{ existingSlip.note }}
            </p>
          </div>


          <a
            v-if="existingSlipUrl"
            :href="existingSlipUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="secondary-button"
          >
            ดูสลิปขนาดเต็ม
          </a>


          <!-- OWNER -->

          <div
            v-if="
              isOwner &&
              installment.status ===
                'submitted'
            "
            class="owner-box"
          >

            <h3>
              ตรวจสอบการชำระ
            </h3>

            <p>
              ตรวจสอบสลิปก่อนอนุมัติ
              หรือไม่อนุมัติเพื่อให้แก้ไข
            </p>

            <button
              type="button"
              class="approve-button"
              :disabled="submitting"
              @click="approvePayment"
            >
              {{
                submitting
                  ? 'กำลังบันทึก...'
                  : '✓ อนุมัติการชำระ'
              }}
            </button>

            <button
              type="button"
              class="reject-button"
              :disabled="submitting"
              @click="rejectPayment"
            >
              ✕ ไม่อนุมัติ
            </button>

          </div>

        </section>


        <!-- ==========================================
             UPLOAD SLIP
        =========================================== -->

        <section
          v-else
          class="card upload-card"
        >

          <div class="section-heading">

            <div>
              <span>
                PAYMENT PROOF
              </span>

              <h2>
                แนบหลักฐานการชำระ
              </h2>

              <p>
                ผู้ผ่อนคนที่ 1 หรือคนที่ 2
                สามารถแนบได้
              </p>
            </div>

          </div>


          <label
            class="upload-area"
            :class="{
              selected: !!previewUrl
            }"
          >

            <input
              ref="fileInput"
              type="file"
              accept="image/jpeg,image/png,image/webp"
              :disabled="submitting"
              @change="handleFileChange"
            >

            <template v-if="!previewUrl">

              <div class="upload-plus">
                +
              </div>

              <strong>
                เลือกภาพสลิป
              </strong>

              <small>
                JPG, PNG หรือ WEBP
              </small>

              <small>
                สูงสุด 10 MB
              </small>

            </template>

            <img
              v-else
              :src="previewUrl"
              alt="ภาพสลิปที่เลือก"
              class="preview-image"
            >

          </label>


          <div
            v-if="selectedFile"
            class="selected-file"
          >

            <div class="file-detail">

              <strong>
                {{ selectedFile.name }}
              </strong>

              <small>
                {{
                  formatFileSize(
                    selectedFile.size
                  )
                }}
              </small>

            </div>

            <button
              type="button"
              class="remove-file"
              :disabled="submitting"
              @click="removeSelectedFile"
            >
              ×
            </button>

          </div>


          <div class="form-group">

            <label>
              หมายเหตุ
              <small>
                (ไม่บังคับ)
              </small>
            </label>

            <textarea
              v-model="note"
              maxlength="500"
              rows="3"
              :disabled="submitting"
              placeholder="ระบุหมายเหตุเพิ่มเติม"
            ></textarea>

            <div class="count">
              {{ note.length }} / 500
            </div>

          </div>


          <div class="confirm-amount">

            <span>
              ยอดที่จะบันทึก
            </span>

            <strong>
              {{
                money(paymentAmount)
              }}
              <small>บาท</small>
            </strong>

          </div>


          <button
            type="button"
            class="primary-button"
            :disabled="!canSubmit"
            @click="submitPayment"
          >
            {{
              submitting
                ? 'กำลังบันทึก...'
                : `แนบสลิป ${money(paymentAmount)} บาท`
            }}
          </button>

          <p class="warning-text">
            1 งวดสามารถแนบสลิปได้เพียง 1 ครั้ง
          </p>

        </section>


        <!-- ==========================================
             ADDITIONAL DOCUMENTS
        =========================================== -->

        <section
          v-if="hasSlip"
          class="card documents-card"
        >

          <div class="documents-heading">

            <div>
              <span>
                PAYMENT DOCUMENTS
              </span>

              <h2>
                เอกสารเพิ่มเติม
              </h2>

              <p>
                เพิ่มใบเสร็จ ใบกำกับภาษี
                หรือเอกสารประกอบของงวดนี้
              </p>
            </div>

            <b>
              {{ documents.length }}
            </b>

          </div>


          <!-- DOCUMENT LIST -->

          <div
            v-if="documents.length"
            class="document-list"
          >

            <article
              v-for="doc in documents"
              :key="doc.id"
              class="document-row"
            >

              <div
                :class="[
                  'document-icon',
                  {
                    pdf:
                      String(
                        doc.mime_type ||
                        ''
                      ).includes('pdf')
                  }
                ]"
              >
                {{ documentIcon(doc) }}
              </div>


              <div class="document-detail">

                <strong>
                  {{ doc.name }}
                </strong>

                <span>
                  {{
                    documentTypeText(
                      doc.document_type
                    )
                  }}
                </span>

                <small>
                  {{
                    formatDateTime(
                      doc.created_at
                    )
                  }}
                  ·
                  {{
                    formatFileSize(
                      doc.file_size
                    )
                  }}
                </small>

              </div>


              <button
                type="button"
                class="document-open"
                @click="openDocument(doc)"
              >
                เปิด
                <b>›</b>
              </button>

            </article>

          </div>


          <div
            v-else
            class="document-empty"
          >
            ยังไม่มีเอกสารเพิ่มเติม
          </div>


          <div class="document-divider"></div>


          <!-- TYPE -->

          <label class="document-field">

            <span>
              ประเภทเอกสาร
            </span>

            <select
              v-model="documentType"
              :disabled="documentSaving"
            >

              <option
                v-for="type in documentTypes"
                :key="type.value"
                :value="type.value"
              >
                {{ type.label }}
              </option>

            </select>

          </label>


          <!-- NAME -->

          <label class="document-field">

            <span>
              ชื่อเอกสาร
            </span>

            <input
              v-model="documentName"
              type="text"
              maxlength="120"
              placeholder="เช่น ใบเสร็จงวดที่ 25"
              :disabled="documentSaving"
            >

          </label>


          <!-- FILE -->

          <label
            class="document-upload"
            :class="{
              selected:
                !!documentFile
            }"
          >

            <input
              :key="documentInputKey"
              type="file"
              accept="image/jpeg,image/png,image/webp,application/pdf"
              :disabled="documentSaving"
              @change="handleDocumentFile"
            >

            <template v-if="!documentFile">

              <div class="document-upload-plus">
                +
              </div>

              <strong>
                เลือกเอกสาร
              </strong>

              <small>
                JPG, PNG, WEBP หรือ PDF
                สูงสุด 20 MB
              </small>

            </template>

            <template v-else>

              <div class="document-selected">
                ✓
              </div>

              <strong>
                {{ documentFileName }}
              </strong>

              <small>
                {{ documentFileSize }}
              </small>

              <span>
                แตะเพื่อเปลี่ยนไฟล์
              </span>

            </template>

          </label>


          <button
            type="button"
            class="add-document-button"
            :disabled="
              documentSaving ||
              !documentFile ||
              !documentName.trim()
            "
            @click="addInstallmentDocument"
          >
            {{
              documentSaving
                ? 'กำลังเพิ่มเอกสาร...'
                : '+ เพิ่มเอกสาร'
            }}
          </button>

        </section>


        <!-- MEMBER -->

        <!-- <section class="member-card">

          <div>

            <strong>
              {{
                memberNo === 1
                  ? 'ผู้ผ่อนคนที่ 1'
                  : 'ผู้ผ่อนคนที่ 2'
              }}
            </strong>

            <small>
              ยอดที่แสดงเป็นยอดเต็มของงวด
            </small>

          </div>

        </section> -->

      </div>

      <BottomNav />

    </template>

  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

button,
input,
select,
textarea {
  font: inherit;
}

.payment-page {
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
      #fff,
      #f8fafc 270px,
      #f3f6f9
    );

  font-family:
    "Noto Sans Thai",
    "Sarabun",
    system-ui,
    sans-serif;
}

.page-content {
  width: min(100%, 520px);

  margin: auto;

  padding:
    25px
    16px
    115px;
}

/* =======================
   LOGO
======================= */

.mitsubishi-logo {
  position: relative;
}

.diamond {
  position: absolute;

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

/* =======================
   LOADING
======================= */

.loading-screen {
  position: fixed;
  inset: 0;

  z-index: 99999;

  display: grid;
  place-items: center;

  background:
    linear-gradient(
      145deg,
      #fff,
      #f7f9fc,
      #f1f5f9
    );

  overflow: hidden;
}

.loading-decor {
  position: absolute;

  width: 650px;
  height: 650px;

  border: 1px solid
    rgba(100,125,155,.08);

  border-radius: 46%;
}

.decor-one {
  top: -470px;
  right: -390px;
}

.decor-two {
  left: -410px;
  bottom: -490px;
}

.loading-content {
  display: flex;
  flex-direction: column;
  align-items: center;

  position: relative;
  z-index: 2;
}

.loading-brand {
  display: flex;

  margin-top: 21px;

  font-size: 38px;
  letter-spacing: -1.8px;
}

.loading-brand strong {
  font-weight: 850;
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

  margin-top: 50px;

  padding: 11px 18px;

  background: #fff;

  border: 1px solid #e1e7ee;
  border-radius: 999px;
}

.loading-spinner {
  width: 28px;
  height: 28px;

  border: 3px solid #dce3eb;
  border-top-color: var(--blue);

  border-radius: 50%;

  animation: spin .7s linear infinite;
}

.loading-info strong,
.loading-info small {
  display: block;
}

.loading-info strong {
  font-size: 11px;
}

.loading-info small {
  margin-top: 2px;

  color: #8b98a8;

  font-size: 8px;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* =======================
   STATE
======================= */

.state-page {
  min-height: 100dvh;

  display: grid;
  place-items: center;

  padding: 24px;
}

.state-card {
  width: min(100%,390px);

  padding: 30px 22px;

  text-align: center;

  background: #fff;

  border-radius: 24px;

  box-shadow:
    0 17px 45px
    rgba(31,48,69,.08);
}

.error-icon {
  width: 52px;
  height: 52px;

  display: grid;
  place-items: center;

  margin:
    0 auto 14px;

  color: #fff;
  background: #dc5050;

  border-radius: 17px;

  font-weight: 900;
}

.state-card h2 {
  margin: 0;

  font-size: 19px;
}

.state-card p {
  color: var(--muted);

  font-size: 11px;
}

.retry-button {
  min-width: 160px;
  height: 48px;

  margin-top: 15px;

  color: #fff;
  background: var(--blue);

  border: 0;
  border-radius: 999px;
}

/* =======================
   BRAND
======================= */

.brand-header {
  margin-bottom: 27px;
}

.brand-row {
  display: flex;
  align-items: center;

  gap: 10px;
}

.brand-name {
  display: flex;

  font-size: 21px;

  letter-spacing: -.8px;
}

.brand-name strong {
  font-weight: 850;
}

/* =======================
   HEADER
======================= */

.page-header {
  display: grid;

  grid-template-columns:
    44px 1fr 44px;

  align-items: center;

  gap: 12px;

  margin-bottom: 20px;
}

.back-button,
.header-icon {
  width: 44px;
  height: 44px;

  display: grid;
  place-items: center;

  border: 0;
  border-radius: 14px;

  color: #43566c;
  background: #eef2f6;
}

.back-button {
  font-size: 31px;
}

.header-icon {
  color: var(--blue);

  font-size: 21px;
}

.eyebrow {
  color: var(--blue);

  font-size: 8px;
  font-weight: 850;

  letter-spacing: 2px;
}

.page-header h1 {
  margin: 2px 0 0;

  font-size: 27px;
  font-weight: 850;
}

.page-header p {
  margin: 3px 0 0;

  color: var(--muted);

  font-size: 9px;
}

/* =======================
   VEHICLE
======================= */

.vehicle-card {
  position: relative;

  min-height: 160px;

  margin-bottom: 14px;

  padding: 19px;

  overflow: hidden;

  background: #fff;

  border: 1px solid var(--border);
  border-radius: 22px;
}

.vehicle-copy {
  width: 59%;

  position: relative;
  z-index: 2;
}

.vehicle-copy span {
  color: #718196;

  font-size: 9px;
}

.vehicle-copy h2 {
  margin: 5px 0 0;

  font-size: 20px;

  line-height: 1.2;
}

.vehicle-copy p {
  margin: 5px 0;

  color: #78889b;

  font-size: 9px;
}

.vehicle-image {
  position: absolute;

  right: -45px;
  bottom: -8px;

  width: 70%;
  max-height: 145px;

  object-fit: contain;

  filter:
    drop-shadow(
      0 14px 11px
      rgba(20,32,48,.15)
    );
}

/* =======================
   CARD
======================= */

.card {
  margin-bottom: 14px;

  padding: 19px;

  background: #fff;

  border: 1px solid var(--border);
  border-radius: 22px;

  box-shadow:
    0 9px 30px
    rgba(31,48,69,.05);
}

/* =======================
   INSTALLMENT
======================= */

.installment-top {
  display: flex;
  justify-content: space-between;

  margin-bottom: 14px;
}

.installment-top > span {
  color: #718196;

  font-size: 9px;
}

.installment-main {
  display: flex;
  align-items: center;

  gap: 14px;
}

.installment-box {
  width: 80px;
  height: 84px;

  flex: 0 0 80px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  color: var(--blue);
  background: #edf4ff;

  border-radius: 17px;
}

.installment-box small {
  font-size: 9px;
}

.installment-box strong {
  font-size: 34px;

  line-height: 1;
}

.amount-info span {
  color: #78889b;

  font-size: 9px;
}

.amount-info h2 {
  margin: 5px 0;

  font-size: 22px;
}

.amount-info h2 small {
  color: #718196;

  font-size: 10px;
}

.amount-info p {
  margin: 0;

  color: #78889b;

  font-size: 9px;
}

.status-pill {
  padding: 6px 9px;

  border-radius: 999px;

  font-size: 8px;
  font-style: normal;

  font-weight: 800;
}

.status-pill.pending,
.status-pill.partial {
  color: #b76d03;
  background: #fff1d2;
}

.status-pill.submitted {
  color: #176eb4;
  background: #e4f3ff;
}

.status-pill.paid {
  color: #16854d;
  background: #ddf8e9;
}

.status-pill.rejected {
  color: #c34343;
  background: #ffebeb;
}

/* =======================
   MESSAGES
======================= */

.message {
  display: flex;
  align-items: center;

  gap: 9px;

  margin-bottom: 13px;
  padding: 11px 13px;

  border-radius: 14px;

  font-size: 10px;
}

.message > span {
  width: 25px;
  height: 25px;

  display: grid;
  place-items: center;

  flex: 0 0 25px;

  color: #fff;

  border-radius: 50%;
}

.success-message {
  color: #177244;
  background: #e7f8ef;
}

.success-message > span {
  background: #22a965;
}

.error-message {
  color: #a33c3c;
  background: #ffeded;
}

.error-message > span {
  background: #df5555;
}

/* =======================
   SLIP
======================= */

.slip-header {
  display: flex;
  align-items: center;

  gap: 10px;

  margin-bottom: 14px;
}

.slip-header span {
  color: var(--blue);

  font-size: 8px;
}

.slip-header h2 {
  margin: 2px 0 0;

  color: #177244;

  font-size: 16px;
}

.slip-header p {
  margin: 2px 0;

  color: var(--muted);

  font-size: 9px;
}

.success-circle {
  width: 43px;
  height: 43px;

  display: grid;
  place-items: center;

  flex: 0 0 43px;

  color: #fff;
  background: #20a966;

  border-radius: 50%;
}

.slip-preview {
  display: block;

  overflow: hidden;

  border-radius: 16px;

  background: #edf2f5;
}

.slip-preview img {
  display: block;

  width: 100%;
  max-height: 420px;

  object-fit: contain;
}

.file-view {
  min-height: 150px;

  display: grid;
  place-items: center;

  color: #53697e;
}

.slip-info {
  margin-top: 12px;
}

.slip-info > div {
  display: flex;
  justify-content: space-between;

  gap: 12px;

  padding: 8px 0;

  border-bottom:
    1px solid #edf0f4;
}

.slip-info span {
  color: #78889b;

  font-size: 9px;
}

.slip-info strong {
  max-width: 65%;

  color: #344a61;

  text-align: right;

  overflow-wrap: anywhere;

  font-size: 9px;
}

.existing-note {
  margin-top: 11px;

  padding: 10px;

  background: #f5f7fa;

  border-radius: 12px;
}

.existing-note span {
  color: #78889b;

  font-size: 8px;
}

.existing-note p {
  margin: 3px 0 0;

  font-size: 10px;
}

.secondary-button {
  min-height: 47px;

  display: flex;
  align-items: center;
  justify-content: center;

  margin-top: 12px;

  color: var(--blue);
  background: #edf4ff;

  border-radius: 999px;

  text-decoration: none;

  font-size: 10px;
  font-weight: 800;
}

/* =======================
   OWNER
======================= */

.owner-box {
  margin-top: 15px;

  padding: 14px;

  background: #f4f8ff;

  border-radius: 16px;
}

.owner-box h3 {
  margin: 0;

  font-size: 12px;
}

.owner-box p {
  margin: 3px 0 12px;

  color: #75879a;

  font-size: 9px;
}

.approve-button,
.reject-button {
  width: 100%;
  min-height: 47px;

  border-radius: 999px;

  font-size: 10px;
  font-weight: 850;
}

.approve-button {
  color: #fff;
  background: #16975a;

  border: 0;
}

.reject-button {
  margin-top: 8px;

  color: #ca4141;
  background: #fff;

  border: 1px solid #efadad;
}

/* =======================
   UPLOAD SLIP
======================= */

.section-heading span,
.documents-heading span {
  color: var(--blue);

  font-size: 8px;
  font-weight: 850;
}

.section-heading h2,
.documents-heading h2 {
  margin: 3px 0 0;

  font-size: 17px;
}

.section-heading p,
.documents-heading p {
  margin: 4px 0;

  color: var(--muted);

  font-size: 9px;
}

.upload-area {
  position: relative;

  min-height: 180px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  overflow: hidden;

  margin-top: 14px;

  background: #f5f9ff;

  border:
    1.5px dashed #a9c9ef;

  border-radius: 17px;

  text-align: center;
}

.upload-area input,
.document-upload input {
  position: absolute;

  width: 1px;
  height: 1px;

  opacity: 0;
}

.upload-plus {
  width: 45px;
  height: 45px;

  display: grid;
  place-items: center;

  margin-bottom: 7px;

  color: #fff;
  background: var(--blue);

  border-radius: 14px;

  font-size: 24px;
}

.upload-area strong {
  font-size: 11px;
}

.upload-area small {
  margin-top: 3px;

  color: #8796a8;

  font-size: 8px;
}

.preview-image {
  width: 100%;
  max-height: 420px;

  object-fit: contain;
}

.selected-file {
  display: flex;
  align-items: center;

  margin-top: 10px;
  padding: 10px;

  background: #f3f7fc;

  border-radius: 13px;
}

.file-detail {
  min-width: 0;

  flex: 1;
}

.file-detail strong {
  display: block;

  overflow: hidden;

  font-size: 10px;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.file-detail small {
  color: var(--muted);

  font-size: 8px;
}

.remove-file {
  width: 30px;
  height: 30px;

  border: 0;
  border-radius: 50%;

  color: #ca4646;
  background: #ffe8e8;
}

.form-group {
  margin-top: 14px;
}

.form-group label {
  display: block;

  margin-bottom: 6px;

  font-size: 9px;
  font-weight: 800;
}

.form-group textarea {
  width: 100%;
  min-height: 88px;

  padding: 11px;

  background: #f7f9fc;

  border: 1px solid #e0e6ed;
  border-radius: 13px;

  outline: none;
}

.count {
  color: var(--muted);

  text-align: right;

  font-size: 8px;
}

.confirm-amount {
  display: flex;
  justify-content: space-between;

  margin: 14px 0 11px;
  padding: 12px;

  background: #f3f7ff;

  border-radius: 13px;
}

.confirm-amount span {
  font-size: 9px;
}

.confirm-amount strong {
  color: var(--blue);

  font-size: 17px;
}

.confirm-amount small {
  font-size: 8px;
}

.primary-button {
  width: 100%;
  min-height: 55px;

  color: #fff;

  background: var(--blue);

  border: 0;
  border-radius: 999px;

  font-size: 11px;
  font-weight: 850;
}

.primary-button:disabled {
  opacity: .5;
}

.warning-text {
  color: var(--muted);

  text-align: center;

  font-size: 8px;
}

/* =======================
   DOCUMENTS
======================= */

.documents-heading {
  display: flex;
  justify-content: space-between;

  gap: 10px;
}

.documents-heading b {
  min-width: 31px;
  height: 27px;

  display: grid;
  place-items: center;

  color: var(--blue);
  background: #eaf3ff;

  border-radius: 9px;

  font-size: 10px;
}

.document-list {
  margin-top: 12px;
}

.document-row {
  display: grid;

  grid-template-columns:
    43px
    minmax(0,1fr)
    auto;

  align-items: center;

  gap: 9px;

  padding: 9px 0;

  border-bottom:
    1px solid #edf0f4;
}

.document-icon {
  width: 41px;
  height: 41px;

  display: grid;
  place-items: center;

  color: var(--blue);
  background: #eaf3ff;

  border-radius: 12px;

  font-size: 8px;
  font-weight: 900;
}

.document-icon.pdf {
  color: #ce4545;
  background: #ffeded;
}

.document-detail {
  min-width: 0;
}

.document-detail strong {
  display: block;

  overflow: hidden;

  font-size: 10px;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.document-detail span,
.document-detail small {
  display: block;

  margin-top: 2px;

  color: var(--muted);

  font-size: 7px;
}

.document-open {
  padding: 7px 8px;

  color: var(--blue);
  background: #edf4ff;

  border: 0;
  border-radius: 9px;

  font-size: 8px;
}

.document-empty {
  padding: 20px;

  color: var(--muted);

  text-align: center;

  font-size: 9px;
}

.document-divider {
  height: 1px;

  margin: 15px 0;

  background: #edf0f4;
}

.document-field {
  display: block;

  margin-bottom: 11px;
}

.document-field > span {
  display: block;

  margin-bottom: 5px;

  color: #50657c;

  font-size: 9px;
  font-weight: 800;
}

.document-field input,
.document-field select {
  width: 100%;
  height: 46px;

  padding: 0 12px;

  background: #f6f8fb;

  border: 1px solid #e0e6ed;
  border-radius: 13px;

  outline: none;
}

.document-upload {
  position: relative;

  min-height: 110px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  padding: 13px;

  background: #f6f9fd;

  border:
    1.5px dashed #aecbed;

  border-radius: 15px;

  text-align: center;
}

.document-upload.selected {
  background: #f1fbf5;

  border-color: #a7dfbe;
}

.document-upload-plus,
.document-selected {
  width: 37px;
  height: 37px;

  display: grid;
  place-items: center;

  margin-bottom: 6px;

  color: #fff;
  background: var(--blue);

  border-radius: 11px;

  font-size: 20px;
}

.document-selected {
  background: #20a966;

  border-radius: 50%;
}

.document-upload strong {
  max-width: 90%;

  overflow: hidden;

  font-size: 9px;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.document-upload small,
.document-upload span {
  margin-top: 3px;

  color: var(--muted);

  font-size: 7px;
}

.add-document-button {
  width: 100%;
  min-height: 48px;

  margin-top: 12px;

  color: var(--blue);
  background: #edf4ff;

  border: 1px solid #ccdcf7;
  border-radius: 999px;

  font-size: 10px;
  font-weight: 850;
}

.add-document-button:disabled {
  opacity: .5;
}

/* =======================
   MEMBER
======================= */

.member-card {
  margin-bottom: 12px;
  padding: 12px 14px;

  background: rgba(255,255,255,.8);

  border: 1px solid var(--border);
  border-radius: 15px;
}

.member-card strong {
  display: block;

  font-size: 10px;
}

.member-card small {
  display: block;

  margin-top: 2px;

  color: var(--muted);

  font-size: 8px;
}

@media (max-width: 400px) {

  .page-content {
    padding-left: 13px;
    padding-right: 13px;
  }

  .vehicle-copy {
    width: 62%;
  }

  .vehicle-image {
    right: -55px;

    width: 75%;
  }

  .card {
    padding: 16px;
  }

  .installment-box {
    width: 72px;
    height: 76px;

    flex-basis: 72px;
  }

  .installment-box strong {
    font-size: 30px;
  }

  .amount-info h2 {
    font-size: 19px;
  }

}
/* =====================================================
   READABILITY UPDATE
   เพิ่มขนาดตัวอักษรสำหรับมือถือ
===================================================== */

/* Header */
.eyebrow {
  font-size: 10px;
}

.page-header h1 {
  font-size: 29px;
}

.page-header p {
  font-size: 12px;
}

/* Vehicle */
.vehicle-copy > span {
  font-size: 11px;
}

.vehicle-copy h2 {
  font-size: 22px;
}

.vehicle-copy p {
  font-size: 11px;
}

/* Installment */

.installment-top > span {
  font-size: 11px;
}

.installment-box small {
  font-size: 11px;
}

.installment-box strong {
  font-size: 36px;
}

.amount-info span {
  font-size: 11px;
}

.amount-info h2 {
  font-size: 24px;
}

.amount-info h2 small {
  font-size: 12px;
}

.amount-info p {
  font-size: 11px;
}

/* Status */

.status-pill {
  padding: 7px 11px;
  font-size: 10px;
}

/* Success / Error */

.message {
  font-size: 12px;
}

/* Slip */

.slip-header span {
  font-size: 10px;
}

.slip-header h2 {
  font-size: 18px;
}

.slip-header p {
  font-size: 11px;
}

.slip-info span {
  font-size: 11px;
}

.slip-info strong {
  font-size: 11px;
}

.existing-note span {
  font-size: 10px;
}

.existing-note p {
  font-size: 12px;
}

/* Buttons */

.secondary-button {
  min-height: 51px;
  font-size: 12px;
}

.approve-button,
.reject-button {
  min-height: 51px;
  font-size: 12px;
}

/* Owner */

.owner-box h3 {
  font-size: 14px;
}

.owner-box p {
  font-size: 11px;
  line-height: 1.6;
}

/* Upload */

.section-heading span,
.documents-heading span {
  font-size: 10px;
}

.section-heading h2,
.documents-heading h2 {
  font-size: 19px;
}

.section-heading p,
.documents-heading p {
  font-size: 11px;
  line-height: 1.55;
}

.upload-area strong {
  font-size: 13px;
}

.upload-area small {
  font-size: 10px;
}

/* Selected file */

.file-detail strong {
  font-size: 12px;
}

.file-detail small {
  font-size: 10px;
}

/* Note */

.form-group label {
  font-size: 11px;
}

.form-group textarea {
  font-size: 13px;
  line-height: 1.6;
}

.count {
  font-size: 10px;
}

/* Confirm amount */

.confirm-amount span {
  font-size: 11px;
}

.confirm-amount strong {
  font-size: 19px;
}

.confirm-amount small {
  font-size: 10px;
}

/* Main Submit */

.primary-button {
  min-height: 58px;
  font-size: 13px;
}

.warning-text {
  margin-top: 11px;
  font-size: 10px;
}

/* =====================================================
   ADDITIONAL DOCUMENTS
===================================================== */

.documents-heading p {
  font-size: 11px;
  line-height: 1.55;
}

.documents-heading b {
  font-size: 12px;
}

/* Document list */

.document-detail strong {
  font-size: 12px;
}

.document-detail span {
  font-size: 10px;
}

.document-detail small {
  margin-top: 3px;
  font-size: 9px;
}

.document-icon {
  font-size: 9px;
}

.document-open {
  padding: 8px 10px;
  font-size: 10px;
}

.document-empty {
  font-size: 11px;
}

/* Document form */

.document-field > span {
  margin-bottom: 7px;
  font-size: 11px;
}

.document-field input,
.document-field select {
  height: 51px;
  font-size: 12px;
}

/* Document upload */

.document-upload {
  min-height: 125px;
}

.document-upload strong {
  font-size: 11px;
}

.document-upload small {
  font-size: 9px;
}

.document-upload span {
  font-size: 9px;
}

/* Add receipt/document button */

.add-document-button {
  min-height: 52px;
  font-size: 12px;
}

/* Member */

.member-card {
  padding: 14px 15px;
}

.member-card strong {
  font-size: 12px;
}

.member-card small {
  margin-top: 3px;
  font-size: 10px;
}

/* =====================================================
   LOADING
===================================================== */

.loading-caption {
  font-size: 9px;
}

.loading-info strong {
  font-size: 13px;
}

.loading-info small {
  font-size: 10px;
}

/* =====================================================
   MOBILE <= 400px
   ไม่ลดตัวหนังสือจนเล็กเกินไป
===================================================== */

@media (max-width: 400px) {

  .page-header h1 {
    font-size: 27px;
  }

  .page-header p {
    font-size: 11px;
  }

  .vehicle-copy h2 {
    font-size: 20px;
  }

  .amount-info h2 {
    font-size: 21px;
  }

  .installment-box strong {
    font-size: 33px;
  }

  .section-heading h2,
  .documents-heading h2 {
    font-size: 18px;
  }

  .primary-button {
    font-size: 12px;
  }

  .document-detail strong {
    font-size: 11px;
  }

  .document-detail span {
    font-size: 9px;
  }

  .document-detail small {
    font-size: 8.5px;
  }
}

/* =====================================================
   VERY SMALL PHONE <= 350px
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
  }

  .back-button,
  .header-icon {
    width: 40px;
    height: 40px;
  }

  .page-header h1 {
    font-size: 25px;
  }

  .page-header p {
    font-size: 10px;
  }

  .amount-info h2 {
    font-size: 19px;
  }

  /* ยังรักษาขนาดข้อความขั้นต่ำ */
  .slip-info span,
  .slip-info strong,
  .document-field > span,
  .section-heading p,
  .documents-heading p {
    font-size: 10px;
  }

  .primary-button,
  .approve-button,
  .reject-button,
  .add-document-button {
    font-size: 11px;
  }
}
</style>