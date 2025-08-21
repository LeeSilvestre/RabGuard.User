<template>
  <div id="app">
    <div class="app-container">
    <HeaderComponent v-if="!isRestrictedPage" />
      <Sidebar
        v-if="!isRestrictedPage"
        :is-mobile="isMobile"
        :is-mobile-sidebar-open="isMobileSidebarOpen"
        :toggle-mobile-sidebar="toggleMobileSidebar"
      />
      <main class="main-content" :style="{ marginLeft: contentMargin }" v-if="!isRestrictedPage">
      <router-view />
      </main>
      <router-view v-else />
    </div>
  </div>
</template>

<script>
import Sidebar from '@/components/sidebar/SidebarComponent';
import { sidebarWidth, collapsed } from '@/components/sidebar/state';
import HeaderComponent from '@/components/HeaderComponent';
import { computed, ref, onMounted, onUnmounted } from 'vue';

export default {
  components: { Sidebar, HeaderComponent },
  setup() {
    const isMobile = ref(window.innerWidth <= 768);
    const isMobileSidebarOpen = ref(false);

    function handleResize() {
      isMobile.value = window.innerWidth <= 768;
      if (!isMobile.value) {
        isMobileSidebarOpen.value = false; // Close mobile sidebar on desktop
      }
    }

    function toggleMobileSidebar() {
      isMobileSidebarOpen.value = !isMobileSidebarOpen.value;
    }

    onMounted(() => {
      window.addEventListener('resize', handleResize);
    });
    onUnmounted(() => {
      window.removeEventListener('resize', handleResize);
    });

    return {
      sidebarWidth,
      isMobile,
      isMobileSidebarOpen,
      toggleMobileSidebar,
      contentMargin: computed(() => {
        if (isMobile.value) {
          return '0'; // Always 0 on mobile
        }
        return collapsed.value ? '70px' : '280px';
      })
    };
  },
  computed: {
    isRestrictedPage() {
      // Check if the current route is the landing page or login page
      return this.$route.path === '/' || this.$route.path === '/login';
    },
  },
};
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&display=swap');

html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow-x: hidden;
  position: relative;
}

#app {
  font-family: 'Quicksand', Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  height: 100%;
  width: 100%;
  position: relative;
}

.app-container {
  position: relative;
  height: 100%;
  width: 100%;
  overflow-x: hidden;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

.main-content {
  transition: margin-left 0.3s ease;
  padding: 20px;
  height: calc(100% - 60px);
  margin-top: 60px;
  position: relative;
  z-index: 1;
  overflow-x: hidden;
}

#nav {
  padding: 30px;
}

#nav a {
  font-weight: bold;
  color: #2c3e50;
}

#nav a.router-link-exact-active {
  color: #42b983;
}

body {
  box-sizing: border-box;
  background-color: #f7f8f9;
}

* {
  box-sizing: inherit;
}

/* Responsive Styles */
@media (max-width: 1024px) {
  .main-content {
    padding: 15px;
  }
}

@media (max-width: 768px) {
  .main-content {
    padding: 12px;
    margin-top: 50px;
    height: calc(100% - 50px);
  }

  .app-container {
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
  }
}

@media (max-width: 480px) {
  .main-content {
    padding: 10px;
    margin-top: 45px;
    height: calc(100% - 45px);
  }

  html, body {
    overflow-x: hidden;
    position: fixed;
    width: 100%;
  }

  .app-container {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
  }
}

.swal2-container {
  z-index: 3000 !important;
}
.swal2-popup {
  font-family: 'Quicksand', sans-serif !important;
}
</style>
