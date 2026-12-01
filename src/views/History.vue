<script setup>
import { computed, onMounted, ref } from 'vue'
import { supabase } from '../supabase.js'
import { useContract } from '../composables/useContract.js'
import BottomNav from '../components/BottomNav.vue'

const {
  loading,
  error,
  membership,
  load
} = useContract()

const rows = ref([])
const pageError = ref('')
const historyLoading = ref(false)

/* =====================================================
   SUMMARY
===================================================== */

const totalPaid = computed(() =>
  rows.value
    .filter((item) => item.status === 'paid')
    .reduce(
      (sum, item) =>
        sum + Number(item.amount || 0),
      0
    )
)

const paidCount = computed(() =>
  rows.value.filter(
    (item) => item.status === 'paid'
  ).length
)

const submittedCount = computed(() =>
  rows.value.filter(
    (item) => item.status === 'submitted'
  ).length
)

/* =====================================================
   FORMAT
===================================================== */

const money = (value) =>
  new Intl.NumberFormat('th-TH', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  }).format(Number(value || 0))

const formatDate = (value) => {
  if (!value) return '-'

  const date = new Date(`${value}T00:00:00`)

  if (Number.isNaN(date.getTime())) {
    return value
  }

  return new Intl.DateTimeFormat('th-TH', {
    day: 'numeric',
    month: 'short',
    year: 'numeric'
  }).format(date)
}

const formatDateTime = (value) => {
  if (!value) return '-'

  const date = new Date(value)

  if (Number.isNaN(date.getTime())) {
    return '-'
  }

  return new Intl.DateTimeFormat('th-TH', {
    day: '2-digit',
    month: 'short',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  }).format(date)
}

const statusText = (status) =>
  ({
    paid: 'ชำระแล้ว',
    pending: 'รอชำระ',
    partial: 'ชำระบางส่วน',
    submitted: 'รอตรวจสอบ',
    rejected: 'ไม่อนุมัติ'
  })[status] ||
  status ||
  '-'

const statusIcon = (status) => {
  if (status === 'paid') return '✓'
  if (status === 'submitted') return '⌛'
  if (status === 'rejected') return '!'
  if (status === 'partial') return '◒'

  return '◷'
}

/* =====================================================
   LOAD HISTORY
===================================================== */

async function init() {
  pageError.value = ''
  historyLoading.value = true

  try {
    /*
      ใช้ load() จาก useContract
      ห้ามสร้าง load() ซ้ำในหน้านี้
    */
    const ok = await load()

    if (!ok) {
      return
    }

    const contractId =
      membership.value?.contract_id

    if (!contractId) {
      pageError.value =
        'ไม่พบข้อมูลสัญญา'
      return
    }

    /*
      แก้จาก \ ... \
      เป็น template literal ที่ถูกต้อง
    */
    const {
      data,
      error: queryError
    } = await supabase
      .from('installments')
      .select(`
        id,
        installment_no,
        amount,
        due_date,
        status,
        verified_at,
        installment_slips(
          id,
          amount,
          uploaded_by,
          storage_path,
          file_name,
          mime_type,
          file_size,
          note,
          created_at
        )
      `)
      .eq(
        'contract_id',
        contractId
      )
      .order(
        'installment_no',
        {
          ascending: false
        }
      )

    if (queryError) {
      throw queryError
    }

    /*
      เอาเฉพาะงวดที่เคยมีสลิป

      latestSlip = สลิปล่าสุดของงวดนั้น
    */
    rows.value = (data || [])
      .filter(
        (item) =>
          item.installment_slips?.length
      )
      .map((item) => {
        const slips =
          [...item.installment_slips]
            .sort(
              (a, b) =>
                new Date(
                  b.created_at || 0
                ) -
                new Date(
                  a.created_at || 0
                )
            )

        return {
          ...item,
          latestSlip: slips[0] || null
        }
      })
  } catch (e) {
    console.error(
      'History.init:',
      e
    )

    pageError.value =
      e?.message ||
      'โหลดประวัติชำระไม่สำเร็จ'
  } finally {
    historyLoading.value = false
  }
}

onMounted(() => {
  init()
})
</script>

