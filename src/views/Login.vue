<script setup>
import {
  computed,
  onBeforeUnmount,
  onMounted,
  ref
} from 'vue'

import { useRoute, useRouter } from 'vue-router'
import { supabase } from '../supabase.js'
import teslaCar from '../assets/tesla-model-3.png'

const route = useRoute()
const router = useRouter()

/*
  0 = Splash
  1 = Get Started
  2 = Login
*/
const step = ref(0)

const email = ref('')
const password = ref('')
const error = ref('')
const busy = ref(false)
const showPassword = ref(false)

const ONBOARDING_KEY = 'auto_finance_onboarding_completed'

let splashTimer = null
let focusTimer = null

let touchStartX = 0
let touchStartY = 0

const slideStyle = computed(() => ({
  transform: `translate3d(-${step.value * 100}%, 0, 0)`
}))

/* =====================================================
   START APP
===================================================== */

onMounted(async () => {
  /*
    เช็ก localStorage ก่อน Supabase

    เคยผ่าน Get Started แล้ว
    -> แสดง Login ทันที

    ยังไม่เคย
    -> แสดง Splash
  */
  const onboardingCompleted =
    localStorage.getItem(ONBOARDING_KEY) === '1'

  step.value = onboardingCompleted ? 2 : 0

  try {
    /*
      ตรวจสอบ Supabase Session เบื้องหลัง
    */
    const {
      data,
      error: sessionError
    } = await supabase.auth.getSession()

    if (sessionError) {
      console.error(
        'Get session error:',
        sessionError
      )
    }

    /*
      ถ้ายังมี Session อยู่
      เข้า Dashboard ทันที
    */
    if (data?.session) {
      await router.replace('/dashboard')
      return
    }

    /*
      เคยผ่าน onboarding แล้ว
      ตอนนี้อยู่หน้า Login เรียบร้อย
    */
    if (onboardingCompleted) {
      return
    }

    /*
      ผู้ใช้ใหม่เท่านั้น

      Splash 2 วินาที
      -> Get Started
    */
    splashTimer = window.setTimeout(() => {
      if (step.value === 0) {
        step.value = 1
      }
    }, 2000)
  } catch (err) {
    console.error('Startup error:', err)

    /*
      ถ้า Supabase มีปัญหา

      ผู้ใช้เก่า:
      ยังคงอยู่หน้า Login

      ผู้ใช้ใหม่:
      Splash -> Get Started
    */
    if (!onboardingCompleted) {
      splashTimer = window.setTimeout(() => {
        if (step.value === 0) {
          step.value = 1
        }
      }, 2000)
    }
  }
})

/* =====================================================
   CLEANUP
===================================================== */

onBeforeUnmount(() => {
  if (splashTimer) {
    window.clearTimeout(splashTimer)
  }

  if (focusTimer) {
    window.clearTimeout(focusTimer)
  }
})

/* =====================================================
   GET STARTED -> LOGIN
===================================================== */

function openLogin() {
  /*
    จำว่าอุปกรณ์นี้เคยผ่าน
    Get Started แล้ว
  */
  localStorage.setItem(
    ONBOARDING_KEY,
    '1'
  )

  error.value = ''

  step.value = 2

  /*
    รอ Slide animation
    แล้วค่อย Focus Email
  */
  focusTimer = window.setTimeout(() => {
    document
      .querySelector('#login-email')
      ?.focus()
  }, 750)
}

/* =====================================================
   SWIPE
===================================================== */

function handleTouchStart(event) {
  const touch = event.touches?.[0]

  if (!touch) return

  touchStartX = touch.clientX
  touchStartY = touch.clientY
}

