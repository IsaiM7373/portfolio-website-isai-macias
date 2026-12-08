<script setup>
import { ref, onMounted } from 'vue'

const activeTab = ref('home')
const contentPane = ref(null)

const sections = [
  { id: 'home', title: 'Home' },
  { id: 'about', title: 'About Me' },
  { id: 'portfolio', title: 'Portfolio' }
]

const navigateTo = (sectionId) => {
  activeTab.value = sectionId
  // Return to the top of the page on every tab change (mobile scrolls the window, desktop scrolls the pane)
  window.scrollTo({ top: 0 })
  contentPane.value?.scrollTo({ top: 0 })
}

const GITHUB_USERNAME = 'IsaiM7373'
const TARGET_REPO_NAME = 'portfolio-website-isai-macias'

const projectRepo = ref(null)
const isLoading = ref(true)
const error = ref(null)

const fetchSpecificRepo = async () => {
  isLoading.value = true
  error.value = null
  try {
    const response = await fetch(`https://api.github.com/repos/${GITHUB_USERNAME}/${TARGET_REPO_NAME}`)
    if (!response.ok) {
      throw new Error(
        response.status === 403
          ? 'GitHub is rate-limiting requests right now. Please try again in a few minutes.'
          : 'Could not load the repository from GitHub.'
      )
    }
    projectRepo.value = await response.json()
  } catch (err) {
    error.value =
      err instanceof TypeError
        ? 'Network error. Check your connection and try again.'
        : err.message
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  fetchSpecificRepo()
})

// Format the date "Nov 6, 2026")
const formatDate = (dateString) => {
  if (!dateString) return ''
  return new Date(dateString).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}
</script>

<template>
  <div class="split-pane-layout">

    <!-- Sidebar (compact sticky header on mobile) -->
    <aside class="sidebar">
      <div class="identity">
        <img src="./assets/me.jpg" alt="Isai Macias" class="profile-avatar" />
        <div>
          <h1 class="name">Isai Macias</h1>
          <p class="descrip">Future Network Admin</p>
        </div>
      </div>

      <nav aria-label="Main">
        <ul>
          <li
            v-for="section in sections"
            :key="section.id"
            :class="{ active: activeTab === section.id }"
          >
            <a
              href="#"
              :aria-current="activeTab === section.id ? 'page' : undefined"
              @click.prevent="navigateTo(section.id)"
            >
              {{ section.title }}
            </a>
          </li>
        </ul>
      </nav>
    </aside>

    <main ref="contentPane" class="content-pane">
      <Transition name="page" mode="out-in">

        <!-- Home -->
        <section v-if="activeTab === 'home'" key="home" class="page-view">
          <h2 class="page-title hero-title">Welcome</h2>
          <p class="intro-text">
            Welcome to my professional portfolio. Here you will find my journey towards network administration, my ongoing projects, and my hands-on experience in tech infrastructure.
          </p>

          <div class="actions">
            <button class="btn btn-primary" @click="navigateTo('portfolio')">View my project</button>
            <button class="btn btn-ghost" @click="navigateTo('about')">About me</button>
          </div>

          <div class="highlight-box">
            <h3>Current Focus</h3>
            <ul class="tag-list">
              <li class="tag">Studying CompTIA Network+</li>
              <li class="tag">Networking Fundamentals</li>
              <li class="tag">System Configuration</li>
            </ul>
          </div>
        </section>

        <!-- About -->
        <section v-else-if="activeTab === 'about'" key="about" class="page-view">
          <h2 class="page-title">About Me</h2>
          <p class="intro-text">
            I am on track to becoming a network administrator. I am taking definitive steps to achieve this goal, and while it is a long journey, I am confident in my path. Currently studying for my CompTIA Network+ certification while breaking into the tech world, inspired by Mr. Fox.
          </p>

          <div class="about-grid">
            <div class="card">
              <h3>Education &amp; Goals</h3>
              <p>Targeting CompTIA Network+ and CCNA certifications to specialize in enterprise network architecture and security administration.</p>
            </div>
            <div class="card">
              <h3>Technical Interests</h3>
              <p>Subnetting, routing protocols (OSPF, BGP), firewall configurations, switch management, and network troubleshooting.</p>
            </div>
          </div>
        </section>

        <!-- Portfolio -->
        <section v-else-if="activeTab === 'portfolio'" key="portfolio" class="page-view">
          <h2 class="page-title">Portfolio Project</h2>
          <p class="intro-text">Automatically fetching this project's repository details live from GitHub.</p>

          <!-- Skeleton loader -->
          <div v-if="isLoading" class="skeleton" role="status" aria-label="Loading repository">
            <span class="sk-line w40"></span>
            <span class="sk-line w90"></span>
            <span class="sk-line w60"></span>
          </div>

          <!-- Friendly error + retry -->
          <div v-else-if="error" class="status-card error" role="alert">
            <p>{{ error }}</p>
            <button class="btn btn-ghost" @click="fetchSpecificRepo">Retry</button>
          </div>

          <!-- Repo card -->
          <div v-else-if="projectRepo" class="repo-grid">
            <div class="repo-card wide-card">
              <div class="repo-header">
                <h3>
                  <a :href="projectRepo.html_url" target="_blank" rel="noopener noreferrer">
                    {{ projectRepo.name }}
                  </a>
                </h3>
                <span v-if="projectRepo.language" class="lang-tag">{{ projectRepo.language }}</span>
              </div>

              <p class="repo-desc">
                {{ projectRepo.description || 'No description provided for this repository.' }}
              </p>

              <div class="repo-footer">
                <span class="repo-meta">
                  <span>★ {{ projectRepo.stargazers_count }}</span>
                  <span>⑂ {{ projectRepo.forks_count }}</span>
                  <span>Updated {{ formatDate(projectRepo.updated_at) }}</span>
                </span>
                <a :href="projectRepo.html_url" target="_blank" rel="noopener noreferrer" class="repo-link">
                  View on GitHub →
                </a>
              </div>
            </div>
          </div>
        </section>

      </Transition>
    </main>
  </div>
