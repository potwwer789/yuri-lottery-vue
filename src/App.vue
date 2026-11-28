<template>
  <div class="min-h-screen flex flex-col justify-between zelda-body">
    <!-- 頂部導覽列 -->
    <header class="sticky top-0 z-40 zelda-header px-4 py-3">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-4">
        <div class="flex items-center space-x-3 cursor-pointer" @click="switchTab('tab-home')">
          <div class="w-10 h-10 bg-[#eef3f9] text-[#0f2a4d] border-2 border-[#7fd8ff] flex items-center justify-center font-black text-xl">
            ▲
          </div>
          <div>
            <h1 class="text-lg font-black tracking-wider zelda-title">{{ titles.site || DEF_TITLES.site }}</h1>
            <div class="flex items-center space-x-2 text-xs text-[#9fb0bd]">
              <span class="px-2 py-0.5 bg-[#5f86b8]/25 text-[#dbe8f7] font-bold border border-[#8fb0d8]/50">
                <i class="fa-solid fa-layer-group"></i> 前端模式（可接 Go API）
              </span>
              <span v-if="settings.testMode" class="px-2 py-0.5 bg-orange-500/20 text-orange-300 font-bold border border-orange-400/50">
                🧪 測試模式
              </span>
            </div>
          </div>
        </div>

        <nav class="flex items-center space-x-1 sm:space-x-2 overflow-x-auto text-sm">
          <button
            v-for="t in visibleTabs"
            :key="t.id"
            @click="switchTab(t.id)"
            :class="currentTab === t.id
              ? 'bg-[#2150a8] text-white border-[#7fd8ff]'
              : 'bg-black/40 text-[#9fb0bd] border-white/20'"
            class="px-3 py-1.5 font-bold border transition"
          >
            <i :class="t.icon"></i> {{ tr(t.label) }}
          </button>
        </nav>
      </div>
    </header>

    <!-- 主畫面 -->
    <main class="max-w-7xl w-full mx-auto p-4 sm:p-6 flex-grow">
      <!-- 大廳 -->
      <section v-if="currentTab === 'tab-home'" class="space-y-8">
        <div class="zelda-panel p-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-5xl font-black tracking-tight zelda-title home-underline">
            {{ titles.home || DEF_TITLES.home }}
          </h2>
          <p class="text-[#9fb0bd] max-w-xl mx-auto text-sm sm:text-base">
            主持人用手機掃描下方 QR Code 進入遙控唱名介面（首次需輸入主持人密碼，預設 1234）：
          </p>
          <div class="flex flex-col items-center space-y-3 pt-2">
            <div class="bg-white p-4 border-4 border-[#8fb0d8]">
              <div ref="hostQrRef" class="w-[180px] h-[180px] flex items-center justify-center"></div>
            </div>
            <span class="text-[#dbe8f7] font-bold text-sm bg-[#5f86b8]/25 px-4 py-1 border border-[#8fb0d8]/50">
              <i class="fa-solid fa-qrcode mr-1.5"></i> 主持人手機掃此 Code 進入遙控端
            </span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 pt-6 max-w-4xl mx-auto">
            <div @click="switchTab('tab-screen')" class="zelda-panel zelda-hover p-6 cursor-pointer space-y-3">
              <i class="fa-solid fa-desktop text-4xl text-[#7fd8ff]"></i>
              <h3 class="font-bold text-lg">1. 舞台大螢幕端</h3>
              <p class="text-xs text-[#9fb0bd]">現場大螢幕專用，即時顯示得獎卡片。</p>
            </div>
            <div @click="switchTab('tab-remote')" class="zelda-panel zelda-hover p-6 cursor-pointer space-y-3">
              <i class="fa-solid fa-mobile-screen text-4xl text-[#9cc0ee]"></i>
              <h3 class="font-bold text-lg">2. 主持人遙控端</h3>
              <p class="text-xs text-[#9fb0bd]">手機控制面板，遠端抽獎與唱名。</p>
            </div>
            <div @click="switchTab('tab-admin')" class="zelda-panel zelda-hover p-6 cursor-pointer space-y-3">
              <i class="fa-solid fa-gears text-4xl text-[#8fd6c8]"></i>
              <h3 class="font-bold text-lg">3. 後台管理員端</h3>
              <p class="text-xs text-[#9fb0bd]">名單上傳、獎項設定與棄權補位。</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 遙控端 -->
      <section v-if="currentTab === 'tab-remote'" class="space-y-6 max-w-xl mx-auto">
        <div class="zelda-panel p-6 space-y-6">
          <div class="flex items-center justify-between border-b border-white/15 pb-4">
            <h2 class="text-xl font-bold text-[#dbe8f7]">
              <i class="fa-solid fa-gamepad"></i> {{ titles.remote || DEF_TITLES.remote }}
            </h2>
            <span class="px-2.5 py-1 bg-[#2150a8]/40 text-[#7fd8ff] text-xs font-bold border border-[#7fd8ff]/50">
              <i class="fa-solid fa-signal mr-1"></i> 連線舞台大螢幕
            </span>
          </div>

          <div class="space-y-2">
            <label class="block text-xs font-bold text-[#9fb0bd]">大螢幕畫面切換</label>
            <div class="grid grid-cols-3 gap-2">
              <button
                v-for="m in [['opening', '開幕圖'], ['draw', '抽獎畫面'], ['closing', '閉幕圖']]"
                :key="m[0]"
                @click="setScreenMode(m[0])"
                :class="settings.screenMode === m[0] ? 'bg-[#2150a8] text-white border-[#7fd8ff]' : 'bg-black/40 text-[#9fb0bd] border-white/20'"
                class="py-2 text-xs font-bold border transition"
              >
                {{ m[1] }}
              </button>
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold text-[#9fb0bd] mb-2">1. 選擇抽獎模式</label>
            <div class="grid grid-cols-2 gap-3">
              <button
                @click="drawType = 'NORMAL'"
                :class="drawType === 'NORMAL' ? 'bg-[#2150a8] text-white border-[#7fd8ff]' : 'bg-black/40 text-[#9fb0bd] border-white/20'"
                class="py-3 font-bold text-sm border transition"
              >
                一般設定獎項
              </button>
              <button
                @click="drawType = 'EXTRA'"
                :class="drawType === 'EXTRA' ? 'bg-[#2150a8] text-white border-[#7fd8ff]' : 'bg-black/40 text-[#9fb0bd] border-white/20'"
                class="py-3 font-bold text-sm border transition"
              >
                現場加碼獎
              </button>
            </div>
          </div>

          <div v-if="drawType === 'NORMAL'" class="space-y-2">
            <label class="block text-xs font-bold text-[#9fb0bd]">2. 選擇抽獎獎項</label>
            <select v-model="selectedPrizeId" class="w-full bg-[#07101d] border border-[#8fb0d8]/60 p-3 text-[#dbe8f7] font-bold">
              <option v-for="p in prizes" :key="p.id" :value="p.id" :disabled="remainingCount(p) <= 0">
                {{ p.prizeName }} (剩餘 {{ remainingCount(p) }}/{{ p.count }})
              </option>
            </select>
            <div class="text-xs text-[#9fb0bd] flex justify-between px-1">
              <span>剩餘可抽名額：<strong :class="selectedPrizeRem > 0 ? 'text-[#dbe8f7]' : 'text-[#ff7a6b]'">{{ selectedPrizeRem }}</strong> 人</span>
              <span>總設定人數：<span>{{ selectedPrizeTotal }}</span> 人</span>
            </div>
          </div>

          <div v-else class="space-y-2">
            <label class="block text-xs font-bold text-[#7fd8ff]">2. 自訂加碼內容</label>
            <input
              v-model="extraTitle"
              type="text"
              placeholder="例如：董事長加碼 10,000 元"
              class="w-full bg-[#07101d] border border-[#8fb0d8]/60 p-3 text-white"
            />
          </div>

          <div class="space-y-2">
            <label class="block text-xs font-bold text-[#9fb0bd]">3. 單次抽取人數</label>
            <div class="flex items-center space-x-3">
              <input v-model.number="drawCount" type="range" min="1" max="10" class="w-full" />
              <input v-model.number="drawCount" type="number" min="1" max="10" class="w-20 bg-[#07101d] border border-[#8fb0d8]/60 p-2 text-center font-bold text-[#dbe8f7] text-lg" />
            </div>
          </div>

          <button
            @click="runDraw"
            :disabled="isSpinning"
            class="w-full py-5 zelda-draw-btn font-black text-2xl transition disabled:opacity-50"
          >
            <i :class="isSpinning ? 'fa-solid fa-spinner fa-spin' : (settings.testMode ? 'fa-solid fa-flask' : 'fa-solid fa-play')"></i>
            {{ isSpinning ? '抽獎中...' : (settings.testMode ? '測試抽獎（不計入正式）' : '按下抽獎 (大螢幕同步)') }}
          </button>

          <div class="border-t border-[#8fb0d8]/40 pt-4 space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-bold text-[#dbe8f7]">
                <i class="fa-solid fa-microphone text-[#7fd8ff]"></i> 該獎項已中獎名單 (唱名用)
              </h3>
              <span class="text-xs bg-[#5f86b8]/25 text-[#dbe8f7] px-2.5 py-0.5 font-bold">
                共 {{ remoteWinnersList.length }} 人
              </span>
            </div>
            <div class="bg-black/60 border border-white/15 p-4 max-h-60 overflow-y-auto space-y-2">
              <div v-if="!remoteWinnersList.length" class="text-center text-[#9fb0bd] text-sm py-4">尚無得獎人員</div>
              <div
                v-for="(w, i) in remoteWinnersList"
                :key="i"
                class="flex items-center justify-between bg-[#5f86b8]/15 border border-[#8fb0d8]/30 p-2.5"
              >
                <div>
                  <span class="text-xs text-[#7fd8ff] font-bold mr-2">[{{ w.dept }}]</span>
                  <span class="text-white font-black text-base">{{ w.name }}</span>
                  <span v-if="w.english" class="text-xs text-[#9fb0bd] ml-1">({{ w.english }})</span>
                </div>
                <span class="text-xs text-[#9fb0bd] font-mono">{{ w.time }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 舞台大螢幕 -->
      <section v-if="currentTab === 'tab-screen'" :style="{ zoom: screenZoom }" class="space-y-6">
        <div class="zelda-panel p-6 min-h-[520px] flex flex-col justify-between relative overflow-hidden">
          <div class="text-center space-y-2">
            <h3 class="text-3xl sm:text-5xl font-black zelda-title tracking-widest">
              {{ titles.screen || DEF_TITLES.screen }}
            </h3>
            <p class="text-[#7fd8ff] font-bold text-lg">{{ screenSubtitle }}</p>
          </div>

          <div class="my-8">
            <div class="bg-[#08111f] border-2 border-[#8fb0d8] p-6 min-h-[260px] flex flex-wrap items-center justify-center gap-6">
              <div v-if="isSpinning" class="text-center py-10 space-y-4">
                <div class="text-6xl text-[#7fd8ff] animate-spin"><i class="fa-solid fa-compact-disc"></i></div>
                <div class="text-2xl font-black zelda-title tracking-widest animate-pulse">正在為您開出幸運得主...</div>
              </div>
              <div
                v-else-if="latestWinners.length"
                v-for="(w, idx) in latestWinners"
                :key="idx"
                class="winner-card p-6 text-center space-y-2 min-w-[200px]"
              >
                <div class="text-xs font-bold text-[#1f4fa8]">{{ w.dept }}</div>
                <div class="text-3xl font-black text-[#0f2a4d]">{{ w.name }}</div>
                <div class="text-xs text-[#4b6178] font-mono">{{ w.english }}</div>
              </div>
              <div v-else class="text-[#9fb0bd] font-bold text-xl tracking-widest">
                <i class="fa-solid fa-gift text-[#7fd8ff] mr-2"></i> 遙控端連線就緒
              </div>
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-between border-t border-white/15 pt-4 gap-3 text-xs text-[#9fb0bd]">
            <span>Yuri 尾牙抽獎系統</span>
            <div class="flex gap-2">
              <button @click="toggleFullscreen" class="px-3 py-1.5 bg-[#2150a8] text-white border border-[#7fd8ff] font-bold">
                全螢幕
              </button>
              <button @click="switchTab('tab-winners')" class="px-3 py-1.5 bg-black/50 text-[#dbe8f7] border border-[#8fb0d8]/50 font-bold">
                查看中獎榜
              </button>
            </div>
          </div>

          <!-- 開幕 / 閉幕遮罩 -->
          <div
            v-if="settings.screenMode === 'opening' || settings.screenMode === 'closing'"
            @click="toggleFullscreen"
            class="fixed inset-0 z-[60] bg-[#050b14] flex flex-col items-center justify-center cursor-pointer p-6 text-center"
          >
            <img
              v-if="activeOverlayImage && !imgFailed"
              :src="activeOverlayImage"
              @error="imgFailed = true"
              class="max-w-full max-h-[80vh] object-contain"
              alt=""
            />
            <div v-else class="space-y-4">
              <div class="text-5xl sm:text-7xl font-black zelda-title tracking-widest">
                {{ titles.screen || DEF_TITLES.screen }}
              </div>
              <div class="text-xl sm:text-3xl text-[#7fd8ff] font-bold">
                {{ settings.screenMode === 'opening' ? '即將開始，敬請期待' : '感謝您的參與，期待明年再相見' }}
              </div>
            </div>
            <button
              @click.stop="setScreenMode('draw')"
              class="mt-6 px-5 py-2 bg-[#2150a8] text-white border border-[#7fd8ff] text-sm font-bold"
            >
              切換至抽獎畫面
            </button>
          </div>
        </div>
      </section>

      <!-- 參加名單 -->
      <section v-if="currentTab === 'tab-participants'" class="space-y-6">
        <div class="zelda-panel p-6">
          <h2 class="text-2xl font-black zelda-title">
            <i class="fa-solid fa-users mr-2"></i>{{ titles.participants || DEF_TITLES.participants }}
          </h2>
          <p class="text-sm text-[#9fb0bd] mt-1">
            {{ tr('共') }} <span class="text-[#dbe8f7] font-bold">{{ participants.length }}</span> {{ tr('人') }}
          </p>
        </div>
        <div class="zelda-panel overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left text-sm">
              <thead class="bg-[#eef3f9] text-[#0f2a4d] font-bold">
                <tr>
                  <th class="p-4">{{ tr('公司') }}</th>
                  <th class="p-4">{{ tr('部門') }}</th>
                  <th class="p-4">{{ tr('姓名') }}</th>
                  <th class="p-4">{{ tr('英文名') }}</th>
                  <th class="p-4">{{ tr('狀態') }}</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-white/10">
                <tr v-if="!participants.length">
                  <td colspan="5" class="p-6 text-center text-[#9fb0bd]">{{ tr('尚無參加名單') }}</td>
                </tr>
                <tr v-for="p in participants" :key="p.id" class="hover:bg-[#5f86b8]/10">
                  <td class="p-4">{{ p.company }}</td>
                  <td class="p-4">{{ p.dept }}</td>
                  <td class="p-4 font-bold text-white">{{ p.name }}</td>
                  <td class="p-4 text-[#9fb0bd]">{{ p.english }}</td>
                  <td class="p-4 text-xs">
                    <span v-if="wonStatusMap.get(p.id)?.size" class="text-[#7fd8ff] font-bold">
                      {{ [...wonStatusMap.get(p.id)].map(t => tr(t === '加碼獎' ? '加碼獎已中' : '正式獎已中')).join('、') }}
                    </span>
                    <span v-else class="text-[#8a8a8a]">{{ tr('未中獎') }}</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 中獎榜 -->
      <section v-if="currentTab === 'tab-winners'" class="space-y-6">
        <div class="zelda-panel p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-black zelda-title">
              <i class="fa-solid fa-trophy mr-2"></i>{{ titles.winners || DEF_TITLES.winners }}
            </h2>
            <p class="text-sm text-[#9fb0bd] mt-1">
              {{ tr('已產生成果：') }}<span class="text-[#dbe8f7] font-bold">{{ activeWinners.length }}</span> {{ tr('位得獎者') }}
            </p>
          </div>
          <button @click="exportWinnersExcel" class="px-4 py-2 bg-[#2150a8] text-white border border-[#7fd8ff] font-bold text-sm">
            <i class="fa-solid fa-file-excel"></i> {{ tr('匯出中獎名單 Excel') }}
          </button>
        </div>

        <div class="space-y-3">
          <h3 class="text-xl font-black text-[#dbe8f7]">{{ tr('一般獎得獎名單') }} ({{ normalWinners.length }} {{ tr('人') }})</h3>
          <div class="zelda-panel overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-[#eef3f9] text-[#0f2a4d] font-bold">
                  <tr>
                    <th class="p-4">{{ tr('獎項名稱') }}</th>
                    <th class="p-4">{{ tr('部門') }}</th>
                    <th class="p-4">{{ tr('姓名') }}</th>
                    <th class="p-4">{{ tr('英文名') }}</th>
                    <th class="p-4">{{ tr('中獎時間') }}</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-white/10">
                  <tr v-if="!normalWinners.length">
                    <td colspan="5" class="p-6 text-center text-[#9fb0bd]">{{ tr('尚無得獎者') }}</td>
                  </tr>
                  <tr v-for="(w, i) in normalWinners" :key="i">
                    <td class="p-4 font-bold text-[#dbe8f7]">{{ w.prizeName }}</td>
                    <td class="p-4">{{ w.dept }}</td>
                    <td class="p-4 font-black text-white">{{ w.name }}</td>
                    <td class="p-4 text-[#9fb0bd]">{{ w.english }}</td>
                    <td class="p-4 font-mono text-xs text-[#9fb0bd]">{{ w.time }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

        <div class="space-y-3">
          <h3 class="text-xl font-black text-[#dbe8f7]">{{ tr('現場加碼獎得獎名單') }} ({{ extraWinners.length }} {{ tr('人') }})</h3>
          <div class="zelda-panel overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-[#eef3f9] text-[#0f2a4d] font-bold">
                  <tr>
                    <th class="p-4">{{ tr('獎項名稱') }}</th>
                    <th class="p-4">{{ tr('部門') }}</th>
                    <th class="p-4">{{ tr('姓名') }}</th>
                    <th class="p-4">{{ tr('英文名') }}</th>
                    <th class="p-4">{{ tr('中獎時間') }}</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-white/10">
                  <tr v-if="!extraWinners.length">
                    <td colspan="5" class="p-6 text-center text-[#9fb0bd]">{{ tr('尚無得獎者') }}</td>
                  </tr>
                  <tr v-for="(w, i) in extraWinners" :key="i">
                    <td class="p-4 font-bold text-[#dbe8f7]">{{ w.prizeName }}</td>
                    <td class="p-4">{{ w.dept }}</td>
                    <td class="p-4 font-black text-white">{{ w.name }}</td>
                    <td class="p-4 text-[#9fb0bd]">{{ w.english }}</td>
                    <td class="p-4 font-mono text-xs text-[#9fb0bd]">{{ w.time }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </section>

      <!-- 後台管理 -->
      <section v-if="currentTab === 'tab-admin'" class="space-y-6">
        <div class="zelda-panel p-6 flex flex-wrap items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-black text-[#dbe8f7]">
              <i class="fa-solid fa-sliders mr-2"></i>{{ titles.admin || DEF_TITLES.admin }}
            </h2>
            <p class="text-sm text-[#9fb0bd] mt-1">名單匯入、棄權補位、圖片設定與重置</p>
          </div>
          <button
            @click="openResetModal"
            class="px-4 py-2 bg-red-600/25 border border-red-400/60 text-[#ff9a8d] hover:bg-red-600 hover:text-white font-bold text-xs transition"
          >
            <i class="fa-solid fa-rotate mr-1"></i> 清空重置全系統
          </button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="zelda-panel p-6 space-y-4">
            <h3 class="font-bold text-lg text-[#dbe8f7]">1. 匯入參與同仁 (Excel)</h3>
            <p class="text-xs text-[#9fb0bd]">欄位：<code>ID</code>、<code>公司</code>、<code>部門</code>、<code>姓名</code>、<code>英文</code></p>
            <input type="file" accept=".xlsx,.xls" @change="onFileChange($event, 'participants')" class="block w-full text-xs text-[#9fb0bd]" />
            <button @click="importExcel('participants')" class="w-full py-2.5 bg-[#2150a8] text-white border border-[#7fd8ff] font-bold text-sm">
              匯入同仁名單
            </button>
            <button @click="downloadTemplate('participants')" class="w-full py-2 border border-[#8fb0d8]/50 text-[#dbe8f7] font-bold text-xs">
              下載人員名單範本 Excel
            </button>
          </div>

          <div class="zelda-panel p-6 space-y-4">
            <h3 class="font-bold text-lg text-[#dbe8f7]">2. 匯入一般獎項 (Excel)</h3>
            <p class="text-xs text-[#9fb0bd]">欄位：<code>ID</code>、<code>獎項名稱</code>、<code>數量</code></p>
            <input type="file" accept=".xlsx,.xls" @change="onFileChange($event, 'prizes')" class="block w-full text-xs text-[#9fb0bd]" />
            <button @click="importExcel('prizes')" class="w-full py-2.5 bg-[#2150a8] text-white border border-[#7fd8ff] font-bold text-sm">
              匯入獎項設定
            </button>
            <button @click="downloadTemplate('prizes')" class="w-full py-2 border border-[#8fb0d8]/50 text-[#dbe8f7] font-bold text-xs">
              下載獎項範本 Excel
            </button>
          </div>
        </div>

        <div class="zelda-panel p-6 space-y-4">
          <h3 class="font-bold text-lg text-[#dbe8f7]">3. 棄權與補位</h3>
          <div v-if="!winners.length" class="text-sm text-[#9fb0bd]">尚無中獎紀錄</div>
          <div
            v-for="(w, idx) in winners"
            :key="idx"
            class="flex items-center justify-between bg-black/40 border border-white/15 p-3"
          >
            <div class="text-sm">
              <span class="text-[#dbe8f7] font-bold">{{ w.prizeName }}</span>
              ‧ <span class="font-black">{{ w.name }}</span>
              <span class="text-xs text-[#9fb0bd]">({{ w.dept }})</span>
            </div>
            <span v-if="w.status === '棄權'" class="text-xs text-[#ff7a6b] font-bold">已棄權</span>
            <button
              v-else
              @click="forfeitWinner(idx)"
              class="px-3 py-1 bg-red-600/25 border border-red-400/50 text-[#ff9a8d] hover:bg-red-600 hover:text-white text-xs font-bold"
            >
              棄權並補位
            </button>
          </div>
        </div>

        <div class="zelda-panel p-6 space-y-4">
          <h3 class="font-bold text-lg text-[#dbe8f7]">4. 測試模式與開幕/閉幕圖片網址</h3>
          <div class="flex flex-wrap gap-3">
            <button
              @click="settings.testMode = !settings.testMode"
              :class="settings.testMode ? 'bg-orange-500/30 text-orange-200 border-orange-400' : 'bg-black/40 text-[#9fb0bd] border-white/20'"
              class="px-4 py-2 border font-bold text-sm"
            >
              {{ settings.testMode ? '🧪 測試模式：開啟中' : '測試模式：已關閉' }}
            </button>
          </div>
          <input v-model="settings.openingUrl" type="url" placeholder="開幕圖網址 https://..." class="w-full bg-[#07101d] border border-[#8fb0d8]/50 p-3 text-sm text-white" />
          <input v-model="settings.closingUrl" type="url" placeholder="閉幕圖網址 https://..." class="w-full bg-[#07101d] border border-[#8fb0d8]/50 p-3 text-sm text-white" />
          <button @click="imgFailed = false; notifyToast('已更新圖片設定')" class="px-5 py-2 bg-[#2150a8] text-white border border-[#7fd8ff] font-bold text-sm">
            套用圖片設定
          </button>
        </div>
      </section>
    </main>

    <!-- 密碼驗證視窗 -->
    <div v-if="pwModal.open" class="fixed inset-0 z-[80] bg-black/80 flex items-center justify-center p-4">
      <div class="zelda-panel p-6 max-w-sm w-full text-center space-y-4">
        <h4 class="text-lg font-bold text-[#dbe8f7]">{{ pwModal.title }}</h4>
        <input
          v-model="pwModal.input"
          @keydown.enter="confirmPw"
          type="password"
          placeholder="預設密碼 1234"
          class="w-full bg-[#07101d] border border-[#8fb0d8] p-3 text-center text-lg text-white"
        />
        <div class="flex gap-3">
          <button @click="cancelPw" class="flex-1 py-2.5 border border-white/25 text-[#9fb0bd] font-bold text-sm">取消</button>
          <button @click="confirmPw" class="flex-1 py-2.5 bg-[#2150a8] text-white border border-[#7fd8ff] font-bold text-sm">確定</button>
        </div>
      </div>
    </div>

    <!-- 「輸入清空」二次確認視窗 -->
    <div v-if="resetModal.open" class="fixed inset-0 z-[90] bg-black/85 flex items-center justify-center p-4">
      <div class="zelda-panel p-6 max-w-md w-full text-center space-y-4 border-2 border-[#ff7a6b]">
        <div class="text-3xl">⚠️</div>
        <h4 class="text-xl font-black text-[#ff9a8d]">確定要清空嗎？</h4>
        <p class="text-sm text-[#9fb0bd]">
          即將清空名單 <b>{{ participants.length }}</b> 人、獎項 <b>{{ prizes.length }}</b> 項、中獎紀錄 <b>{{ winners.length }}</b> 筆。
        </p>
        <p class="text-xs text-[#9fb0bd]">請輸入「<strong class="text-[#ff9a8d]">清空</strong>」兩個字確認：</p>
        <input
          v-model="resetModal.text"
          @keydown.enter="resetModal.text.trim() === '清空' && executeReset()"
          type="text"
          placeholder="清空"
          class="w-full bg-[#07101d] border border-[#ff7a6b] p-3 text-center text-lg text-white"
        />
        <div class="flex gap-3">
          <button @click="resetModal.open = false" class="flex-1 py-2.5 border border-white/25 text-[#9fb0bd] font-bold text-sm">取消</button>
          <button
            @click="executeReset"
            :disabled="resetModal.text.trim() !== '清空'"
            class="flex-1 py-2.5 bg-red-600 text-white font-black text-sm disabled:opacity-35"
          >
            確定清空
          </button>
        </div>
      </div>
    </div>

    <!-- 左下字體縮放、右下語言切換、上方提示 -->
    <div class="fixed left-3 bottom-3 z-[60] flex bg-[#08111f]/95 border border-[#8fb0d8]/60 text-xs">
      <button @click="stepFont(-1)" class="px-2.5 py-1.5 text-[#dbe8f7] font-bold">A−</button>
      <button @click="resetFont" class="px-2.5 py-1.5 text-[#9fb0bd]">{{ Math.round(fontScale * 100) }}%</button>
      <button @click="stepFont(1)" class="px-2.5 py-1.5 text-[#dbe8f7] font-bold">A+</button>
    </div>

    <div class="fixed right-3 bottom-3 z-[60]">
      <select v-model="lang" class="bg-[#08111f]/95 border border-[#8fb0d8]/60 text-[#dbe8f7] text-xs px-2.5 py-1.5">
        <option value="zh">繁體中文</option>
        <option value="en">English</option>
        <option value="ja">日本語</option>
        <option value="ko">한국어</option>
        <option value="th">ภาษาไทย</option>
        <option value="vi">Tiếng Việt</option>
        <option value="id">Bahasa Indonesia</option>
      </select>
    </div>

    <div v-if="toast.msg" :class="toast.type === 'err' ? 'border-[#ff7a6b]' : 'border-[#7fd8ff]'" class="fixed top-4 left-1/2 -translate-x-1/2 z-[100] bg-[#08111f] text-white border-2 px-4 py-2.5 text-sm font-bold shadow-xl">
      {{ toast.msg }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'

const DEF_TITLES = {
  site: '2026 尾牙極致抽獎',
  home: '2026 尾牙控制中心',
  remote: '主持人抽獎控制台',
  screen: '2026 尾牙幸運大抽獎',
  winners: '幸運中獎榮譽榜',
  participants: '參加人員名單',
  admin: '後台管理員控制台'
}

const LANG_MAP = {
  '大廳': { en: 'Lobby', ja: 'ロビー', ko: '로비', th: 'ล็อบบี้', vi: 'Sảnh chính', id: 'Lobi' },
  '大螢幕': { en: 'Screen', ja: '大画面', ko: '대형 화면', th: 'จอใหญ่', vi: 'Màn hình', id: 'Layar' },
  '遙控': { en: 'Remote', ja: 'リモコン', ko: '리모컨', th: 'รีโมต', vi: 'Điều khiển', id: 'Remote' },
  '參加名單': { en: 'Participants', ja: '参加者名簿', ko: '참가자 명단', th: 'รายชื่อผู้เข้าร่วม', vi: 'Danh sách', id: 'Peserta' },
  '中獎榜': { en: 'Winners', ja: '当選者一覧', ko: '당첨자 명단', th: 'รายชื่อผู้ถูกรางวัล', vi: 'Trúng thưởng', id: 'Pemenang' },
  '後台': { en: 'Admin', ja: '管理', ko: '관리', th: 'ผู้ดูแลระบบ', vi: 'Quản trị', id: 'Admin' },
  '共': { en: 'Total', ja: '合計', ko: '총', th: 'ทั้งหมด', vi: 'Tổng', id: 'Total' },
  '人': { en: '', ja: '名', ko: '명', th: 'คน', vi: 'người', id: 'orang' },
  '公司': { en: 'Company', ja: '会社', ko: '회사', th: 'บริษัท', vi: 'Công ty', id: 'Perusahaan' },
  '部門': { en: 'Dept', ja: '部署', ko: '부서', th: 'แผนก', vi: 'Phòng ban', id: 'Departemen' },
  '姓名': { en: 'Name', ja: '氏名', ko: '이름', th: 'ชื่อ', vi: 'Họ tên', id: 'Nama' },
  '英文名': { en: 'English', ja: '英語名', ko: '영문명', th: 'ชื่ออังกฤษ', vi: 'Tên tiếng Anh', id: 'Nama Inggris' },
  '狀態': { en: 'Status', ja: '状況', ko: '상태', th: 'สถานะ', vi: 'Trạng thái', id: 'Status' },
  '未中獎': { en: 'Not won', ja: '未当選', ko: '미당첨', th: 'ยังไม่ถูกรางวัล', vi: 'Chưa trúng', id: 'Belum menang' },
  '加碼獎已中': { en: 'Bonus won', ja: 'ボーナス賞当選', ko: '추가상 당첨', th: 'ได้รางวัลพิเศษ', vi: 'Đã trúng giải thêm', id: 'Menang bonus' },
  '正式獎已中': { en: 'Main won', ja: '正式賞当選', ko: '정규상 당첨', th: 'ได้รางวัลหลัก', vi: 'Đã trúng giải chính', id: 'Menang utama' },
  '尚無參加名單': { en: 'No participants', ja: '参加者なし', ko: '참가자 없음', th: 'ยังไม่มีรายชื่อ', vi: 'Chưa có danh sách', id: 'Belum ada peserta' },
  '已產生成果：': { en: 'Drawn: ', ja: '抽選済み：', ko: '추첨 완료: ', th: 'จับแล้ว: ', vi: 'Đã rút: ', id: 'Terundi: ' },
  '位得獎者': { en: 'winner(s)', ja: '名', ko: '명', th: 'คน', vi: 'người', id: 'pemenang' },
  '匯出中獎名單 Excel': { en: 'Export Excel', ja: 'Excel出力', ko: 'Excel 내보내기', th: 'ส่งออก Excel', vi: 'Xuất Excel', id: 'Ekspor Excel' },
  '一般獎得獎名單': { en: 'Regular Winners', ja: '通常賞当選者', ko: '일반상 당첨자', th: 'ผู้ถูกรางวัลทั่วไป', vi: 'Giải thường', id: 'Pemenang Reguler' },
  '現場加碼獎得獎名單': { en: 'Bonus Winners', ja: 'ボーナス賞当選者', ko: '추가상 당첨자', th: 'ผู้ถูกรางวัลพิเศษ', vi: 'Giải加碼', id: 'Pemenang Bonus' },
  '獎項名稱': { en: 'Prize', ja: '賞品', ko: '상품', th: 'รางวัล', vi: 'Giải thưởng', id: 'Hadiah' },
  '中獎時間': { en: 'Time', ja: '時刻', ko: '시간', th: 'เวลา', vi: 'Thời gian', id: 'Waktu' },
  '尚無得獎者': { en: 'No winners yet', ja: '当選者なし', ko: '당첨자 없음', th: 'ยังไม่มีผู้ถูกรางวัล', vi: 'Chưa có người trúng', id: 'Belum ada pemenang' }
}

const lang = ref('zh')
const tr = (key) => {
  if (lang.value === 'zh') return key
  return LANG_MAP[key]?.[lang.value] ?? key
}

const fontScale = ref(1)
const applyFont = () => {
  document.documentElement.style.fontSize = `${fontScale.value * 16}px`
}
const stepFont = (d) => {
  fontScale.value = Math.min(1.4, Math.max(0.85, +(fontScale.value + d * 0.1).toFixed(2)))
  applyFont()
}
const resetFont = () => {
  fontScale.value = 1
  applyFont()
}

const screenZoom = ref(1)
const updateZoom = () => {
  const z = parseFloat(new URLSearchParams(location.search).get('zoom'))
  screenZoom.value = z >= 1 && z <= 3 ? z : 1
}

const roleParam = new URLSearchParams(location.search).get('role') || 'home'
const allTabs = [
  { id: 'tab-home', label: '大廳', icon: 'fa-solid fa-house' },
  { id: 'tab-screen', label: '大螢幕', icon: 'fa-solid fa-desktop' },
  { id: 'tab-remote', label: '遙控', icon: 'fa-solid fa-mobile-screen' },
  { id: 'tab-participants', label: '參加名單', icon: 'fa-solid fa-users' },
  { id: 'tab-winners', label: '中獎榜', icon: 'fa-solid fa-trophy' },
  { id: 'tab-admin', label: '後台', icon: 'fa-solid fa-gears' }
]
const visibleTabs = computed(() => {
  if (roleParam === 'remote') return allTabs.filter(t => ['tab-remote', 'tab-winners'].includes(t.id))
  if (roleParam === 'screen') return allTabs.filter(t => t.id === 'tab-screen')
  if (roleParam === 'winners' || roleParam === 'participants') {
    return allTabs.filter(t => ['tab-participants', 'tab-winners'].includes(t.id))
  }
  return allTabs
})

const currentTab = ref('tab-home')
const unlockedRoles = ref({ admin: false, host: false })
const passwords = ref({ admin: '1234', host: '1234' })

const pwModal = ref({ open: false, title: '', input: '', resolver: null })
const askPassword = (title) => new Promise((resolve) => {
  pwModal.value = { open: true, title, input: '', resolver: resolve }
})
const confirmPw = () => {
  const val = pwModal.value.input.trim()
  const r = pwModal.value.resolver
  pwModal.value.open = false
  if (r) r(val)
}
const cancelPw = () => {
  const r = pwModal.value.resolver
  pwModal.value.open = false
  if (r) r(null)
}

const switchTab = async (tabId) => {
  if (tabId === 'tab-admin' && !unlockedRoles.value.admin) {
    const pw = await askPassword('請輸入管理員密碼（預設 1234）')
    if (pw === null) return
    if (pw !== passwords.value.admin) return notifyToast('管理員密碼錯誤', 'err')
    unlockedRoles.value.admin = true
  }
  if (tabId === 'tab-remote' && !unlockedRoles.value.host) {
    const pw = await askPassword('請輸入主持人密碼（預設 1234）')
    if (pw === null) return
    if (pw !== passwords.value.host && pw !== passwords.value.admin) return notifyToast('主持人密碼錯誤', 'err')
    unlockedRoles.value.host = true
  }
  currentTab.value = tabId
  if (tabId === 'tab-home') renderHostQr()
}

const participants = ref([
  { id: '101', company: '晶呈集團', dept: '資訊部', name: '王小明', english: 'Alex' },
  { id: '102', company: '晶呈集團', dept: '管理部', name: '李美麗', english: 'Mary' },
  { id: '103', company: '晶呈集團', dept: '業務部', name: '張大華', english: 'David' },
  { id: '104', company: '晶呈集團', dept: '製造部', name: '陳雅婷', english: 'Tina' },
  { id: '105', company: '晶呈集團', dept: '研發部', name: '林志豪', english: 'Kevin' }
])

const prizes = ref([
  { id: 'P1', prizeName: '特獎 - 現金 10,000 元', count: 1 },
  { id: 'P2', prizeName: '頭獎 - iPhone', count: 2 },
  { id: 'P3', prizeName: '普獎 - 禮券', count: 3 }
])

const winners = ref([])
const latestWinners = ref([])
const screenSubtitle = ref('等待主持人觸發抽獎...')
const isSpinning = ref(false)
const imgFailed = ref(false)

const settings = ref({
  openingUrl: '',
  closingUrl: '',
  screenMode: 'opening',
  testMode: false
})
const titles = ref({ ...DEF_TITLES })

const activeOverlayImage = computed(() => (
  settings.value.screenMode === 'opening' ? settings.value.openingUrl : settings.value.closingUrl
))

const drawType = ref('NORMAL')
const selectedPrizeId = ref('P1')
const extraTitle = ref('')
const drawCount = ref(1)

const activeWinners = computed(() => winners.value.filter(w => w.status !== '棄權'))
const normalWinners = computed(() => activeWinners.value.filter(w => w.type === '一般獎'))
const extraWinners = computed(() => activeWinners.value.filter(w => w.type === '加碼獎'))

const remainingCount = (p) => Math.max(0, p.count - activeWinners.value.filter(w => w.prizeId === p.id).length)
const selectedPrizeObj = computed(() => prizes.value.find(p => p.id === selectedPrizeId.value))
const selectedPrizeRem = computed(() => (selectedPrizeObj.value ? remainingCount(selectedPrizeObj.value) : 0))
const selectedPrizeTotal = computed(() => (selectedPrizeObj.value ? selectedPrizeObj.value.count : 0))

const remoteWinnersList = computed(() => {
  if (drawType.value === 'EXTRA') return activeWinners.value.filter(w => w.prizeId === 'EXTRA')
  return activeWinners.value.filter(w => w.prizeId === selectedPrizeId.value)
})

const wonStatusMap = computed(() => {
  const map = new Map()
  activeWinners.value.forEach((w) => {
    const s = map.get(w.participantId) || new Set()
    s.add(w.type)
    map.set(w.participantId, s)
  })
  return map
})

const toast = ref({ msg: '', type: 'ok' })
let toastTimer = null
const notifyToast = (msg, type = 'ok') => {
  toast.value = { msg, type }
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toast.value.msg = '' }, 2400)
}

const setScreenMode = (mode) => {
  settings.value.screenMode = mode
  imgFailed.value = false
}

const runDraw = () => {
  if (isSpinning.value) return
  const cat = drawType.value === 'NORMAL' ? '一般獎' : '加碼獎'
  const takenIds = new Set(activeWinners.value.filter(w => w.type === cat).map(w => w.participantId))
  const pool = participants.value.filter(p => !takenIds.has(p.id))
  if (!pool.length) return notifyToast(`所有人均已中過${cat}，沒有剩餘可抽名單`, 'err')

  let title = ''
  let pid = 'EXTRA'
  let maxAllowed = pool.length

  if (drawType.value === 'NORMAL') {
    const p = selectedPrizeObj.value
    if (!p) return notifyToast('請先選擇獎項', 'err')
    const rem = remainingCount(p)
    if (rem <= 0) return notifyToast('該獎項名額已抽完', 'err')
    title = p.prizeName
    pid = p.id
    maxAllowed = Math.min(rem, pool.length)
  } else {
    title = extraTitle.value.trim() || '現場加碼特別獎'
  }

  const n = Math.min(Math.max(1, Number(drawCount.value) || 1), maxAllowed)
  const copy = [...pool]
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[copy[i], copy[j]] = [copy[j], copy[i]]
  }
  const picked = copy.slice(0, n)
  const nowStr = new Date().toLocaleTimeString('zh-TW', { hour12: false })
  const newRows = picked.map(p => ({
    participantId: p.id,
    prizeId: pid,
    prizeName: title,
    type: cat,
    company: p.company,
    dept: p.dept,
    name: p.name,
    english: p.english,
    time: nowStr,
    status: '有效'
  }))

  winners.value.unshift(...newRows)
  settings.value.screenMode = 'draw'
  currentTab.value = 'tab-screen'
  screenSubtitle.value = `正在抽出：${title}`
  isSpinning.value = true

  setTimeout(() => {
    latestWinners.value = newRows
    isSpinning.value = false
    notifyToast(`已抽出 ${newRows.length} 位得獎者`)
    if (window.confetti) {
      window.confetti({ particleCount: 140, spread: 80, origin: { y: 0.6 }, colors: ['#2150a8', '#ffffff', '#7fd8ff', '#5f737b'] })
    }
  }, 1200)
}

const forfeitWinner = (idx) => {
  const target = winners.value[idx]
  if (!target || target.status === '棄權') return
  target.status = '棄權'

  const cat = target.type
  const takenIds = new Set(activeWinners.value.filter(w => w.type === cat).map(w => w.participantId))
  const pool = participants.value.filter(p => !takenIds.has(p.id))
  if (!pool.length) return notifyToast('已標記棄權，但無可補位名單', 'err')

  const refill = pool[Math.floor(Math.random() * pool.length)]
  winners.value.unshift({
    participantId: refill.id,
    prizeId: target.prizeId,
    prizeName: target.prizeName,
    type: target.type,
    company: refill.company,
    dept: refill.dept,
    name: refill.name,
    english: refill.english,
    time: new Date().toLocaleTimeString('zh-TW', { hour12: false }),
    status: '有效'
  })
  notifyToast(`已棄權並補抽：${refill.name}`)
}

const pendingFiles = ref({ participants: null, prizes: null })
const onFileChange = (e, kind) => {
  pendingFiles.value[kind] = e.target.files?.[0] || null
}
const importExcel = (kind) => {
  const file = pendingFiles.value[kind]
  if (!file || !window.XLSX) return notifyToast('請先選擇 Excel 檔案', 'err')
  const reader = new FileReader()
  reader.onload = (ev) => {
    const wb = window.XLSX.read(new Uint8Array(ev.target.result), { type: 'array' })
    const rows = window.XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]])
    if (kind === 'participants') {
      participants.value = rows.map((r, i) => ({
        id: String(r.ID ?? i + 1),
        company: String(r.公司 ?? '晶呈集團'),
        dept: String(r.部門 ?? '一般'),
        name: String(r.姓名 ?? '未命名'),
        english: String(r.英文 ?? '')
      }))
      notifyToast(`已匯入 ${participants.value.length} 筆同仁名單`)
    } else {
      prizes.value = rows.map((r, i) => ({
        id: String(r.ID ?? `P${i + 1}`),
        prizeName: String(r.獎項名稱 ?? '特別獎'),
        count: Number(r.數量) || 1
      }))
      if (prizes.value[0]) selectedPrizeId.value = prizes.value[0].id
      notifyToast(`已匯入 ${prizes.value.length} 筆獎項設定`)
    }
  }
  reader.readAsArrayBuffer(file)
}

