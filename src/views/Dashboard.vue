<script setup>
import { computed, onMounted } from 'vue'
import { useContract } from '../composables/useContract.js'
import BottomNav from '../components/BottomNav.vue'
import teslaCar from '../assets/tesla-model-3.png'

const {
  loading,
  error,
  contract,
  role,
  installments,
  load
} = useContract()

/* =====================================================
   SUMMARY
===================================================== */

const paidCount = computed(() =>
  installments.value.filter(
    (item) => item.status === 'paid'
  ).length
)

const remaining = computed(() =>
  installments.value.filter(
    (item) => item.status !== 'paid'
  )
)

const next = computed(() =>
  remaining.value.find((item) =>
    ['partial', 'submitted', 'rejected'].includes(item.status)
  ) ||
  remaining.value.find(
    (item) => item.status === 'pending'
  ) ||
  null
)

const remainingTotal = computed(() =>
  remaining.value.reduce(
    (total, item) =>
      total + Number(item.amount || 0),
    0
  )
)

const contractTotal = computed(() =>
  installments.value.reduce(
    (total, item) =>
      total + Number(item.amount || 0),
    0
  )
)

const progressPercent = computed(() => {
  const total = Number(
    contract.value?.total_installments || 0
  )

  if (!total) return 0

  return Math.min(
    100,
    Math.max(
      0,
      Math.round(
        (paidCount.value / total) * 100
      )
    )
  )
})

const visibleInstallments = computed(() => {
  const currentIndex =
    installments.value.findIndex(
      (item) => item.id === next.value?.id
    )

  if (currentIndex >= 0) {
    return installments.value.slice(
      Math.max(0, currentIndex - 1),
      currentIndex + 2
    )
  }

  return installments.value.slice(
    Math.max(
      0,
      installments.value.length - 3
    )
  )
})

/* =====================================================
   FORMAT
===================================================== */

const money = (value) =>
  new Intl.NumberFormat('th-TH', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  }).format(Number(value || 0))

