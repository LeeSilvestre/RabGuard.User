<template>
  <header class="header-bar">
    <div class="header-content" :style="{ marginLeft: headerMargin }">
      <div class="header-left">
        <i class="fas fa-clock"></i>
        <p class="date-text">{{ currentDate }}</p>
      </div>
      <div class="username">
        <!-- Dynamically display the username -->
        <p class="user-text">{{ user?.fname || 'Guest' }}</p>
      </div>
    </div>
  </header>
</template>

<script>
import { mapState } from 'vuex';
import { collapsed } from './sidebar/state';

export default {
  name: 'PatientsList',
  data() {
    return {
      patients: [],
      currentDate: ''
    };
  },
  computed: {
    ...mapState(["user"]),
    loggedInPatient() {
      if (this.user && this.patients) {
        return this.patients.find(patient => patient.user_id === this.user.user_id) || {};
      }
      return {};
    },
    headerMargin() {
      return collapsed.value ? '70px' : '280px';
    }
  },
  mounted() {
    this.updateTime();
    setInterval(this.updateTime, 1000);
  },
  methods: {
    updateTime() {
      const date = new Date();
      const options = { 
        weekday: 'long', year: 'numeric', month: 'long', day: 'numeric', 
        hour: 'numeric', minute: 'numeric', second: 'numeric' 
      };
      this.currentDate = date.toLocaleDateString('en-US', options);
    }
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&display=swap');

.header-bar {
  margin-top: 0;
  display: flex;
  align-items: center;
  background-color: #ffffff;
  color: #2c3e50;
  width: 100%;
  height: auto;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  padding: 0 24px;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  transition: all 0.3s ease;
  font-family: 'Quicksand', sans-serif;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  padding: 15px 0;
  transition: margin-left 0.3s ease;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 16px;
}

.header-bar i {
  font-size: 22px;
  color: #3498db;
  transition: color 0.3s ease;
}

.header-bar .username {
  background-color: #f8f9fa;
  padding: 8px 16px;
  border-radius: 20px;
  transition: all 0.3s ease;
}

.header-bar .username:hover {
  background-color: #e9ecef;
  transform: translateY(-1px);
}

.header-bar p {
  margin: 0;
  font-family: 'Quicksand', sans-serif;
}

.date-text {
  font-size: 18px;
  font-weight: 500;
  color: #6c757d;
  letter-spacing: 0.3px;
}

.user-text {
  font-size: 16px;
  font-weight: 600;
  color: #2c3e50;
  letter-spacing: 0.2px;
}

/* Responsive styling */
@media (max-width: 1024px) {
  .header-content {
    margin-left: 70px !important;
    padding: 12px 0;
  }

  .header-bar i {
    font-size: 20px;
  }

  .date-text {
    font-size: 16px;
  }

  .user-text {
    font-size: 15px;
  }
}

@media (max-width: 768px) {
  .header-bar {
    padding: 0 16px;
  }

  .header-content {
    margin-left: 70px !important;
    padding: 10px 0;
  }

  .header-bar i {
    font-size: 18px;
  }

  .date-text {
    font-size: 14px;
  }

  .user-text {
    font-size: 14px;
  }

  .header-bar .username {
    padding: 6px 12px;
  }
}

@media (max-width: 480px) {
  .header-bar {
    padding: 0 12px;
  }

  .header-content {
    margin-left: 70px !important;
    padding: 8px 0;
  }

  .header-bar i {
    font-size: 16px;
  }

  .date-text {
    font-size: 12px;
  }

  .user-text {
    font-size: 12px;
  }

  .header-bar .username {
    padding: 4px 10px;
  }
}
@media (min-width: 768px) {
  .form-column {
    flex: 1 1 45%; /* Two columns on larger screens */
  }

  .profile-card {
    flex: 1 1 calc(45% - 1rem); /* Two cards per row on tablets */
  }
}

@media (max-width: 767px) {
  .bg-title {
    font-size: 50px; /* Smaller background title */
    margin-left: 5%;
  }

  .top-container {
    margin-left: 0; /* Adjust for smaller screens */
  }

  .patient .text {
    font-size: 1rem; /* Reduce font size */
  }

  .cards-container {
    flex-direction: column; /* Stack cards on small screens */
  }
}
</style>
