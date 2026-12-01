<script setup>
import { computed, onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import { supabase } from "../supabase.js";
import { useContract } from "../composables/useContract.js";
import BottomNav from "../components/BottomNav.vue";

const router = useRouter();

const {
  loading: contractLoading,
  error: contractError,
  role,
  load: loadContract,
} = useContract();

const loading = ref(true);
const loggingOut = ref(false);
const errorMessage = ref("");
const user = ref(null);
const loginHistory = ref([]);
const historyError = ref("");
const historyLoading = ref(false);

const loginName = computed(() => {
  const metadata = user.value?.user_metadata || {};
  return (
    metadata.full_name ||
    metadata.display_name ||
    metadata.name ||
    user.value?.email ||
    "ผู้ใช้งาน"
  );
});

const email = computed(() => user.value?.email || "-");
const userInitial = computed(() =>
  String(loginName.value || email.value || "U")
    .trim()
    .charAt(0)
    .toUpperCase(),
);
const lastSignIn = computed(() => formatDateTime(user.value?.last_sign_in_at));
const canViewAllHistory = computed(() => role.value === "owner");

function formatDateTime(value) {
  if (!value) return "-";
  const date = new Date(value);
  if (Number.isNaN(date.getTime())) return "-";
  return new Intl.DateTimeFormat("th-TH", {
    day: "2-digit",
    month: "short",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  }).format(date);
}

function historyInitial(item) {
  const text = item?.display_name || item?.email || "U";
  return String(text).trim().charAt(0).toUpperCase();
}

async function loadLoginHistory() {
  historyError.value = "";
  if (!user.value?.id) {
    loginHistory.value = [];
    return;
  }
  historyLoading.value = true;
  try {
    let query = supabase
      .from("login_history")
      .select(
        `
        id,
        user_id,
        email,
        display_name,
        signed_in_at,
        created_at
      `,
      )
      .order("signed_in_at", { ascending: false })
      .limit(50);

    if (!canViewAllHistory.value) {
      query = query.eq("user_id", user.value.id);
    }

    const { data, error } = await query;
    if (error) throw error;
    loginHistory.value = data || [];
  } catch (error) {
    console.error("Settings.loadLoginHistory:", error);
    loginHistory.value = [];
    historyError.value =
      error?.message || "ไม่สามารถโหลดประวัติการเข้าใช้งานได้";
  } finally {
    historyLoading.value = false;
  }
}

async function loadPage() {
  loading.value = true;
  errorMessage.value = "";
  historyError.value = "";
  try {
    const { data, error } = await supabase.auth.getUser();
    if (error) throw error;
    if (!data?.user) {
      await router.replace("/login");
      return;
    }
    user.value = data.user;
    const contractOk = await loadContract();
    if (!contractOk && contractError.value)
      console.warn("Settings contract:", contractError.value);
    await loadLoginHistory();
  } catch (error) {
    console.error("Settings.loadPage:", error);
    errorMessage.value = error?.message || "ไม่สามารถโหลดข้อมูลผู้ใช้งานได้";
  } finally {
    loading.value = false;
  }
}

async function logout() {
  if (loggingOut.value) return;
  loggingOut.value = true;
  errorMessage.value = "";
  try {
    const { error } = await supabase.auth.signOut();
    if (error) throw error;
    await router.replace("/login");
  } catch (error) {
    console.error("Settings.logout:", error);
    errorMessage.value = error?.message || "ไม่สามารถออกจากระบบได้";
  } finally {
    loggingOut.value = false;
  }
}

onMounted(loadPage);
</script>

<template>
  <main class="settings-page">
    <section
      v-if="loading || contractLoading"
      class="loading-screen"
      aria-live="polite"
    >
      <div class="loading-content">
        <div class="mitsubishi-logo logo-large">
          <span class="diamond diamond-top"></span
          ><span class="diamond diamond-left"></span
          ><span class="diamond diamond-right"></span>
        </div>
        <div class="loading-brand">
          <strong>Auto</strong><span>Finance</span>
        </div>
        <div class="loading-caption">MY CAR PAYMENT</div>
        <div class="loading-info">
          <span class="loading-spinner"></span>
          <div>
            <strong>กำลังโหลดข้อมูลบัญชี</strong
            ><small>กรุณารอสักครู่...</small>
          </div>
        </div>
      </div>
    </section>

    <template v-else>
      <div class="page-content">
        <header class="brand-header">
          <div class="brand-row">
            <div class="mitsubishi-logo logo-small">
              <span class="diamond diamond-top"></span
              ><span class="diamond diamond-left"></span
              ><span class="diamond diamond-right"></span>
            </div>
            <div class="brand-name">
              <strong>Auto</strong><span>Finance</span>
            </div>
          </div>
        </header>
        <header class="page-header">
          <RouterLink to="/dashboard" class="back-button">‹</RouterLink>
          <div>
            <div class="eyebrow">SETTINGS</div>
            <h1>ตั้งค่า</h1>
            <p>บัญชีและการใช้งานระบบ</p>
          </div>
          <div class="settings-icon">⚙</div>
        </header>
        <div v-if="errorMessage" class="message error-message">
          <span>!</span>
          <p>{{ errorMessage }}</p>
        </div>

        <section class="profile-card">
          <div class="avatar">{{ userInitial }}</div>
          <div class="profile-info">
            <span>บัญชีที่เข้าสู่ระบบ</span>
            <h2>{{ loginName }}</h2>
            <p>{{ email }}</p>
          </div>
          <div class="online-badge"><i></i>ออนไลน์</div>
        </section>

        <section class="card">
          <div class="section-heading">
            <div>
              <span>ACCOUNT</span>
              <h2>ข้อมูลบัญชี</h2>
            </div>
            <div class="section-icon blue">👤</div>
          </div>
          <div class="info-row">
            <div class="info-icon blue">Aa</div>
            <div class="info-content">
              <span>ชื่อ Login</span><strong>{{ loginName }}</strong>
            </div>
          </div>
          <div class="info-row">
            <div class="info-icon cyan">@</div>
            <div class="info-content">
              <span>Email</span><strong>{{ email }}</strong>
            </div>
          </div>
          <div class="info-row">
            <div class="info-icon green">◷</div>
            <div class="info-content">
              <span>เข้าสู่ระบบล่าสุด</span><strong>{{ lastSignIn }}</strong>
            </div>
          </div>
          <div class="info-row">
            <div class="info-icon violet">#</div>
            <div class="info-content">
              <span>สิทธิ์การใช้งาน</span
              ><strong>{{
                role === "owner"
                  ? "ผู้ผ่อนคนที่ 2 / ผู้ตรวจสอบ"
                  : "ผู้ผ่อนคนที่ 1"
              }}</strong>
            </div>
          </div>
        </section>

        <section class="history-section">
          <div class="history-heading">
            <div>
              <span>LOGIN HISTORY</span>
              <h2>ประวัติการเข้าใช้งาน</h2>
              <p>
                {{
                  canViewAllHistory
                    ? "ประวัติการเข้าใช้งานที่คุณมีสิทธิ์ตรวจสอบ"
                    : "ประวัติการเข้าใช้งานของบัญชีนี้"
                }}
              </p>
            </div>
            <button
              type="button"
              class="history-count"
              :disabled="historyLoading"
              @click="loadLoginHistory"
            >
              {{ historyLoading ? "…" : loginHistory.length }}
            </button>
          </div>
          <div v-if="historyError" class="history-error">
            <span>!</span>
            <div>{{ historyError }}</div>
          </div>
          <div v-else-if="!loginHistory.length" class="card history-empty">
            <div class="history-empty-icon">◷</div>
            <h3>ยังไม่มีประวัติการเข้าใช้งาน</h3>
            <p>เมื่อ Login ใหม่ รายการจะแสดงอยู่ที่ส่วนนี้</p>
          </div>
          <div v-else class="card history-card">
            <article
              v-for="item in loginHistory"
              :key="item.id"
              class="history-row"
            >
              <div class="history-avatar">{{ historyInitial(item) }}</div>
              <div class="history-detail">
                <strong>{{
                  item.display_name || item.email || "ผู้ใช้งาน"
                }}</strong
                ><span>{{ item.email || "-" }}</span
                ><small>{{
                  formatDateTime(item.signed_in_at || item.created_at)
                }}</small>
              </div>
              <div v-if="item.user_id === user?.id" class="my-account">คุณ</div>
            </article>
          </div>
        </section>

        <section class="card">
          <div class="section-heading">
            <div>
              <span>SYSTEM</span>
              <h2>การใช้งานระบบ</h2>
            </div>
            <div class="section-icon">⚙</div>
          </div>
          <div class="system-grid">
            <div><span>การยืนยันตัวตน</span><strong>Supabase Auth</strong></div>
            <div>
              <span>สถานะ</span><strong class="active">พร้อมใช้งาน</strong>
            </div>
            <div>
              <span>Login history</span
              ><strong>{{ loginHistory.length }} รายการ</strong>
            </div>
            <div>
              <span>Role</span><strong>{{ role || "-" }}</strong>
            </div>
          </div>
        </section>

        <section class="logout-card">
          <div class="logout-info">
            <div class="logout-icon">↪</div>
            <div>
              <strong>ออกจากระบบ</strong
              ><span>คุณจะต้องเข้าสู่ระบบใหม่เพื่อใช้งานครั้งถัดไป</span>
            </div>
          </div>
          <button
            type="button"
            class="logout-button"
            :disabled="loggingOut"
            @click="logout"
          >
            {{ loggingOut ? "กำลังออกจากระบบ..." : "ออกจากระบบ" }}
          </button>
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
.settings-page {
  --blue: #176cf5;
  --black: #111318;
  --text: #1b2838;
  --muted: #7a899c;
  --border: #e3e8ef;
  min-height: 100dvh;
  color: var(--text);
  background: linear-gradient(180deg, #fff, #f8fafc 270px, #f3f6f9);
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
  padding: max(25px, env(safe-area-inset-top)) 17px
    calc(115px + env(safe-area-inset-bottom));
}
.loading-screen {
  position: fixed;
  inset: 0;
  z-index: 99999;
  display: grid;
  place-items: center;
  background: linear-gradient(145deg, #fff, #f7f9fc, #f1f5f9);
}
.loading-content {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.loading-brand,
.brand-name {
  display: flex;
  align-items: baseline;
}
.loading-brand {
  margin-top: 21px;
  font-size: 40px;
  letter-spacing: -1.8px;
}
.loading-brand strong,
.brand-name strong {
  font-weight: 850;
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
  padding: 12px 19px;
  background: #fff;
  border: 1px solid #e1e7ee;
  border-radius: 999px;
}
.loading-info strong,
.loading-info small {
  display: block;
}
.loading-info strong {
  font-size: 13px;
}
.loading-info small {
  margin-top: 3px;
  color: #929dac;
  font-size: 10px;
}
.loading-spinner {
  width: 30px;
  height: 30px;
  border: 3px solid #dce3eb;
  border-top-color: var(--blue);
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.mitsubishi-logo {
  position: relative;
  flex: 0 0 auto;
}
.diamond {
  position: absolute;
  background: linear-gradient(145deg, #f5222a, #d80f17);
  clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%);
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
.brand-header {
  margin-bottom: 28px;
}
.brand-row {
  display: flex;
  align-items: center;
  gap: 10px;
}
.brand-name {
  font-size: 23px;
  letter-spacing: -0.8px;
}
.page-header {
  display: grid;
  grid-template-columns: 44px minmax(0, 1fr) 44px;
  align-items: center;
  gap: 13px;
  margin-bottom: 21px;
}
.back-button,
.settings-icon {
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
}
.settings-icon {
  text-align: center;
  color: var(--blue);
}
.eyebrow,
.section-heading span,
.history-heading > div > span {
  color: var(--blue);
  font-size: 10px;
  font-weight: 850;
  letter-spacing: 1.4px;
}
.page-header h1 {
  margin: 2px 0 0;
  font-size: 30px;
  font-weight: 850;
}
.page-header p {
  margin: 5px 0 0;
  color: var(--muted);
  font-size: 12px;
}
.card,
.profile-card,
.logout-card {
  margin-bottom: 14px;
  background: #fff;
  border: 1px solid var(--border);
  border-radius: 22px;
  box-shadow: 0 9px 30px rgba(31, 48, 69, 0.05);
}
.card {
  padding: 18px;
}
.profile-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 18px;
}
.avatar {
  width: 58px;
  height: 58px;
  flex: 0 0 58px;
  display: grid;
  place-items: center;
  color: #fff;
  background: linear-gradient(145deg, #2177ff, #1761eb);
  border-radius: 18px;
  font-size: 22px;
  font-weight: 900;
}
.profile-info {
  min-width: 0;
  flex: 1;
}
.profile-info > span,
.info-content span,
.system-grid span {
  color: #8190a1;
  font-size: 10px;
}
.profile-info h2 {
  margin: 3px 0 0;
  overflow: hidden;
  font-size: 16px;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.profile-info p {
  margin: 3px 0 0;
  overflow: hidden;
  color: #768699;
  font-size: 11px;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.online-badge {
  display: flex;
  align-items: center;
  gap: 5px;
  padding: 6px 9px;
  color: #16814d;
  background: #ddf8e9;
  border-radius: 999px;
  font-size: 10px;
  font-weight: 800;
}
.online-badge i {
  width: 7px;
  height: 7px;
  background: #1bab63;
  border-radius: 50%;
}
.section-heading,
.history-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}
.section-heading {
  align-items: center;
  margin-bottom: 9px;
}
.section-heading h2,
.history-heading h2 {
  margin: 3px 0 0;
  color: var(--black);
  font-size: 19px;
}
.section-icon {
  width: 40px;
  height: 40px;
  display: grid;
  place-items: center;
  background: #eef2f6;
  border-radius: 13px;
}
.section-icon.blue {
  color: var(--blue);
  background: #eaf3ff;
}
.info-row {
  min-height: 70px;
  display: flex;
  align-items: center;
  gap: 11px;
  border-bottom: 1px solid #edf0f4;
}
.info-row:last-child {
  border-bottom: 0;
}
.info-icon {
  width: 41px;
  height: 41px;
  flex: 0 0 41px;
  display: grid;
  place-items: center;
  border-radius: 13px;
  font-size: 11px;
  font-weight: 900;
}
.info-icon.blue {
  color: #177ecc;
  background: #eaf6ff;
}
.info-icon.cyan {
  color: #1189a8;
  background: #e7f9fb;
}
.info-icon.green {
  color: #218956;
  background: #e8f8ef;
}
.info-icon.violet {
  color: #7357c5;
  background: #f0ebff;
}
.info-content {
  min-width: 0;
  flex: 1;
}
.info-content strong {
  display: block;
  margin-top: 3px;
  color: #314a63;
  overflow-wrap: anywhere;
  font-size: 12px;
}
.history-section {
  margin: 26px 0;
}
.history-heading {
  margin: 0 4px 12px;
}
.history-heading p {
  margin: 4px 0 0;
  color: var(--muted);
  font-size: 10px;
  line-height: 1.5;
}
.history-count {
  min-width: 35px;
  height: 30px;
  display: grid;
  place-items: center;
  padding: 0 8px;
  color: var(--blue);
  background: #eaf3ff;
  border: 0;
  border-radius: 10px;
  font-size: 11px;
  font-weight: 850;
  cursor: pointer;
}
.history-card {
  padding: 0 16px;
}
.history-row {
  min-height: 78px;
  display: flex;
  align-items: center;
  gap: 11px;
  border-bottom: 1px solid #edf0f4;
}
.history-row:last-child {
  border-bottom: 0;
}
.history-avatar {
  width: 43px;
  height: 43px;
  flex: 0 0 43px;
  display: grid;
  place-items: center;
  color: var(--blue);
  background: #eaf3ff;
  border-radius: 14px;
  font-size: 14px;
  font-weight: 900;
}
.history-detail {
  min-width: 0;
  flex: 1;
}
.history-detail strong,
.history-detail span,
.history-detail small {
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.history-detail strong {
  color: #2c4055;
  font-size: 12px;
}
.history-detail span {
  margin-top: 2px;
  color: #728196;
  font-size: 10px;
}
.history-detail small {
  margin-top: 4px;
  color: #8b98a7;
  font-size: 10px;
}
.my-account {
  padding: 5px 8px;
  color: #18824e;
  background: #ddf8e9;
  border-radius: 999px;
  font-size: 9px;
  font-weight: 850;
}
.history-error,
.message {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 12px;
  color: #a33e3e;
  background: #ffeded;
  border-radius: 14px;
  font-size: 11px;
}
.history-error > span,
.message > span {
  width: 25px;
  height: 25px;
  display: grid;
  place-items: center;
  color: #fff;
  background: #df5555;
  border-radius: 50%;
}
.message {
  margin-bottom: 13px;
}
.message p {
  margin: 0;
}
.history-empty {
  padding: 29px 18px;
  text-align: center;
}
.history-empty-icon {
  width: 55px;
  height: 55px;
  display: grid;
  place-items: center;
  margin: 0 auto 10px;
  color: var(--blue);
  background: #eaf3ff;
  border-radius: 18px;
  font-size: 24px;
}
.history-empty h3 {
  margin: 0;
  font-size: 15px;
}
.history-empty p {
  margin: 5px 0 0;
  color: var(--muted);
  font-size: 10px;
}
.system-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 9px;
  margin-top: 14px;
}
.system-grid > div {
  padding: 12px;
  background: #f6f8fb;
  border-radius: 14px;
}
.system-grid strong {
  display: block;
  margin-top: 4px;
  color: #314a63;
  font-size: 11px;
}
.system-grid strong.active {
  color: #17834e;
}
.logout-card {
  padding: 16px;
}
.logout-info {
  display: flex;
  align-items: center;
  gap: 11px;
  margin-bottom: 14px;
}
.logout-icon {
  width: 43px;
  height: 43px;
  display: grid;
  place-items: center;
  color: #cc4646;
  background: #ffeded;
  border-radius: 13px;
}
.logout-info strong {
  display: block;
  font-size: 13px;
}
.logout-info span {
  display: block;
  margin-top: 3px;
  color: #8491a1;
  font-size: 10px;
}
.logout-button {
  width: 100%;
  min-height: 52px;
  color: #cf4646;
  background: #fff4f4;
  border: 1px solid #efb6b6;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 850;
  cursor: pointer;
}
@media (max-width: 400px) {
  .page-content {
    padding-left: 13px;
    padding-right: 13px;
  }
  .online-badge {
    font-size: 9px;
  }
}
@media (max-width: 350px) {
  .page-content {
    padding-left: 11px;
    padding-right: 11px;
  }
  .online-badge {
    display: none;
  }
  .system-grid {
    grid-template-columns: 1fr;
  }
}
</style>