const formatDate = (value) => {
  if (!value) return 'ไม่ระบุวัน'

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

const statusText = (status) =>
  ({
    paid: 'ชำระแล้ว',
    pending: 'รอชำระ',
    partial: 'ชำระบางส่วน',
    submitted: 'รอตรวจสอบ',
    rejected: 'ไม่อนุมัติ'
  })[status] || status

/* =====================================================
   LOAD
===================================================== */

onMounted(() => {
  load()
})
</script>

<template>
  <main class="dashboard-page">

    <!-- ================================================
         FULL SCREEN LOADING
    ================================================= -->

    <Transition name="loading-fade">
      <section
        v-if="loading"
        class="loading-screen"
        aria-live="polite"
      >
        <div class="loading-decor decor-one"></div>
        <div class="loading-decor decor-two"></div>

        <div class="loading-content">

          <!-- Mitsubishi -->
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
              <strong>กำลังโหลดข้อมูล</strong>
              <small>กรุณารอสักครู่...</small>
            </div>
          </div>

        </div>
      </section>
    </Transition>


    <!-- ================================================
         ERROR
    ================================================= -->

    <section
      v-if="!loading && error"
      class="state-page"
    >
      <div class="state-card">

        <div class="state-icon error-icon">
          !
        </div>

        <h2>
          โหลดข้อมูลไม่สำเร็จ
        </h2>

        <p>
          {{ error }}
        </p>

        <button
          type="button"
          class="retry-button"
          @click="load"
        >
          ลองโหลดอีกครั้ง
        </button>

      </div>
    </section>


    <!-- ================================================
         NO CONTRACT
    ================================================= -->

    <section
      v-else-if="!loading && !contract"
      class="state-page"
    >
      <div class="state-card">

        <div class="state-icon">
          i
        </div>

        <h2>
          ไม่พบข้อมูลสัญญา
        </h2>

        <p>
          ยังไม่มีข้อมูลสัญญาที่เชื่อมกับบัญชีนี้
        </p>

        <button
          type="button"
          class="retry-button"
          @click="load"
        >
          โหลดข้อมูลอีกครั้ง
        </button>

      </div>
    </section>


    <!-- ================================================
         DASHBOARD
    ================================================= -->

    <template v-else-if="!loading && contract">

      <div class="dashboard-content">

        <!-- HEADER -->

        <header class="app-header">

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

          <div class="profile-button">
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
            >
              <circle
                cx="12"
                cy="8"
                r="3.5"
              />

              <path
                d="M5 21c.7-4.1 3-6.2 7-6.2s6.3 2.1 7 6.2"
              />
            </svg>
          </div>

        </header>


        <!-- TITLE -->

        <section class="page-heading">

          <div class="eyebrow">
            MY CAR PAYMENT
          </div>

          <h1>
            ค่างวดรถของฉัน
          </h1>

          <p>
            ติดตามยอดและสถานะค่างวดได้ในที่เดียว
          </p>

        </section>


        <!-- VEHICLE -->

        <section class="card vehicle-card">

          <div class="vehicle-info">

            <span class="section-label">
              รถในสัญญา
            </span>

            <h2>
              {{ contract.car_name || 'รถในสัญญา' }}
            </h2>

            <p>
              เลขที่สัญญา
              {{ contract.contract_no || '-' }}
            </p>

            <span class="active-badge">
              <i></i>
              ใช้งานอยู่
            </span>

          </div>


          <div class="vehicle-visual">

            <div class="car-glow"></div>

            <img
              :src="teslaCar"
              alt="รถในสัญญา"
              class="vehicle-image"
              draggable="false"
            >

          </div>

        </section>


        <!-- SUMMARY -->

        <section class="card summary-card">

          <div class="summary-heading">

            <div>

              <span class="section-label">
                ยอดเงินเรียกเก็บคงเหลือ
              </span>

              <div class="remaining-amount">
                {{ money(remainingTotal) }}

                <small>
                  บาท
                </small>
              </div>

            </div>


            <div class="total-note">

              <span>
                จากยอดรวม
                {{ money(contractTotal) }}
                บาท
              </span>

              <small>
                ({{ contract.total_installments }} งวด)
              </small>

            </div>

          </div>


          <div class="progress-area">

            <div class="progress-track">

              <span
                :style="{
                  width: progressPercent + '%'
                }"
              ></span>

            </div>

            <strong>
              {{ progressPercent }}%
            </strong>

          </div>


          <div class="summary-counts">

            <span>
              ชำระแล้ว
              <strong>
                {{ paidCount }} งวด
              </strong>
            </span>

            <span>
              คงเหลือ
              <strong>
                {{ remaining.length }} งวด
              </strong>
            </span>

          </div>

        </section>


        <!-- ==========================================
             CURRENT INSTALLMENT
        =========================================== -->

        <section
          v-if="next"
          class="card current-card"
        >

          <div class="current-top">

            <span class="section-label">
              งวดปัจจุบัน
            </span>

            <em
              :class="[
                'status-pill',
                next.status
              ]"
            >
              {{ statusText(next.status) }}
            </em>

          </div>


          <div class="current-content">

            <div class="installment-number">

              <small>
                งวดที่
              </small>

              <strong>
                {{ next.installment_no }}
              </strong>

            </div>


            <div class="current-detail">

              <span>
                จำนวนเงิน
              </span>

              <h2>
                {{ money(next.amount) }}

                <small>
                  บาท
                </small>
              </h2>

              <p>
                กำหนดชำระ
                {{ formatDate(next.due_date) }}
              </p>

            </div>

          </div>


          <!-- PAYMENT -->

          <RouterLink
            v-if="
              [
                'pending',
                'partial',
                'rejected'
              ].includes(next.status)
            "
            class="primary-button"
            :to="`/payment/${next.id}`"
          >

            <span>
              แนบสลิปชำระงวดนี้
            </span>

            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
            >
              <path d="M5 12h14" />
              <path d="m13 6 6 6-6 6" />
            </svg>

          </RouterLink>


          <!-- SUBMITTED -->

          <template
            v-else-if="next.status === 'submitted'"
          >

            <div class="submitted-message">

              <span class="submitted-check">
                ✓
              </span>

              <div>

                <strong>
                  แนบสลิปแล้ว
                </strong>

                <small>
                  กำลังรอผู้ผ่อนคนที่ 2 ตรวจสอบ
                </small>

              </div>

            </div>


            <RouterLink
              class="secondary-button"
              :to="`/payment/${next.id}`"
            >
              ดูรายละเอียดสลิป
            </RouterLink>


            <RouterLink
              v-if="role === 'owner'"
              class="approve-button"
              :to="`/payment/${next.id}`"
            >
              ตรวจสอบและอนุมัติสลิป
            </RouterLink>

          </template>

        </section>


        <!-- COMPLETE -->

        <section
          v-else
          class="card complete-card"
        >

          <div class="complete-icon">
            ✓
          </div>

          <div>

            <h3>
              ชำระครบแล้ว
            </h3>

            <p>
              ไม่มีงวดค้างชำระ
            </p>

          </div>

        </section>


        <!-- ==========================================
             SCHEDULE LINK
        =========================================== -->

        <RouterLink
          to="/schedule"
          class="schedule-card"
        >

          <span class="schedule-icon">

            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
            >
              <rect
                x="3"
                y="5"
                width="18"
                height="16"
                rx="3"
              />

              <path d="M7 3v4" />
              <path d="M17 3v4" />
              <path d="M3 10h18" />
            </svg>

          </span>


          <div class="schedule-copy">

            <strong>
              ตารางผ่อน
            </strong>

            <span>
              ดูยอดเต็ม กำหนดชำระ และสถานะทุกงวด
            </span>

          </div>


          <span class="schedule-arrow">
            ›
          </span>

        </RouterLink>


        <!-- ==========================================
             STATUS
        =========================================== -->

        <section class="status-section">

          <div class="status-heading">

            <h2>
              สถานะการผ่อน
            </h2>

            <RouterLink to="/schedule">
              ดูทั้งหมด
              <span>›</span>
            </RouterLink>

          </div>


          <div class="card status-card">

            <RouterLink
              v-for="item in visibleInstallments"
              :key="item.id"
              class="status-row"
              :to="`/payment/${item.id}`"
            >

              <div class="status-left">

                <strong>
                  งวดที่
                  {{ item.installment_no }}
                </strong>

                <em
                  :class="[
                    'status-badge',
                    item.status
                  ]"
                >
                  <i></i>

                  {{ statusText(item.status) }}
                </em>

              </div>


              <div class="status-date">
                {{ formatDate(item.due_date) }}
              </div>


              <div class="status-amount">
                {{ money(item.amount) }}

                <small>
                  บาท
                </small>
              </div>


              <span class="status-arrow">
                ›
              </span>

            </RouterLink>


            <div
              v-if="!visibleInstallments.length"
              class="empty-status"
            >
              ยังไม่มีข้อมูลค่างวด
            </div>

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
}


