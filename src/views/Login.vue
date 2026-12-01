<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import { useRoute, useRouter } from "vue-router";
import { supabase } from "../supabase.js";
import teslaCar from "../assets/tesla-model-3.png";

const route = useRoute();
const router = useRouter();
const step = ref(0);
const email = ref("");
const password = ref("");
const error = ref("");
const busy = ref(false);
const showPassword = ref(false);
const ONBOARDING_KEY = "auto_finance_onboarding_completed";
let splashTimer = null;
let focusTimer = null;
let touchStartX = 0;
let touchStartY = 0;

const slideStyle = computed(() => ({
  transform: `translate3d(-${step.value * 100}%, 0, 0)`,
}));

onMounted(async () => {
  const onboardingCompleted = localStorage.getItem(ONBOARDING_KEY) === "1";
  step.value = onboardingCompleted ? 2 : 0;
  try {
    const { data, error: sessionError } = await supabase.auth.getSession();
    if (sessionError) console.error("Get session error:", sessionError);
    if (data?.session) {
      await router.replace("/dashboard");
      return;
    }
    if (onboardingCompleted) return;
    splashTimer = window.setTimeout(() => {
      if (step.value === 0) step.value = 1;
    }, 2000);
  } catch (err) {
    console.error("Startup error:", err);
    if (!onboardingCompleted)
      splashTimer = window.setTimeout(() => {
        if (step.value === 0) step.value = 1;
      }, 2000);
  }
});

onBeforeUnmount(() => {
  if (splashTimer) window.clearTimeout(splashTimer);
  if (focusTimer) window.clearTimeout(focusTimer);
});

function openLogin() {
  localStorage.setItem(ONBOARDING_KEY, "1");
  error.value = "";
  step.value = 2;
  focusTimer = window.setTimeout(
    () => document.querySelector("#login-email")?.focus(),
    750,
  );
}

function handleTouchStart(event) {
  const touch = event.touches?.[0];
  if (!touch) return;
  touchStartX = touch.clientX;
  touchStartY = touch.clientY;
}
function handleTouchEnd(event) {
  const touch = event.changedTouches?.[0];
  if (!touch) return;
  const differenceX = touchStartX - touch.clientX;
  const differenceY = touchStartY - touch.clientY;
  if (
    Math.abs(differenceY) > Math.abs(differenceX) ||
    Math.abs(differenceX) < 65
  )
    return;
  if (step.value === 1 && differenceX > 0) openLogin();
}

async function saveLoginHistory(currentUser) {
  try {
    if (!currentUser?.id) return;
    const metadata = currentUser.user_metadata || {};
    const displayName =
      metadata.full_name ||
      metadata.display_name ||
      metadata.name ||
      currentUser.email ||
      "ผู้ใช้งาน";
    const { error: historyInsertError } = await supabase
      .from("login_history")
      .insert({
        user_id: currentUser.id,
        email: currentUser.email || null,
        display_name: displayName,
        signed_in_at: new Date().toISOString(),
      });
    if (historyInsertError)
      console.error("Save login history:", historyInsertError);
  } catch (historySaveError) {
    console.error("Save login history:", historySaveError);
  }
}

async function login() {
  if (busy.value) return;
  error.value = "";
  const normalizedEmail = email.value.trim().toLowerCase();
  if (!normalizedEmail) {
    error.value = "กรุณากรอกอีเมล";
    return;
  }
  if (!password.value) {
    error.value = "กรุณากรอกรหัสผ่าน";
    return;
  }
  busy.value = true;
  try {
    const { data, error: loginError } = await supabase.auth.signInWithPassword({
      email: normalizedEmail,
      password: password.value,
    });
    if (loginError) throw loginError;
    if (!data?.session) throw new Error("ไม่พบ session หลังเข้าสู่ระบบ");
    await saveLoginHistory(data.user);
    localStorage.setItem(ONBOARDING_KEY, "1");
    const redirect =
      typeof route.query.redirect === "string" &&
      route.query.redirect.startsWith("/") &&
      !route.query.redirect.startsWith("//")
        ? route.query.redirect
        : "/dashboard";
    await router.replace(redirect);
  } catch (loginError) {
    const message = loginError?.message || "";
    const lowerMessage = message.toLowerCase();
    if (lowerMessage.includes("invalid login credentials"))
      error.value = "อีเมลหรือรหัสผ่านไม่ถูกต้อง";
    else if (lowerMessage.includes("email not confirmed"))
      error.value = "กรุณายืนยันอีเมลก่อนเข้าสู่ระบบ";
    else if (lowerMessage.includes("network") || lowerMessage.includes("fetch"))
      error.value = "ไม่สามารถเชื่อมต่อระบบได้ กรุณาลองใหม่";
    else error.value = message || "เข้าสู่ระบบไม่สำเร็จ กรุณาลองใหม่";
  } finally {
    busy.value = false;
  }
}
</script>

