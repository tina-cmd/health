<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import { useRouter } from 'vue-router'
import { supabase } from '@/utils/supabase'
import { Pie, Bar } from 'vue-chartjs'
import { Chart as ChartJS, ArcElement, Tooltip, Legend, CategoryScale, LinearScale, BarElement } from 'chart.js'

ChartJS.register(ArcElement, Tooltip, Legend, CategoryScale, LinearScale, BarElement)

const router = useRouter()

const userRole = ref(null)
const userName = ref('')
const userBarangay = ref('')
const dashboardTitle = computed(() => {
  const barangayText = userBarangay.value || ''
  const roleText = userRole.value || 'Dashboard'
  if (!barangayText) return `${roleText} Dashboard`
  if (roleText === 'Admin' || roleText === 'Barangay Health Committee') {
    return `${barangayText} — Committee on Health Dashboard`
  }
  return `${barangayText} — ${roleText} Dashboard`
})
const loading = ref(true)

// Year filter — dynamic, defaults to current year
const currentSystemYear = new Date().getFullYear()
const selectedYear = ref(currentSystemYear)
const availableYears = computed(() => {
  const years = []
  for (let y = 2024; y <= currentSystemYear + 1; y++) years.push(y)
  return years
})

const stats = ref({
  households: 0,
  population: 0,
  maleCount: 0,
  femaleCount: 0,
})

const ageDistribution = ref({})
const populationByPurok = ref({})

// Report-style summary text
const reportSummary = ref('')

const chartPalette = {
  primary: '#0E7490',
  secondary: '#14B8A6',
  accent: '#F59E0B',
  ember: '#F97316',
  violet: '#7C3AED',
  sky: '#2563EB',
  slate: '#475569',
}

const pieOptions = {
  responsive: true,
  maintainAspectRatio: false,
  animation: {
    duration: 900,
    easing: 'easeOutQuart',
  },
  interaction: {
    mode: 'nearest',
    intersect: true,
  },
  plugins: {
    legend: {
      position: 'bottom',
      labels: {
        usePointStyle: true,
        pointStyle: 'circle',
        boxWidth: 10,
        boxHeight: 10,
        padding: 16,
        color: '#1f2937',
        font: { size: 11, weight: '600' },
      },
    },
    tooltip: {
      backgroundColor: 'rgba(15, 23, 42, 0.92)',
      borderColor: 'rgba(255, 255, 255, 0.12)',
      borderWidth: 1,
      padding: 10,
      cornerRadius: 10,
      displayColors: true,
      titleColor: '#f8fafc',
      bodyColor: '#e2e8f0',
      caretPadding: 8,
      callbacks: {
        label(context) {
          const value = Number(context.parsed || 0)
          const total = context.dataset.data.reduce((sum, curr) => sum + Number(curr || 0), 0)
          const percent = total ? ((value / total) * 100).toFixed(1) : '0.0'
          return `${context.label}: ${value.toLocaleString()} (${percent}%)`
        },
      },
    },
  },
}

const barOptions = {
  responsive: true,
  maintainAspectRatio: false,
  animation: {
    duration: 900,
    easing: 'easeOutQuart',
  },
  interaction: {
    mode: 'index',
    intersect: false,
  },
  plugins: {
    legend: { display: false },
    tooltip: {
      backgroundColor: 'rgba(15, 23, 42, 0.92)',
      borderColor: 'rgba(255, 255, 255, 0.12)',
      borderWidth: 1,
      padding: 10,
      cornerRadius: 10,
      titleColor: '#f8fafc',
      bodyColor: '#e2e8f0',
    },
  },
  scales: {
    x: {
      grid: { display: false },
      ticks: { color: '#475569', font: { size: 11, weight: '600' } },
    },
    y: {
      beginAtZero: true,
      ticks: { stepSize: 1, color: '#64748b', font: { size: 11 } },
      grid: { color: 'rgba(71, 85, 105, 0.12)', drawBorder: false },
    },
  },
}

const genderChartData = computed(() => ({
  labels: ['Male', 'Female'],
  datasets: [{
    data: [stats.value.maleCount, stats.value.femaleCount],
    backgroundColor: [chartPalette.sky, '#DC2626'],
    hoverBackgroundColor: ['#3B82F6', '#EF4444'],
    borderColor: '#ffffff',
    borderWidth: 3,
    hoverBorderWidth: 4,
    hoverOffset: 14,
    spacing: 2,
    borderRadius: 4,
  }]
}))