<template>
  <main class="history-page">

    <!-- =================================================
         FULLSCREEN LOADING
    ================================================== -->

    <Transition name="loading-fade">

      <section
        v-if="loading || historyLoading"
        class="loading-screen"
        aria-live="polite"
        aria-label="กำลังโหลดประวัติชำระ"
      >

        <div class="loading-decor decor-one"></div>
        <div class="loading-decor decor-two"></div>

        <div class="loading-content">

          <!-- Mitsubishi -->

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
                กำลังโหลดประวัติ
              </strong>

              <small>
                กรุณารอสักครู่...
              </small>
            </div>

          </div>

        </div>

      </section>

    </Transition>


    <!-- =================================================
         ERROR
    ================================================== -->

    <section
      v-if="
        !loading &&
        !historyLoading &&
        (error || pageError)
      "
      class="state-page"
    >

      <div class="state-card">

        <div class="state-icon error-icon">
          !
        </div>

        <h2>
          โหลดประวัติไม่สำเร็จ
        </h2>

        <p>
          {{ pageError || error }}
        </p>

        <button
          type="button"
          class="retry-button"
          @click="init"
        >
          ลองโหลดอีกครั้ง
        </button>

      </div>

    </section>


    <!-- =================================================
         CONTENT
    ================================================== -->

    <template
      v-else-if="
        !loading &&
        !historyLoading
      "
    >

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
              PAYMENT HISTORY
            </div>

            <h1>
              ประวัติชำระ
            </h1>

            <p>
              รายการที่มีการแนบหลักฐานการชำระแล้ว
            </p>

          </div>


          <div class="history-header-icon">

            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              aria-hidden="true"
            >
              <path
                d="M3 12a9 9 0 1 0 3-6.7"
              />

              <path
                d="M3 4v6h6"
              />

              <path
                d="M12 7v5l3 2"
              />
            </svg>

          </div>

        </header>


        <!-- ==========================================
             SUMMARY
        =========================================== -->

        <section class="summary-grid">

          <div class="summary-card">

            <div class="summary-icon blue">

              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path
                  d="M6 2h8l4 4v16H6z"
                />

                <path
                  d="M14 2v5h5"
                />

                <path
                  d="M9 13h6"
                />
              </svg>

            </div>

            <div>

              <span>
                รายการที่มีสลิป
              </span>

              <strong>
                {{ rows.length }}
              </strong>

              <small>
                งวด
              </small>

            </div>

          </div>


          <div class="summary-card">

            <div class="summary-icon green">
              ✓
            </div>

            <div>

              <span>
                ชำระสำเร็จ
              </span>

              <strong>
                {{ paidCount }}
              </strong>

              <small>
                งวด
              </small>

            </div>

          </div>

        </section>


        <!-- ==========================================
             TOTAL PAID
        =========================================== -->

        <section
          v-if="rows.length"
          class="total-card"
        >

          <div class="total-copy">

            <span>
              ยอดงวดที่ชำระสำเร็จ
            </span>

            <small>
              รวมจากยอดเต็มของงวดที่ชำระแล้ว
            </small>

          </div>


          <div class="total-amount">

            <strong>
              {{ money(totalPaid) }}
            </strong>

            <span>
              บาท
            </span>

          </div>


          <div class="total-progress">

            <div>

              <span>
                ชำระแล้ว
              </span>

              <strong>
                {{ paidCount }} งวด
              </strong>

            </div>

            <div>

              <span>
                รอตรวจสอบ
              </span>

              <strong>
                {{ submittedCount }} งวด
              </strong>

            </div>

          </div>

        </section>


        <!-- ==========================================
             EMPTY
        =========================================== -->

        <section
          v-if="!rows.length"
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
                d="M3 12a9 9 0 1 0 3-6.7"
              />

              <path
                d="M3 4v6h6"
              />

              <path
                d="M12 7v5l3 2"
              />
            </svg>

          </div>

          <h2>
            ยังไม่มีประวัติชำระ
          </h2>

          <p>
            เมื่อมีการแนบสลิป
            รายการจะแสดงอยู่ที่หน้านี้
          </p>

          <RouterLink
            to="/schedule"
            class="empty-button"
          >
            ดูตารางผ่อน

            <span>
              →
            </span>
          </RouterLink>

        </section>


        <!-- ==========================================
             HISTORY
        =========================================== -->

        <section
          v-else
          class="history-section"
        >

          <div class="list-heading">

            <div>

              <span>
                RECENT PAYMENTS
              </span>

              <h2>
                รายการชำระ
              </h2>

            </div>

            <b>
              {{ rows.length }}
            </b>

          </div>


          <div class="history-list">

            <RouterLink
              v-for="item in rows"
              :key="item.id"
              :to="`/payment/${item.id}`"
              class="history-card"
            >

              <!-- TOP -->

              <div class="history-top">

                <div
                  :class="[
                    'status-icon',
                    item.status
                  ]"
                >
                  {{
                    statusIcon(
                      item.status
                    )
                  }}
                </div>


                <div class="history-title">

                  <span>
                    ค่างวด
                  </span>

                  <h2>
                    งวดที่
                    {{ item.installment_no }}
                  </h2>

                  <small>
                    กำหนด
                    {{
                      formatDate(
                        item.due_date
                      )
                    }}
                  </small>

                </div>


                <em
                  :class="[
                    'status-badge',
                    item.status
                  ]"
                >

                  <i></i>

                  {{
                    statusText(
                      item.status
                    )
                  }}

                </em>

              </div>


              <!-- AMOUNT -->

              <div class="amount-box">

                <div>

                  <span>
                    ยอดเต็มของงวด
                  </span>

                  <strong>
                    {{ money(item.amount) }}

                    <small>
                      บาท
                    </small>
                  </strong>

                </div>


                <div class="slip-count">

                  <span>
                    หลักฐาน
                  </span>

                  <strong>
                    {{
                      item
                        .installment_slips
                        .length
                    }}
                    สลิป
                  </strong>

                </div>

              </div>


              <!-- DETAILS -->

              <div class="history-meta">

                <div>

                  <span>
                    แนบล่าสุด
                  </span>

                  <strong>
                    {{
                      formatDateTime(
                        item
                          .latestSlip
                          ?.created_at
                      )
                    }}
                  </strong>

                </div>


                <div>

                  <span>
                    ยอดในสลิปล่าสุด
                  </span>

                  <strong>
                    {{
                      money(
                        item
                          .latestSlip
                          ?.amount
                      )
                    }}
                    บาท
                  </strong>

                </div>

              </div>


              <!-- OPEN -->

              <div class="open-row">

                <span>
                  ดูรายละเอียดและหลักฐาน
                </span>

                <b>
                  ›
                </b>

              </div>

            </RouterLink>

          </div>

        </section>

      </div>


      <BottomNav />

    </template>

  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