const downloadTemplate = (kind) => {
  if (!window.XLSX) return
  const isP = kind === 'participants'
  const data = isP
    ? [['ID', '公司', '部門', '姓名', '英文'], ['101', '晶呈集團', '資訊部', '王小明', 'Alex'], ['102', '晶呈集團', '管理部', '李美麗', 'Mary']]
    : [['ID', '獎項名稱', '數量'], ['P1', '特獎 - 10萬現金', 1], ['P2', '頭獎 - iPhone', 2]]
  const wb = window.XLSX.utils.book_new()
  window.XLSX.utils.book_append_sheet(wb, window.XLSX.utils.aoa_to_sheet(data), isP ? '參加人員' : '獎項')
  window.XLSX.writeFile(wb, isP ? '參加人員名單範本.xlsx' : '獎項設定範本.xlsx')
}

const exportWinnersExcel = () => {
  if (!window.XLSX || !activeWinners.value.length) return notifyToast('目前尚無中獎紀錄', 'err')
  const wb = window.XLSX.utils.book_new()
  ;['一般獎', '加碼獎'].forEach((cat) => {
    const list = activeWinners.value.filter(w => w.type === cat)
    if (!list.length) return
    const rows = [['獎項名稱', '公司', '部門', '姓名', '英文', '時間'], ...list.map(w => [w.prizeName, w.company, w.dept, w.name, w.english, w.time])]
    window.XLSX.utils.book_append_sheet(wb, window.XLSX.utils.aoa_to_sheet(rows), cat)
  })
  window.XLSX.writeFile(wb, settings.value.testMode ? '測試中獎名單.xlsx' : '2026尾牙中獎名單.xlsx')
}

