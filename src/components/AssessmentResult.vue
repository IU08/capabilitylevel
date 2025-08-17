<template>
  <section class="ram">
    <div class="top-grid">
      <!-- Scope kiri -->
      <aside class="scope-card">
        <h3 class="scope__title">Assessment Scope</h3>

        <div class="scope__list" style="margin-top: 10px;">
          <div class="scope__item">
            <span class="label">Framework</span>
            <div class="value">{{ scope.framework }}</div>
          </div>

          <div class="scope__item">
            <span class="label">Assessment Period</span>
            <div class="value">{{ scope.period }}</div>
          </div>

          <div class="scope__item">
            <span class="label">Tools</span>
            <div class="value">{{ scope.tools }}</div>
          </div>

          <div class="scope__item">
            <span class="label">Objectives Terpilih</span>

            <!-- Satu baris: ID | BAR | SKOR -->
            <div class="sel-list">
              <div class="sel-row" v-for="o in scope.selectedObjectives" :key="o.id">
                <div class="sel-id">{{ o.id }}</div>

                <div class="meter meter--diverge">
                  <div class="zero"></div>
                  <div class="half left">
                    <div class="fill" :style="{ width: negPct(o.score) }"></div>
                  </div>
                  <div class="half right">
                    <div class="fill" :style="{ width: posPct(o.score) }"></div>
                  </div>
                </div>

                <div class="sel-score" :class="{ pos: o.score > 0, neg: o.score < 0 }">
                  {{ o.score }}
                </div>
              </div>

              <div class="hint">Total: {{ scope.selected }} dari {{ scope.total }}</div>
            </div>
          </div>
        </div>
      </aside>

      <!-- Radar kanan -->
      <div class="top-grid__radar">
        <header class="ram__header">
          <h2>Radar Chart</h2>
        </header>
        <div class="radar">
          <canvas ref="radarEl"></canvas>
        </div>
      </div>
    </div>

    <!-- ===== List cards ===== -->
    <header class="ram__header" style="margin-top:14px">
      <h2>Capability Assessment</h2>
    </header>

    <div class="ram__list">
      <article v-for="(item, idx) in items" :key="idx" class="card">
        <div class="card__row card__row--top">
          <div class="card__title">
            <span class="pill pill--primary">{{ item.objectiveId }}</span>
            <h3 class="title">{{ item.objectiveName }}</h3>
          </div>

          <div class="card__meta">
            <span class="badge" :class="levelColor(item.capabilityLevel)">
              Level {{ item.capabilityLevel }}
            </span>
          </div>
        </div>

        <div class="grid">
          <div class="grid__col">
            <span class="label">Current Level</span>
            <div class="value value--lg">Level {{ item.capabilityLevel }}</div>
            <div class="hint">0 (Incomplete) – 5 (Optimizing)</div>
          </div>

          <div class="grid__col">
            <span class="label">Target Level</span>
            <div class="value">Level {{ item.targetLevel }}</div>
            <div class="hint">Gap: {{ gap(item) >= 0 ? '+' : '' }}{{ gap(item) }}</div>
          </div>

          <div class="grid__col">
            <span class="label">Rating Scale</span>
            <div class="value">{{ formatPercent(item.ratingScale) }}</div>
            <div class="bar">
              <div class="bar__fill" :style="{ width: pct(item.ratingScale) }"></div>
            </div>
          </div>
        </div>

        <footer class="card__footer">
          <button type="button" class="btn btn--secondary" @click="toggleDetails(idx, item)">
            {{ isOpen(idx) ? 'Tutup' : 'Lihat Detail' }}
          </button>
        </footer>

        <transition name="fade">
          <div v-if="isOpen(idx)" class="detail">
            <div class="detail__row">
              <div class="detail__col">
                <div class="detail__label">Level Saat ini</div>
                <div class="detail__value">{{ levelLabel(item.capabilityLevel) }}</div>
                <p class="detail__hint">Level {{ item.capabilityLevel }} berarti {{ levelExplain(item.capabilityLevel) }}.</p>
              </div>

              <div class="detail__col">
                <div class="detail__label">Level yang Diharapkan</div>
                <div class="detail__value">{{ levelLabel(item.targetLevel) }}</div>
                <p class="detail__hint">Level {{ item.targetLevel }} berarti {{ levelExplain(item.targetLevel) }}.</p>
              </div>
            </div>

            <div class="next">
              <div class="next__title">Rekomendasi perbaikan</div>
              <ul>
                <li v-for="(rec, i) in nextSteps(item)" :key="i">{{ rec }}</li>
              </ul>
            </div>
          </div>
        </transition>
      </article>
    </div>
  </section>