let barangay = ''

async function loadDashboardData() {
  loading.value = true
  const year = selectedYear.value
  const yearStart = `${year}-01-01`
  const yearEnd = `${year}-12-31`

  try {
    const [hhRes, membersRes] = await Promise.all([
      supabase.from('household_heads').select('*').eq('barangay', barangay).lte('created_at', yearEnd + 'T23:59:59').eq('is_archived', false),
      supabase.from('household_members').select('sex, age, age_group, created_at').eq('barangay', barangay).lte('created_at', yearEnd + 'T23:59:59'),
    ])

    const heads = hhRes.data || []
    const members = membersRes.data || []

    const totalPop = heads.reduce((s, h) => s + (h.population || 0), 0)
    const totalMale = heads.reduce((s, h) => s + (h.male_count || 0), 0)
    const totalFemale = heads.reduce((s, h) => s + (h.female_count || 0), 0)

    stats.value = {
      households: heads.length,
      population: totalPop,
      maleCount: totalMale,
      femaleCount: totalFemale,
    }

    // Age distribution
    const ageGroups = { '0-4': 0, '5-9': 0, '10-14': 0, '15-19': 0, '20-39': 0, '40-59': 0, '60+': 0 }
    members.forEach(m => {
      const a = m.age || 0
      if (a <= 4) ageGroups['0-4']++
      else if (a <= 9) ageGroups['5-9']++
      else if (a <= 14) ageGroups['10-14']++
      else if (a <= 19) ageGroups['15-19']++
      else if (a <= 39) ageGroups['20-39']++
      else if (a <= 59) ageGroups['40-59']++
      else ageGroups['60+']++
    })
    ageDistribution.value = {
      labels: Object.keys(ageGroups),
      datasets: [{
        data: Object.values(ageGroups),
        backgroundColor: [
          chartPalette.primary,
          chartPalette.secondary,
          chartPalette.sky,
          chartPalette.violet,
          chartPalette.accent,
          chartPalette.ember,
          chartPalette.slate,
        ],
        hoverBackgroundColor: ['#0891B2', '#2DD4BF', '#3B82F6', '#8B5CF6', '#FBBF24', '#FB923C', '#64748B'],
        borderColor: '#ffffff',
        borderWidth: 3,
        hoverBorderWidth: 4,
        hoverOffset: 12,
        spacing: 2,
        borderRadius: 4,
      }]
    }

    // Population by Purok
    const purokMap = {}
    heads.forEach(h => {
      const p = h.purok || 'Unknown'
      purokMap[p] = (purokMap[p] || 0) + (h.population || 0)
    })
    const purokLabels = Object.keys(purokMap).sort()
    populationByPurok.value = {
      labels: purokLabels,
      datasets: [{
        label: 'Population',
        data: purokLabels.map(l => purokMap[l]),
        backgroundColor: 'rgba(23, 107, 95, 0.85)',
        hoverBackgroundColor: '#F3B12B',
        borderColor: 'rgba(23, 107, 95, 1)',
        borderWidth: 1,
        borderRadius: 10,
        borderSkipped: false,
        barThickness: 52,
        maxBarThickness: 72,
        categoryPercentage: 1,
        barPercentage: 1,
        minBarLength: 6,
      }]
    }

    // Build report-style summary
    reportSummary.value = `As of ${year}, Barangay ${barangay} has a total population of ${totalPop.toLocaleString()} individuals across ${heads.length.toLocaleString()} households. ` +
      `The population is composed of ${totalMale.toLocaleString()} males and ${totalFemale.toLocaleString()} females. ` +
      (purokLabels.length > 0 ? `The population is distributed across ${purokLabels.length} purok(s): ${purokLabels.join(', ')}.` : '')

  } catch (err) {
    console.error('Dashboard data error:', err)
  } finally {
    loading.value = false
  }
}

watch(selectedYear, () => loadDashboardData())

