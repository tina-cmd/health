<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { supabase } from '@/utils/supabase'
import { getAgeDistribution } from '@/utils/ageClassification'

const router = useRouter()
const loading = ref(true)
const scrollY = ref(0)
const featuresSection = ref(null)

const events = ref([])
const medicine = ref([])
const tools = ref([])
const householdHeads = ref([])
const householdMembers = ref([])
const stats = ref({ households: 0, population: 0, events: 0, medicineTypes: 0, maleCount: 0, femaleCount: 0 })

const genderDistribution = computed(() => {
  const male = stats.value.maleCount || 0
  const female = stats.value.femaleCount || 0
  const total = male + female
  return {
    male,
    female,
    total,
    malePercent: total > 0 ? ((male / total) * 100).toFixed(1) : 0,
    femalePercent: total > 0 ? ((female / total) * 100).toFixed(1) : 0,
  }
})

const ageDistribution = computed(() => {
  return getAgeDistribution(householdMembers.value)
})

const classificationSummary = computed(() => {
  const counts = { '4ps': 0, 'senior_only': 0, 'with_pregnant': 0, 'with_under_five': 0, 'indigent': 0 }
  for (const h of householdHeads.value) {
    const classifications = h.classifications || []
    for (const key of Object.keys(counts)) {
      if (classifications.includes(key)) counts[key]++
    }
  }
  return [
    { key: '4ps', label: '4Ps Beneficiary', icon: 'mdi-hand-heart', color: '#4CAF50', count: counts['4ps'] },
    { key: 'senior_only', label: 'Senior-Only', icon: 'mdi-account-clock', color: '#FF9800', count: counts['senior_only'] },
    { key: 'with_pregnant', label: 'With Pregnant', icon: 'mdi-baby-carriage', color: '#E91E63', count: counts['with_pregnant'] },
    { key: 'with_under_five', label: 'With Under-5', icon: 'mdi-baby-face-outline', color: '#2196F3', count: counts['with_under_five'] },
    { key: 'indigent', label: 'Indigent', icon: 'mdi-home-alert', color: '#795548', count: counts['indigent'] },
  ]
})

const upcomingEvents = computed(() => {
  const today = new Date().toISOString().slice(0, 10)
  return events.value
    .filter(e => e.start >= today)
    .sort((a, b) => a.start.localeCompare(b.start))
    .slice(0, 8)
})

const availableMedicine = computed(() => medicine.value.filter(m => m.quantity > 0))
const availableTools = computed(() => tools.value.filter(t => t.quantity > 0))
const lowStockMedicine = computed(() => medicine.value.filter(m => m.quantity > 0 && m.quantity <= 5))

const eventTypeColor = (type) => {
  const map = { event: 'var(--hs-success)', task: 'var(--hs-primary)', reminder: 'var(--hs-warning)', holiday: 'var(--hs-danger)' }
  return map[type] || 'var(--hs-success)'
}

const eventTypeIcon = (type) => {
  const map = { event: 'mdi-calendar-star', task: 'mdi-checkbox-marked-circle-outline', reminder: 'mdi-bell-ring-outline', holiday: 'mdi-palm-tree' }
  return map[type] || 'mdi-calendar'
}

const scrollToFeatures = () => {
  if (featuresSection.value) {
    featuresSection.value.scrollIntoView({ behavior: 'smooth' })
  }
}