</template>

<script setup>
import { toRefs, ref, reactive, onMounted, onBeforeUnmount, watch } from 'vue'
import { Chart, RadarController, RadialLinearScale, PointElement, LineElement, Filler, Tooltip, Legend } from 'chart.js'
Chart.register(RadarController, RadialLinearScale, PointElement, LineElement, Filler, Tooltip, Legend)

/** Props */
const props = defineProps({
  items: {
    type: Array,
    default: () => ([
      { objectiveId: 'APO11', objectiveName: 'Managed Quality', capabilityLevel: 1, targetLevel: 3, ratingScale: 0.25 },
      { objectiveId: 'BAI05', objectiveName: 'Managed Organizational Change', capabilityLevel: 1, targetLevel: 3, ratingScale: 0.80 },
      { objectiveId: 'MEA03', objectiveName: 'Managed Compliance With External Requirements', capabilityLevel: 1, targetLevel: 4, ratingScale: 0.43 },
    ]),
  },
  scope: {
    type: Object,
    default: () => ({
      framework: 'COBIT 2019',
      period: '2025',
      tools: 'Goals Cascade + Design Toolkit',
      selected: 3,
      total: 40,
      selectedObjectives: [
        { id: 'APO11', score: 65 },
        { id: 'BAI05', score: 65 },
        { id: 'MEA03', score: 90 },
      ],
    }),
  },
})
const { items, scope } = toRefs(props)

/** Expand/collapse */
const openMap = reactive({})
function isOpen(idx){ return !!openMap[idx] }
function toggleDetails(idx){ openMap[idx] = !openMap[idx] }

const defaultRecs = {
  APO11: [
    'Pilih dan adopsi suatu kerangka kerja IT control.',
    'Buat dokumen Sistem Manajemen Mutu (SMM) khusus untuk TI.',
    'Fasilitasi sebuah platform terpusat, seperti knowledge management system untuk mendokumentasikan dan membagikan lessons learned.',
    'Buat jadwal rutin untuk meninjau kinerja mutu TI, terutama pada layanan yang kritis, serta pertimbangkan hasil survei ketidakpuasan pengguna dan kebutuhan dari para stakeholder.',
  ],
  BAI05: [
    'Rencanakan analisis dampak perubahan terhadap proses bisnis, peran, sistem, dan kesiapan organisasi sebelum melakukan perubahan.',
    'Rencanakan komunikasi perubahan secara rutin dan gunakan saluran resmi seperti email atau pengumuman di situs web internal.',
    'Kembangkan visi dan tujuan bersama yang selaras dengan tujuan organisasi untuk dijadikan arah utama perubahan, lalu identifikasi quick wins beserta penyelesaiannya.',
  ],
  MEA03: [
    'Kembangkan sebuah database atau dokumen terpusat yang berisi daftar semua peraturan eksternal yang relevan; susun beserta konsekuensi dari ketidakpatuhannya dan perbarui secara berkala.',
    'Tinjau kebijakan dan prosedur TI minimal setahun sekali agar tetap selaras dengan perubahan regulasi.',
    'Buat rencana komunikasi resmi untuk menyosialisasikan perubahan regulasi terhadap karyawan/unit yang relevan.',
    'Bentuk tim audit internal TI atau maksimalkan fungsi Satuan Pengendali Internal (SPI) untuk melakukan evaluasi kepatuhan rutin terhadap standar hukum yang berlaku.',
  ],
}

/** Radar chart */
const radarEl = ref(null)
const radarChart = ref(null)
function buildRadarData(){
  const labels = items.value.map(i => i.objectiveId)
  const current = items.value.map(i => Number(i.capabilityLevel || 0))
  const target = items.value.map(i => Number(i.targetLevel || 0))
  return { labels, current, target }
}
function renderRadar(){
  const { labels, current, target } = buildRadarData()
  radarChart.value = new Chart(radarEl.value.getContext('2d'), {
    type: 'radar',
    data: {
      labels,
      datasets: [
        { label: 'Current', data: current, backgroundColor:'rgba(37,99,235,.18)', borderColor:'rgba(37,99,235,.8)', pointBackgroundColor:'rgba(37,99,235,1)', pointRadius:3, fill:true },
        { label: 'Target',  data: target,  backgroundColor:'rgba(16,185,129,.18)', borderColor:'rgba(16,185,129,.8)', pointBackgroundColor:'rgba(16,185,129,1)', pointRadius:3, fill:true },
      ],
    },
    options: {
      responsive:true, maintainAspectRatio:false,
      plugins:{ legend:{ position:'top' }, tooltip:{ enabled:true } },
      scales:{ r:{ beginAtZero:true, min:0, max:5, ticks:{ stepSize:1 } } }
    }
  })
}
function updateRadar(){
  if(!radarChart.value) return
  const { labels, current, target } = buildRadarData()
  radarChart.value.data.labels = labels
  radarChart.value.data.datasets[0].data = current
  radarChart.value.data.datasets[1].data = target
  radarChart.value.update()
}
onMounted(renderRadar)
onBeforeUnmount(()=>{ radarChart.value?.destroy() })
watch(items, updateRadar, { deep:true })

