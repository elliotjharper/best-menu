<template>
  <div
    class="side-menu"
    :class="{ expanded: isExpanded }"
    @mouseenter="isExpanded = true"
    @mouseleave="handleMenuLeave"
  >
    <div class="menu-header">
      <span class="header-icon">◆</span>
      <transition name="fade">
        <span v-if="isExpanded" class="header-text">Menu</span>
      </transition>
    </div>

    <div class="menu-items">
      <div
        v-for="(item, index) in menuItems"
        :key="item.name"
        class="menu-item-group"
        @mouseleave="handleItemLeave"
      >
        <!-- Root item -->
        <div
          class="menu-item"
          :class="{
            active: activeItem === index,
          }"
        >
          <span
            class="menu-icon"
            v-html="item.icon"
            @mouseenter="handleItemLeave"
          ></span>
          <transition name="slide-label">
            <span
              v-if="isExpanded"
              class="menu-label"
              :class="{
                'label-hidden': hoveredItem !== null && hoveredItem !== index,
              }"
              @mouseenter="handleItemHover(index)"
              >{{ item.name }}</span
            >
          </transition>
        </div>

        <!-- Submenu -->
        <transition name="submenu">
          <div
            v-if="
              hoveredItem === index && item.children && item.children.length
            "
            class="submenu"
            @mouseenter="handleItemHover(index)"
          >
            <div
              v-for="child in item.children"
              :key="child.name"
              class="submenu-item"
            >
              <span class="submenu-icon" v-html="child.icon"></span>
              <span class="submenu-label">{{ child.name }}</span>
            </div>
          </div>
        </transition>
      </div>
    </div>

    <div class="menu-footer">
      <div class="menu-item">
        <span class="menu-icon">⚙</span>
        <transition name="slide-label">
          <span
            v-if="isExpanded"
            class="menu-label"
            :class="{ 'label-hidden': hoveredItem !== null }"
            >Settings</span
          >
        </transition>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const isExpanded = ref(false);
const hoveredItem = ref(null);
const activeItem = ref(null);

const menuItems = ref([
  {
    name: "Dashboard",
    icon: "&#9632;", // ■
    children: [
      { name: "Overview", icon: "○" },
      { name: "Analytics", icon: "◎" },
      { name: "Reports", icon: "◇" },
    ],
  },
  {
    name: "Projects",
    icon: "&#9654;", // ▶
    children: [
      { name: "Active", icon: "●" },
      { name: "Archived", icon: "◻" },
      { name: "Templates", icon: "◈" },
      { name: "Imports", icon: "↓" },
    ],
  },
  {
    name: "Team",
    icon: "&#9829;", // ♥
    children: [
      { name: "Members", icon: "◉" },
      { name: "Roles", icon: "⊞" },
      { name: "Invitations", icon: "✉" },
    ],
  },
  {
    name: "Messages",
    icon: "&#9993;", // ✉
    children: [
      { name: "Inbox", icon: "▼" },
      { name: "Sent", icon: "▲" },
      { name: "Drafts", icon: "✎" },
      { name: "Trash", icon: "✕" },
    ],
  },
  {
    name: "Calendar",
    icon: "&#9783;", // ☷
    children: [
      { name: "Schedule", icon: "◧" },
      { name: "Events", icon: "★" },
      { name: "Reminders", icon: "⏰" },
    ],
  },
  {
    name: "Storage",
    icon: "&#9881;", // ⚙
    children: [
      { name: "Files", icon: "📄" },
      { name: "Uploads", icon: "↑" },
      { name: "Shared", icon: "⇌" },
    ],
  },
]);

function handleItemHover(index) {
  hoveredItem.value = index;
  activeItem.value = index;
}

function handleItemLeave() {
  hoveredItem.value = null;
}

function handleMenuLeave() {
  isExpanded.value = false;
  hoveredItem.value = null;
  activeItem.value = null;
}
</script>