const resetModal = ref({ open: false, text: '' })
const openResetModal = () => {
  resetModal.value = { open: true, text: '' }
}
const executeReset = () => {
  if (resetModal.value.text.trim() !== '清空') return
  winners.value = []
  latestWinners.value = []
  screenSubtitle.value = '等待主持人觸發抽獎...'
  settings.value.screenMode = 'opening'
  resetModal.value.open = false
  notifyToast('已清空目前系統中獎與畫面狀態')
}

const toggleFullscreen = () => {
  if (!document.fullscreenElement && document.documentElement.requestFullscreen) {
    document.documentElement.requestFullscreen().catch(() => {})
  }
}

const hostQrRef = ref(null)
const renderHostQr = () => {
  nextTick(() => {
    const el = hostQrRef.value
    if (!el || typeof window.QRCode === 'undefined') return
    el.innerHTML = ''
    const url = `${location.origin}${location.pathname}?role=remote`
    new window.QRCode(el, { text: url, width: 180, height: 180 })
  })
}

watch(currentTab, (val) => {
  if (val === 'tab-home') renderHostQr()
})

onMounted(() => {
  updateZoom()
  window.addEventListener('resize', updateZoom)
  if (roleParam === 'screen') currentTab.value = 'tab-screen'
  else if (roleParam === 'winners') currentTab.value = 'tab-winners'
  else if (roleParam === 'participants') currentTab.value = 'tab-participants'
  else if (roleParam === 'remote') switchTab('tab-remote')
  else if (roleParam === 'admin') switchTab('tab-admin')
  else renderHostQr()
})