/* =====================================================
   PAGE
===================================================== */

.dashboard-page {
  --blue: #176cf5;
  --blue-dark: #0d58e5;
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
      #f8fafc 260px,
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

.dashboard-content {
  width: min(100%, 520px);

  margin:
    0
    auto;

  padding:
    max(
      26px,
      env(safe-area-inset-top)
    )
    17px
    calc(
      115px +
      env(safe-area-inset-bottom)
    );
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
    .5s
    ease;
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
    rgba(
      255,
      255,
      255,
      .9
    );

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
   MITSUBISHI
===================================================== */

.mitsubishi-logo {
  position: relative;

  flex:
    0
    0
    auto;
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
  left: 4px;
  top: 40px;

  transform:
    rotate(60deg);
}

.logo-large .diamond-right {
  right: 4px;
  top: 40px;

  transform:
    rotate(-60deg);
}


/* SMALL */

.logo-small {
  width: 38px;
  height: 34px;
}

.logo-small .diamond {
  width: 17px;
  height: 17px;
}

.logo-small .diamond-top {
  top: 0;
  left: 10.5px;
}

.logo-small .diamond-left {
  left: 2px;
  top: 15px;

  transform:
    rotate(60deg);
}

.logo-small .diamond-right {
  right: 2px;
  top: 15px;

  transform:
    rotate(-60deg);
}


/* =====================================================
   STATE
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

  background: white;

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

  color: white;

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

  color: var(--black);

  font-size: 20px;
}

.state-card p {
  margin:
    8px
    0
    0;

  color: var(--muted);

  font-size: 13px;

  line-height: 1.6;
}

.retry-button {
  min-width: 165px;
  height: 49px;

  margin-top: 22px;

  color: white;

  background:
    var(--blue);

  border: 0;

  border-radius: 999px;

  font-size: 13px;

  font-weight: 750;

  cursor: pointer;
}


/* =====================================================
   HEADER
===================================================== */

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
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

.profile-button {
  width: 44px;
  height: 44px;

  display: grid;
  place-items: center;

  color: #40536a;

  background: #edf1f5;

  border-radius: 50%;
}

.profile-button svg {
  width: 23px;
  height: 23px;
}


/* =====================================================
   HEADING
===================================================== */

.page-heading {
  margin:
    34px
    0
    25px;
}

.eyebrow {
  margin-bottom: 7px;

  color:
    var(--blue);

  font-size: 9px;

  font-weight: 850;

  letter-spacing: 3px;
}

.page-heading h1 {
  margin: 0;

  color:
    var(--black);

  font-size:
    clamp(
      31px,
      8vw,
      40px
    );

  line-height: 1.15;

  font-weight: 850;

  letter-spacing: -1.3px;
}

.page-heading p {
  margin:
    7px
    0
    0;

  color:
    var(--muted);

  font-size: 13px;
}


/* =====================================================
   CARD
===================================================== */

.card {
  margin-bottom: 14px;

  background:
    rgba(
      255,
      255,
      255,
      .97
    );

  border:
    1px solid
    var(--border);

  border-radius: 23px;

  box-shadow:
    0
    10px
    32px
    rgba(
      31,
      48,
      69,
      .055
    );
}

.section-label {
  display: block;

  color:
    #6e7d90;

  font-size: 11px;

  font-weight: 700;
}


/* =====================================================
   VEHICLE
===================================================== */

.vehicle-card {
  position: relative;

  min-height: 202px;

  padding: 21px;

  overflow: hidden;
}

.vehicle-info {
  position: relative;
  z-index: 3;

  width: 58%;

  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.vehicle-info h2 {
  margin:
    8px
    0
    0;

  color:
    var(--black);

  font-size: 24px;

  line-height: 1.15;

  font-weight: 850;

  letter-spacing: -.6px;
}

.vehicle-info p {
  margin:
    7px
    0
    0;

  color:
    #68778b;

  font-size: 11px;
}

.active-badge {
  display: inline-flex;
  align-items: center;

  gap: 7px;

  margin-top: 17px;

  padding:
    7px
    11px;

  color:
    #158a50;

  background:
    #ddf8e9;

  border-radius: 999px;

  font-size: 10px;

  font-weight: 800;
}

.active-badge i {
  width: 7px;
  height: 7px;

  background:
    #17ad64;

  border-radius: 50%;
}

.vehicle-visual {
  position: absolute;

  right: -37px;
  bottom: -7px;

  width: 67%;
  height: 84%;

  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
}

.car-glow {
  position: absolute;

  inset: 10%;

  background:
    radial-gradient(
      circle,
      rgba(
        23,
        108,
        245,
        .11
      ),
      transparent 68%
    );

  filter:
    blur(15px);
}

.vehicle-image {
  position: relative;
  z-index: 2;

  width: 130%;
  max-height: 100%;

  object-fit: contain;

  filter:
    drop-shadow(
      0
      17px
      13px
      rgba(
        24,
        36,
        52,
        .16
      )
    );

  pointer-events: none;

  user-select: none;
}


/* =====================================================
   SUMMARY
===================================================== */

.summary-card {
  padding: 21px;
}

.summary-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;

  gap: 15px;
}

.remaining-amount {
  margin-top: 7px;

  color:
    var(--black);

  font-size:
    clamp(
      29px,
      8vw,
      39px
    );

  line-height: 1;

  font-weight: 900;

  letter-spacing: -1.3px;
}

.remaining-amount small {
  color:
    #6d7f94;

  font-size: 14px;

  font-weight: 700;

  letter-spacing: 0;
}

.total-note {
  padding-top: 4px;

  color:
    #718198;

  text-align: right;

  font-size: 9px;
}

.total-note span,
.total-note small {
  display: block;
}

.total-note small {
  margin-top: 4px;
}

.progress-area {
  display: flex;
  align-items: center;

  gap: 11px;

  margin-top: 23px;
}

.progress-track {
  flex: 1;

  height: 10px;

  overflow: hidden;

  background:
    #e8ecf1;

  border-radius: 999px;
}

.progress-track span {
  display: block;

  height: 100%;

  background:
    linear-gradient(
      90deg,
      #176cf5,
      #2b85ff
    );

  border-radius: inherit;

  transition:
    width .4s ease;
}

.progress-area > strong {
  min-width: 36px;

  color:
    #41526a;

  text-align: right;

  font-size: 13px;
}

.summary-counts {
  display: flex;
  justify-content: space-between;

  margin-top: 16px;
}

.summary-counts span {
  color:
    #718198;

  font-size: 10px;
}

.summary-counts strong {
  margin-left: 4px;

  color:
    #34475f;

  font-size: 11px;
}


/* =====================================================
   CURRENT
===================================================== */

.current-card {
  padding: 21px;
}

.current-top {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin-bottom: 14px;
}

.current-content {
  display: flex;
  align-items: center;

  gap: 17px;
}

.installment-number {
  width: 88px;
  height: 91px;

  flex:
    0
    0
    88px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  color:
    var(--blue);

  background:
    linear-gradient(
      145deg,
      #eaf3ff,
      #f3f8ff
    );

  border-radius: 17px;
}

.installment-number small {
  color:
    #687b91;

  font-size: 11px;
}

.installment-number strong {
  margin-top: 2px;

  font-size: 37px;

  line-height: 1;

  font-weight: 900;
}

.current-detail {
  min-width: 0;

  flex: 1;
}

.current-detail > span {
  color:
    #758398;

  font-size: 10px;
}

.current-detail h2 {
  margin:
    5px
    0;

  color:
    var(--black);

  font-size: 24px;

  line-height: 1.15;

  font-weight: 900;

  white-space: nowrap;
}

.current-detail h2 small {
  color:
    #6e7c8f;

  font-size: 12px;
}

.current-detail p {
  margin: 0;

  color:
    #61728a;

  font-size: 10px;
}


/* =====================================================
   STATUS COLORS
===================================================== */

.status-pill,
.status-badge {
  display: inline-flex;
  align-items: center;

  gap: 6px;

  padding:
    7px
    11px;

  border-radius: 999px;

  font-size: 10px;

  font-style: normal;

  font-weight: 800;

  white-space: nowrap;
}

.status-pill.pending,
.status-pill.partial,
.status-badge.pending,
.status-badge.partial {
  color: #b76d03;

  background:
    #fff1d2;
}

.status-pill.submitted,
.status-badge.submitted {
  color: #176eb4;

  background:
    #e4f3ff;
}

.status-pill.rejected,
.status-badge.rejected {
  color: #c34343;

  background:
    #ffebeb;
}

.status-pill.paid,
.status-badge.paid {
  color: #16854d;

  background:
    #ddf8e9;
}

.status-badge i {
  width: 7px;
  height: 7px;

  background:
    currentColor;

  border-radius: 50%;
}


/* =====================================================
   PRIMARY BUTTON
===================================================== */

.primary-button,
.secondary-button,
.approve-button {
  width: 100%;

  min-height: 59px;

  display: flex;
  align-items: center;
  justify-content: center;

  margin-top: 20px;

  padding:
    0
    22px;

  border-radius: 999px;

  text-decoration: none;

  font-size: 14px;

  font-weight: 800;
}

.primary-button {
  position: relative;

  color: white;

  background:
    linear-gradient(
      135deg,
      #2177ff,
      #1761eb
    );

  box-shadow:
    0
    14px
    30px
    rgba(
      23,
      108,
      245,
      .23
    );
}

.primary-button svg {
  position: absolute;

  right: 22px;

  width: 21px;
  height: 21px;
}

.secondary-button {
  margin-top: 10px;

  color:
    var(--blue);

  background:
    #f3f7ff;

  border:
    1px solid
    #cbdcf8;
}

.approve-button {
  margin-top: 10px;

  color: white;

  background:
    #17965a;
}


/* =====================================================
   SUBMITTED
===================================================== */

.submitted-message {
  display: flex;
  align-items: center;

  gap: 10px;

  margin-top: 18px;

  padding: 13px;

  background:
    #eaf9f1;

  border-radius: 15px;
}

.submitted-check {
  width: 34px;
  height: 34px;

  flex:
    0
    0
    34px;

  display: grid;
  place-items: center;

  color: white;

  background:
    #20a966;

  border-radius: 50%;

  font-weight: 900;
}

.submitted-message strong {
  display: block;

  color: #147747;

  font-size: 12px;
}

.submitted-message small {
  display: block;

  margin-top: 2px;

  color: #678376;

  font-size: 9px;
}


/* =====================================================
   COMPLETE
===================================================== */

.complete-card {
  display: flex;
  align-items: center;

  gap: 13px;

  padding: 19px;
}

.complete-icon {
  width: 49px;
  height: 49px;

  display: grid;
  place-items: center;

  color: white;

  background:
    #20a966;

  border-radius: 17px;

  font-size: 22px;

  font-weight: 900;
}

.complete-card h3 {
  margin: 0;

  color: #193e61;

  font-size: 15px;
}

.complete-card p {
  margin:
    3px
    0
    0;

  color: #7d8d9f;

  font-size: 10px;
}


/* =====================================================
   SCHEDULE
===================================================== */

.schedule-card {
  display: grid;

  grid-template-columns:
    45px
    minmax(0, 1fr)
    25px;

  align-items: center;

  gap: 12px;

  margin-bottom: 22px;

  padding:
    16px
    18px;

  color:
    var(--text);

  background: white;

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

  text-decoration: none;
}

.schedule-icon {
  width: 42px;
  height: 42px;

  display: grid;
  place-items: center;

  color: #56708e;
}

.schedule-icon svg {
  width: 27px;
  height: 27px;
}

.schedule-copy strong {
  display: block;

  color: #1d2837;

  font-size: 14px;

  font-weight: 850;
}

.schedule-copy span {
  display: block;

  margin-top: 3px;

  color: #8390a0;

  font-size: 9px;
}

.schedule-arrow {
  color: #748397;

  text-align: right;

  font-size: 28px;
}


/* =====================================================
   STATUS
===================================================== */

.status-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin:
    0
    7px
    11px;
}

.status-heading h2 {
  margin: 0;

  color:
    var(--black);

  font-size: 19px;

  font-weight: 850;
}

.status-heading a {
  display: flex;
  align-items: center;

  gap: 5px;

  color:
    var(--blue);

  text-decoration: none;

  font-size: 11px;

  font-weight: 750;
}

.status-heading a span {
  font-size: 22px;
}

.status-card {
  overflow: hidden;
}

.status-row {
  min-height: 71px;

  display: grid;

  grid-template-columns:
    minmax(115px, 1.2fr)
    minmax(75px, 1fr)
    auto
    14px;

  align-items: center;

  gap: 9px;

  padding:
    10px
    16px;

  color: inherit;

  border-bottom:
    1px solid
    #edf0f4;

  text-decoration: none;
}

.status-row:last-child {
  border-bottom: 0;
}

.status-left {
  min-width: 0;

  display: flex;
  align-items: center;

  gap: 8px;
}

.status-left > strong {
  color: #253344;

  font-size: 11px;

  white-space: nowrap;
}

.status-badge {
  padding:
    6px
    9px;

  font-size: 9px;
}

.status-date {
  color: #69798d;

  text-align: center;

  font-size: 9px;
}

.status-amount {
  color: #172131;

  text-align: right;

  font-size: 11px;

  font-weight: 850;

  white-space: nowrap;
}

.status-amount small {
  color: #69798d;

  font-size: 8px;

  font-weight: 600;
}

.status-arrow {
  color: #718198;

  font-size: 23px;
}

.empty-status {
  padding: 25px;

  color:
    var(--muted);

  text-align: center;

  font-size: 12px;
}


/* =====================================================
   MOBILE
===================================================== */

@media (max-width: 400px) {

  .dashboard-content {
    padding-right: 13px;
    padding-left: 13px;
  }

  .page-heading {
    margin-top: 27px;
  }

  .vehicle-card {
    min-height: 187px;

    padding: 18px;
  }

  .vehicle-info {
    width: 61%;
  }

  .vehicle-info h2 {
    font-size: 21px;
  }

  .vehicle-visual {
    right: -46px;

    width: 70%;
  }

  .summary-card,
  .current-card {
    padding: 18px;
  }

  .summary-heading {
    flex-direction: column;

    gap: 8px;
  }

  .total-note {
    padding-top: 0;

    text-align: left;
  }

  .current-content {
    gap: 13px;
  }

  .installment-number {
    width: 76px;
    height: 82px;

    flex-basis: 76px;
  }

  .current-detail h2 {
    font-size: 20px;
  }

  .status-row {
    grid-template-columns:
      minmax(100px, 1fr)
      auto
      13px;
  }

  .status-date {
    display: none;
  }

  .status-left {
    align-items: flex-start;
    flex-direction: column;

    gap: 4px;
  }

}


/* =====================================================
   SHORT SCREEN
===================================================== */

@media (max-height: 700px) {

  .loading-brand {
    font-size: 32px;
  }

  .loading-info {
    margin-top: 35px;
  }

}
/* =====================================================
   READABILITY UPDATE
   Dashboard.vue
===================================================== */

/* =========================
   BRAND
========================= */

.brand-name {
  font-size: 23px;
}

/* =========================
   PAGE TITLE
========================= */

.eyebrow {
  font-size: 10px;
}

.page-heading h1 {
  font-size: clamp(33px, 8vw, 42px);
}

.page-heading p {
  margin-top: 8px;

  font-size: 13px;
  line-height: 1.55;
}

/* =========================
   VEHICLE
========================= */

.section-label {
  font-size: 12px;
}

.vehicle-info h2 {
  margin-top: 8px;

  font-size: 25px;
}

.vehicle-info p {
  margin-top: 7px;

  font-size: 11px;
}

.active-badge {
  padding: 7px 11px;

  font-size: 11px;
}

/* =========================
   SUMMARY
========================= */

.remaining-amount {
  margin-top: 9px;

  font-size: clamp(31px, 8vw, 41px);
}

.remaining-amount small {
  font-size: 15px;
}

.total-note {
  font-size: 10px;
  line-height: 1.5;
}

.total-note small {
  font-size: 10px;
}

.progress-area > strong {
  font-size: 14px;
}

.summary-counts span {
  font-size: 11px;
}

.summary-counts strong {
  font-size: 13px;
}

/* =========================
   CURRENT INSTALLMENT
========================= */

.current-top .section-label {
  font-size: 12px;
}

.installment-number small {
  font-size: 12px;
}

.installment-number strong {
  font-size: 39px;
}

.current-detail > span {
  font-size: 11px;
}

.current-detail h2 {
  margin-top: 6px;
  margin-bottom: 6px;

  font-size: 25px;
}

.current-detail h2 small {
  font-size: 13px;
}

.current-detail p {
  font-size: 11px;
}

/* =========================
   STATUS
========================= */

.status-pill,
.status-badge {
  padding: 7px 11px;

  font-size: 10px;
}

/* =========================
   PAYMENT BUTTON
========================= */

.primary-button {
  min-height: 61px;

  font-size: 14px;
}

.secondary-button,
.approve-button {
  min-height: 53px;

  font-size: 12px;
}

/* =========================
   SUBMITTED
========================= */

.submitted-message strong {
  font-size: 13px;
}

.submitted-message small {
  margin-top: 3px;

  font-size: 10px;
  line-height: 1.5;
}

/* =========================
   COMPLETE
========================= */

.complete-card h3 {
  font-size: 17px;
}

.complete-card p {
  margin-top: 4px;

  font-size: 11px;
}

/* =========================
   SCHEDULE
========================= */

.schedule-card {
  min-height: 79px;
}

.schedule-copy strong {
  font-size: 16px;
}

.schedule-copy span {
  margin-top: 4px;

  font-size: 10px;
  line-height: 1.45;
}

/* =========================
   STATUS HEADING
========================= */

.status-heading h2 {
  font-size: 21px;
}

.status-heading a {
  font-size: 12px;
}

/* =========================
   STATUS LIST
========================= */

.status-row {
  min-height: 78px;
}

.status-left > strong {
  font-size: 13px;
}

.status-badge {
  font-size: 10px;
}

.status-date {
  font-size: 10px;
}

.status-amount {
  font-size: 13px;
}

.status-amount small {
  font-size: 9px;
}

.status-arrow {
  font-size: 25px;
}

/* =========================
   EMPTY
========================= */

.empty-status {
  padding: 27px;

  font-size: 12px;
}

/* =========================
   ERROR
========================= */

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

/* =========================
   LOADING
========================= */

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
   NORMAL MOBILE
===================================================== */

@media (max-width: 400px) {

  .dashboard-content {
    padding-left: 13px;
    padding-right: 13px;
  }

  .page-heading h1 {
    font-size: 34px;
  }

  .page-heading p {
    font-size: 12px;
  }

  /* Vehicle */

  .vehicle-info h2 {
    font-size: 22px;
  }

  .vehicle-info p {
    font-size: 10px;
  }

  .section-label {
    font-size: 11px;
  }

  /* Summary */

  .remaining-amount {
    font-size: 33px;
  }

  .remaining-amount small {
    font-size: 13px;
  }

  .total-note,
  .total-note small {
    font-size: 9px;
  }

  .summary-counts span {
    font-size: 10px;
  }

  .summary-counts strong {
    font-size: 12px;
  }

  /* Installment */

  .installment-number small {
    font-size: 11px;
  }

  .installment-number strong {
    font-size: 35px;
  }

  .current-detail > span {
    font-size: 10px;
  }

  .current-detail h2 {
    font-size: 22px;
  }

  .current-detail h2 small {
    font-size: 11px;
  }

  .current-detail p {
    font-size: 10px;
  }

  .status-pill {
    font-size: 9px;
  }

  /* Button */

  .primary-button {
    min-height: 59px;

    font-size: 13px;
  }

  /* Schedule */

  .schedule-copy strong {
    font-size: 15px;
  }

  .schedule-copy span {
    font-size: 9px;
  }

  /* Status */

  .status-heading h2 {
    font-size: 19px;
  }

  .status-heading a {
    font-size: 11px;
  }

  .status-left > strong {
    font-size: 12px;
  }

  .status-badge {
    font-size: 9px;
  }

  .status-amount {
    font-size: 12px;
  }

  .status-date {
    font-size: 9px;
  }
}

/* =====================================================
   SMALL PHONE
   ใช้ layout ช่วยแทนการลด Font มากเกินไป
===================================================== */

@media (max-width: 350px) {

  .dashboard-content {
    padding-left: 11px;
    padding-right: 11px;
  }

  .brand-name {
    font-size: 21px;
  }

  .page-heading {
    margin-top: 25px;
  }

  .page-heading h1 {
    font-size: 31px;
  }

  .page-heading p {
    font-size: 11px;
  }

  /* Vehicle */

  .vehicle-card {
    padding: 16px;
  }

  .vehicle-info {
    width: 64%;
  }

  .vehicle-info h2 {
    font-size: 20px;
  }

  /* Summary */

  .summary-card {
    padding: 16px;
  }

  .remaining-amount {
    font-size: 30px;
  }

  /*
    จอเล็กให้ยอดรวมเรียงลงมา
    แทนการลดตัวหนังสือ
  */

  .summary-heading {
    flex-direction: column;

    gap: 9px;
  }

  .total-note {
    text-align: left;
  }

  /* Current installment */

  .current-card {
    padding: 16px;
  }

  .installment-number {
    width: 72px;
    height: 78px;

    flex-basis: 72px;
  }

  .installment-number strong {
    font-size: 32px;
  }

  .current-detail h2 {
    font-size: 20px;
  }

  /* Status list */

  .status-row {
    grid-template-columns:
      minmax(100px, 1fr)
      auto
      14px;

    min-height: 80px;
  }

  .status-date {
    display: none;
  }

  .status-left {
    align-items: flex-start;
    flex-direction: column;

    gap: 5px;
  }

  .status-left > strong {
    font-size: 12px;
  }

  .status-badge {
    font-size: 9px;
  }

  .status-amount {
    font-size: 11px;
  }
}
</style>