/** Helpers */
function pct(x){ const v=Math.max(0,Math.min(1,Number(x||0))); return `${(v*100).toFixed(0)}%` }
function formatPercent(x){ const v=Math.max(0,Math.min(1,Number(x||0))); return `${(v*100).toFixed(0)}%` }
function levelColor(level){ const l=Number(level||0); if(l>=4)return'badge--high'; if(l>=2)return'badge--med'; return'badge--low' }
function levelLabel(level){ const map={0:'Incomplete',1:'Performed',2:'Managed',3:'Established',4:'Predictable',5:'Optimizing'}; return map[level] ?? `Level ${level}` }
function levelExplain(level){
  const txt={0:'aktivitas belum konsisten dijalankan',1:'aktivitas dasar dilakukan tapi belum terkelola',2:'proses dikelola & dipantau secara konsisten',3:'proses terdokumentasi & terstandardisasi',4:'kinerja proses terukur secara kuantitatif',5:'perbaikan berkelanjutan dilakukan secara sistematis'}
  return txt[level] ?? 'sesuai definisi COBIT 2019'
}
function gap(item){ return Number(item.targetLevel||0) - Number(item.capabilityLevel||0) }


function nextSteps(item){
  return defaultRecs[item.objectiveId] || ['Belum ada rekomendasi spesifik untuk objective ini.']
}

/* Diverging bar helpers: -100..+100 -> 0..100% pada masing-masing sisi */
function posPct(v){ const s = Math.max(0, Math.min(100, Number(v||0))); return `${s}%` }
function negPct(v){ const s = Math.max(0, Math.min(100, -Number(v||0))); return `${s}%` }
</script>