onUnmounted(() => {
  window.removeEventListener('resize', updateZoom)
})
</script>

<style scoped>
.zelda-body {
  background:
    radial-gradient(ellipse at 50% -10%, rgba(95, 134, 184, 0.28), transparent 55%),
    radial-gradient(ellipse at 50% 110%, rgba(33, 80, 168, 0.22), transparent 50%),
    #08111f;
  color: #eef3fa;
}
.zelda-header {
  background: linear-gradient(180deg, #08111f, #0e1c33);
  border-bottom: 3px solid #8fb0d8;
}
.zelda-panel {
  background: linear-gradient(180deg, rgba(17, 32, 56, 0.96), rgba(9, 18, 33, 0.96));
  border: 1px solid rgba(143, 176, 216, 0.45);
  border-top: 3px solid #8fb0d8;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
}
.zelda-hover:hover {
  border-color: #7fd8ff;
  border-top-color: #7fd8ff;
  box-shadow: 0 0 22px rgba(127, 216, 255, 0.3);
  transform: translateY(-2px);
}
.zelda-title {
  background: linear-gradient(180deg, #ffffff 0%, #bcd2ef 55%, #5f86b8 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
.home-underline::after {
  content: "▲";
  display: block;
  width: 220px;
  margin: 0.9rem auto 0;
  height: 16px;
  line-height: 16px;
  font-size: 0.9rem;
  -webkit-text-fill-color: #8fb0d8;
  background: linear-gradient(90deg, transparent, #8fb0d8 30%, #8fb0d8 70%, transparent) center/100% 2px no-repeat;
}
.zelda-draw-btn {
  background: linear-gradient(180deg, #6f95bd 0%, #2f64b8 50%, #1f4fa8 100%);
  color: #fff;
  border: 2px solid #cfe2f8;
  box-shadow: 0 0 24px rgba(63, 120, 214, 0.5);
}
.zelda-draw-btn:hover:not(:disabled) {
  background: linear-gradient(180deg, #e2f6ff, #7fd8ff);
  color: #06223a;
}
.winner-card {
  background: linear-gradient(160deg, #f7faff, #d3e0ef);
  color: #0f2a4d;
  border: 2px solid #5f86b8;
  position: relative;
}
.winner-card::before {
  content: "▲";
  position: absolute;
  top: -15px;
  left: 50%;
  transform: translateX(-50%);
  color: #8fb0d8;
  background: #08111f;
  padding: 0 0.35rem;
  font-size: 0.9rem;
}
</style>