</template>

<style scoped>

.split-pane-layout {
  --bg: #0f172a;
  --surface: #1e293b;
  --border: #334155;
  --text: #f8fafc;
  --muted: #94a3b8;
  --accent: #38bdf8;
  --accent-strong: #0284c7;
  --danger: #f87171;
  --radius: 14px;

  display: flex;
  flex-direction: column;
  min-height: 100vh;
  font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.6;
  background-color: var(--bg);
  color: var(--text);
  -webkit-font-smoothing: antialiased;
}

.split-pane-layout *,
.split-pane-layout *::before,
.split-pane-layout *::after {
  box-sizing: border-box;
}

.split-pane-layout :focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
  border-radius: 6px;
}

/* ---------- Sidebar: compact sticky header on mobile ---------- */
.sidebar {
  position: sticky;
  top: 0;
  z-index: 10;
  width: 100%;
  background-color: rgb(30 41 59 / 0.92);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border);
  padding: 0.9rem 1.25rem;
}

.identity {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.profile-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid var(--accent);
}

.name {
  font-size: 1.1rem;
  font-weight: 700;
  margin: 0;
  color: #ffffff;
}

.descrip {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--accent);
  margin: 0;
}

/* Horizontally scrollable nav row */
.sidebar ul {
  display: flex;
  gap: 0.5rem;
  list-style: none;
  padding: 0;
  margin: 0.9rem 0 0;
  overflow-x: auto;
  scrollbar-width: none;
}
.sidebar ul::-webkit-scrollbar { display: none; }