onMounted(async () => {
  const { data: { user } } = await supabase.auth.getUser()
  userRole.value = user?.user_metadata?.role || null
  userName.value = user?.user_metadata?.full_name || 'User'
  userBarangay.value = user?.user_metadata?.barangay || ''
  barangay = userBarangay.value
  await loadDashboardData()
})

const showAbout = ref(false)

function openMembersDirectory(sex = '') {
  const query = { tab: 'directory' }
  if (sex) query.sex = sex
  router.push({ name: 'householdprofiling', query })
}

function openHouseholdHeadRecords() {
  router.push({ name: 'hhpsrecords' })
}
</script>

<template>
    <div class="home-page">
      <!-- Page Header -->
      <div class="hs-page-header">
        <div class="home-header-row">
          <div>
            <h1>Welcome, {{ userName }}</h1>
            <p>{{ dashboardTitle }}</p>
            <p class="hs-module-desc">Overview of barangay health statistics and population data.</p>
          </div>
          <div class="year-filter">
            <label class="hs-label">As of</label>
            <select v-model="selectedYear" class="hs-input year-select">
              <option v-for="y in availableYears" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Loading state -->
      <template v-if="loading">
        <div class="hs-stats-grid">
          <div v-for="n in 4" :key="n" class="hs-stat-card"><div class="hs-skeleton lg" style="height:80px;"></div></div>
        </div>
      </template>

      <template v-else>
        <!-- Year Indicator -->
        <div class="year-indicator">
          <span class="mdi mdi-calendar-outline"></span> As of {{ selectedYear }}
        </div>

        <!-- Primary Stat Cards — 4 core metrics -->
        <div class="hs-stats-grid">
          <button type="button" class="hs-stat-card hs-stat-card-action" @click="openMembersDirectory()">
            <div class="hs-stat-icon hs-stat-icon-info"><span class="mdi mdi-account-multiple"></span></div>
            <div class="hs-stat-info">
              <div class="hs-stat-label">Total Population</div>
              <div class="hs-stat-value">{{ stats.population.toLocaleString() }}</div>
            </div>
          </button>
          <button type="button" class="hs-stat-card hs-stat-card-action" @click="openHouseholdHeadRecords">
            <div class="hs-stat-icon hs-stat-icon-primary"><span class="mdi mdi-home-group"></span></div>
            <div class="hs-stat-info">
              <div class="hs-stat-label">Total Households</div>
              <div class="hs-stat-value">{{ stats.households.toLocaleString() }}</div>
            </div>
          </button>
          <button type="button" class="hs-stat-card hs-stat-card-action" @click="openMembersDirectory('F')">
            <div class="hs-stat-icon hs-stat-icon-danger"><span class="mdi mdi-gender-female"></span></div>
            <div class="hs-stat-info">
              <div class="hs-stat-label">Female</div>
              <div class="hs-stat-value">{{ stats.femaleCount.toLocaleString() }}</div>
            </div>
          </button>
          <button type="button" class="hs-stat-card hs-stat-card-action" @click="openMembersDirectory('M')">
            <div class="hs-stat-icon hs-stat-icon-success"><span class="mdi mdi-gender-male"></span></div>
            <div class="hs-stat-info">
              <div class="hs-stat-label">Male</div>
              <div class="hs-stat-value">{{ stats.maleCount.toLocaleString() }}</div>
            </div>
          </button>
        </div>

        <!-- Report Summary Section -->
        <div class="hs-card hs-mt-4">
          <div class="hs-card-header">
            <span><span class="mdi mdi-text-box-outline hs-text-primary"></span> Summary Report</span>
          </div>
          <div class="hs-card-body">
            <p class="report-summary-text">{{ reportSummary }}</p>
          </div>
        </div>

        <!-- Charts Section -->
        <div class="charts-grid hs-mt-6">
          <!-- Gender Distribution Pie -->
          <div v-if="stats.maleCount + stats.femaleCount > 0" class="hs-chart-card">
            <h3><span class="mdi mdi-chart-pie hs-text-primary"></span> Gender Distribution</h3>
            <div class="hs-chart-centered chart-surface chart-surface-pie">
              <Pie :data="genderChartData" :options="pieOptions" />
            </div>
          </div>

          <!-- Age Distribution Pie -->
          <div v-if="ageDistribution.labels" class="hs-chart-card">
            <h3><span class="mdi mdi-chart-donut hs-text-primary"></span> Age Group Distribution</h3>
            <div class="hs-chart-centered chart-surface chart-surface-pie">
              <Pie :data="ageDistribution" :options="pieOptions" />
            </div>
          </div>

          <!-- Population by Purok Bar -->
          <div v-if="populationByPurok.labels" class="hs-chart-card">
            <h3><span class="mdi mdi-chart-bar hs-text-primary"></span> Population by Purok</h3>
            <div class="chart-surface chart-surface-bar">
              <Bar :data="populationByPurok" :options="barOptions" />
            </div>
          </div>
        </div>

        <!-- About Section -->
        <div class="hs-card hs-mt-6">
          <div class="hs-card-header">
            <span>About HealthSync</span>
            <button class="hs-btn hs-btn-ghost hs-btn-sm" @click="showAbout = !showAbout">
              <span class="mdi" :class="showAbout ? 'mdi-chevron-up' : 'mdi-chevron-down'"></span>
            </button>
          </div>
          <div class="hs-card-body">
            <p class="about-intro">
              <strong>Buenavista HealthSync (BHS)</strong> is a digital health platform designed to
              transform barangay healthcare services through secure online record management.
            </p>
            <div v-if="showAbout">
              <div class="about-section">
                <h4>Mission</h4>
                <p>To empower barangay healthcare workers with a secure, efficient platform for managing community health data and improving service delivery.</p>
              </div>
              <div class="about-section">
                <h4>Vision</h4>
                <p>To be the leading digital health platform for barangays, promoting data-driven, accessible, and sustainable healthcare.</p>
              </div>
              <div class="about-section">
                <h4>Key Features</h4>
                <div class="features-grid">
                  <div class="feature-item"><span class="mdi mdi-check-circle hs-text-success"></span> Secure Data Entry</div>
                  <div class="feature-item"><span class="mdi mdi-check-circle hs-text-success"></span> Digital Records</div>
                  <div class="feature-item"><span class="mdi mdi-check-circle hs-text-success"></span> Real-Time Access</div>
                  <div class="feature-item"><span class="mdi mdi-check-circle hs-text-success"></span> Reports & Analytics</div>
                  <div class="feature-item"><span class="mdi mdi-check-circle hs-text-success"></span> Role-Based Access</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </template>
    </div>