button {
  font: inherit;

  -webkit-tap-highlight-color:
    transparent;
}


/* =====================================================
   PAGE
===================================================== */

.history-page {
  --blue: #176cf5;
  --red: #ed1c24;

  --black: #111318;
  --text: #1b2838;
  --muted: #7a899c;
  --border: #e4e9ef;

  min-height: 100dvh;

  color: var(--text);

  background:
    linear-gradient(
      180deg,
      #ffffff 0%,
      #f8fafc 270px,
      #f3f6f9 100%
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
    max(
      25px,
      env(safe-area-inset-top)
    )
    17px
    calc(
      115px +
      env(safe-area-inset-bottom)
    );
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


/* LARGE */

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

  transform:
    rotate(60deg);
}

.logo-large .diamond-right {
  top: 40px;
  right: 4px;

  transform:
    rotate(-60deg);
}


/* SMALL */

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

  transform:
    rotate(60deg);
}

.logo-small .diamond-right {
  top: 14px;
  right: 2px;

  transform:
    rotate(-60deg);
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
      #ffffff 0%,
      #f7f9fc 55%,
      #f1f5f9 100%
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

  pointer-events: none;
}

.decor-one {
  top: -470px;
  right: -390px;

  transform:
    rotate(25deg);
}

.decor-two {
  left: -410px;
  bottom: -490px;

  transform:
    rotate(-25deg);
}

.loading-content {
  position: relative;
  z-index: 2;

  display: flex;
  flex-direction: column;
  align-items: center;

  animation:
    loadingIn
    .5s ease;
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

  padding:
    11px
    18px;

  background:
    rgba(255, 255, 255, .92);

  border:
    1px solid
    #e1e7ee;

  border-radius: 999px;

  box-shadow:
    0
    12px
    35px
    rgba(
      31,
      48,
      69,
      .07
    );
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

  flex:
    0
    0
    29px;

  border:
    3px solid
    #dce3eb;

  border-top-color:
    var(--blue);

  border-radius: 50%;

  animation:
    loadingSpin
    .7s
    linear
    infinite;
}