.sidebar a {
  display: block;
  white-space: nowrap;
  padding: 0.55rem 1rem;
  color: #cbd5e1;
  text-decoration: none;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.sidebar a:hover {
  background-color: var(--border);
  color: #ffffff;
}

.sidebar li.active a {
  background-color: var(--accent-strong);
  color: #ffffff;
  font-weight: 600;
}

/* ---------- Content ---------- */
.content-pane {
  flex: 1;
  width: 100%;
  padding: 2rem 1.25rem 4rem;
  background-color: var(--bg);
}

.page-view {
  max-width: 860px;
}

.page-title {
  font-size: clamp(1.9rem, 4vw, 2.75rem);
  line-height: 1.15;
  letter-spacing: -0.02em;
  color: #ffffff;
  margin: 0 0 1rem;
}

.hero-title {
  background: linear-gradient(90deg, #ffffff, var(--accent));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.intro-text {
  color: var(--muted);
  font-size: 1.05rem;
  line-height: 1.7;
  max-width: 62ch;
  margin: 0 0 1.75rem;
}

/* Buttons */
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 2.25rem;
}

.btn {
  padding: 0.7rem 1.25rem;
  border-radius: 10px;
  font-family: inherit;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid transparent;
  transition: background-color 0.2s ease, border-color 0.2s ease;
}
.btn-primary { background: var(--accent-strong); color: #ffffff; }
.btn-primary:hover { background: #0369a1; }
.btn-ghost { background: transparent; color: var(--text); border-color: var(--border); }
.btn-ghost:hover { border-color: var(--accent); }

/* Cards */
.highlight-box,
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 1.5rem;
  border-radius: var(--radius);
  transition: border-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
}

.highlight-box:hover,
.card:hover {
  border-color: var(--accent);
  transform: translateY(-2px);
  box-shadow: 0 12px 30px -14px rgb(56 189 248 / 0.4);
}

.highlight-box h3,
.card h3 {
  color: var(--accent);
  margin: 0 0 0.6rem;
}

.card p {
  color: var(--muted);
  margin: 0;
}

.about-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.25rem;
}

/* Skill chips */
.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

.tag {
  font-size: 0.8rem;
  padding: 0.3rem 0.75rem;
  border-radius: 999px;
  background: rgb(56 189 248 / 0.12);
  color: var(--accent);
  border: 1px solid rgb(56 189 248 / 0.3);
}

/* ---------- Repo card ---------- */
.repo-grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 1.25rem;
}

.repo-card {
  grid-column: span 12;
  background-color: var(--surface);
  border: 1px solid var(--border);
  padding: 1.5rem;
  border-radius: var(--radius);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: border-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
}

.repo-card:hover {
  border-color: var(--accent);
  transform: translateY(-2px);
  box-shadow: 0 12px 30px -14px rgb(56 189 248 / 0.4);
}

.repo-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.75rem;
}

.repo-header h3 { margin: 0; }

.repo-header h3 a {
  color: var(--accent);
  text-decoration: none;
  font-size: 1.25rem;
  overflow-wrap: anywhere;
}
.repo-header h3 a:hover { text-decoration: underline; }

.lang-tag {
  flex-shrink: 0;
  font-size: 0.75rem;
  background-color: #0369a1;
  color: #e0f2fe;
  padding: 0.25rem 0.6rem;
  border-radius: 12px;
}

.repo-desc {
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.6;
  margin: 0 0 1.5rem;
}

.repo-footer {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.85rem;
}

.repo-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  color: var(--muted);
}

.repo-link {
  color: var(--accent);
  text-decoration: none;
  font-weight: 600;
}
.repo-link:hover { text-decoration: underline; }

/* ---------- Loading + error states ---------- */
.skeleton,
.status-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 1.5rem;
}

.skeleton {
  display: grid;
  gap: 0.9rem;
}

.sk-line {
  display: block;
  height: 14px;
  border-radius: 7px;
  background: linear-gradient(90deg, var(--border) 25%, #3f4f68 50%, var(--border) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.4s infinite linear;
}
.w40 { width: 40%; }
.w60 { width: 60%; }
.w90 { width: 90%; }

@keyframes shimmer {
  from { background-position: 200% 0; }
  to { background-position: -200% 0; }
}

.status-card.error {
  border-color: var(--danger);
  display: grid;
  gap: 1rem;
  justify-items: start;
}
.status-card.error p {
  margin: 0;
  color: var(--danger);
}


.page-enter-active,
.page-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.page-enter-from { opacity: 0; transform: translateY(8px); }
.page-leave-to { opacity: 0; }

@media (prefers-reduced-motion: reduce) {
  .split-pane-layout *,
  .split-pane-layout *::before,
  .split-pane-layout *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}


@media (min-width: 768px) {
  .split-pane-layout {
    flex-direction: row;
    height: 100vh;
    overflow: hidden;
  }

  .sidebar {
    position: static;
    flex-shrink: 0;
    width: 280px;
    height: 100vh;
    padding: 2.5rem 1.5rem;
    background-color: var(--surface);
    backdrop-filter: none;
    border-bottom: none;
    border-right: 1px solid var(--border);
    overflow-y: auto;
  }

  .identity {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .profile-avatar {
    width: 110px;
    height: 110px;
    border-width: 3px;
  }

  .name { font-size: 1.6rem; }
  .descrip { font-size: 0.85rem; }

  .sidebar ul {
    flex-direction: column;
    margin-top: 2rem;
    overflow: visible;
  }

  .content-pane {
    height: 100vh;
    overflow-y: auto;
    padding: 3.5rem 3rem 5rem;
  }
}
</style>