<style scoped>
:root{ --bg:#fff; --card:#fff; --ink:#111827; --muted:#6b7280; --line:#e5e7eb; --bar:#f3f4f6; --panel-h:320px; }

*{ box-sizing:border-box; } section{ color:var(--ink); }
.ram{ padding:20px; display:grid; gap:18px; background:var(--bg); border-radius:16px; border:1px solid var(--line); }

/* ===== layout: scope kiri, radar kanan ===== */
.top-grid{ display:grid; grid-template-columns:1fr 1.6fr; gap:16px; }
@media (max-width:900px){ .top-grid{ grid-template-columns:1fr; } }

/* Scope (kiri) */
.scope-card{
  height:var(--panel-h);
  display:flex; flex-direction:column; overflow:auto;
  background:var(--card); border:1px solid var(--line); border-radius:12px;
  padding:14px; box-shadow:0 6px 16px rgba(0,0,0,.06);
}
.scope__title{ margin:0 0 4px; font-size:23px; font-weight:700; }
.scope__list{ display:flex; flex-direction:column; gap:16px; }
.scope__item .label{ display:block; color:var(--muted); font-size:12px; margin-bottom:6px; }
.scope__item .value{ font-weight:700; font-size:16px; }

/* List objective terpilih: satu baris */
.sel-list{ display:grid; gap:10px; }
.sel-row{
  display:grid;
  grid-template-columns: 72px 1fr 48px; /* ID | BAR | SKOR */
  align-items:center; gap:12px;
}
.sel-id{ font-weight:700; white-space:nowrap; }
.sel-score{ text-align:right; font-weight:700; }
.sel-score.pos{ color:#16a34a; }
.sel-score.neg{ color:#dc2626; }

/* Diverging meter (-100..+100) */
.meter--diverge{ position:relative; display:flex; align-items:center; height:12px; }
.meter--diverge .zero{
  position:absolute; left:50%; top:-3px; bottom:-3px; width:2px; background:#d1d5db; border-radius:2px;
}
.meter--diverge .half{
  position:relative; width:50%; height:8px; background:var(--bar); border:1px solid var(--line);
}
.meter--diverge .half.left{ border-right:none; border-top-left-radius:999px; border-bottom-left-radius:999px; }
.meter--diverge .half.right{ border-left:none;  border-top-right-radius:999px; border-bottom-right-radius:999px; }
.meter--diverge .half .fill{ position:absolute; top:0; bottom:0; width:0; }
.meter--diverge .half.left .fill{ right:0; background:linear-gradient(90deg,#fecaca,#ef4444); }
.meter--diverge .half.right .fill{ left:0;  background:linear-gradient(90deg,#bbf7d0,#16a34a); }

/* Radar (kanan) */
.radar{
  position:relative; height:var(--panel-h);
  border:1px solid var(--line); border-radius:12px;
  padding:12px; background:var(--card); box-shadow:0 6px 16px rgba(0,0,0,.06);
}

/* Header reuse */
.ram__header h2{ font-size:23px; margin:0 0 6px; }
.ram__header p{ margin:0; color:var(--muted); font-size:14px; }

/* Cards */
.ram__list{ display:grid; gap:14px; }
.card{ background:var(--card); border:1px solid var(--line); border-radius:14px; padding:16px; box-shadow:0 6px 16px rgba(0,0,0,0.06); }
.card__row--top{ display:flex; align-items:flex-start; justify-content:space-between; gap:8px; margin-bottom:10px; }
.card__title{ display:flex; gap:10px; align-items:center; flex-wrap:wrap; }
.title{ font-size:16px; margin:0; font-weight:700; }
.pill{ display:inline-flex; align-items:center; height:24px; padding:0 10px; font-size:12px; border-radius:999px; border:1px solid var(--line); background:#eef2ff; color:#1e3a8a; white-space:nowrap; }
.card__meta{ display:flex; align-items:center; gap:8px; }
.badge{ padding:6px 10px; border-radius:10px; font-size:12px; font-weight:700; border:1px solid transparent; }
.badge--high{ background:#dcfce7; color:#166534; border-color:#bbf7d0; }
.badge--med{  background:#fef9c3; color:#92400e; border-color:#fde68a; }
.badge--low{  background:#fee2e2; color:#991b1b; border-color:#fecaca; }

/* Grid dalam card */
.grid{ display:grid; grid-template-columns:repeat(12,1fr); gap:14px; margin-top:6px; }
.grid__col{ grid-column:span 3; min-width:0; }
@media (max-width:900px){ .grid__col{ grid-column:span 6; } }
@media (max-width:620px){ .grid__col{ grid-column:span 12; } }
.label{ display:block; color:var(--muted); font-size:12px; margin-bottom:6px; }
.value{ font-weight:700; font-size:16px; }
.value--lg{ font-size:18px; }
.hint{ margin-top:4px; color:var(--muted); font-size:12px; }

/* Progress bar di kartu */
.bar{ position:relative; height:8px; border-radius:999px; background:var(--bar); border:1px solid var(--line); margin-top:10px; overflow:hidden; }
.bar__fill{ position:absolute; left:0; top:0; bottom:0; width:0%; background:linear-gradient(90deg,#93c5fd,#2563eb); border-right:1px solid rgba(0,0,0,.06); border-radius:999px; transition:width .35s ease; }

/* Footer & detail */
.card__footer{ display:flex; justify-content:flex-end; margin-top:16px; }
.btn{ height:34px; padding:0 12px; border-radius:10px; border:1px solid var(--line); color:#111827; background:#f9fafb; cursor:pointer; }
.btn:hover{ background:#eef2f7; }
.btn--secondary{ border-color:var(--line); }

.detail{ margin-top:14px; padding-top:14px; border-top:1px dashed var(--line); }
.detail__row{ display:grid; grid-template-columns:repeat(12,1fr); gap:14px; }
.detail__col{ grid-column:span 6; }
@media (max-width:620px){ .detail__col{ grid-column:span 12; } }
.detail__label{ font-size:12px; color:var(--muted); }
.detail__value{ font-size:16px; font-weight:700; margin-top:4px; }
.detail__hint{ margin:6px 0 0; color:var(--muted); font-size:13px; }
.next{ margin-top:12px; }
.next__title{ font-weight:700; margin-bottom:6px; }
.next ul{ margin:0; padding-left:18px; line-height:1.6; }

/* Transition */
.fade-enter-active,.fade-leave-active{ transition:opacity .2s ease; }
.fade-enter-from,.fade-leave-to{ opacity:0; }
</style>