onMounted(async () => {
  // Add scroll listener
  window.addEventListener('scroll', () => {
    scrollY.value = window.scrollY
  })

  try {
    const [evRes, medRes, toolRes, hhRes, membersRes] = await Promise.all([
      supabase.from('events').select('*').order('start', { ascending: true }),
      supabase.from('medicine').select('*').order('created_at', { ascending: false }),
      supabase.from('tools').select('*').order('created_at', { ascending: false }),
      supabase.from('household_heads').select('head_id, population, male_count, female_count, classifications', { count: 'exact', head: false }).eq('is_archived', false),
      supabase.from('household_members').select('birthdate, sex, age, age_group'),
    ])

    events.value = evRes.data || []
    medicine.value = medRes.data || []
    tools.value = toolRes.data || []
    householdHeads.value = hhRes.data || []
    householdMembers.value = membersRes.data || []

    const totalPop = (hhRes.data || []).reduce((sum, h) => sum + (h.population || 0), 0)
    const totalMale = (hhRes.data || []).reduce((sum, h) => sum + (h.male_count || 0), 0)
    const totalFemale = (hhRes.data || []).reduce((sum, h) => sum + (h.female_count || 0), 0)
    stats.value = {
      households: hhRes.count || 0,
      population: totalPop,
      events: events.value.length,
      medicineTypes: medicine.value.length,
      maleCount: totalMale,
      femaleCount: totalFemale,
    }
  } catch (err) {
    console.error('Failed to load public data:', err)
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div class="public-page">
    <!-- Navigation Bar -->
    <nav class="modern-navbar">
      <div class="navbar-container">
        <div class="navbar-brand">
          <img src="/images/logo.png" alt="HealthSync" class="navbar-logo" />
          <h1 class="navbar-title">HealthSync</h1>
        </div>
        <button class="modern-btn-secondary" @click="router.push('/admin')">
          <span class="mdi mdi-login-variant"></span> Sign In
        </button>
      </div>
    </nav>

    <!-- Hero Section -->
    <header class="modern-hero">
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <div class="hero-text-group">
          <span class="hero-tag">COMMUNITY HEALTH MANAGEMENT</span>
          <h2 class="hero-title">Empowering Community Health</h2>
          <p class="hero-subtitle">Integrated health management system for Buenavista, Agusan del Norte</p>
          <div class="hero-cta">
            <button class="modern-btn-primary" @click="router.push('/admin')">
              <span class="mdi mdi-arrow-right"></span> Access System
            </button>
            <button class="modern-btn-outline" @click="scrollToFeatures">
              <span class="mdi mdi-information-outline"></span> Learn More
            </button>
          </div>
        </div>
        <div class="hero-visual">
          <div class="hero-card hero-card-1">
            <span class="mdi mdi-heart-pulse"></span>
            <p>Real-time Health Monitoring</p>
          </div>
          <div class="hero-card hero-card-2">
            <span class="mdi mdi-chart-line"></span>
            <p>Data Analytics & Reports</p>
          </div>
          <div class="hero-card hero-card-3">
            <span class="mdi mdi-account-multiple"></span>
            <p>Community Management</p>
          </div>
        </div>
      </div>
    </header>

    <!-- Key Metrics Section -->
    <section class="metrics-section">
      <div class="metrics-container">
        <div v-if="loading" class="metrics-loading">
          <div class="hs-spinner"></div>
        </div>
        <template v-else>
          <div class="metric-item">
            <div class="metric-number">{{ stats.households }}</div>
            <div class="metric-label">Households</div>
          </div>
          <div class="metric-item">
            <div class="metric-number">{{ stats.population }}</div>
            <div class="metric-label">Population</div>
          </div>
          <div class="metric-item">
            <div class="metric-number">{{ stats.maleCount }}</div>
            <div class="metric-label">Male</div>
          </div>
          <div class="metric-item">
            <div class="metric-number">{{ stats.femaleCount }}</div>
            <div class="metric-label">Female</div>
          </div>
        </template>
      </div>
    </section>

    <!-- Page Intro -->
    <div class="public-intro">
      <h2 class="public-intro-title">📊 Public Health Dashboard</h2>
      <p class="public-intro-desc">Stay informed about community health programs, upcoming events, and available medical resources in our barangay.</p>
    </div>

    <main class="public-main">
      <!-- Loading -->
      <div v-if="loading" class="hs-empty-state public-loading">
        <div class="hs-spinner"></div>
        <p>Loading public data...</p>
      </div>

      <template v-else>
        <!-- Features Section -->
        <section ref="featuresSection" id="features" class="features-section">
          <div class="section-header">
            <h2 class="section-title">Our Health Services</h2>
            <p class="section-subtitle">Comprehensive healthcare solutions for the community</p>
          </div>
          <div class="features-grid">
            <div class="feature-card">
              <div class="feature-icon" style="background: linear-gradient(135deg, #e8f5e9, #c8e6c9);">
                <span class="mdi mdi-home-group"></span>
              </div>
              <h3>Household Profiling</h3>
              <p>Comprehensive household and population tracking across all puroks to ensure no one is left behind</p>
              <ul class="feature-list">
                <li><span class="mdi mdi-check-circle"></span> Population tracking</li>
                <li><span class="mdi mdi-check-circle"></span> Demographic data</li>
                <li><span class="mdi mdi-check-circle"></span> Family profiling</li>
              </ul>
            </div>
            <div class="feature-card">
              <div class="feature-icon" style="background: linear-gradient(135deg, #fce4ec, #f8bbd0);">
                <span class="mdi mdi-mother-nurse"></span>
              </div>
              <h3>Maternal & Women Care</h3>
              <p>Specialized care for women of reproductive age and cervical cancer screening programs</p>
              <ul class="feature-list">
                <li><span class="mdi mdi-check-circle"></span> WRA monitoring</li>
                <li><span class="mdi mdi-check-circle"></span> Cancer screening</li>
                <li><span class="mdi mdi-check-circle"></span> Prenatal care</li>
              </ul>
            </div>
            <div class="feature-card">
              <div class="feature-icon" style="background: linear-gradient(135deg, #e3f2fd, #bbdefb);">
                <span class="mdi mdi-baby-face-outline"></span>
              </div>
              <h3>Child Care Programs</h3>
              <p>Vitamin A supplementation and nutritional programs for children aged 1-4 years</p>
              <ul class="feature-list">
                <li><span class="mdi mdi-check-circle"></span> Vitamin supplementation</li>
                <li><span class="mdi mdi-check-circle"></span> Growth monitoring</li>
                <li><span class="mdi mdi-check-circle"></span> Nutritional support</li>
              </ul>
            </div>
            <div class="feature-card">
              <div class="feature-icon" style="background: linear-gradient(135deg, #fff3e0, #ffe0b2);">
                <span class="mdi mdi-shield-plus"></span>
              </div>
              <h3>Preventive Health</h3>
              <p>Mass deworming and health promotion programs for children and adolescents</p>
              <ul class="feature-list">
                <li><span class="mdi mdi-check-circle"></span> Deworming programs</li>
                <li><span class="mdi mdi-check-circle"></span> Health education</li>
                <li><span class="mdi mdi-check-circle"></span> Disease prevention</li>
              </ul>
            </div>
          </div>
        </section>

        <!-- Inventory & Events Section -->
        <section class="inventory-events-section">
          <div class="section-header">
            <h2 class="section-title">Resources & Activities</h2>
            <p class="section-subtitle">Current inventory and scheduled health activities</p>
          </div>
          
          <div class="inventory-events-grid">
            <!-- Upcoming Events -->
            <div class="resource-card">
              <div class="card-header">
                <h3><span class="mdi mdi-calendar-month-outline"></span> Upcoming Events</h3>
              </div>
              <div v-if="upcomingEvents.length === 0" class="resource-empty">
                <span class="mdi mdi-calendar-blank-outline"></span>
                <p>No upcoming events</p>
              </div>
              <div v-else class="events-list">
                <div v-for="ev in upcomingEvents.slice(0, 8)" :key="ev.id" class="event-item">
                  <div class="event-date-badge">
                    <div class="date-month">{{ new Date(ev.start).toLocaleDateString('en', { month: 'short' }) }}</div>
                    <div class="date-day">{{ new Date(ev.start).getDate() }}</div>
                  </div>
                  <div class="event-details">
                    <div class="event-title">{{ ev.text }}</div>
                    <div class="event-type" :style="{ background: eventTypeColor(ev.type) + '18', color: eventTypeColor(ev.type) }">
                      <span class="mdi" :class="'mdi-' + (ev.type === 'event' ? 'calendar-star' : ev.type === 'task' ? 'checkbox-marked-circle-outline' : 'bell-ring-outline')"></span>
                      {{ ev.type }}
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Medicine Inventory -->
            <div class="resource-card">
              <div class="card-header">
                <h3><span class="mdi mdi-pill"></span> Medicine Inventory</h3>
              </div>
              <div v-if="availableMedicine.length === 0" class="resource-empty">
                <span class="mdi mdi-pill"></span>
                <p>No medicine in stock</p>
              </div>
              <div v-else class="inventory-list">
                <div v-for="med in availableMedicine.slice(0, 10)" :key="med.medicine_id" class="inventory-item">
                  <div class="inventory-info">
                    <div class="inventory-name">{{ med.name }}</div>
                    <div class="inventory-quantity">{{ med.quantity }} units</div>
                  </div>
                  <div
                    v-if="med.quantity <= 5"
                    class="status-badge status-low"
                  >Low</div>
                  <div
                    v-else-if="med.quantity <= 20"
                    class="status-badge status-moderate"
                  >Moderate</div>
                  <div v-else class="status-badge status-good">Good</div>
                </div>
              </div>
            </div>

            <!-- Tools & Equipment -->
            <div class="resource-card">
              <div class="card-header">
                <h3><span class="mdi mdi-wrench"></span> Equipment Available</h3>
              </div>
              <div v-if="availableTools.length === 0" class="resource-empty">
                <span class="mdi mdi-wrench"></span>
                <p>No tools available</p>
              </div>
              <div v-else class="inventory-list">
                <div v-for="tool in availableTools.slice(0, 10)" :key="tool.tool_id" class="inventory-item">
                  <div class="inventory-info">
                    <div class="inventory-name">{{ tool.name }}</div>
                    <div class="inventory-quantity">{{ tool.quantity }} units</div>
                  </div>
                  <div class="status-badge status-good">Ready</div>
                </div>
              </div>
            </div>

            <!-- Community Stats -->
            <div class="resource-card">
              <div class="card-header">
                <h3><span class="mdi mdi-chart-pie"></span> Population Stats</h3>
              </div>
              <div class="stats-grid">
                <div class="stat-mini">
                  <div class="stat-value">{{ genderDistribution.male }}</div>
                  <div class="stat-desc">Male Population</div>
                  <div class="stat-percent" style="color: #1976D2;">{{ genderDistribution.malePercent }}%</div>
                </div>
                <div class="stat-mini">
                  <div class="stat-value">{{ genderDistribution.female }}</div>
                  <div class="stat-desc">Female Population</div>
                  <div class="stat-percent" style="color: #E91E63;">{{ genderDistribution.femalePercent }}%</div>
                </div>
                <div class="classification-mini-grid">
                  <div v-for="cls in classificationSummary" :key="cls.key" class="classification-mini">
                    <div class="mini-value">{{ cls.count }}</div>
                    <div class="mini-label">{{ cls.label }}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- CTA Section -->
        <section class="cta-section">
          <div class="cta-content">
            <h2>Ready to Access the System?</h2>
            <p>Sign in to access the full health management system and view detailed records.</p>
            <button class="modern-btn-primary" @click="router.push('/admin')">
              <span class="mdi mdi-login-variant"></span> Sign In Now
            </button>
          </div>
        </section>
      </template>
    </main>

    <!-- Footer -->
    <footer class="modern-footer">
      <div class="footer-content">
        <div class="footer-section">
          <img src="/images/logo.png" alt="HealthSync" class="footer-logo" />
          <p class="footer-text">Community Health Management System</p>
        </div>
        <div class="footer-section">
          <h4>Municipality of Buenavista</h4>
          <p>Agusan del Norte, Philippines</p>
        </div>
        <div class="footer-section">
          <h4>Contact</h4>
          <p>Buenavista Health Center</p>
          <p><span class="mdi mdi-phone"></span> Available for inquiries</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2025 Buenavista HealthSync. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.public-page {
  min-height: 100vh;
  background: var(--hs-gray-50);
}

/* Hero Header */
.public-hero {
  position: relative;
  background: linear-gradient(135deg, #ffffff 0%, #e8f5e9 45%, #c8e6c9 100%);
  padding: 0;
  overflow: hidden;
  border-bottom: 2px solid #a5d6a7;
}
.public-hero-bg {
  position: absolute;
  inset: 0;
  background: url('/images/logo.png') center/20% no-repeat;
  opacity: 0.06;
}
.public-hero-content {
  position: relative;
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px 24px;
}
.public-hero-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0;
}
.public-brand {
  display: flex;
  align-items: center;
  gap: 14px;
}
.public-logo {
  width: 56px;
  height: 56px;
  object-fit: contain;
  background: #ffffff;
  border-radius: 12px;
  padding: 6px;
  box-shadow: 0 2px 10px rgba(46, 125, 50, 0.18);
}
.public-title {
  font-size: var(--hs-font-size-lg);
  font-weight: 700;
  color: #1b5e20;
  margin: 0;
  line-height: 1.2;
}
.public-subtitle {
  font-size: var(--hs-font-size-xs);
  color: #388e3c;
  margin: 0;
}
.public-hero-text {
  max-width: 600px;
  display: none;
}
.public-hero-text h2 {
  font-size: var(--hs-font-size-3xl);
  font-weight: 700;
  color: #1b5e20;
  margin: 0 0 10px;
  letter-spacing: -0.02em;
}
.public-hero-text p {
  font-size: var(--hs-font-size-base);
  color: #2e7d32;
  line-height: 1.7;
  margin: 0;
}
.public-intro {
  max-width: 1200px;
  margin: 0 auto;
  padding: 28px 24px 0;
}
.public-intro-title {
  font-size: var(--hs-font-size-2xl);
  font-weight: 700;
  color: var(--hs-gray-900);
  margin: 0 0 6px;
  letter-spacing: -0.01em;
}
.public-intro-desc {
  font-size: var(--hs-font-size-base);
  color: var(--hs-gray-500);
  margin: 0;
  line-height: 1.7;
}

/* Main */
.public-main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px 28px;
  position: relative;
  z-index: 1;
}

/* Sections */
.public-section {
  margin-bottom: 28px;
}
.public-section-title {
  font-size: var(--hs-font-size-lg);
  font-weight: 600;
  color: var(--hs-gray-900);
  margin-bottom: 6px;
  display: flex;
  align-items: center;
  gap: 8px;
  letter-spacing: -0.01em;
}
.public-section-title .mdi {
  color: var(--hs-primary);
  font-size: 22px;
}
.public-section-desc {
  font-size: var(--hs-font-size-sm);
  color: var(--hs-gray-500);
  margin-bottom: 16px;
}

/* Stats Grid */
.public-stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}
.public-stat-card {
  background: var(--hs-white);
  border-radius: var(--hs-radius-xl);
  padding: 22px 24px;
  display: flex;
  align-items: center;
  gap: 16px;
  border: 1px solid var(--hs-border);
  box-shadow: var(--hs-shadow-sm);
  transition: transform 150ms ease, box-shadow 150ms ease;
}
.public-stat-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--hs-shadow-md);
}
.public-stat-icon-wrap {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  flex-shrink: 0;
}
.public-stat-households .public-stat-icon-wrap { background: #e8f5e9; color: #2e7d32; }
.public-stat-population .public-stat-icon-wrap { background: #e3f2fd; color: #1565c0; }
.public-stat-events .public-stat-icon-wrap { background: #fff3e0; color: #e65100; }
.public-stat-medicine .public-stat-icon-wrap { background: #f3e5f5; color: #6a1b9a; }
.public-stat-body {
  min-width: 0;
}
.public-stat-value {
  font-size: var(--hs-font-size-2xl);
  font-weight: 700;
  color: var(--hs-gray-900);
  line-height: 1.1;
  letter-spacing: -0.02em;
}
.public-stat-label {
  font-size: var(--hs-font-size-xs);
  color: var(--hs-gray-500);
  margin-top: 2px;
}

/* Programs Grid */
.public-programs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
}
.public-program-card {
  background: var(--hs-white);
  border-radius: var(--hs-radius-xl);
  padding: 28px 24px;
  text-align: center;
  border: 1px solid var(--hs-border);
  transition: transform 150ms ease, box-shadow 150ms ease;
}
.public-program-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--hs-shadow-md);
}
.public-program-icon {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 26px;
  margin-bottom: 12px;
}
.public-program-card h3 {
  font-size: var(--hs-font-size-base);
  font-weight: 600;
  color: var(--hs-gray-900);
  margin: 0 0 6px;
}
.public-program-card p {
  font-size: var(--hs-font-size-sm);
  color: var(--hs-gray-500);
  line-height: 1.5;
  margin: 0;
}

/* Two Column */
.public-two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}