@keyframes loadingSpin {
  to {
    transform:
      rotate(360deg);
  }
}

.loading-fade-enter-active,
.loading-fade-leave-active {
  transition:
    opacity
    .22s ease;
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

  color:
    var(--black);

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

  margin-bottom: 21px;
}

.back-button,
.history-header-icon {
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

.history-header-icon {
  color:
    var(--blue);
}

.history-header-icon svg {
  width: 23px;
  height: 23px;
}

.eyebrow {
  margin-bottom: 4px;

  color:
    var(--blue);

  font-size: 8px;

  font-weight: 850;

  letter-spacing: 2.4px;
}

.page-title h1 {
  margin: 0;

  color:
    var(--black);

  font-size: 27px;

  font-weight: 850;

  letter-spacing: -.8px;
}

.page-title p {
  margin:
    3px
    0
    0;

  color:
    var(--muted);

  font-size: 10px;
}


/* =====================================================
   ERROR
===================================================== */

.state-page {
  min-height: 100dvh;

  display: grid;
  place-items: center;

  padding: 24px;
}

.state-card {
  width:
    min(
      100%,
      390px
    );

  padding:
    30px
    24px;

  text-align: center;

  background: #fff;

  border:
    1px solid
    var(--border);

  border-radius: 25px;

  box-shadow:
    0
    17px
    45px
    rgba(
      31,
      48,
      69,
      .08
    );
}

.state-icon {
  width: 54px;
  height: 54px;

  display: grid;
  place-items: center;

  margin:
    0
    auto
    15px;

  color: #fff;

  background:
    var(--blue);

  border-radius: 18px;

  font-size: 22px;

  font-weight: 900;
}

.error-icon {
  background:
    #df4c4c;
}

.state-card h2 {
  margin: 0;

  color:
    var(--black);

  font-size: 20px;
}

.state-card p {
  margin:
    8px
    0
    0;

  color:
    var(--muted);

  font-size: 12px;

  line-height: 1.6;
}

.retry-button {
  min-width: 165px;
  height: 49px;

  margin-top: 22px;

  color: #fff;

  background:
    var(--blue);

  border: 0;

  border-radius: 999px;

  font-size: 13px;

  font-weight: 750;

  cursor: pointer;
}


/* =====================================================
   SUMMARY
===================================================== */

.summary-grid {
  display: grid;

  grid-template-columns:
    1fr
    1fr;

  gap: 11px;

  margin-bottom: 13px;
}

.summary-card {
  min-width: 0;

  display: flex;
  align-items: center;

  gap: 12px;

  padding: 15px;

  background: #fff;

  border:
    1px solid
    var(--border);

  border-radius: 20px;

  box-shadow:
    0
    9px
    28px
    rgba(
      31,
      48,
      69,
      .05
    );
}

.summary-icon {
  width: 43px;
  height: 43px;

  flex:
    0
    0
    43px;

  display: grid;
  place-items: center;

  border-radius: 14px;

  font-weight: 900;
}

.summary-icon svg {
  width: 21px;
  height: 21px;
}

.summary-icon.blue {
  color:
    var(--blue);

  background:
    #eaf3ff;
}

.summary-icon.green {
  color: #fff;

  background:
    #21a866;
}

.summary-card span {
  display: block;

  color: #748398;

  font-size: 8px;

  font-weight: 700;
}

.summary-card strong {
  display: inline-block;

  margin-top: 3px;

  color:
    var(--black);

  font-size: 25px;

  line-height: 1;

  font-weight: 900;
}

.summary-card small {
  margin-left: 3px;

  color: #78889b;

  font-size: 9px;
}


/* =====================================================
   TOTAL
===================================================== */

.total-card {
  margin-bottom: 25px;

  padding: 20px;

  color: #fff;

  background:
    linear-gradient(
      135deg,
      #2177ff,
      #1761eb
    );

  border-radius: 23px;

  box-shadow:
    0
    14px
    32px
    rgba(
      23,
      108,
      245,
      .2
    );
}

.total-copy > span {
  display: block;

  font-size: 11px;

  font-weight: 800;
}

.total-copy > small {
  display: block;

  margin-top: 3px;

  color:
    rgba(
      255,
      255,
      255,
      .72
    );

  font-size: 8px;
}

.total-amount {
  display: flex;
  align-items: baseline;

  gap: 6px;

  margin-top: 11px;
}

.total-amount strong {
  font-size:
    clamp(
      28px,
      8vw,
      38px
    );

  line-height: 1;

  font-weight: 900;

  letter-spacing: -1px;
}

.total-amount span {
  font-size: 12px;

  font-weight: 700;

  opacity: .85;
}

.total-progress {
  display: flex;
  justify-content: space-between;

  margin-top: 19px;
  padding-top: 13px;

  border-top:
    1px solid
    rgba(
      255,
      255,
      255,
      .22
    );
}

.total-progress > div:last-child {
  text-align: right;
}

.total-progress span {
  display: block;

  color:
    rgba(
      255,
      255,
      255,
      .7
    );

  font-size: 8px;
}

.total-progress strong {
  display: block;

  margin-top: 2px;

  font-size: 11px;
}


/* =====================================================
   CARD
===================================================== */

.card {
  background: #fff;

  border:
    1px solid
    var(--border);

  border-radius: 23px;

  box-shadow:
    0
    10px
    30px
    rgba(
      31,
      48,
      69,
      .055
    );
}


/* =====================================================
   EMPTY
===================================================== */

.empty-card {
  padding:
    32px
    20px;

  text-align: center;
}

.empty-icon {
  width: 60px;
  height: 60px;

  display: grid;
  place-items: center;

  margin:
    0
    auto
    12px;

  color:
    var(--blue);

  background:
    #eaf3ff;

  border-radius: 19px;
}

.empty-icon svg {
  width: 28px;
  height: 28px;
}

.empty-card h2 {
  margin: 0;

  color:
    #25384d;

  font-size: 16px;
}

.empty-card p {
  margin:
    6px
    0
    18px;

  color:
    #8492a2;

  font-size: 10px;
}

.empty-button {
  position: relative;

  min-height: 51px;

  display: flex;
  align-items: center;
  justify-content: center;

  color: #fff;

  background:
    var(--blue);

  border-radius: 999px;

  text-decoration: none;

  font-size: 12px;

  font-weight: 800;
}

.empty-button span {
  position: absolute;

  right: 20px;

  font-size: 18px;
}


/* =====================================================
   LIST HEADER
===================================================== */

.list-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin:
    0
    3px
    13px;
}