</template>

<style scoped>
.home-page { max-width: var(--hs-content-max-width); }

.hs-page-header {
  position: relative;
  overflow: hidden;
  padding: 16px 18px;
  border-radius: 16px;
  border: 1px solid var(--hs-primary-light);
  background:
    linear-gradient(125deg, #ffffff 0%, #f4f9ec 100%);
  box-shadow: var(--hs-shadow-md);
}

.hs-page-header::after {
  content: none;
}

.hs-page-header::before {
  content: none;
}

.home-header-row h1 {
  margin-bottom: 4px;
  font-weight: 800;
  letter-spacing: 0.01em;
  color: var(--hs-primary-darker);
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.4);
}

.home-header-row p {
  margin: 0;
  color: var(--hs-gray-700);
  font-weight: 500;
}

.home-header-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 12px;
}

.year-filter {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 12px;
  border: 1px solid var(--hs-gray-300);
  background: var(--hs-white);
}

.year-select {
  width: 100px;
  padding: 6px 10px;
  font-size: var(--hs-font-size-sm);
  font-weight: 500;
}

.year-indicator {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: linear-gradient(90deg, rgba(14, 116, 144, 0.14), rgba(20, 184, 166, 0.14));
  color: #0e7490;
  border: 1px solid rgba(14, 116, 144, 0.26);
  border-radius: var(--hs-radius-md);
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 12px;
  letter-spacing: 0.01em;
}

.report-summary-text {
  font-size: var(--hs-font-size-sm);
  color: var(--hs-gray-600);
  line-height: 1.7;
}

.charts-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--hs-space-4);
}