function handleTouchEnd(event) {
  const touch =
    event.changedTouches?.[0]

  if (!touch) return

  const differenceX =
    touchStartX - touch.clientX

  const differenceY =
    touchStartY - touch.clientY

  /*
    ถ้าลากแนวตั้ง
    ถือว่าเป็น Scroll
  */
  if (
    Math.abs(differenceY) >
    Math.abs(differenceX)
  ) {
    return
  }

  /*
    ต้อง Swipe อย่างน้อย 65px
  */
  if (Math.abs(differenceX) < 65) {
    return
  }

  /*
    Get Started
    Swipe ซ้าย
    -> Login
  */
  if (
    step.value === 1 &&
    differenceX > 0
  ) {
    openLogin()
  }
}

/* =====================================================
   LOGIN
===================================================== */

async function login() {
  if (busy.value) return

  error.value = ''

  const normalizedEmail =
    email.value
      .trim()
      .toLowerCase()

  if (!normalizedEmail) {
    error.value = 'กรุณากรอกอีเมล'
    return
  }

  if (!password.value) {
    error.value = 'กรุณากรอกรหัสผ่าน'
    return
  }

  busy.value = true

  try {
    const {
      data,
      error: loginError
    } = await supabase.auth.signInWithPassword({
      email: normalizedEmail,
      password: password.value
    })

    if (loginError) {
      throw loginError
    }

    if (!data?.session) {
      throw new Error(
        'ไม่พบ session หลังเข้าสู่ระบบ'
      )
    }

    /*
      Login สำเร็จ
      จำว่าเคยเข้าใช้งานแล้ว
    */
    localStorage.setItem(
      ONBOARDING_KEY,
      '1'
    )

    /*
      รองรับ Redirect เดิม
    */
    const redirect =
      typeof route.query.redirect === 'string' &&
      route.query.redirect.startsWith('/') &&
      !route.query.redirect.startsWith('//')
        ? route.query.redirect
        : '/dashboard'

    await router.replace(redirect)
  } catch (loginError) {
    const message =
      loginError?.message || ''

    const lowerMessage =
      message.toLowerCase()

    if (
      lowerMessage.includes(
        'invalid login credentials'
      )
    ) {
      error.value =
        'อีเมลหรือรหัสผ่านไม่ถูกต้อง'
    } else if (
      lowerMessage.includes(
        'email not confirmed'
      )
    ) {
      error.value =
        'กรุณายืนยันอีเมลก่อนเข้าสู่ระบบ'
    } else if (
      lowerMessage.includes('network') ||
      lowerMessage.includes('fetch')
    ) {
      error.value =
        'ไม่สามารถเชื่อมต่อระบบได้ กรุณาลองใหม่'
    } else {
      error.value =
        message ||
        'เข้าสู่ระบบไม่สำเร็จ กรุณาลองใหม่'
    }
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <main
    class="auth-page"
    @touchstart.passive="handleTouchStart"
    @touchend.passive="handleTouchEnd"
  >
    <div
      class="auth-slider"
      :style="slideStyle"
    >

      <!-- =================================================
           SCREEN 1
           SPLASH
      ================================================== -->

      <section class="screen splash-screen">

        <div class="decor decor-a"></div>
        <div class="decor decor-b"></div>

        <div class="splash-content">

          <div
            class="mitsubishi-logo logo-large"
            aria-hidden="true"
          >
            <span class="diamond diamond-top"></span>
            <span class="diamond diamond-left"></span>
            <span class="diamond diamond-right"></span>
          </div>

          <div class="splash-brand">
            <strong>Auto</strong>
            <span>Finance</span>
          </div>

          <div class="brand-caption">
            MY CAR PAYMENT
          </div>

        </div>

        <div class="splash-loading">

          <span class="loading-spinner"></span>

          <span>
            Loading...
          </span>

        </div>

      </section>


      <!-- =================================================
           SCREEN 2
           GET STARTED
      ================================================== -->

      <section class="screen intro-screen">

        <div class="decor intro-decor-a"></div>
        <div class="decor intro-decor-b"></div>

        <!-- BRAND -->

        <header class="top-brand">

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

        </header>


        <!-- CONTENT -->

        <div class="intro-copy">

          <div class="eyebrow">
            MY CAR PAYMENT
          </div>

          <h1>
            จัดการค่างวดรถ

            <span>
              ง่ายในที่เดียว
            </span>
          </h1>

          <p>
            ตรวจสอบค่างวด แนบสลิป
            และติดตามประวัติการชำระเงิน
            ได้จากที่เดียว
          </p>

        </div>


        <!-- CAR -->

        <div class="car-stage">

          <div class="car-glow"></div>

          <img
            class="hero-car"
            :src="teslaCar"
            alt="Tesla Model 3"
            draggable="false"
          >

          <div class="car-shadow"></div>

        </div>


        <!-- GET STARTED -->

        <div class="intro-bottom">

          <button
            type="button"
            class="get-started"
            @click="openLogin"
          >

            <span class="button-circle blue">

              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                aria-hidden="true"
              >
                <path d="M5 12h14" />
                <path d="m13 6 6 6-6 6" />
              </svg>

            </span>


            <span class="get-started-text">
              Get Started
            </span>


            <span class="button-circle gray">

              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                aria-hidden="true"
              >
                <path d="m9 18 6-6-6-6" />
              </svg>

            </span>

          </button>


          <div class="swipe-text">
            ปัดไปทางซ้ายเพื่อเข้าสู่ระบบ
          </div>

        </div>

      </section>


      <!-- =================================================
           SCREEN 3
           LOGIN
      ================================================== -->

      <section class="screen login-screen">

        <div class="decor login-decor-a"></div>
        <div class="decor login-decor-b"></div>

        <div class="login-container">

          <!-- BRAND -->

          <header class="top-brand login-brand">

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

          </header>


          <!-- WELCOME -->

          <div class="welcome">

            <div class="eyebrow">
              MY CAR PAYMENT
            </div>

            <h1>
              Welcome Back!
            </h1>

            <p>
              เข้าสู่ระบบเพื่อจัดการค่างวดรถของคุณ
            </p>

          </div>


          <!-- LOGIN FORM -->

          <form
            class="login-form"
            @submit.prevent="login"
          >

            <!-- EMAIL -->

            <div class="field">

              <label for="login-email">
                อีเมล
              </label>

              <div class="input-box">

                <span class="input-icon">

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
                      height="14"
                      rx="3"
                    />

                    <path d="m3 7 9 6 9-6" />
                  </svg>

                </span>


                <input
                  id="login-email"
                  v-model="email"
                  type="email"
                  inputmode="email"
                  autocomplete="username"
                  placeholder="name@example.com"
                  :disabled="busy"
                  required
                >

              </div>

            </div>


            <!-- PASSWORD -->

            <div class="field">

              <label for="login-password">
                รหัสผ่าน
              </label>

              <div class="input-box">

                <span class="input-icon">

                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.8"
                    aria-hidden="true"
                  >
                    <rect
                      x="5"
                      y="10"
                      width="14"
                      height="11"
                      rx="2.5"
                    />

                    <path
                      d="M8 10V7a4 4 0 0 1 8 0v3"
                    />
                  </svg>

                </span>


                <input
                  id="login-password"
                  v-model="password"
                  :type="showPassword ? 'text' : 'password'"
                  autocomplete="current-password"
                  placeholder="กรอกรหัสผ่าน"
                  :disabled="busy"
                  required
                >


                <button
                  type="button"
                  class="eye-button"
                  :disabled="busy"
                  :aria-label="
                    showPassword
                      ? 'ซ่อนรหัสผ่าน'
                      : 'แสดงรหัสผ่าน'
                  "
                  @click="showPassword = !showPassword"
                >

                  <!-- SHOW -->

                  <svg
                    v-if="!showPassword"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.8"
                  >
                    <path
                      d="M2 12s3.5-6 10-6 10 6 10 6-3.5 6-10 6S2 12 2 12Z"
                    />

                    <circle
                      cx="12"
                      cy="12"
                      r="2.6"
                    />
                  </svg>


                  <!-- HIDE -->

                  <svg
                    v-else
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.8"
                  >
                    <path d="m3 3 18 18" />

                    <path
                      d="M10.5 6.1A9 9 0 0 1 12 6c6.5 0 10 6 10 6a17 17 0 0 1-3 3.8"
                    />

                    <path
                      d="M6.6 6.6C3.5 8.3 2 12 2 12s3.5 6 10 6a9 9 0 0 0 3-.5"
                    />
                  </svg>

                </button>

              </div>

            </div>


            <!-- ERROR -->

            <Transition name="error">

              <div
                v-if="error"
                class="error-box"
                role="alert"
                aria-live="polite"
              >

                <span class="error-icon">
                  !
                </span>

                <span>
                  {{ error }}
                </span>

              </div>

            </Transition>


            <!-- LOGIN BUTTON -->

            <button
              class="login-button"
              type="submit"
              :disabled="busy"
            >

              <template v-if="busy">

                <span class="login-spinner"></span>

                <span>
                  กำลังเข้าสู่ระบบ...
                </span>

              </template>


              <template v-else>

                <span>
                  เข้าสู่ระบบ
                </span>

                <svg
                  class="login-arrow"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  aria-hidden="true"
                >
                  <path d="M5 12h14" />
                  <path d="m13 6 6 6-6 6" />
                </svg>

              </template>

            </button>


            <!-- SECURITY -->

            <div class="security">

              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                aria-hidden="true"
              >
                <rect
                  x="5"
                  y="10"
                  width="14"
                  height="11"
                  rx="2"
                />

                <path
                  d="M8 10V7a4 4 0 0 1 8 0v3"
                />
              </svg>

              <span>
                สำหรับผู้ผ่อนและเจ้าของสัญญา
              </span>

            </div>

          </form>


          <footer class="footer">
            MY CAR PAYMENT
          </footer>

        </div>

      </section>

    </div>

  </main>
</template>


<style scoped>
/* =====================================================
   RESET
===================================================== */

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

.auth-page {
  --blue: #246cf5;
  --blue-dark: #1557e7;

  --red: #ed1c24;

  --black: #111318;
  --text: #192334;
  --muted: #7d8898;

  position: fixed;
  inset: 0;

  width: 100%;
  height: 100dvh;

  overflow: hidden;

  color: var(--text);

  background: #f7f9fc;

  font-family:
    "Noto Sans Thai",
    "Sarabun",
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}


/* =====================================================
   SLIDER
===================================================== */

.auth-slider {
  display: flex;

  width: 100%;
  height: 100%;

  transition:
    transform
    .7s
    cubic-bezier(.22, 1, .36, 1);

  will-change: transform;
}

.screen {
  position: relative;

  flex: 0 0 100%;

  width: 100%;
  height: 100%;

  overflow: hidden;

  background:
    linear-gradient(
      145deg,
      #ffffff 0%,
      #f8fafc 60%,
      #f2f5f8 100%
    );
}


/* =====================================================
   DECORATION
===================================================== */

.decor {
  position: absolute;

  width: 650px;
  height: 650px;

  border:
    1px solid
    rgba(100, 125, 155, .08);

  border-radius: 46%;

  pointer-events: none;
}

.decor-a {
  top: -440px;
  right: -350px;

  transform: rotate(25deg);
}

.decor-b {
  bottom: -510px;
  left: -390px;

  transform: rotate(-25deg);
}

.intro-decor-a {
  top: -470px;
  left: -430px;

  transform: rotate(25deg);
}

.intro-decor-b {
  right: -500px;
  bottom: -370px;

  transform: rotate(-20deg);
}

.login-decor-a {
  top: -500px;
  right: -410px;

  transform: rotate(25deg);
}

.login-decor-b {
  bottom: -510px;
  left: -390px;

  transform: rotate(-20deg);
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


/* LARGE */

.logo-large {
  width: 130px;
  height: 114px;
}

.logo-large .diamond {
  width: 59px;
  height: 59px;
}

.logo-large .diamond-top {
  top: 0;
  left: 35.5px;
}

.logo-large .diamond-left {
  top: 50px;
  left: 5px;

  transform: rotate(60deg);
}

.logo-large .diamond-right {
  top: 50px;
  right: 5px;

  transform: rotate(-60deg);
}


/* SMALL */

.logo-small {
  width: 39px;
  height: 35px;
}

.logo-small .diamond {
  width: 17px;
  height: 17px;
}

.logo-small .diamond-top {
  left: 11px;
  top: 0;
}

.logo-small .diamond-left {
  left: 2px;
  top: 15px;

  transform: rotate(60deg);
}

.logo-small .diamond-right {
  right: 2px;
  top: 15px;

  transform: rotate(-60deg);
}


/* =====================================================
   BRAND
===================================================== */

.top-brand {
  position: relative;
  z-index: 5;

  display: flex;
  align-items: center;

  gap: 10px;
}

.brand-name {
  display: flex;
  align-items: baseline;

  color: #13161b;

  font-size: 19px;

  letter-spacing: -.7px;
}

.brand-name strong {
  font-weight: 850;
}

.brand-name span {
  font-weight: 400;
}

.eyebrow {
  margin-bottom: 12px;

  color: var(--blue);

  font-size: 9px;

  font-weight: 850;

  letter-spacing: 3px;
}


/* =====================================================
   SPLASH
===================================================== */

.splash-screen {
  display: flex;
  align-items: center;
  justify-content: center;
}

.splash-content {
  position: relative;
  z-index: 5;

  display: flex;
  flex-direction: column;
  align-items: center;

  transform:
    translateY(-30px);

  animation:
    splashIn
    .8s
    cubic-bezier(.22, 1, .36, 1);
}

@keyframes splashIn {
  from {
    opacity: 0;

    transform:
      translateY(-5px)
      scale(.92);
  }

  to {
    opacity: 1;

    transform:
      translateY(-30px)
      scale(1);
  }
}

.splash-brand {
  display: flex;
  align-items: baseline;

  margin-top: 21px;

  color: #111318;

  font-size:
    clamp(38px, 9vw, 50px);

  letter-spacing: -2px;
}

.splash-brand strong {
  font-weight: 850;
}

.splash-brand span {
  font-weight: 400;
}

.brand-caption {
  margin-top: 8px;

  color: #8792a1;

  font-size: 9px;

  font-weight: 650;

  letter-spacing: 5px;
}

.splash-loading {
  position: absolute;

  left: 50%;

  bottom:
    calc(
      65px +
      env(safe-area-inset-bottom)
    );

  display: flex;
  flex-direction: column;
  align-items: center;

  gap: 11px;

  color: #8490a2;

  font-size: 11px;

  transform:
    translateX(-50%);
}

.loading-spinner {
  width: 39px;
  height: 39px;

  display: block;

  border:
    3px solid
    #dfe5ed;

  border-top-color:
    var(--blue);

  border-radius: 50%;

  animation:
    spin
    .75s
    linear
    infinite;
}

@keyframes spin {
  to {
    transform:
      rotate(360deg);
  }
}


/* =====================================================
   GET STARTED
===================================================== */

.intro-screen {
  display: flex;
  flex-direction: column;

  padding:
    max(
      32px,
      env(safe-area-inset-top)
    )
    21px
    calc(
      22px +
      env(safe-area-inset-bottom)
    );
}

.intro-copy {
  position: relative;
  z-index: 5;

  margin-top:
    clamp(
      52px,
      8vh,
      82px
    );
}

.intro-copy h1 {
  margin: 0;

  color: var(--black);

  font-size:
    clamp(
      38px,
      9vw,
      54px
    );

  line-height: 1.07;

  font-weight: 850;

  letter-spacing: -2px;
}

.intro-copy h1 span {
  display: block;

  margin-top: 4px;

  color: var(--blue);
}

.intro-copy p {
  max-width: 400px;

  margin: 18px 0 0;

  color: var(--muted);

  font-size: 14px;

  line-height: 1.7;
}


/* =====================================================
   CAR
===================================================== */

.car-stage {
  position: relative;
  z-index: 3;

  flex: 1;

  display: flex;
  align-items: center;
  justify-content: center;

  min-height: 230px;
}

.car-glow {
  position: absolute;

  width:
    min(
      105vw,
      540px
    );

  height: 260px;

  border-radius: 50%;

  background:
    radial-gradient(
      ellipse,
      rgba(
        36,
        108,
        245,
        .12
      ),
      transparent 68%
    );

  filter:
    blur(14px);
}

.hero-car {
  position: relative;
  z-index: 3;

  display: block;

  width:
    min(
      125%,
      610px
    );

  max-height: 39vh;

  object-fit: contain;

  transform:
    translateX(6%);

  filter:
    drop-shadow(
      0
      23px
      17px
      rgba(
        20,
        32,
        49,
        .16
      )
    );

  user-select: none;

  pointer-events: none;
}

.car-shadow {
  position: absolute;
  z-index: 1;

  bottom: 18%;

  width:
    min(
      74%,
      340px
    );

  height: 27px;

  border-radius: 50%;

  background:
    rgba(
      30,
      38,
      49,
      .18
    );

  filter:
    blur(17px);
}


/* =====================================================
   GET STARTED BUTTON
===================================================== */

.intro-bottom {
  position: relative;
  z-index: 5;
}

.get-started {
  width: 100%;
  height: 70px;

  display: grid;

  grid-template-columns:
    58px
    1fr
    58px;

  align-items: center;

  padding: 6px;

  color: #16191f;

  background:
    rgba(
      255,
      255,
      255,
      .97
    );

  border:
    1px solid
    #e3e7ec;

  border-radius: 999px;

  box-shadow:
    0
    17px
    40px
    rgba(
      31,
      48,
      69,
      .09
    );

  cursor: pointer;

  transition:
    transform .18s ease,
    box-shadow .18s ease;
}

.get-started:hover {
  transform:
    translateY(-2px);

  box-shadow:
    0
    21px
    45px
    rgba(
      31,
      48,
      69,
      .13
    );
}

.get-started:active {
  transform:
    scale(.985);
}

.button-circle {
  width: 57px;
  height: 57px;

  display: grid;
  place-items: center;

  border-radius: 50%;
}

.button-circle.blue {
  color: white;

  background:
    var(--blue);

  box-shadow:
    0
    10px
    24px
    rgba(
      36,
      108,
      245,
      .26
    );
}

.button-circle.gray {
  color: #172131;

  background:
    #f1f3f5;
}

.button-circle svg {
  width: 21px;
  height: 21px;
}

.get-started-text {
  font-size: 15px;

  font-weight: 750;
}

.swipe-text {
  margin-top: 12px;

  color: #a0a9b5;

  text-align: center;

  font-size: 10px;
}


/* =====================================================
   LOGIN PAGE
===================================================== */

.login-screen {
  overflow-y: auto;

  padding:
    max(
      32px,
      env(safe-area-inset-top)
    )
    20px
    calc(
      22px +
      env(safe-area-inset-bottom)
    );
}

.login-container {
  position: relative;
  z-index: 5;

  width:
    min(
      100%,
      440px
    );

  min-height:
    calc(
      100dvh -
      58px
    );

  margin: 0 auto;

  display: flex;
  flex-direction: column;
}

.login-brand {
  margin-bottom:
    clamp(
      48px,
      7vh,
      70px
    );
}

.welcome {
  margin-bottom: 38px;
}

.welcome h1 {
  margin: 0;

  color:
    var(--black);

  font-size:
    clamp(
      36px,
      9vw,
      44px
    );

  line-height: 1.12;

  font-weight: 850;

  letter-spacing: -1.7px;
}

.welcome p {
  margin:
    11px
    0
    0;

  color:
    var(--muted);

  font-size: 14px;

  line-height: 1.6;
}


/* =====================================================
   FORM
===================================================== */

.login-form {
  width: 100%;
}

.field {
  margin-bottom: 21px;
}

.field label {
  display: block;

  margin:
    0
    0
    9px
    2px;

  color: #171b22;

  font-size: 14px;

  font-weight: 750;
}

.input-box {
  position: relative;
}

.input-box input {
  width: 100%;
  height: 63px;

  padding:
    0
    52px;

  border:
    1.5px solid
    #dfe7f1;

  border-radius: 18px;

  outline: none;

  color: #182333;

  background:
    rgba(
      239,
      244,
      252,
      .9
    );

  font-size: 16px;

  transition:
    background .18s ease,
    border-color .18s ease,
    box-shadow .18s ease;
}

.input-box input::placeholder {
  color: #9ba8ba;
}

.input-box input:focus {
  background: #fff;

  border-color:
    rgba(
      36,
      108,
      245,
      .55
    );

  box-shadow:
    0
    0
    0
    4px
    rgba(
      36,
      108,
      245,
      .09
    );
}

.input-box input:disabled {
  opacity: .68;
}

.input-icon {
  position: absolute;

  z-index: 2;

  left: 18px;
  top: 50%;

  width: 20px;
  height: 20px;

  color: #8797aa;

  transform:
    translateY(-50%);

  pointer-events: none;
}

.input-icon svg {
  width: 100%;
  height: 100%;
}


/* =====================================================
   PASSWORD EYE
===================================================== */

.eye-button {
  position: absolute;

  z-index: 3;

  top: 50%;
  right: 9px;

  width: 43px;
  height: 43px;

  display: grid;
  place-items: center;

  padding: 0;

  color: #8494a9;

  background: transparent;

  border: 0;

  border-radius: 13px;

  transform:
    translateY(-50%);

  cursor: pointer;
}

.eye-button:hover:not(:disabled) {
  color:
    var(--blue);

  background:
    rgba(
      36,
      108,
      245,
      .07
    );
}

.eye-button:disabled {
  opacity: .6;
  cursor: not-allowed;
}

.eye-button svg {
  width: 21px;
  height: 21px;
}


/* =====================================================
   ERROR
===================================================== */

.error-box {
  display: flex;
  align-items: center;

  gap: 10px;

  margin:
    1px
    0
    18px;

  padding:
    12px
    14px;

  color: #b42318;

  background:
    #fff1ef;

  border:
    1px solid
    #ffd8d3;

  border-radius: 14px;

  font-size: 12.5px;
}

.error-icon {
  flex: 0 0 auto;

  width: 22px;
  height: 22px;

  display: grid;
  place-items: center;

  color: #fff;

  background:
    #e5483f;

  border-radius: 50%;

  font-size: 12px;

  font-weight: 900;
}

.error-enter-active,
.error-leave-active {
  transition:
    .2s ease;
}

.error-enter-from,
.error-leave-to {
  opacity: 0;

  transform:
    translateY(-5px);
}


/* =====================================================
   LOGIN BUTTON
===================================================== */

.login-button {
  position: relative;

  width: 100%;
  height: 63px;

  margin-top: 8px;

  display: flex;
  align-items: center;
  justify-content: center;

  gap: 11px;

  color: white;

  background:
    linear-gradient(
      135deg,
      #327dff,
      #1d62ed
    );

  border: 0;

  border-radius: 999px;

  box-shadow:
    0
    16px
    34px
    rgba(
      36,
      108,
      245,
      .25
    );

  font-size: 15.5px;

  font-weight: 750;

  cursor: pointer;

  transition:
    transform .18s ease,
    box-shadow .18s ease;
}

.login-button:hover:not(:disabled) {
  transform:
    translateY(-2px);

  box-shadow:
    0
    20px
    41px
    rgba(
      36,
      108,
      245,
      .31
    );
}

.login-button:active:not(:disabled) {
  transform:
    scale(.987);
}

.login-button:disabled {
  opacity: .67;

  cursor: not-allowed;
}

.login-arrow {
  position: absolute;

  right: 22px;

  width: 20px;
  height: 20px;
}

.login-spinner {
  width: 20px;
  height: 20px;

  border:
    2.5px solid
    rgba(
      255,
      255,
      255,
      .35
    );

  border-top-color:
    white;

  border-radius: 50%;

  animation:
    spin
    .65s
    linear
    infinite;
}


/* =====================================================
   SECURITY
===================================================== */

.security {
  margin-top: 22px;

  display: flex;
  align-items: center;
  justify-content: center;

  gap: 7px;

  color: #8998ab;

  font-size: 11.5px;
}

.security svg {
  width: 14px;
  height: 14px;
}


/* =====================================================
   FOOTER
===================================================== */

.footer {
  margin-top: auto;

  padding-top: 45px;

  color: #8795a7;

  text-align: center;

  font-size: 8px;

  font-weight: 650;

  letter-spacing: 5px;
}


/* =====================================================
   MOBILE
===================================================== */

@media (max-width: 520px) {
  .intro-screen,
  .login-screen {
    padding-left: 20px;
    padding-right: 20px;
  }
}


/* =====================================================
   SMALL MOBILE
===================================================== */

@media (max-width: 380px) {
  .intro-screen,
  .login-screen {
    padding-left: 17px;
    padding-right: 17px;
  }

  .intro-copy {
    margin-top: 37px;
  }

  .intro-copy h1 {
    font-size: 35px;
  }

  .intro-copy p {
    font-size: 12.5px;
  }

  .hero-car {
    max-height: 34vh;
  }

  .login-brand {
    margin-bottom: 36px;
  }

  .welcome {
    margin-bottom: 28px;
  }

  .welcome h1 {
    font-size: 33px;
  }

  .welcome p {
    font-size: 12.5px;
  }

  .field {
    margin-bottom: 16px;
  }

  .input-box input {
    height: 58px;
  }

  .login-button {
    height: 59px;
  }
}


/* =====================================================
   SHORT SCREEN
===================================================== */

@media (max-height: 700px) {
  .intro-copy {
    margin-top: 27px;
  }

  .intro-copy h1 {
    font-size: 35px;
  }

  .intro-copy p {
    margin-top: 10px;
  }

  .car-stage {
    min-height: 160px;
  }

  .hero-car {
    max-height: 28vh;
  }

  .get-started {
    height: 61px;

    grid-template-columns:
      49px
      1fr
      49px;
  }

  .button-circle {
    width: 48px;
    height: 48px;
  }

  .login-brand {
    margin-bottom: 26px;
  }

  .welcome {
    margin-bottom: 22px;
  }

  .welcome h1 {
    font-size: 32px;
  }

  .welcome p {
    margin-top: 6px;
  }

  .field {
    margin-bottom: 13px;
  }

  .input-box input {
    height: 54px;
  }

  .login-button {
    height: 55px;
  }

  .security {
    margin-top: 13px;
  }

  .footer {
    padding-top: 23px;
  }
}


/* =====================================================
   REDUCE MOTION
===================================================== */

@media (prefers-reduced-motion: reduce) {
  .auth-slider,
  .login-button,
  .get-started,
  .input-box input {
    transition-duration: .01ms;
  }
}
</style>