<script setup>
import SideMenu from './components/SideMenu.vue'
</script>

<template>
  <div class="app-layout">
    <SideMenu />
    <main class="main-content">
      <div class="hero">
        <h1>best-side-menu<span class="accent">0evar</span></h1>
        <p class="subtitle">Hover the menu on the left to explore</p>
        <div class="instructions">
          <div class="step">
            <span class="step-number">1</span>
            <span>Hover the sidebar to reveal labels</span>
          </div>
          <div class="step">
            <span class="step-number">2</span>
            <span>Hover a menu item to see its submenu</span>
          </div>
          <div class="step">
            <span class="step-number">3</span>
            <span>Other root items fade away ✨</span>
          </div>
        </div>
      </div>
      <div class="grid">
        <div class="card" v-for="i in 6" :key="i">
          <div class="card-shimmer"></div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-layout {
  display: flex;
  min-height: 100vh;
}

.main-content {
  margin-left: 68px;
  flex: 1;
  padding: 60px 48px;
  transition: margin-left 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.hero {
  margin-bottom: 60px;
}

h1 {
  font-size: 48px;
  font-weight: 800;
  color: #e0e0ff;
  margin-bottom: 12px;
  letter-spacing: -1px;
}

.accent {
  background: linear-gradient(135deg, #7c5cfc, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  font-size: 18px;
  color: rgba(255, 255, 255, 0.45);
  margin-bottom: 40px;
}

.instructions {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

.step {
  display: flex;
  align-items: center;
  gap: 12px;
  background: rgba(124, 92, 252, 0.08);
  border: 1px solid rgba(124, 92, 252, 0.15);
  border-radius: 12px;
  padding: 14px 20px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 14px;
}

.step-number {
  background: linear-gradient(135deg, #7c5cfc, #a78bfa);
  color: white;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 13px;
  flex-shrink: 0;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.card {
  height: 180px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  overflow: hidden;
  position: relative;
}

.card-shimmer {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(124, 92, 252, 0.04) 50%,
    transparent 100%
  );
  animation: shimmer 3s ease-in-out infinite;
}

@keyframes shimmer {
  0%, 100% { transform: translateX(-100%); }
  50% { transform: translateX(100%); }
}
</style>