.hs-chart-card {
  position: relative;
  overflow: hidden;
  border: 1px solid var(--hs-border);
  border-radius: var(--hs-radius-lg);
  background: linear-gradient(145deg, #ffffff, #f7fbfb);
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
  transition: transform 220ms ease, box-shadow 220ms ease, border-color 220ms ease;
}

.hs-chart-card::before {
  content: '';
  position: absolute;
  inset: -50% auto auto -20%;
  width: 180px;
  height: 180px;
  border-radius: 999px;
  background: radial-gradient(circle, rgba(46, 139, 127, 0.22), rgba(46, 139, 127, 0));
  pointer-events: none;
}

.hs-chart-card h3 {
  margin: 0;
  padding: 14px 16px 6px;
  font-size: var(--hs-font-size-sm);
  color: var(--hs-gray-700);
}

.hs-chart-card:hover {
  transform: translateY(-4px);
  border-color: rgba(23, 107, 95, 0.28);
  box-shadow: 0 18px 36px rgba(23, 107, 95, 0.18);
}

.chart-surface {
  position: relative;
  padding: 8px 14px 14px;
  min-height: 280px;
}

.chart-surface::after {
  content: '';
  position: absolute;
  inset: 6px;
  border-radius: 12px;
  border: 1px solid rgba(148, 163, 184, 0.18);
  pointer-events: none;
}

.chart-surface-pie {
  min-height: 320px;
  display: grid;
  place-items: center;
}

.chart-surface-bar {
  min-height: 320px;
}

.hs-stat-card-action {
  position: relative;
  overflow: hidden;
  width: 100%;
  min-height: 108px;
  text-align: left;
  border: 1px solid var(--hs-gray-300);
  border-left: 4px solid var(--hs-primary);
  background: linear-gradient(150deg, #ffffff 0%, #f4f4f5 100%);
  cursor: pointer;
  box-shadow: 0 10px 22px rgba(15, 23, 42, 0.07);
  transition: transform 220ms ease, box-shadow 220ms ease, border-color 220ms ease;
}

.hs-stat-card-action::after {
  content: none;
}

.hs-stat-card-action::before {
  content: none;
}

.hs-stat-card-action:hover {
  border-color: var(--hs-primary-light);
  box-shadow: var(--hs-shadow-lg);
  transform: translateY(-4px);
}

.hs-stat-card-action:hover::after {
  opacity: 0;
}

.hs-stats-grid .hs-stat-card:nth-child(2)::before {
  background: radial-gradient(circle, rgba(20, 184, 166, 0.2), rgba(20, 184, 166, 0));
}

.hs-stats-grid .hs-stat-card:nth-child(2) {
  border-left-color: var(--hs-primary-dark);
}

.hs-stats-grid .hs-stat-card:nth-child(3)::before {
  background: radial-gradient(circle, rgba(220, 38, 38, 0.2), rgba(220, 38, 38, 0));
}

.hs-stats-grid .hs-stat-card:nth-child(3) {
  border-left-color: var(--hs-danger);
}

.hs-stats-grid .hs-stat-card:nth-child(4)::before {
  background: radial-gradient(circle, rgba(14, 165, 94, 0.2), rgba(14, 165, 94, 0));
}

.hs-stats-grid .hs-stat-card:nth-child(4) {
  border-left-color: var(--hs-success);
}

.hs-stats-grid .hs-stat-card:nth-child(1) {
  border-left-color: var(--hs-primary);
}

.hs-stats-grid .hs-stat-card .hs-stat-label {
  font-weight: 600;
  color: #0f172a;
}

.hs-stats-grid .hs-stat-card .hs-stat-value {
  font-weight: 800;
  color: #020617;
  letter-spacing: 0.01em;
}

.hs-stats-grid .hs-stat-card .hs-stat-icon {
  border: none;
  background: transparent;
  box-shadow: none;
}

/* About */
.about-intro {
  color: var(--hs-gray-600);
  font-size: var(--hs-font-size-sm);
  margin-bottom: 14px;
  line-height: 1.6;
}
.about-section { margin-bottom: 14px; }
.about-section h4 {
  font-size: var(--hs-font-size-sm);
  font-weight: 500;
  color: var(--hs-gray-700);
  margin-bottom: 4px;
}
.about-section p {
  font-size: var(--hs-font-size-xs);
  color: var(--hs-gray-600);
  line-height: 1.6;
}
.features-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}
.feature-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: var(--hs-font-size-xs);
  color: var(--hs-gray-700);
}

@media (max-width: 1024px) {
  .charts-grid { grid-template-columns: 1fr; }
}
</style>
