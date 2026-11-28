<template>
  <div class="min-h-screen flex flex-col">
    <!-- 頂部導覽列 -->
    <header class="bg-[#0e1c33] border-b-2 border-[#8fb0d8] px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="font-black text-lg tracking-wider text-[#dbe8f7]">
        ▲ 2026 尾牙抽獎前台（假資料測試版）
      </div>
      <nav class="flex flex-wrap gap-2 text-sm">
        <button
          v-for="t in tabs"
          :key="t.id"
          @click="currentTab = t.id"
          :class="currentTab === t.id
            ? 'bg-[#2150a8] text-white border-[#7fd8ff]'
            : 'bg-black/40 text-[#9fb0bd] border-white/20'"
          class="px-3 py-1.5 border font-bold"
        >
          {{ t.label }}
        </button>
      </nav>
    </header>

    <!-- 主畫面 -->
    <main class="max-w-5xl w-full mx-auto p-6 flex-1">
      <!-- 大廳 -->
      <section v-if="currentTab === 'home'" class="bg-[#112038] border-t-4 border-[#8fb0d8] p-8 text-center space-y-4">
        <h1 class="text-3xl sm:text-5xl font-black">2026 尾牙控制中心</h1>
        <p class="text-[#9fb0bd]">目前使用的是前端假資料，方便先看畫面與測試抽獎流程。</p>
        <div class="flex justify-center gap-3 pt-2">
          <button @click="currentTab = 'remote'" class="px-5 py-2.5 bg-[#2150a8] text-white font-bold border border-[#7fd8ff]">
            前往主持人遙控
          </button>
          <button @click="currentTab = 'screen'" class="px-5 py-2.5 bg-white/10 text-white font-bold border border-[#8fb0d8]">
            前往舞台大螢幕
          </button>
        </div>
      </section>

      <!-- 主持人遙控 -->
      <section v-if="currentTab === 'remote'" class="max-w-lg mx-auto bg-[#112038] border-t-4 border-[#8fb0d8] p-6 space-y-5">
        <h2 class="text-2xl font-black text-[#dbe8f7]">主持人抽獎控制台</h2>
        <div>
          <label class="block text-xs text-[#9fb0bd] mb-1">選擇獎項</label>
          <select v-model="selectedPrizeId" class="w-full bg-[#07101d] border border-[#8fb0d8] p-3 text-white">
            <option v-for="p in prizes" :key="p.id" :value="p.id">
              {{ p.name }}（名額 {{ p.count }}）
            </option>
          </select>
        </div>
        <button
          @click="drawMock"
          class="w-full py-4 bg-[#2150a8] hover:bg-[#2f64b8] text-white font-black text-xl border border-[#7fd8ff]"
        >
          按下抽獎（同步更新大螢幕）
        </button>
      </section>

      <!-- 大螢幕 -->
      <section v-if="currentTab === 'screen'" class="bg-[#112038] border-t-4 border-[#8fb0d8] p-8 text-center space-y-6 min-h-[360px] flex flex-col justify-center">
        <div class="text-sm text-[#7fd8ff] font-bold">{{ lastDrawTitle || '等待主持人抽獎...' }}</div>
        <div v-if="latestWinners.length" class="flex flex-wrap justify-center gap-4">
          <div
            v-for="w in latestWinners"
            :key="w.id + w.time"
            class="bg-[#eef3f9] text-[#0f2a4d] border-2 border-[#5f86b8] px-6 py-4 min-w-[180px]"
          >
            <div class="text-xs font-bold text-[#1f4fa8]">{{ w.dept }}</div>
            <div class="text-3xl font-black mt-1">{{ w.name }}</div>
            <div class="text-xs text-[#4b6178] mt-1">{{ w.english }}</div>
          </div>
        </div>
        <div v-else class="text-[#9fb0bd] text-xl">尚未開出名單，請到「遙控」按抽獎試試看</div>
      </section>

      <!-- 參加名單 -->
      <section v-if="currentTab === 'participants'" class="bg-[#112038] border-t-4 border-[#8fb0d8] p-6 space-y-4">
        <h2 class="text-2xl font-black">參加人員名單（共 {{ participants.length }} 人）</h2>
        <table class="w-full text-left text-sm border-collapse">
          <thead class="bg-[#eef3f9] text-[#0f2a4d]">
            <tr>
              <th class="p-3">ID</th>
              <th class="p-3">部門</th>
              <th class="p-3">姓名</th>
              <th class="p-3">英文名</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="p in participants" :key="p.id" class="border-b border-white/10">
              <td class="p-3">{{ p.id }}</td>
              <td class="p-3">{{ p.dept }}</td>
              <td class="p-3 font-bold">{{ p.name }}</td>
              <td class="p-3 text-[#9fb0bd]">{{ p.english }}</td>
            </tr>
          </tbody>
        </table>
      </section>

      <!-- 中獎榜 -->
      <section v-if="currentTab === 'winners'" class="bg-[#112038] border-t-4 border-[#8fb0d8] p-6 space-y-4">
        <h2 class="text-2xl font-black">幸運中獎榮譽榜（共 {{ winners.length }} 位）</h2>
        <div v-if="!winners.length" class="text-[#9fb0bd]">目前還沒有中獎紀錄。</div>
        <table v-else class="w-full text-left text-sm border-collapse">
          <thead class="bg-[#eef3f9] text-[#0f2a4d]">
            <tr>
              <th class="p-3">獎項</th>
              <th class="p-3">部門</th>
              <th class="p-3">姓名</th>
              <th class="p-3">時間</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(w, idx) in winners" :key="idx" class="border-b border-white/10">
              <td class="p-3 text-[#dbe8f7] font-bold">{{ w.prizeName }}</td>
              <td class="p-3">{{ w.dept }}</td>
              <td class="p-3 font-black">{{ w.name }}</td>
              <td class="p-3 text-[#9fb0bd]">{{ w.time }}</td>
            </tr>
          </tbody>
        </table>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const currentTab = ref('home')
const tabs = [
  { id: 'home', label: '大廳' },
  { id: 'remote', label: '遙控' },
  { id: 'screen', label: '大螢幕' },
  { id: 'participants', label: '參加名單' },
  { id: 'winners', label: '中獎榜' }
]

const participants = ref([
  { id: '101', dept: '資訊部', name: '王小明', english: 'Alex' },
  { id: '102', dept: '管理部', name: '李美麗', english: 'Mary' },
  { id: '103', dept: '業務部', name: '張大華', english: 'David' },
  { id: '104', dept: '製造部', name: '陳雅婷', english: 'Tina' }
])

const prizes = ref([
  { id: 'P1', name: '特獎 - 現金 10,000 元', count: 1 },
  { id: 'P2', name: '頭獎 - iPhone', count: 1 },
  { id: 'P3', name: '普獎 - 禮券', count: 2 }
])

const selectedPrizeId = ref('P1')
const winners = ref([])
const latestWinners = ref([])
const lastDrawTitle = ref('')

function drawMock() {
  const prize = prizes.value.find(p => p.id === selectedPrizeId.value) || prizes.value[0]
  const wonIds = new Set(winners.value.map(w => w.id))
  const pool = participants.value.filter(p => !wonIds.has(p.id))
  if (!pool.length) {
    alert('假資料名單已經全數抽完囉！')
    return
  }
  const picked = pool[Math.floor(Math.random() * pool.length)]
  const now = new Date().toLocaleTimeString('zh-TW', { hour12: false })
  const record = { ...picked, prizeName: prize.name, time: now }
  winners.value.unshift(record)
  latestWinners.value = [record]
  lastDrawTitle.value = `抽出：${prize.name}`
  currentTab.value = 'screen'
  if (window.confetti) window.confetti({ particleCount: 100, spread: 70, origin: { y: 0.6 } })
}
</script>