/* Shared card */
.public-card {
  background: var(--hs-white);
  border: 1px solid var(--hs-border);
  border-radius: var(--hs-radius-xl);
  overflow: hidden;
  padding: 20px;
}
.public-card .public-card-title {
  padding: 18px 20px 0;
}

/* Events */
.public-events-list {
  max-height: 420px;
  overflow-y: auto;
}
.public-event-item {
  display: flex;
  gap: 14px;
  padding: 14px 18px;
  border-bottom: 1px solid var(--hs-gray-100);
  align-items: flex-start;
  transition: background 100ms ease;
}
.public-event-item:hover {
  background: var(--hs-gray-50);
}
.public-event-item:last-child {
  border-bottom: none;
}
.public-event-date {
  background: var(--hs-primary-bg);
  border-radius: var(--hs-radius-md);
  padding: 6px 12px;
  text-align: center;
  min-width: 52px;
}
.public-event-month {
  font-size: 10px;
  font-weight: 600;
  color: var(--hs-primary);
  text-transform: uppercase;
}
.public-event-day {
  font-size: var(--hs-font-size-xl);
  font-weight: 700;
  color: var(--hs-primary-dark);
  line-height: 1;
}
.public-event-info {
  flex: 1;
}
.public-event-title {
  font-weight: 600;
  font-size: var(--hs-font-size-base);
  color: var(--hs-gray-900);
  margin-bottom: 4px;
}
.public-event-meta {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
}
.public-event-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 500;
  text-transform: capitalize;
}
.public-event-desc {
  color: var(--hs-gray-500);
  font-size: var(--hs-font-size-xs);
}