<template>
  <main
    class="auth-page"
    @touchstart.passive="handleTouchStart"
    @touchend.passive="handleTouchEnd"
  >
    <div class="auth-slider" :style="slideStyle">
      <section class="screen splash-screen">
        <div class="splash-content">
          <div class="mitsubishi-logo logo-large">
            <span class="diamond diamond-top"></span
            ><span class="diamond diamond-left"></span
            ><span class="diamond diamond-right"></span>
          </div>
          <div class="splash-brand">
            <strong>Auto</strong><span>Finance</span>
          </div>
          <div class="brand-caption">MY CAR PAYMENT</div>
        </div>
        <div class="splash-loading">
          <span class="loading-spinner"></span><span>Loading...</span>
        </div>
      </section>
      <section class="screen intro-screen">
        <header class="top-brand">
          <div class="mitsubishi-logo logo-small">
            <span class="diamond diamond-top"></span
            ><span class="diamond diamond-left"></span
            ><span class="diamond diamond-right"></span>
          </div>
          <div class="brand-name">
            <strong>Auto</strong><span>Finance</span>
          </div>
        </header>
        <div class="intro-copy">
          <div class="eyebrow">MY CAR PAYMENT</div>
          <h1>จัดการค่างวดรถ<span>ง่ายในที่เดียว</span></h1>
          <p>ตรวจสอบค่างวด แนบสลิป และติดตามประวัติการชำระเงินได้จากที่เดียว</p>
        </div>
        <div class="car-stage">
          <img
            class="hero-car"
            :src="teslaCar"
            alt="รถยนต์"
            draggable="false"
          />
        </div>
        <div class="intro-bottom">
          <button type="button" class="get-started" @click="openLogin">
            <span>Get Started</span><b>→</b>
          </button>
          <div class="swipe-text">ปัดไปทางซ้ายเพื่อเข้าสู่ระบบ</div>
        </div>
      </section>
      <section class="screen login-screen">
        <div class="login-container">
          <header class="top-brand">
            <div class="mitsubishi-logo logo-small">
              <span class="diamond diamond-top"></span
              ><span class="diamond diamond-left"></span
              ><span class="diamond diamond-right"></span>
            </div>
            <div class="brand-name">
              <strong>Auto</strong><span>Finance</span>
            </div>
          </header>
          <div class="welcome">
            <div class="eyebrow">MY CAR PAYMENT</div>
            <h1>Welcome Back!</h1>
            <p>เข้าสู่ระบบเพื่อจัดการค่างวดรถของคุณ</p>
          </div>
          <form class="login-form" @submit.prevent="login">
            <label class="field"
              ><span>อีเมล</span
              ><input
                id="login-email"
                v-model="email"
                type="email"
                autocomplete="username"
                placeholder="name@example.com"
                :disabled="busy" /></label
            ><label class="field"
              ><span>รหัสผ่าน</span>
              <div class="password-box">
                <input
                  v-model="password"
                  :type="showPassword ? 'text' : 'password'"
                  autocomplete="current-password"
                  placeholder="กรอกรหัสผ่าน"
                  :disabled="busy"
                /><button type="button" @click="showPassword = !showPassword">
                  {{ showPassword ? "ซ่อน" : "ดู" }}
                </button>
              </div></label
            >
            <div v-if="error" class="error-box">{{ error }}</div>
            <button class="login-button" type="submit" :disabled="busy">
              {{ busy ? "กำลังเข้าสู่ระบบ..." : "เข้าสู่ระบบ" }}
            </button>
          </form>
        </div>
      </section>
    </div>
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
.auth-page {
  --blue: #246cf5;
  --black: #111318;
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100dvh;
  overflow: hidden;
  color: #192334;
  background: #f7f9fc;
  font-family:
    "Noto Sans Thai",
    "Sarabun",
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}
.auth-slider {
  display: flex;
  width: 100%;
  height: 100%;
  transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
}
.screen {
  position: relative;
  flex: 0 0 100%;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: linear-gradient(145deg, #fff, #f8fafc 60%, #f2f5f8);
}
.mitsubishi-logo {
  position: relative;
  flex: 0 0 auto;
}
.diamond {
  position: absolute;
  display: block;
  background: linear-gradient(145deg, #f5222a, #d80f17);
  clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%);
}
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
.splash-screen {
  display: flex;
  align-items: center;
  justify-content: center;
}
.splash-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  transform: translateY(-30px);
}
.splash-brand {
  display: flex;
  margin-top: 21px;
  color: #111318;
  font-size: 46px;
  letter-spacing: -2px;
}
.splash-brand strong {
  font-weight: 850;
}
.brand-caption,
.eyebrow {
  color: #8792a1;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 4px;
}
.splash-loading {
  position: absolute;
  left: 50%;
  bottom: 65px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  transform: translateX(-50%);
  color: #8490a2;
  font-size: 11px;
}
.loading-spinner {
  width: 39px;
  height: 39px;
  border: 3px solid #dfe5ed;
  border-top-color: var(--blue);
  border-radius: 50%;
  animation: spin 0.75s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.top-brand {
  display: flex;
  align-items: center;
  gap: 10px;
}
.brand-name {
  display: flex;
  color: #13161b;
  font-size: 21px;
  letter-spacing: -0.7px;
}
.brand-name strong {
  font-weight: 850;
}
.intro-screen,
.login-screen {
  padding: max(32px, env(safe-area-inset-top)) 20px
    calc(22px + env(safe-area-inset-bottom));
}
.intro-screen {
  display: flex;
  flex-direction: column;
}
.intro-copy {
  margin-top: 55px;
}
.eyebrow {
  margin-bottom: 12px;
  color: var(--blue);
}
.intro-copy h1,
.welcome h1 {
  margin: 0;
  color: var(--black);
  font-size: clamp(38px, 9vw, 52px);
  line-height: 1.08;
  font-weight: 850;
  letter-spacing: -2px;
}
.intro-copy h1 span {
  display: block;
  color: var(--blue);
}
.intro-copy p,
.welcome p {
  color: #7d8898;
  font-size: 14px;
  line-height: 1.7;
}
.car-stage {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 220px;
}
.hero-car {
  width: 100%;
  max-height: 38vh;
  object-fit: contain;
  filter: drop-shadow(0 20px 15px rgba(20, 32, 49, 0.15));
}
.get-started {
  width: 100%;
  height: 66px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  color: #fff;
  background: var(--blue);
  border: 0;
  border-radius: 999px;
  font-weight: 800;
  font-size: 15px;
}
.get-started b {
  font-size: 22px;
}
.swipe-text {
  margin-top: 12px;
  color: #a0a9b5;
  text-align: center;
  font-size: 10px;
}
.login-screen {
  overflow-y: auto;
}
.login-container {
  width: min(100%, 440px);
  min-height: calc(100dvh - 60px);
  margin: 0 auto;
}
.welcome {
  margin: 65px 0 38px;
}
.login-form {
  display: grid;
  gap: 18px;
}
.field > span {
  display: block;
  margin: 0 0 7px 2px;
  font-size: 13px;
  font-weight: 750;
}
.field input {
  width: 100%;
  height: 58px;
  padding: 0 16px;
  color: #182333;
  background: #f0f4fa;
  border: 1.5px solid #dfe7f1;
  border-radius: 17px;
  outline: none;
  font-size: 16px;
}
.field input:focus {
  background: #fff;
  border-color: rgba(36, 108, 245, 0.55);
  box-shadow: 0 0 0 4px rgba(36, 108, 245, 0.09);
}
.password-box {
  position: relative;
}
.password-box input {
  padding-right: 60px;
}
.password-box button {
  position: absolute;
  right: 9px;
  top: 50%;
  transform: translateY(-50%);
  padding: 8px;
  color: var(--blue);
  background: transparent;
  border: 0;
  font-size: 11px;
  font-weight: 800;
}
.error-box {
  padding: 12px 14px;
  color: #b42318;
  background: #fff1ef;
  border: 1px solid #ffd8d3;
  border-radius: 14px;
  font-size: 12px;
}
.login-button {
  width: 100%;
  height: 60px;
  color: #fff;
  background: linear-gradient(135deg, #327dff, #1d62ed);
  border: 0;
  border-radius: 999px;
  font-size: 15px;
  font-weight: 800;
  box-shadow: 0 16px 34px rgba(36, 108, 245, 0.25);
}
.login-button:disabled {
  opacity: 0.65;
}
@media (max-width: 380px) {
  .intro-copy h1,
  .welcome h1 {
    font-size: 34px;
  }
  .welcome {
    margin-top: 38px;
  }
  .hero-car {
    max-height: 32vh;
  }
}
</style>
