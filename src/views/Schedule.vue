<script setup>
import {
  computed,
  nextTick,
  onMounted
} from 'vue'

import { useContract } from '../composables/useContract.js'
import BottomNav from '../components/BottomNav.vue'

const {
  loading,
  error,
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

const remainingCount = computed(() =>
  installments.value.filter(
    (item) => item.status !== 'paid'
  ).length
)

const currentInstallment = computed(() =>
  installments.value.find(
    (item) => item.status !== 'paid'
  ) || null
)

const progressPercent = computed(() => {
  const total =
    installments.value.length

  if (!total) {
    return 0
  }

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

/* =====================================================
   FORMAT
===================================================== */

const money = (value) =>
  new Intl.NumberFormat(
    'th-TH',
    {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    }
  ).format(
    Number(value || 0)
  )

const formatDate = (value) => {
  if (!value) {
    return '-'
  }

  const date = new Date(
    `${value}T00:00:00`
  )

  if (
    Number.isNaN(
      date.getTime()
    )
  ) {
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

/* =====================================================
   AUTO SCROLL
===================================================== */

const scrollToCurrentInstallment =
  async () => {
    await nextTick()

    if (
      !currentInstallment.value
    ) {
      return
    }

    window.setTimeout(() => {
      const element =
        document.getElementById(
          `installment-${currentInstallment.value.id}`
        )

      element?.scrollIntoView({
        behavior: 'smooth',
        block: 'center'
      })
    }, 350)
  }

/* =====================================================
   LOAD
===================================================== */

onMounted(async () => {
  await load()

  await scrollToCurrentInstallment()
})
</script>

<template>
  <main class="schedule-page">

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
                กำลังโหลดตารางผ่อน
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
         ERROR
    ================================================= -->

    <section
      v-if="!loading && error"
      class="state-page"
    >

      <div class="state-card">

        <div class="state-error-icon">
          !
        </div>

        <h2>
          โหลดตารางผ่อนไม่สำเร็จ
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
         CONTENT
    ================================================= -->

    <template v-else-if="!loading && !error">

      <div class="page-content">

        <!-- BRAND -->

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


        <!-- PAGE HEADER -->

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
              PAYMENT SCHEDULE
            </div>

            <h1>
              ตารางผ่อน
            </h1>

            <p>
              กำหนดชำระ ยอดเต็ม และสถานะของทุกงวด
            </p>

          </div>


          <div class="schedule-header-icon">

            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              aria-hidden="true"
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
              <path d="M8 14h2" />
              <path d="M14 14h2" />
              <path d="M8 18h2" />
              <path d="M14 18h2" />
            </svg>

          </div>

        </header>


        <!-- ==========================================
             SUMMARY
        =========================================== -->

        <section class="summary-card">

          <div class="summary-main">

            <span>
              ความคืบหน้า
            </span>

            <strong>
              {{ progressPercent }}%
            </strong>

          </div>


          <div class="progress-track">

            <span
              :style="{
                width: progressPercent + '%'
              }"
            ></span>

          </div>


          <div class="summary-stats">

            <div>

              <span>
                ทั้งหมด
              </span>

              <strong>
                {{ installments.length }}
                <small>งวด</small>
              </strong>

            </div>


            <div>

              <span>
                ชำระแล้ว
              </span>

              <strong class="paid-number">
                {{ paidCount }}
                <small>งวด</small>
              </strong>

            </div>


            <div>

              <span>
                คงเหลือ
              </span>

              <strong class="remaining-number">
                {{ remainingCount }}
                <small>งวด</small>
              </strong>

            </div>

          </div>


          <div
            v-if="currentInstallment"
            class="current-summary"
          >

            <div class="current-summary-icon">
              {{ currentInstallment.installment_no }}
            </div>

            <div>

              <span>
                งวดที่ต้องจัดการ
              </span>

              <strong>
                งวดที่
                {{ currentInstallment.installment_no }}
              </strong>

            </div>


            <RouterLink
              :to="`/payment/${currentInstallment.id}`"
            >
              ไปที่งวด
              <b>›</b>
            </RouterLink>

          </div>

        </section>


        <!-- ==========================================
             LIST HEADER
        =========================================== -->

        <div class="list-heading">

          <div>

            <span>
              INSTALLMENTS
            </span>

            <h2>
              รายการค่างวด
            </h2>

          </div>


          <span class="installment-count">
            {{ installments.length }}
          </span>

        </div>


        <!-- ==========================================
             EMPTY
        =========================================== -->

        <section
          v-if="!installments.length"
          class="empty-card"
        >

          <div class="empty-icon">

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

          </div>

          <h2>
            ยังไม่มีข้อมูลตารางผ่อน
          </h2>

          <p>
            เมื่อตารางผ่อนถูกสร้าง
            รายการค่างวดจะแสดงที่หน้านี้
          </p>

        </section>


        <!-- ==========================================
             INSTALLMENTS
        =========================================== -->

        <section
          v-else
          class="installment-list"
        >

          <RouterLink
            v-for="item in installments"
            :id="`installment-${item.id}`"
            :key="item.id"
            :to="`/payment/${item.id}`"
            :class="[
              'installment-card',
              {
                current:
                  item.id ===
                  currentInstallment?.id
              }
            ]"
          >

            <!-- CURRENT LABEL -->

            <div
              v-if="
                item.id ===
                currentInstallment?.id
              "
              class="current-label"
            >
              งวดปัจจุบัน
            </div>


            <!-- NUMBER -->

            <div
              :class="[
                'installment-number',
                item.status
              ]"
            >

              <small>
                งวด
              </small>

              <strong>
                {{ item.installment_no }}
              </strong>

            </div>


            <!-- INFO -->

            <div class="installment-info">

              <div class="due-row">

                <span>
                  กำหนดชำระ
                </span>

                <strong>
                  {{ formatDate(item.due_date) }}
                </strong>

              </div>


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


            <!-- AMOUNT -->

            <div class="installment-amount">

              <span>
                ยอดเต็ม
              </span>

              <strong>
                {{ money(item.amount) }}
              </strong>

              <small>
                บาท
              </small>

            </div>


            <!-- ARROW -->

            <span class="row-arrow">
              ›
            </span>

          </RouterLink>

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

.schedule-page {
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
   MITSUBISHI LOGO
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

  pointer-events: none;
}

.decor-one {
  top: -470px;
  right: -390px;

  transform: rotate(25deg);
}

.decor-two {
  bottom: -490px;
  left: -410px;

  transform: rotate(-25deg);
}

.loading-content {
  position: relative;
  z-index: 2;

  display: flex;
  flex-direction: column;
  align-items: center;
}

.loading-brand {
  display: flex;
  align-items: baseline;

  margin-top: 21px;

  color: var(--black);

  font-size: 40px;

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

  font-size: 9px;
  font-weight: 700;

  letter-spacing: 5px;
}

.loading-info {
  display: flex;
  align-items: center;

  gap: 13px;

  margin-top: 52px;

  padding:
    12px
    19px;

  background:
    rgba(255, 255, 255, .92);

  border:
    1px solid #e1e7ee;

  border-radius: 999px;

  box-shadow:
    0 12px 35px
    rgba(31, 48, 69, .07);
}

.loading-info strong {
  display: block;

  color: #263648;

  font-size: 13px;
}

.loading-info small {
  display: block;

  margin-top: 3px;

  color: #929dac;

  font-size: 10px;
}

.loading-spinner {
  width: 30px;
  height: 30px;

  flex: 0 0 30px;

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
  transition: opacity .2s ease;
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

  font-size: 23px;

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
.schedule-header-icon {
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

.schedule-header-icon {
  color: var(--blue);
}

.schedule-header-icon svg {
  width: 23px;
  height: 23px;
}

.eyebrow {
  margin-bottom: 4px;

  color: var(--blue);

  font-size: 10px;
  font-weight: 850;

  letter-spacing: 2.2px;
}

.page-title h1 {
  margin: 0;

  color: var(--black);

  font-size: 30px;
  font-weight: 850;

  letter-spacing: -.8px;
}

.page-title p {
  margin: 5px 0 0;

  color: var(--muted);

  font-size: 12px;
  line-height: 1.5;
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
  width: min(100%, 390px);

  padding: 30px 24px;

  text-align: center;

  background: #fff;

  border:
    1px solid var(--border);

  border-radius: 25px;

  box-shadow:
    0 17px 45px
    rgba(31, 48, 69, .08);
}

.state-error-icon {
  width: 54px;
  height: 54px;

  display: grid;
  place-items: center;

  margin: 0 auto 15px;

  color: #fff;
  background: #df4c4c;

  border-radius: 18px;

  font-size: 22px;
  font-weight: 900;
}

.state-card h2 {
  margin: 0;

  font-size: 21px;
}

.state-card p {
  margin: 9px 0 0;

  color: var(--muted);

  font-size: 12px;
  line-height: 1.6;
}

.retry-button {
  min-width: 165px;
  height: 52px;

  margin-top: 22px;

  color: #fff;
  background: var(--blue);

  border: 0;
  border-radius: 999px;

  font-size: 13px;
  font-weight: 800;

  cursor: pointer;
}

/* =====================================================
   SUMMARY
===================================================== */

.summary-card {
  margin-bottom: 27px;

  padding: 20px;

  background: #fff;

  border:
    1px solid var(--border);

  border-radius: 23px;

  box-shadow:
    0 10px 30px
    rgba(31, 48, 69, .055);
}

.summary-main {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
}

.summary-main span {
  color: #718196;

  font-size: 11px;
  font-weight: 700;
}

.summary-main strong {
  color: var(--blue);

  font-size: 30px;
  line-height: 1;

  font-weight: 900;
}

.progress-track {
  height: 10px;

  margin: 15px 0 18px;

  overflow: hidden;

  background: #e8ecf1;

  border-radius: 999px;
}

.progress-track > span {
  display: block;

  height: 100%;

  background:
    linear-gradient(
      90deg,
      #176cf5,
      #3288ff
    );

  border-radius: inherit;

  transition: width .4s ease;
}

.summary-stats {
  display: grid;

  grid-template-columns:
    repeat(3, 1fr);

  gap: 8px;
}

.summary-stats > div {
  padding:
    10px
    6px;

  text-align: center;

  background: #f7f9fc;

  border-radius: 13px;
}

.summary-stats span {
  display: block;

  color: #7a899b;

  font-size: 10px;
}

.summary-stats strong {
  display: block;

  margin-top: 4px;

  color: #27394d;

  font-size: 18px;
  font-weight: 900;
}

.summary-stats strong small {
  font-size: 10px;
}

.summary-stats .paid-number {
  color: #198955;
}

.summary-stats .remaining-number {
  color: #bb7109;
}

/* CURRENT SUMMARY */

.current-summary {
  display: grid;

  grid-template-columns:
    43px
    minmax(0, 1fr)
    auto;

  align-items: center;

  gap: 10px;

  margin-top: 16px;
  padding-top: 15px;

  border-top:
    1px solid #edf0f4;
}

.current-summary-icon {
  width: 43px;
  height: 43px;

  display: grid;
  place-items: center;

  color: #fff;
  background: var(--blue);

  border-radius: 13px;

  font-size: 16px;
  font-weight: 900;
}

.current-summary div:nth-child(2) span {
  display: block;

  color: #7b8b9d;

  font-size: 10px;
}

.current-summary div:nth-child(2) strong {
  display: block;

  margin-top: 2px;

  color: #273b50;

  font-size: 13px;
}

.current-summary a {
  display: flex;
  align-items: center;

  gap: 4px;

  color: var(--blue);

  text-decoration: none;

  font-size: 11px;
  font-weight: 800;
}

.current-summary a b {
  font-size: 19px;
  font-weight: 400;
}

/* =====================================================
   LIST HEADING
===================================================== */

.list-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin:
    0
    4px
    13px;
}

.list-heading > div > span {
  color: var(--blue);

  font-size: 10px;
  font-weight: 850;

  letter-spacing: 1.4px;
}

.list-heading h2 {
  margin: 3px 0 0;

  color: var(--black);

  font-size: 21px;
  font-weight: 850;
}

.installment-count {
  min-width: 36px;
  height: 31px;

  display: grid;
  place-items: center;

  padding: 0 8px;

  color: var(--blue);
  background: #eaf2ff;

  border-radius: 10px;

  font-size: 12px;
  font-weight: 850;
}

/* =====================================================
   INSTALLMENTS
===================================================== */

.installment-list {
  display: grid;

  gap: 10px;
}

.installment-card {
  position: relative;

  min-height: 90px;

  display: grid;

  grid-template-columns:
    58px
    minmax(0, 1fr)
    auto
    15px;

  align-items: center;

  gap: 12px;

  padding:
    14px
    14px;

  color: inherit;
  background: #fff;

  border:
    1px solid var(--border);

  border-radius: 20px;

  box-shadow:
    0 8px 25px
    rgba(31, 48, 69, .045);

  text-decoration: none;

  transition:
    transform .16s ease,
    border-color .16s ease,
    box-shadow .16s ease;
}

.installment-card:active {
  transform: scale(.99);
}

.installment-card.current {
  padding-top: 23px;

  background:
    linear-gradient(
      100deg,
      #f0f6ff,
      #ffffff 72%
    );

  border-color:
    rgba(23, 108, 245, .35);

  box-shadow:
    0 11px 30px
    rgba(23, 108, 245, .09);
}

.current-label {
  position: absolute;

  top: 0;
  left: 16px;

  padding:
    4px
    9px;

  color: #fff;
  background: var(--blue);

  border-radius:
    0
    0
    9px
    9px;

  font-size: 9px;
  font-weight: 800;
}

/* NUMBER */

.installment-number {
  width: 55px;
  height: 57px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  color: #2974ba;
  background: #edf5fd;

  border-radius: 15px;
}

.installment-number small {
  font-size: 10px;
  font-weight: 700;
}

.installment-number strong {
  margin-top: 1px;

  font-size: 21px;
  line-height: 1;

  font-weight: 900;
}

.installment-card.current
.installment-number {
  color: #fff;

  background:
    linear-gradient(
      145deg,
      #2177ff,
      #1761eb
    );

  box-shadow:
    0 7px 17px
    rgba(23, 108, 245, .2);
}

/* PAID */

.installment-number.paid {
  color: #167849;
  background: #e8f8ef;
}

/* REJECTED */

.installment-number.rejected {
  color: #c34444;
  background: #ffeded;
}

/* =====================================================
   DATE / STATUS
===================================================== */

.installment-info {
  min-width: 0;
}

.due-row > span {
  display: block;

  color: #8997a7;

  font-size: 10px;
}

.due-row > strong {
  display: block;

  margin-top: 3px;

  color: #364c64;

  font-size: 12px;
  font-weight: 800;
}

.status-badge {
  display: inline-flex;
  align-items: center;

  gap: 5px;

  margin-top: 6px;

  padding:
    6px
    9px;

  border-radius: 999px;

  font-size: 10px;
  font-style: normal;
  font-weight: 800;

  white-space: nowrap;
}

.status-badge i {
  width: 6px;
  height: 6px;

  background: currentColor;

  border-radius: 50%;
}

.status-badge.paid {
  color: #198451;
  background: #ddf8e9;
}

.status-badge.pending,
.status-badge.partial {
  color: #b76e04;
  background: #fff1d2;
}

.status-badge.submitted {
  color: #176eb4;
  background: #e4f3ff;
}

.status-badge.rejected {
  color: #c34343;
  background: #ffebeb;
}

/* =====================================================
   AMOUNT
===================================================== */

.installment-amount {
  text-align: right;

  white-space: nowrap;
}

.installment-amount > span {
  display: block;

  color: #8897a7;

  font-size: 10px;
}

.installment-amount > strong {
  display: block;

  margin-top: 3px;

  color: #17283b;

  font-size: 15px;
  font-weight: 900;
}

.installment-amount > small {
  display: block;

  margin-top: 1px;

  color: #7e8d9f;

  font-size: 9px;
}

.row-arrow {
  color: #718298;

  font-size: 24px;
  font-weight: 300;
}

/* =====================================================
   EMPTY
===================================================== */

.empty-card {
  padding:
    35px
    20px;

  text-align: center;

  background: #fff;

  border:
    1px solid var(--border);

  border-radius: 23px;
}

.empty-icon {
  width: 59px;
  height: 59px;

  display: grid;
  place-items: center;

  margin:
    0
    auto
    12px;

  color: var(--blue);
  background: #eaf3ff;

  border-radius: 18px;
}

.empty-icon svg {
  width: 27px;
  height: 27px;
}

.empty-card h2 {
  margin: 0;

  font-size: 17px;
}

.empty-card p {
  margin: 6px 0 0;

  color: var(--muted);

  font-size: 11px;
  line-height: 1.6;
}

/* =====================================================
   MOBILE
===================================================== */

@media (max-width: 400px) {

  .page-content {
    padding-left: 13px;
    padding-right: 13px;
  }

  .brand-header {
    margin-bottom: 23px;
  }

  .page-title h1 {
    font-size: 28px;
  }

  .page-title p {
    font-size: 11px;
  }

  .summary-card {
    padding: 17px;
  }

  .summary-main strong {
    font-size: 28px;
  }

  .summary-stats span {
    font-size: 9px;
  }

  .summary-stats strong {
    font-size: 17px;
  }

  .installment-card {
    grid-template-columns:
      54px
      minmax(0, 1fr)
      auto
      13px;

    gap: 9px;

    padding-right: 11px;
    padding-left: 11px;
  }

  .installment-number {
    width: 51px;
    height: 54px;
  }

  .due-row > strong {
    font-size: 11px;
  }

  .status-badge {
    font-size: 9px;
  }

  .installment-amount > strong {
    font-size: 14px;
  }

}

/* =====================================================
   SMALL PHONE

   จอเล็กมาก:
   เปลี่ยน layout แทนการลดตัวหนังสือ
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
  .schedule-header-icon {
    width: 40px;
    height: 40px;
  }

  .page-title h1 {
    font-size: 25px;
  }

  .page-title p {
    font-size: 10px;
  }

  .summary-stats {
    gap: 5px;
  }

  .summary-stats > div {
    padding:
      9px
      3px;
  }

  .current-summary {
    grid-template-columns:
      40px
      minmax(0, 1fr);
  }

  .current-summary a {
    grid-column: 2;

    justify-self: start;
  }

  /*
    แถวค่างวดเปลี่ยน layout
    ไม่บีบตัวหนังสือ
  */

  .installment-card {
    grid-template-columns:
      52px
      minmax(0, 1fr)
      14px;

    min-height: 104px;
  }

  .installment-amount {
    grid-column:
      2;

    margin-top: -5px;

    text-align: left;
  }

  .installment-amount > span {
    display: none;
  }

  .installment-amount > strong,
  .installment-amount > small {
    display: inline;
  }

  .installment-amount > strong {
    font-size: 13px;
  }

  .installment-amount > small {
    margin-left: 3px;

    font-size: 9px;
  }

  .row-arrow {
    grid-column: 3;
    grid-row: 1 / span 2;

    align-self: center;
  }

}

/* =====================================================
   REDUCED MOTION
===================================================== */

@media (
  prefers-reduced-motion:
  reduce
) {

  .installment-card,
  .progress-track > span,
  .loading-fade-enter-active,
  .loading-fade-leave-active {
    transition-duration: .01ms;
  }

}
</style>