.list-heading span {
  color:
    var(--blue);

  font-size: 8px;

  font-weight: 850;

  letter-spacing: 1.5px;
}

.list-heading h2 {
  margin:
    2px
    0
    0;

  color:
    var(--black);

  font-size: 19px;

  font-weight: 850;
}

.list-heading b {
  min-width: 34px;
  height: 29px;

  display: grid;
  place-items: center;

  padding:
    0
    8px;

  color:
    var(--blue);

  background:
    #eaf2ff;

  border-radius: 10px;

  font-size: 11px;
}


/* =====================================================
   HISTORY
===================================================== */

.history-list {
  display: grid;

  gap: 12px;
}

.history-card {
  display: block;

  padding: 16px;

  color: inherit;

  background: #fff;

  border:
    1px solid
    var(--border);

  border-radius: 22px;

  box-shadow:
    0
    10px
    30px
    rgba(
      31,
      48,
      69,
      .055
    );

  text-decoration: none;

  transition:
    transform
    .18s ease,
    box-shadow
    .18s ease;
}

.history-card:active {
  transform:
    scale(.99);
}

.history-top {
  display: flex;
  align-items: center;

  gap: 11px;
}

.status-icon {
  width: 43px;
  height: 43px;

  flex:
    0
    0
    43px;

  display: grid;
  place-items: center;

  color: #fff;

  background:
    #20a966;

  border-radius: 14px;

  font-size: 16px;

  font-weight: 900;
}

.status-icon.pending,
.status-icon.partial {
  background:
    #eaa83b;
}

.status-icon.submitted {
  background:
    #408fd4;
}

.status-icon.rejected {
  background:
    #df5959;
}

.history-title {
  min-width: 0;

  flex: 1;
}

.history-title > span {
  color:
    #8a98a8;

  font-size: 8px;
}

.history-title h2 {
  margin:
    1px
    0
    0;

  color:
    #25354a;

  font-size: 15px;

  font-weight: 850;
}

.history-title small {
  display: block;

  margin-top: 2px;

  color:
    #7c8c9f;

  font-size: 8px;
}


/* =====================================================
   BADGE
===================================================== */

