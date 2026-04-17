<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

// 狀態管理
const isCountdown = ref(false); // 切換倒數或現在時間
const showZhuyin = ref(false);  // 切換注音顯示
const isDarkMode = ref(false);  // 切換黑白底色
const currentTime = ref(new Date());

// 使用者輸入資料
const targetTime = ref('');
const subject = ref('');
const proctorName = ref('');

// 每秒更新時間計時器
let timerInterval;
onMounted(() => {
  timerInterval = setInterval(() => {
    currentTime.value = new Date();
  }, 1000);
});
onUnmounted(() => clearInterval(timerInterval));

// 顯示時間邏輯：計算倒數或呈現現在時間
const displayTime = computed(() => {
  if (isCountdown.value) {
    if (!targetTime.value) return "00:00:00";
    
    // 確保倒數計算與每秒更新的 currentTime 同步
    const now = currentTime.value; 
    const [hours, minutes] = targetTime.value.split(':');
    const target = new Date(now);
    target.setHours(parseInt(hours), parseInt(minutes), 0, 0);
    
    let diff = target - now;
    // 若時間已過，回傳特殊標記以便模板渲染注音
    if (diff <= 0) return "TIMEOUT";
    
    const h = Math.floor(diff / 3600000);
    const m = Math.floor((diff % 3600000) / 60000);
    const s = Math.floor((diff % 60000) / 1000);
    return `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
  }
  return currentTime.value.toLocaleTimeString('zh-TW', { hour12: false });
});
</script>

<template>
  <div :class="['container', isDarkMode ? 'dark-mode' : 'light-mode']">
    <!-- 最上方標題列 -->
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-btn">淡江大學教科系</a>
      <h1 class="title">
        <ruby v-if="showZhuyin">互<rt>ㄏㄨˋ</rt>動<rt>ㄉㄨㄥˋ</rt>程<rt>ㄔㄥˊ</rt>式<rt>ㄕˋ</rt>設<rt>ㄕㄜˋ</rt>計<rt>ㄐㄧˋ</rt></ruby>
        <span v-else>互動程式設計</span>_413730549
      </h1>
    </header>

    <!-- 三個並排按鈕 -->
    <div class="button-group">
      <button @click="isCountdown = !isCountdown" class="action-btn">
        <ruby v-if="showZhuyin">{{ isCountdown ? '現' : '倒' }}<rt>{{ isCountdown ? 'ㄒㄧㄢˋ' : 'ㄉㄠˋ' }}</rt>在<rt>ㄗㄞˋ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt></ruby>
        <span v-else>{{ isCountdown ? '切換至現在時間' : '切換至倒計時' }}</span>
      </button>
      <button @click="showZhuyin = !showZhuyin" class="action-btn">
        <ruby v-if="showZhuyin">注<rt>ㄓㄨˋ</rt>音<rt>ㄧㄣ</rt></ruby>
        <span v-else>顯示/隱藏注音</span>
      </button>
      <button @click="isDarkMode = !isDarkMode" class="action-btn">
        <ruby v-if="showZhuyin">黑<rt>ㄏㄟ</rt>白<rt>ㄅㄞˊ</rt>切<rt>ㄑㄧㄝ</rt>換<rt>ㄏㄨㄢˋ</rt></ruby>
        <span v-else>切換深淺模式</span>
      </button>
    </div>

    <!-- 時間顯示區 -->
    <div class="display-section">
      <div class="time-box">
        <template v-if="displayTime === 'TIMEOUT'">
          <ruby v-if="showZhuyin">時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt>已<rt>ㄧˇ</rt>到<rt>ㄉㄠˋ</rt></ruby>
          <span v-else>時間已到</span>
        </template>
        <template v-else>
          {{ displayTime }}
        </template>
      </div>
      
      <!-- 即時顯示輸入內容 -->
      <div class="live-info-card">
        <p>
          <ruby v-if="showZhuyin">科<rt>ㄎㄜ</rt>目<rt>ㄇㄨˋ</rt></ruby><span v-else>科目</span>：
          <span v-if="!subject"><ruby v-if="showZhuyin">未<rt>ㄨㄟˋ</rt>填<rt>ㄊㄧㄢˊ</rt>寫<rt>ㄒㄧㄝˇ</rt></ruby><span v-else>未填寫</span></span>
          <span v-else>{{ subject }}</span>
        </p>
        <p>
          <ruby v-if="showZhuyin">監<rt>ㄐㄧㄢ</rt>考<rt>ㄎㄠˇ</rt>者<rt>ㄓㄜˇ</rt></ruby><span v-else>監考老師</span>：
          <span v-if="!proctorName"><ruby v-if="showZhuyin">未<rt>ㄨㄟˋ</rt>填<rt>ㄊㄧㄢˊ</rt>寫<rt>ㄒㄧㄝˇ</rt></ruby><span v-else>未填寫</span></span>
          <span v-else>{{ proctorName }}</span>
        </p>
      </div>

      <!-- 資料輸入區 -->
      <div class="input-card">
        <h3 class="card-title">監考設定面板</h3>
        <div class="input-field">
          <label>
            <ruby v-if="showZhuyin">目<rt>ㄇㄨˋ</rt>標<rt>ㄅㄧㄠ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt></ruby><span v-else>目標時間</span>:
          </label>
          <input type="time" v-model="targetTime">
        </div>
        <div class="input-field">
          <label>
            <ruby v-if="showZhuyin">科<rt>ㄎㄜ</rt>目<rt>ㄇㄨˋ</rt></ruby><span v-else>科目</span>:
          </label>
          <input type="text" v-model="subject" placeholder="輸入考科">
        </div>
        <div class="input-field">
          <label>
            <ruby v-if="showZhuyin">名<rt>ㄇㄧㄥˊ</rt>字<rt>ㄗˋ</rt></ruby><span v-else>老師名稱</span>:
          </label>
          <input type="text" v-model="proctorName" placeholder="輸入姓名">
        </div>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --primary-color: #4a90e2;
  --accent-color: #e74c3c;
  --transition-speed: 0.3s;
}

body { 
  margin: 0; 
  font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif; 
  -webkit-font-smoothing: antialiased;
}

.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  transition: background-color var(--transition-speed), color var(--transition-speed);
}

.light-mode { background-color: #f5f7fa; color: #2c3e50; }
.dark-mode { background-color: #1a1a2e; color: #e0e0e0; }

.header {
  display: flex;
  align-items: center;
  width: 100%;
  max-width: 800px;
  justify-content: space-between;
  margin-bottom: 40px;
  border-bottom: 2px solid rgba(128, 128, 128, 0.2);
  padding-bottom: 15px;
}

.nav-btn {
  background-color: var(--accent-color);
  color: white;
  padding: 10px 20px;
  text-decoration: none;
  border-radius: 50px;
  font-weight: bold;
  font-size: 0.85rem;
  transition: transform 0.2s;
  box-shadow: 0 4px 6px rgba(231, 76, 60, 0.2);
}
.nav-btn:hover { transform: translateY(-2px); }

.title { font-size: 1.2rem; margin: 0; opacity: 0.8; }

.button-group {
  display: flex;
  gap: 15px;
  width: 100%;
  max-width: 600px;
  justify-content: center;
  margin-bottom: 40px;
}

.action-btn {
  flex: 1;
  padding: 12px 10px;
  cursor: pointer;
  border: none;
  background: var(--primary-color);
  color: white;
  border-radius: 12px;
  font-weight: 500;
  transition: all 0.2s;
  box-shadow: 0 4px 10px rgba(74, 144, 226, 0.3);
}
.action-btn:hover { filter: brightness(1.1); transform: translateY(-1px); }
.action-btn:active { transform: translateY(0); }

.display-section { text-align: center; width: 100%; max-width: 700px; }

.time-box { 
  font-size: clamp(3.5rem, 18vw, 7.5rem); 
  font-weight: 800; 
  margin: 30px 0; 
  font-family: 'Courier New', Courier, monospace;
  letter-spacing: -2px;
  text-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

.live-info-card {
  background: rgba(128, 128, 128, 0.05);
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 40px;
  display: flex;
  justify-content: space-around;
  border: 1px solid rgba(128, 128, 128, 0.1);
}
.live-info-card p { margin: 5px 0; font-size: 1.1rem; }

.input-card {
  background: var(--is-dark, rgba(255, 255, 255, 1));
  padding: 30px;
  border-radius: 24px;
  box-shadow: 0 15px 35px rgba(0,0,0,0.05);
  display: flex;
  flex-direction: column;
  gap: 20px;
  text-align: left;
}
.dark-mode .input-card { background: rgba(255, 255, 255, 0.05); }

.card-title { margin: 0 0 10px 0; font-size: 1rem; opacity: 0.6; text-transform: uppercase; letter-spacing: 1px; }

.input-field { display: flex; flex-direction: column; }
.input-field label { font-size: 0.9rem; margin-bottom: 8px; font-weight: bold; }
.input-field input { 
  padding: 12px 15px; 
  border-radius: 10px; 
  border: 2px solid rgba(128, 128, 128, 0.2); 
  background: transparent;
  color: inherit;
  outline: none;
  transition: border-color 0.2s;
}
.input-field input:focus { border-color: var(--primary-color); }

/* 手機版優化 */
@media (max-width: 600px) {
  .header { flex-direction: column; gap: 20px; text-align: center; }
  .button-group { flex-direction: column; gap: 10px; }
  .live-info-card { flex-direction: column; gap: 10px; }
  .time-box { margin: 15px 0; }
}
</style>