<style scoped>
.side-menu {
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  width: 68px;
  background: linear-gradient(180deg, #0f0f1a 0%, #1a1a2e 50%, #16213e 100%);
  display: flex;
  flex-direction: column;
  transition: width 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 1000;
  overflow: visible;
  box-shadow: 4px 0 24px rgba(0, 0, 0, 0.4);
  border-right: 1px solid rgba(255, 255, 255, 0.06);
}

.side-menu.expanded {
  width: 182px;
}

/* Header */
.menu-header {
  display: flex;
  align-items: center;
  padding: 20px 20px 16px;
  gap: 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  margin-bottom: 8px;
}

.header-icon {
  font-size: 24px;
  color: #7c5cfc;
  min-width: 28px;
  text-align: center;
  filter: drop-shadow(0 0 8px rgba(124, 92, 252, 0.5));
}

.header-text {
  font-size: 18px;
  font-weight: 700;
  color: #e0e0ff;
  white-space: nowrap;
  letter-spacing: 1px;
  text-transform: uppercase;
}

/* Menu items container */
.menu-items {
  flex: 1;
  overflow: visible;
  padding: 4px 0;
}

.menu-items::-webkit-scrollbar {
  width: 3px;
}

.menu-items::-webkit-scrollbar-thumb {
  background: rgba(124, 92, 252, 0.3);
  border-radius: 10px;
}

/* Menu item */
.menu-item-group {
  position: relative;
}

.menu-item {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  gap: 14px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  opacity: 1;
  transform: translateX(0);
  max-height: 50px;
}

.menu-item:hover {
  background: rgba(124, 92, 252, 0.1);
}

.menu-item.active {
  background: rgba(124, 92, 252, 0.15);
}

.menu-item.active::before {
  content: "";
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 60%;
  background: #7c5cfc;
  border-radius: 0 4px 4px 0;
  box-shadow: 0 0 12px rgba(124, 92, 252, 0.6);
}

.menu-item.hidden {
  opacity: 0;
  max-height: 0;
  padding-top: 0;
  padding-bottom: 0;
  transform: translateX(-20px);
  pointer-events: none;
  overflow: hidden;
}

/* Icons */
.menu-icon {
  font-size: 20px;
  min-width: 28px;
  text-align: center;
  color: rgba(255, 255, 255, 0.55);
  transition: all 0.3s ease;
}

.menu-item:hover .menu-icon,
.menu-item.active .menu-icon {
  color: #7c5cfc;
  filter: drop-shadow(0 0 6px rgba(124, 92, 252, 0.4));
}

/* Labels */
.menu-label {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
  white-space: nowrap;
  font-weight: 500;
  letter-spacing: 0.3px;
  transition:
    opacity 0.25s ease,
    color 0.25s ease;
}

.menu-label.label-hidden {
  opacity: 0.25;
}

.menu-item:hover .menu-label {
  color: #fff;
}

/* Submenu */
.submenu {
  position: absolute;
  left: 100%;
  top: 0;
  min-width: 200px;
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  border: 1px solid rgba(124, 92, 252, 0.15);
  border-radius: 0;
  padding: 8px 0;
  margin-left: 0;
  box-shadow: 8px 4px 24px rgba(0, 0, 0, 0.4);
  z-index: 100;
}

.submenu-item {
  display: flex;
  align-items: center;
  padding: 10px 20px;
  gap: 12px;
  cursor: pointer;
  transition: all 0.25s ease;
  white-space: nowrap;
}

.submenu-item:hover {
  background: rgba(124, 92, 252, 0.12);
  border-radius: 8px;
  margin: 0 6px;
  padding: 10px 14px;
}

.submenu-icon {
  font-size: 14px;
  min-width: 20px;
  text-align: center;
  color: rgba(255, 255, 255, 0.4);
  transition: color 0.2s ease;
}

.submenu-item:hover .submenu-icon {
  color: #a78bfa;
}

.submenu-label {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.6);
  white-space: nowrap;
  font-weight: 400;
  transition: color 0.2s ease;
}

.submenu-item:hover .submenu-label {
  color: #e0e0ff;
}

/* Footer */
.menu-footer {
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  padding: 8px 0;
}

/* === Transitions === */

/* Fade for header text */
.fade-enter-active {
  transition: opacity 0.3s ease 0.15s;
}
.fade-leave-active {
  transition: opacity 0.15s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Slide for labels */
.slide-label-enter-active {
  transition:
    opacity 0.3s ease 0.1s,
    transform 0.3s ease 0.1s;
}
.slide-label-leave-active {
  transition:
    opacity 0.15s ease,
    transform 0.15s ease;
}
.slide-label-enter-from {
  opacity: 0;
  transform: translateX(-8px);
}
.slide-label-leave-to {
  opacity: 0;
  transform: translateX(-8px);
}

/* Submenu slide */
.submenu-enter-active {
  transition:
    opacity 0.25s ease,
    transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}
.submenu-leave-active {
  transition:
    opacity 0.15s ease,
    transform 0.15s ease;
}
.submenu-enter-from {
  opacity: 0;
  transform: translateX(-8px);
}
.submenu-leave-to {
  opacity: 0;
  transform: translateX(-8px);
}
</style>