.status-badge {
  display: inline-flex;
  align-items: center;

  gap: 5px;

  padding:
    6px
    9px;

  border-radius: 999px;

  font-size: 8px;

  font-style: normal;

  font-weight: 800;

  white-space: nowrap;
}

.status-badge i {
  width: 6px;
  height: 6px;

  background:
    currentColor;

  border-radius: 50%;
}

.status-badge.paid {
  color:
    #18834e;

  background:
    #ddf8e9;
}

.status-badge.pending,
.status-badge.partial {
  color:
    #b96f04;

  background:
    #fff1d2;
}

.status-badge.submitted {
  color:
    #176ead;

  background:
    #e5f3ff;
}

.status-badge.rejected {
  color:
    #c34242;

  background:
    #ffebeb;
}


/* =====================================================
   AMOUNT
===================================================== */

.amount-box {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;

  gap: 14px;

  margin-top: 14px;

  padding: 13px;

  background:
    #f5f8fc;

  border-radius: 15px;
}

.amount-box span {
  color:
    #78899d;

  font-size: 8px;
}

.amount-box strong {
  display: block;

  margin-top: 2px;

  color:
    #1a2e44;

  font-size: 16px;

  font-weight: 900;
}

.amount-box strong small {
  color:
    #6e7e91;

  font-size: 9px;

  font-weight: 600;
}

.slip-count {
  text-align: right;
}

.slip-count strong {
  color:
    var(--blue);

  font-size: 11px;
}


/* =====================================================
   META
===================================================== */

.history-meta {
  display: grid;

  grid-template-columns:
    1fr
    1fr;

  gap: 11px;

  padding:
    13px
    2px
    12px;
}

.history-meta > div:last-child {
  text-align: right;
}

.history-meta span {
  color:
    #8a99aa;

  font-size: 8px;
}

.history-meta strong {
  display: block;

  margin-top: 3px;

  color:
    #435a72;

  font-size: 9px;

  font-weight: 750;
}


/* =====================================================
   OPEN
===================================================== */

.open-row {
  display: flex;
  align-items: center;
  justify-content: space-between;

  padding-top: 11px;

  color:
    var(--blue);

  border-top:
    1px solid
    #edf0f4;

  font-size: 9px;

  font-weight: 800;
}

.open-row b {
  font-size: 21px;

  line-height: 1;

  font-weight: 400;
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

  .summary-card {
    gap: 8px;

    padding: 13px;
  }

  .summary-icon {
    width: 38px;
    height: 38px;

    flex-basis: 38px;
  }

  .summary-card strong {
    font-size: 22px;
  }

}


/* =====================================================
   VERY SMALL
===================================================== */

@media (max-width: 350px) {

  .summary-grid {
    grid-template-columns: 1fr;
  }

  .history-meta {
    grid-template-columns: 1fr;
  }

  .history-meta > div:last-child {
    text-align: left;
  }

  .status-badge {
    padding:
      5px
      7px;
  }

}


/* =====================================================
   REDUCED MOTION
===================================================== */

@media (prefers-reduced-motion: reduce) {

  .history-card,
  .loading-fade-enter-active,
  .loading-fade-leave-active {
    transition-duration: .01ms;
  }

}/* =====================================================
   READABILITY UPDATE
   History.vue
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
   SUMMARY
===================================================== */

.summary-card {
  min-height: 82px;
  padding: 16px;
}

.summary-card span {
  font-size: 10px;
}

.summary-card strong {
  margin-top: 5px;
  font-size: 28px;
}

.summary-card small {
  font-size: 11px;
}

.summary-icon {
  width: 46px;
  height: 46px;
  flex-basis: 46px;
}

/* =====================================================
   TOTAL PAID
===================================================== */

.total-copy > span {
  font-size: 12px;
}

.total-copy > small {
  margin-top: 4px;
  font-size: 10px;
  line-height: 1.5;
}

.total-amount strong {
  font-size: clamp(31px, 8vw, 40px);
}

.total-amount span {
  font-size: 13px;
}

.total-progress span {
  font-size: 10px;
}

.total-progress strong {
  margin-top: 3px;
  font-size: 12px;
}

/* =====================================================
   LIST HEADER
===================================================== */

.list-heading > div > span {
  font-size: 10px;
}

.list-heading h2 {
  margin-top: 4px;
  font-size: 21px;
}

