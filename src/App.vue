<template>
  <div class="min-h-screen flex flex-col justify-between zelda-body">
    <header class="sticky top-0 z-40 zelda-header px-4 py-3">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-4">
        <div class="flex items-center space-x-3 cursor-pointer" @click="switchTab('tab-home')">
          <div class="w-10 h-10 bg-[#eef3f9] text-[#0f2a4d] border-2 border-[#7fd8ff] flex items-center justify-center font-black text-xl">
            ▲
          </div>
          <div>
            <h1 class="text-lg font-black tracking-wider zelda-title">{{ titles.site || DEF_TITLES.site }}</h1>
            <div class="flex items-center space-x-2 text-xs text-[#9fb0bd]">
              <span
                :class="apiConnected ? 'bg-emerald-500/20 text-[#8fd6c8] border-emerald-400/50' : 'bg-[#5f86b8]/25 text-[#dbe8f7] border-[#8fb0d8]/50'"
                class="px-2 py-0.5 font-bold border"
              >
                <i :class="apiConnected ? 'fa-solid fa-cloud-check' : 'fa-solid fa-triangle-exclamation'"></i>
                {{ apiConnected ? '已連上後端同步' : '尚未連上後端（離線/假資料）' }}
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
