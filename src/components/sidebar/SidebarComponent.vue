<script>
import { mapState } from 'vuex';
import SidebarLink from './SidebarLink';
import { collapsed, toggleSidebar, sidebarWidth } from './state';
import Swal from 'sweetalert2';

export default {
  components: { SidebarLink },
  props: {
    isMobile: {
      type: Boolean,
      default: false
    },
    isMobileSidebarOpen: {
      type: Boolean,
      default: false
    },
    toggleMobileSidebar: {
      type: Function,
      default: null
      }
  },
  setup(props) {
    // Remove local mobile state, use props instead
    return {
      collapsed,
      toggleSidebar,
      sidebarWidth,
      ...props
    };
  },
  computed: {
    ...mapState(['user']),
  },
  mounted() {
    if (!this.user) {
      this.$store.dispatch('fetchUser');
    }
  },
  methods: {
    async logoutHandler(event) {
      event.preventDefault();
      const result = await Swal.fire({
        title: 'Are you sure?',
        text: 'Do you really want to log out?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#188754',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes, log out',
        cancelButtonText: 'Cancel'
      });
      if (result.isConfirmed) {
        this.$router.push('/login');
        // Optionally, clear user state or tokens here if needed
      }
    }
  },
};
</script>

<template>
  <!-- Overlay for mobile -->
  <div v-if="isMobile && isMobileSidebarOpen" class="sidebar-overlay" @click="toggleMobileSidebar"></div>

  <!-- Mobile Toggle Button -->
  <button
    v-if="isMobile && !isMobileSidebarOpen"
    class="mobile-toggle-btn"
    @click="toggleMobileSidebar"
    aria-label="Toggle sidebar"
  >
    <i :class="isMobileSidebarOpen ? 'fas fa-times' : 'fas fa-bars'"></i>
  </button>

  <!-- Sidebar -->
  <div
    class="sidebar"
    :class="{
      'mobile-hidden': isMobile && !isMobileSidebarOpen,
      'mobile-open': isMobile && isMobileSidebarOpen
    }"
    :style="{ width: collapsed ? '70px' : '280px' }"
  >
    <!-- Logo -->
    <div class="logo-container" :style="{ width: collapsed ? '50px' : '280px' }">
      <img src="@/assets/rabguardlogo.png" alt="Logo" class="logo" :style="{ width: collapsed ? '70px' : '150px' }">
    </div>
    <!-- Sidebar Links -->
    <div class="sidebar-links">
      <SidebarLink to="/dashboard" icon="fas fa-tachometer-alt" @click="isMobile ? toggleMobileSidebar() : undefined">Dashboard</SidebarLink>
      <SidebarLink to="/profile" icon="fas fa-user" @click="isMobile ? toggleMobileSidebar() : undefined">Profile</SidebarLink>
      <SidebarLink to="/request" icon="fas fa-chart-line" @click="isMobile ? toggleMobileSidebar() : undefined">Request Record</SidebarLink>
      <SidebarLink to="/vaccine" icon="fas fa-syringe" @click="isMobile ? toggleMobileSidebar() : undefined">Vaccine Record</SidebarLink>
      <SidebarLink to="/previous" icon="fas fa-history" @click="isMobile ? toggleMobileSidebar() : undefined">History</SidebarLink>
    </div>
    <!-- Logout -->
    <div>
      <SidebarLink to="#" icon="fas fa-sign-out-alt" @click="logoutHandler">Logout</SidebarLink>
    </div>
    <span
        class="collapse-icon"
        :class="{ 'rotate-180': collapsed }"
        @click="toggleSidebar"
      v-if="!isMobile"
      >
        <i class="fas fa-angle-double-left"></i>
      </span>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&display=swap');

.sidebar {
  color: #ffffff;
  background-color: #188754;
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: 250px;
  display: flex;
  flex-direction: column;
  transition: transform 0.3s ease, width 0.3s ease, left 0.3s ease;
  z-index: 2001;
  font-family: 'Quicksand', sans-serif;
  box-shadow: 2px 0 10px rgba(0, 0, 0, 0.1);
}

.sidebar.collapsed {
  width: 70px;
}

.sidebar.mobile-hidden {
  left: -300px;
  box-shadow: none;
  pointer-events: none;
}

.sidebar.mobile-open {
  left: 0;
  box-shadow: 2px 0 10px rgba(0,0,0,0.15);
}

.sidebar-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.3);
  z-index: 2000;
}

.logo-container {
  text-align: center;
  padding: 1.5rem 0;
  margin-bottom: 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.logo {
  width: 150px;
  height: auto;
  transition: width 0.3s ease;
}

.collapse-btn {
  background-color: transparent;
  color: white;
  border: none;
  cursor: pointer;
  padding: 10px;
  margin-left: auto;
  margin-right: auto;
}

.sidebar-links {
  display: flex;
  flex-direction: column;
  flex: 1;
  justify-content: center;
  padding: 24px 0;
}

.sidebar-link {
  display: flex;
  align-items: center;
  padding: 22px 18px;
  text-decoration: none;
  color: white;
  transition: all 0.3s ease;
  font-family: 'Quicksand', sans-serif;
  font-size: 1.22rem;
  font-weight: 600;
  border-radius: 10px;
}

.sidebar-link:hover {
  background-color: #157347;
}

.link.active {
  background-color: rgba(255, 255, 255, 0.15);
}

.separator {
  height: 1px;
  background-color: rgba(255, 255, 255, 0.1);
  margin: 0.5rem 1rem;
}

.mobile-toggle-btn {
  position: fixed;
  z-index: 2100;
  top: 5px;
  left: 10px;
  background-color: transparent;
  color: #000;
  border: none;
  padding: 0.5em 1em;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1em;
  font-family: 'Quicksand', sans-serif;
  box-shadow: none;
  transition: all 0.3s ease;
}

.mobile-toggle-btn:hover {
  background-color: rgba(0,0,0,0.04);
  color: #000;
  transform: translateY(-1px);
}

.collapse-icon {
  margin-top: auto;
  padding: 1rem;
  color: rgba(255, 255, 255, 0.7);
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1.2rem;
  text-align: center;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.collapse-icon:hover {
  color: white;
  background-color: #157347;
}

.rotate-180 {
  transform: rotate(180deg);
}

@media (max-width: 768px) {
  .sidebar {
    width: 250px;
    left: -300px;
    box-shadow: none;
    pointer-events: none;
    transition: left 0.3s cubic-bezier(0.4,0,0.2,1), box-shadow 0.3s;
    overflow-y: auto;
    max-height: 100vh;
  }
  .sidebar.mobile-open {
    left: 0;
    pointer-events: auto;
    box-shadow: 2px 0 10px rgba(0,0,0,0.15);
  }
  .sidebar.mobile-hidden {
    left: -300px;
    pointer-events: none;
    box-shadow: none;
  }
  .mobile-toggle-btn {
    display: block;
  }
  .collapse-icon {
    display: none;
  }
  .logo {
    width: 120px;
  }
  .logo-container {
    padding: 1rem 0;
  }
  .sidebar-link {
    padding: 12px 15px;
    font-size: 0.95rem;
  }
}

@media (min-width: 769px) {
  .sidebar {
    left: 0;
    pointer-events: auto;
    width: 280px;
    box-shadow: 2px 0 10px rgba(0, 0, 0, 0.1);
  }
  .mobile-toggle-btn {
    display: none;
  }
}

@media (max-width: 480px) {
  .sidebar {
    width: 200px;
  }
  .logo {
    width: 100px;
  }
  .sidebar-link {
    padding: 10px 15px;
    font-size: 0.9rem;
  }
}
</style>