/* Low stock banner */
.public-low-stock-banner {
  padding: 10px 18px;
  background: var(--hs-warning-bg);
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: var(--hs-font-size-sm);
  color: var(--hs-warning);
  border-bottom: 1px solid var(--hs-border);
}

/* Footer */
.public-footer {
  text-align: center;
  padding: 28px 24px;
  border-top: 1px solid var(--hs-border);
  margin-top: 20px;
  background: var(--hs-white);
}
.public-footer-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
.public-footer-logo {
  width: 120px;
  height: 120px;
  object-fit: contain;
  opacity: 0.6;
}
.public-footer p {
  color: var(--hs-gray-400);
  font-size: var(--hs-font-size-xs);
  margin: 0;
}

.public-loading {
  padding: 100px 0;
}

/* Gender Distribution */
.public-card-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: var(--hs-font-size-lg);
  font-weight: 600;
  color: var(--hs-gray-900);
  margin-bottom: 16px;
}
.public-card-title .mdi {
  font-size: 20px;
  color: var(--hs-primary);
}
.public-gender-chart {
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.public-gender-bar {
  display: flex;
  height: 28px;
  border-radius: 14px;
  overflow: hidden;
  background: var(--hs-gray-100);
}
.public-gender-bar-male {
  background: #1976D2;
  transition: width 0.6s ease;
  min-width: 2%;
}
.public-gender-bar-female {
  background: #E91E63;
  transition: width 0.6s ease;
  min-width: 2%;
}
.public-gender-legend {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}
.public-gender-legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: var(--hs-font-size-sm);
  color: var(--hs-gray-700);
}
.public-gender-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
}