.list-heading b {
  min-width: 36px;
  height: 31px;
  font-size: 12px;
}

/* =====================================================
   HISTORY CARD
===================================================== */

.history-card {
  padding: 17px;
}

.history-title > span {
  font-size: 10px;
}

.history-title h2 {
  margin-top: 2px;
  font-size: 17px;
}

.history-title small {
  margin-top: 3px;
  font-size: 10px;
}

/* สถานะ */

.status-icon {
  width: 46px;
  height: 46px;
  flex-basis: 46px;

  font-size: 17px;
}

.status-badge {
  padding: 7px 10px;
  font-size: 10px;
}

.status-badge i {
  width: 7px;
  height: 7px;
}

/* =====================================================
   AMOUNT
===================================================== */

.amount-box {
  margin-top: 15px;
  padding: 14px;
}

.amount-box span {
  font-size: 10px;
}

.amount-box strong {
  margin-top: 3px;
  font-size: 18px;
}

.amount-box strong small {
  font-size: 10px;
}

.slip-count strong {
  font-size: 12px;
}

/* =====================================================
   DETAILS
===================================================== */

.history-meta {
  padding-top: 14px;
  padding-bottom: 13px;
}

.history-meta span {
  font-size: 10px;
}

.history-meta strong {
  margin-top: 4px;
  font-size: 11px;
  line-height: 1.45;
}

/* =====================================================
   OPEN DETAILS
===================================================== */

.open-row {
  min-height: 37px;
  padding-top: 11px;

  font-size: 11px;
}

.open-row b {
  font-size: 23px;
}

/* =====================================================
   EMPTY STATE
===================================================== */

.empty-card {
  padding: 34px 20px;
}

.empty-card h2 {
  font-size: 18px;
}

.empty-card p {
  margin-top: 7px;
  margin-bottom: 19px;

  font-size: 11px;
  line-height: 1.6;
}

.empty-button {
  min-height: 54px;
  font-size: 12px;
}

/* =====================================================
   ERROR PAGE
===================================================== */

.state-card h2 {
  font-size: 21px;
}

.state-card p {
  margin-top: 9px;

  font-size: 12px;
  line-height: 1.6;
}

.retry-button {
  height: 52px;
  font-size: 13px;
}

/* =====================================================
   LOADING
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
   PHONE <= 400px
===================================================== */

@media (max-width: 400px) {

  .page-content {
    padding-left: 13px;
    padding-right: 13px;
  }

  .page-title h1 {
    font-size: 28px;
  }

  .page-title p {
    font-size: 11px;
  }

  .summary-card {
    gap: 9px;
    padding: 14px;
  }

  .summary-icon {
    width: 41px;
    height: 41px;
    flex-basis: 41px;
  }

  .summary-card strong {
    font-size: 25px;
  }

  .history-title h2 {
    font-size: 16px;
  }

  .history-title > span,
  .history-title small {
    font-size: 9px;
  }

  .status-badge {
    font-size: 9px;
  }

  .amount-box strong {
    font-size: 16px;
  }

  .history-meta span {
    font-size: 9px;
  }

  .history-meta strong {
    font-size: 10px;
  }
}

/* =====================================================
   SMALL PHONE <= 350px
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
  .history-header-icon {
    width: 40px;
    height: 40px;
  }

  .page-title h1 {
    font-size: 25px;
  }

  .page-title p {
    font-size: 10px;
  }

  /* จอเล็กมากให้ summary เรียงลงมา
     จะได้ไม่ต้องลด font จนเล็ก */
  .summary-grid {
    grid-template-columns: 1fr;
  }

  .summary-card {
    min-height: 72px;
  }

  .history-top {
    align-items: flex-start;
  }

  .status-icon {
    width: 42px;
    height: 42px;
    flex-basis: 42px;
  }

  .history-title h2 {
    font-size: 15px;
  }

  .amount-box span {
    font-size: 9px;
  }

  .amount-box strong {
    font-size: 15px;
  }

  /*
    วันที่และยอดสลิปเรียงลงมา
    แทนการบีบตัวหนังสือ
  */
  .history-meta {
    grid-template-columns: 1fr;
    gap: 9px;
  }

  .history-meta > div:last-child {
    text-align: left;
  }

  .history-meta span {
    font-size: 9px;
  }

  .history-meta strong {
    font-size: 10px;
  }
}
</style>