<style scoped>
/* =========================
   MODERN LANDING PAGE DESIGN
   ========================= */

.public-page {
  min-height: 100vh;
  background: #f5f9f7;
  color: #1f2937;
}

/* =====================
   NAVIGATION BAR
   ===================== */
.modern-navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: white;
  border-bottom: 1px solid #e5e7eb;
  backdrop-filter: blur(10px);
  background-color: rgba(255, 255, 255, 0.95);
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.navbar-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 12px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  cursor: pointer;
}

.navbar-logo {
  width: 40px;
  height: 40px;
  object-fit: contain;
  background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
  border-radius: 10px;
  padding: 4px;
}

.navbar-title {
  font-size: 20px;
  font-weight: 700;
  color: var(--hs-primary);
  margin: 0;
  letter-spacing: -0.5px;
}

/* =====================
   HERO SECTION
   ===================== */
.modern-hero {
  position: relative;
  background: linear-gradient(135deg, #f0fdf4 0%, #dcfce7 50%, #bbf7d0 100%);
  padding: 80px 24px;
  overflow: hidden;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 20% 50%, rgba(74, 122, 26, 0.08) 0%, transparent 50%),
              radial-gradient(circle at 80% 80%, rgba(74, 122, 26, 0.06) 0%, transparent 50%);
  pointer-events: none;
}

.modern-hero .hero-content {
  position: relative;
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.hero-text-group {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.hero-tag {
  display: inline-block;
  background: rgba(74, 122, 26, 0.1);
  color: var(--hs-primary-dark);
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  width: fit-content;
}

.hero-title {
  font-size: 48px;
  font-weight: 800;
  color: #1b5e20;
  line-height: 1.15;
  letter-spacing: -1px;
  margin: 0;
}

.hero-subtitle {
  font-size: 18px;
  color: #2e7d32;
  line-height: 1.6;
  margin: 0;
  max-width: 500px;
}

.hero-cta {
  display: flex;
  gap: 12px;
  margin-top: 8px;
}

.hero-visual {
  position: relative;
  display: grid;
  gap: 16px;
}

.hero-card {
  background: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  gap: 16px;
  font-weight: 500;
  color: #374151;
  transition: all 300ms cubic-bezier(0.4, 0, 0.2, 1);
}

.hero-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 35px rgba(0, 0, 0, 0.12);
  border-color: rgba(74, 122, 26, 0.2);
}

.hero-card .mdi {
  font-size: 32px;
  color: var(--hs-primary);
  flex-shrink: 0;
}

.hero-card-1 { animation: slideInUp 0.6s ease-out; }
.hero-card-2 { animation: slideInUp 0.7s ease-out; }
.hero-card-3 { animation: slideInUp 0.8s ease-out; }

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* =====================
   METRICS SECTION
   ===================== */
.metrics-section {
  background: linear-gradient(135deg, #ffffff 0%, #f9fafb 100%);
  padding: 60px 24px;
  border-bottom: 1px solid #e5e7eb;
}

.metrics-container {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 24px;
}

.metrics-loading {
  grid-column: 1 / -1;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 150px;
}

.metric-item {
  background: white;
  padding: 28px 24px;
  border-radius: 14px;
  text-align: center;
  border: 1px solid #e5e7eb;
  transition: all 300ms ease;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.metric-item:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.08);
  border-color: var(--hs-primary);
}

.metric-number {
  font-size: 32px;
  font-weight: 800;
  color: var(--hs-primary);
  line-height: 1;
  margin-bottom: 8px;
}

.metric-label {
  font-size: 13px;
  color: #6b7280;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* =====================
   BUTTONS
   ===================== */
.modern-btn-primary,
.modern-btn-secondary,
.modern-btn-outline {
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 14px;
  padding: 12px 24px;
  cursor: pointer;
  transition: all 200ms ease;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: var(--hs-font-family);
}

.modern-btn-primary {
  background: var(--hs-primary);
  color: white;
  box-shadow: 0 4px 15px rgba(74, 122, 26, 0.3);
}

.modern-btn-primary:hover {
  background: var(--hs-primary-dark);
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(74, 122, 26, 0.4);
}

.modern-btn-primary:active {
  transform: translateY(0);
}

.modern-btn-secondary {
  background: #f3f4f6;
  color: #1f2937;
}

.modern-btn-secondary:hover {
  background: #e5e7eb;
  transform: translateY(-2px);
}

.modern-btn-outline {
  background: transparent;
  color: var(--hs-primary);
  border: 2px solid var(--hs-primary);
}

.modern-btn-outline:hover {
  background: var(--hs-primary-bg);
  transform: translateY(-2px);
}

/* =====================
   SECTIONS & CONTENT
   ===================== */
.section-header {
  text-align: center;
  margin-bottom: 48px;
}

.section-title {
  font-size: 36px;
  font-weight: 800;
  color: #1f2937;
  margin: 0 0 12px;
  letter-spacing: -0.5px;
}

.section-subtitle {
  font-size: 16px;
  color: #6b7280;
  margin: 0;
}

/* Features Section */
.features-section {
  max-width: 1200px;
  margin: 0 auto;
  padding: 80px 24px;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.feature-card {
  background: white;
  padding: 32px 28px;
  border-radius: 16px;
  border: 1px solid #e5e7eb;
  transition: all 300ms ease;
  display: flex;
  flex-direction: column;
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  border-color: var(--hs-primary);
}

.feature-icon {
  width: 64px;
  height: 64px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  margin-bottom: 20px;
  flex-shrink: 0;
}

.feature-card h3 {
  font-size: 20px;
  font-weight: 700;
  color: #1f2937;
  margin: 0 0 12px;
}

.feature-card > p {
  font-size: 14px;
  color: #6b7280;
  line-height: 1.6;
  margin: 0 0 16px;
  flex-grow: 1;
}

.feature-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.feature-list li {
  font-size: 13px;
  color: #4b5563;
  display: flex;
  align-items: center;
  gap: 8px;
}

.feature-list .mdi {
  color: var(--hs-primary);
  font-size: 16px;
}

/* Overview Section */
.overview-section {
  display: none;
}

/* Inventory & Events Section */
.inventory-events-section {
  max-width: 1400px;
  margin: 0 auto;
  padding: 80px 24px;
}

.inventory-events-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.resource-card {
  background: white;
  border-radius: 14px;
  border: 1px solid #e5e7eb;
  overflow: hidden;
  transition: all 300ms ease;
}

.resource-card:hover {
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.08);
  border-color: var(--hs-primary);
}

.card-header {
  padding: 20px;
  border-bottom: 1px solid #e5e7eb;
  background: linear-gradient(135deg, #f9fafb 0%, #f3f4f6 100%);
}

.card-header h3 {
  font-size: 16px;
  font-weight: 700;
  color: #1f2937;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 8px;
}

.card-header .mdi {
  color: var(--hs-primary);
  font-size: 20px;
}

.resource-empty {
  padding: 40px 20px;
  text-align: center;
  color: #9ca3af;
}

.resource-empty .mdi {
  font-size: 40px;
  margin-bottom: 12px;
  display: block;
}

.events-list {
  max-height: 400px;
  overflow-y: auto;
}

.event-item {
  padding: 16px 20px;
  border-bottom: 1px solid #e5e7eb;
  display: flex;
  gap: 12px;
  align-items: flex-start;
  transition: background 150ms ease;
}

.event-item:last-child {
  border-bottom: none;
}

.event-item:hover {
  background: #f9fafb;
}

.event-date-badge {
  background: var(--hs-primary-bg);
  padding: 8px 12px;
  border-radius: 8px;
  text-align: center;
  min-width: 50px;
  flex-shrink: 0;
}

.date-month {
  font-size: 10px;
  font-weight: 600;
  color: var(--hs-primary);
  text-transform: uppercase;
}

.date-day {
  font-size: 16px;
  font-weight: 700;
  color: var(--hs-primary-dark);
}

.event-details {
  flex: 1;
}

.event-title {
  font-size: 14px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 4px;
}

.event-type {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 500;
  text-transform: capitalize;
}

.inventory-list {
  max-height: 400px;
  overflow-y: auto;
}

.inventory-item {
  padding: 14px 20px;
  border-bottom: 1px solid #e5e7eb;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background 150ms ease;
}

.inventory-item:last-child {
  border-bottom: none;
}

.inventory-item:hover {
  background: #f9fafb;
}

.inventory-info {
  flex: 1;
}

.inventory-name {
  font-size: 13px;
  font-weight: 600;
  color: #1f2937;
  margin-bottom: 2px;
}

.inventory-quantity {
  font-size: 12px;
  color: #6b7280;
}

.status-badge {
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 600;
  white-space: nowrap;
}

.status-low {
  background: #fee2e2;
  color: #991b1b;
}

.status-moderate {
  background: #fef3c7;
  color: #92400e;
}

.status-good {
  background: #dcfce7;
  color: #166534;
}

/* New Stats Grid for Population Stats Card */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 16px;
}

.stat-mini {
  background: white;
  padding: 16px;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  text-align: center;
  transition: all 200ms ease;
}

.stat-mini:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.stat-value {
  font-size: 24px;
  font-weight: 800;
  color: var(--hs-primary);
  line-height: 1;
  margin-bottom: 4px;
}

.stat-desc {
  font-size: 11px;
  color: #6b7280;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  margin-bottom: 4px;
}

.stat-percent {
  font-size: 12px;
  font-weight: 600;
}

.classification-mini-grid {
  grid-column: 1 / -1;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 8px;
  margin-top: 8px;
}

.classification-mini {
  background: white;
  padding: 8px 12px;
  border-radius: 6px;
  border: 1px solid #e5e7eb;
  text-align: center;
}

.mini-value {
  font-size: 14px;
  font-weight: 700;
  color: var(--hs-primary);
  line-height: 1;
}

.mini-label {
  font-size: 9px;
  color: #6b7280;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.2px;
  margin-top: 2px;
}

/* CTA Section */
.cta-section {
  max-width: 1200px;
  margin: 0 auto;
  padding: 80px 24px;
  background: linear-gradient(135deg, var(--hs-primary-bg) 0%, #dcfce7 100%);
  border-radius: 20px;
  text-align: center;
  margin-bottom: 60px;
}

.cta-content {
  max-width: 600px;
  margin: 0 auto;
}

.cta-section h2 {
  font-size: 36px;
  font-weight: 800;
  color: #1b5e20;
  margin: 0 0 16px;
  letter-spacing: -0.5px;
}

.cta-section p {
  font-size: 16px;
  color: #2e7d32;
  margin: 0 0 24px;
  line-height: 1.6;
}

/* Modern Footer */
.modern-footer {
  background: linear-gradient(135deg, #1f2937 0%, #111827 100%);
  color: white;
  padding: 60px 24px 30px;
  margin-top: 80px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 48px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-section {
  display: flex;
  flex-direction: column;
}

.footer-section:first-child {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.footer-logo {
  width: 60px;
  height: 60px;
  object-fit: contain;
  opacity: 0.9;
  margin-bottom: 12px;
  background: rgba(255, 255, 255, 0.1);
  padding: 6px;
  border-radius: 8px;
}

.footer-text {
  font-size: 13px;
  color: #d1d5db;
  margin: 0;
  line-height: 1.6;
}

.footer-section h4 {
  font-size: 15px;
  font-weight: 700;
  margin: 0 0 16px;
  letter-spacing: -0.3px;
  color: #f3f4f6;
}

.footer-section p {
  font-size: 13px;
  color: #d1d5db;
  margin: 0 0 8px;
  line-height: 1.6;
}

.footer-section p:last-child {
  margin-bottom: 0;
}

.footer-bottom {
  max-width: 1400px;
  margin: 0 auto;
  padding-top: 30px;
  text-align: center;
}

.footer-bottom p {
  font-size: 12px;
  color: #9ca3af;
  margin: 0;
  letter-spacing: 0.3px;
}

/* =====================
   RESPONSIVE DESIGN
   ===================== */
@media (max-width: 1024px) {
  .modern-hero .hero-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .hero-title {
    font-size: 36px;
  }

  .metrics-section {
    grid-template-columns: repeat(2, 1fr);
  }

  .features-grid {
    grid-template-columns: 1fr;
  }

  .inventory-events-grid {
    grid-template-columns: 1fr;
  }

  .footer-content {
    grid-template-columns: repeat(2, 1fr);
    gap: 32px;
  }
}

@media (max-width: 768px) {
  .modern-navbar {
    padding: 10px 16px;
  }

  .navbar-container {
    padding: 10px 16px;
  }

  .navbar-title {
    font-size: 16px;
  }

  .modern-hero {
    padding: 50px 16px;
  }

  .hero-title {
    font-size: 28px;
  }

  .hero-subtitle {
    font-size: 15px;
  }

  .hero-cta {
    flex-direction: column;
    width: 100%;
  }

  .hero-cta button {
    width: 100%;
  }

  .hero-visual {
    display: none;
  }

  .metrics-section {
    grid-template-columns: repeat(2, 1fr);
    padding: 40px 16px;
  }

  .features-section {
    padding: 60px 16px;
  }

  .features-grid {
    grid-template-columns: 1fr;
  }

  .overview-section {
    display: none;
  }

  .section-title {
    font-size: 24px;
  }

  .inventory-events-section {
    padding: 60px 16px;
  }

  .inventory-events-grid {
    grid-template-columns: 1fr;
  }

  .cta-section {
    padding: 50px 16px;
    margin-bottom: 40px;
  }

  .cta-section h2 {
    font-size: 24px;
  }

  .modern-footer {
    padding: 40px 16px 20px;
    margin-top: 60px;
  }

  .footer-content {
    grid-template-columns: 1fr;
    gap: 32px;
  }
}

@media (max-width: 480px) {
  .navbar-title {
    display: none;
  }

  .navbar-logo {
    width: 36px;
    height: 36px;
  }

  .hero-title {
    font-size: 22px;
  }

  .hero-subtitle {
    font-size: 14px;
  }

  .metrics-section {
    grid-template-columns: 1fr;
    gap: 16px;
    padding: 30px 16px;
  }

  .metric-item {
    padding: 20px 16px;
  }

  .metric-number {
    font-size: 28px;
  }

  .section-title {
    font-size: 20px;
  }

  .section-subtitle {
    font-size: 13px;
  }

  .feature-card {
    padding: 20px 16px;
  }

  .feature-card h3 {
    font-size: 16px;
  }

  .feature-list {
    gap: 6px;
  }

  .feature-list li {
    font-size: 12px;
  }

  .overview-card {
    padding: 20px 16px;
  }

  .cta-section {
    border-radius: 12px;
    padding: 40px 16px;
  }

  .cta-section h2 {
    font-size: 20px;
  }

  .cta-section p {
    font-size: 13px;
  }

  .footer-section {
    align-items: flex-start;
  }

  .footer-section h4 {
    font-size: 13px;
    margin-bottom: 12px;
  }

  .footer-section p {
    font-size: 12px;
  }

  .footer-logo {
    width: 50px;
    height: 50px;
  }

  .footer-bottom p {
    font-size: 11px;
  }
}
</style>

