<template>
  <div class="page-header">
    <div class="title-banner">
      <h1 class="page-title">
        <i class="fas fa-tachometer-alt page-title-icon"></i>
        Dashboard
        </h1>
            </div>
          </div>
  <div class="dashboard-main">
    <img class="infographic-img" src="@/assets/Rabies_Infographics.png" alt="Animal Bite Infographic">
    <div class="dashboard-right-panel">
      <div class="announcements-section">
        <div class="announcements-header">
          <span class="announcements-icon"><i class="fas fa-bullhorn"></i></span>
          <span class="announcements-title">Announcements</span>
        </div>
        <div v-if="announcements.length" class="announcements-list">
          <div v-for="(announcement, index) in announcements" :key="index" class="announcement-card">
            <div class="announcement-card-content">
              <i class="fas fa-info-circle announcement-card-icon"></i>
              <div class="announcement-message">{{ announcement.message }}</div>
            </div>
            <div v-if="index !== announcements.length - 1" class="announcement-divider"></div>
          </div>
        </div>
        <div v-else class="announcement-empty">
          <i class="fas fa-bullhorn announcement-empty-icon"></i>
          <div class="announcement-empty-text">No Announcement Posted.</div>
            </div>
          </div>
      <div class="important-notices-card">
        <div class="important-notices-header">
          <i class="fas fa-exclamation-triangle important-notices-icon"></i>
          <span class="important-notices-title">Important Notices When Getting a Vaccine</span>
        </div>
        <ul class="important-notices-list">
          <li>Please bring a valid government-issued ID and, if available, your previous vaccination card for verification purposes.</li>
          <li>Arrive at the clinic at least 10 minutes before your scheduled appointment to allow for check-in and screening.</li>
          <li>Wear a face mask at all times and observe proper hand hygiene and social distancing while inside the clinic premises.</li>
          <li>Inform the clinic staff of any allergies, current medications, or underlying medical conditions before receiving the vaccine.</li>
          <li>After vaccination, remain in the observation area for at least 15–30 minutes as advised by the staff to monitor for any immediate reactions.</li>
          <li>Follow all post-vaccination instructions provided by the healthcare team and report any side effects or concerns promptly.</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
  import axios from 'axios';

export default {
  name: 'DashBoard',
  data() {
    return {
      announcements: [],
      queue: [],
    };
  },
  methods: {
    fetchAnnouncements() {
      axios.get('http://192.168.18.14:8000/api/announcement')
        .then((response) => {
          this.announcements = response.data.filter(announcement => announcement.is_active === 0);
        })
        .catch((error) => {
          console.error('Error fetching announcements:', error);
        });
    },
    formatDate(date) {
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      return new Date(date).toLocaleDateString(undefined, options);
    },
  },
  mounted() {
    this.fetchAnnouncements();
  },
};
</script>

<style scoped>
.dashboard {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 10px;
}

.infographic-container {
  display: flex;
  flex-direction: column;
  width: 100%;
  max-width: 1200px;
  margin-left: 10%;
}

.left-container {
  flex: 1;
  text-align: center;
  font-family: Arial, sans-serif;
  margin-right: 10px;
}

h1 {
  color: #2c3e50;
  margin-left: 50px;
}

img {
  max-width: 100%;
  height: auto;
  margin-left: 40px;
}

.right-container {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  width: 100%;
}

.top-container, .bottom-container {
  background-color: #339933;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  color: white;
  font-size: 20px;
  text-align: left;
  margin-top: 80px;
}
.bottom-container{
  margin-bottom: 300px;
}

h2 {
  margin-top: 0;
  color: white;
  font-size: 20px;
}

ul {
  padding-left: 20px;
  list-style-type: disc;
}

/* Card Styles */
.card {
  background-color: white;
  padding: 20px;
  margin-top: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  color: #333;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.card h3 {
  margin-top: 0;
  font-size: 24px;
  color: #2c3e50;
  display: flex;
  align-items: center;
  justify-content: center;
}

.card h3 i {
  margin-right: 10px;
}

.card p {
  font-size: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.status {
  margin-top: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.status i {
  margin-right: 10px;
}

/* Specific styles for the top card icon */
.top-card-icon {
  font-size: 70px; /* Adjust the size as needed */
}

/* Responsive styles */
@media (min-width: 768px) {
  .infographic-container {
    flex-direction: row;
  }

  .right-container {
    width: 50%;
  }

  .top-container, .bottom-container {
    width: 100%;

  }

  .left-container img {
    margin-left: 0;
  }
}

@media (max-width: 767px) {
  .infographic-container {
    flex-direction: column;
    margin-right: 3%;
  }

  .left-container h1 {
    margin-left: 0;
  }

  .left-container img {
    margin-left: 0;
  }

  .right-container {
    width: 100%;
  }

  .top-container, .bottom-container {
    width: 90%;
    margin-left: 0;
    margin-top: 20px;
  }

  .top-container, .bottom-container {
    margin-top: 20px;
  }

  .bottom-container {
    margin-bottom: 20px;
  }
}

.page-header {
  margin-bottom: 0;
  position: relative;
  width: 100%;
}
.title-banner {
  background: linear-gradient(135deg, #188754 0%, #157347 100%);
  padding: 1.5rem 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(24, 135, 84, 0.15);
  position: relative;
  overflow: hidden;
  width: 100%;
  display: flex;
  align-items: center;
  gap: 20px;
}
.title-banner::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(45deg, rgba(255, 255, 255, 0.1) 0%, rgba(255, 255, 255, 0) 100%);
  pointer-events: none;
}
.page-title {
  font-size: 32px;
  font-weight: 700;
  color: white;
  margin: 0;
  letter-spacing: 0.5px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  font-family: 'Quicksand', sans-serif;
  display: flex;
  align-items: center;
  gap: 16px;
}
.page-title-icon {
  font-size: 1.3em;
  margin-right: 8px;
  color: #fff;
  filter: drop-shadow(0 2px 6px rgba(24,135,84,0.18));
}
@media (max-width: 768px) {
  .title-banner {
    padding: 1.25rem 1.5rem;
  }
  .page-title {
    font-size: 24px;
  }
}
@media (max-width: 480px) {
  .title-banner {
    padding: 1rem;
  }
  .page-title {
    font-size: 20px;
  }
}
.infographic-title {
  color: #2c3e50;
  font-size: 2rem;
  font-family: 'Quicksand', sans-serif;
  margin: 32px 0 18px 0;
  text-align: center;
}
.infographic-img {
  display: block;
  max-width: 700px;
  width: 100%;
  height: auto;
  margin: 0 auto 32px auto;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(24,135,84,0.08);
}
.dashboard-right-panel {
  display: flex;
  flex-direction: column;
  gap: 24px;
  width: 100%;
  max-width: 900px;
}
.announcements-section {
  width: 100%;
  max-width: 900px;
  background: #fff;
  padding: 32px 28px 24px 28px;
  border-radius: 18px;
  box-shadow: 0 4px 24px rgba(24, 135, 84, 0.10), 0 1.5px 6px rgba(0,0,0,0.04);
  color: #2c3e50;
  font-size: 2rem;
  text-align: left;
  align-self: stretch;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  border: 1.5px solid #e6e9ef;
  position: relative;
  max-height: 500px;
  min-height: 300px;
}
.announcements-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 18px;
}
.announcements-icon {
  background: linear-gradient(135deg, #188754 0%, #157347 100%);
  color: #fff;
  border-radius: 8px;
  padding: 8px 12px;
  font-size: 1.3rem;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(24,135,84,0.10);
}
.announcements-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: #188754;
  font-family: 'Quicksand', sans-serif;
  letter-spacing: 0.2px;
}
.announcements-list {
  display: flex;
  flex-direction: column;
  gap: 0;
  flex: 1;
}
.announcement-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 16px 0 10px 0;
  position: relative;
  background: #f6fbf7;
  border: 1px solid #e6e9ef;
  border-radius: 8px;
  margin-bottom: 8px;
  height: auto;
  flex: 1;
}
.announcement-card-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  flex: 1;
  height: 100%;
}
.announcement-card-icon {
  color: #188754;
  font-size: 2.2em;
  margin-bottom: 10px;
  margin-top: 0;
}
.announcement-message {
  font-size: 1.5rem;
  font-family: 'Quicksand', sans-serif;
  color: #188754;
  font-weight: 600;
  line-height: 1.5;
  text-align: center;
}
.announcement-divider {
  height: 1px;
  background: #e6e9ef;
  width: 100%;
  position: absolute;
  left: 0;
  bottom: 0;
}
.announcement-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 32px 0 12px 0;
  color: #b0b8c1;
  flex: 1;
}
.announcement-empty-icon {
  font-size: 3rem;
  margin-bottom: 10px;
}
.announcement-empty-text {
  font-size: 1.5rem;
  font-weight: 600;
  color: #b0b8c1;
  font-family: 'Quicksand', sans-serif;
  justify-content: center;
}
.dashboard-main {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  justify-content: center;
  gap: 20px;
  width: 100%;
  max-width: 1800px;
  margin: 0 auto;
  margin-top: 32px;
}
.infographic-img {
  display: block;
  max-width: 700px;
  width: 100%;
  height: auto;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(24,135,84,0.08);
}
@media (max-width: 1024px) {
  .dashboard-main {
    flex-direction: column;
    align-items: center;
    gap: 24px;
    margin-top: 18px;
  }
  .infographic-img, .announcements-section, .important-notices-card {
    max-width: 100%;
  }
  .announcements-section + .important-notices-card {
    margin-top: 16px;
  }
}
@media (max-width: 768px) {
  .dashboard-main {
    flex-direction: column;
    align-items: center;
    gap: 18px;
    margin-top: 12px;
  }
  .infographic-img {
    margin-bottom: 0;
  }
  .announcements-section {
    padding: 18px 8px;
    font-size: 1rem;
  }
  .announcement-card-icon {
    font-size: 1.3em;
  }
  .announcement-message {
    font-size: 1rem;
  }
  .important-notices-card {
    padding: 24px 8px 18px 8px;
    font-size: 0.9rem;
    min-height: 220px;
  }
  .important-notices-title {
    font-size: 0.95rem;
  }
  .important-notices-icon {
    font-size: 1rem;
    padding: 6px 8px;
  }
  .important-notices-list {
    font-size: 0.85rem;
    padding-left: 16px;
    line-height: 1.4;
  }
  .important-notices-list li {
    margin-bottom: 6px;
  }
  .announcement-empty-icon {
    font-size: 1.5rem;
  }
  .announcement-empty-text {
    font-size: 0.95rem;
  }
}
@media (max-width: 480px) {
  .important-notices-card {
    padding: 20px 8px 16px 8px;
    font-size: 0.85rem;
  }
  .important-notices-title {
    font-size: 0.9rem;
  }
  .important-notices-icon {
    font-size: 0.9rem;
    padding: 5px 7px;
  }
  .important-notices-list {
    font-size: 0.8rem;
    padding-left: 14px;
  }
  .important-notices-list li {
    margin-bottom: 5px;
  }
}
.important-notices-card {
  width: 100%;
  max-width: 900px;
  background: #fff;
  padding: 40px 32px 32px 32px;
  border-radius: 18px;
  box-shadow: 0 4px 24px rgba(24, 135, 84, 0.10), 0 1.5px 6px rgba(0,0,0,0.04);
  color: #2c3e50;
  margin: 24px auto 0 auto;
  border: 1.5px solid #e6e9ef;
  display: flex;
  flex-direction: column;
  gap: 18px;
  min-height: 320px;
}

.important-notices-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 10px;
}

.important-notices-icon {
  color: #e6b800;
  font-size: 1.7rem;
  background: #fffbe6;
  border-radius: 8px;
  padding: 8px 12px;
  box-shadow: 0 2px 8px rgba(230,184,0,0.10);
}

.important-notices-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: #e6b800;
  font-family: 'Quicksand', sans-serif;
}

.important-notices-list {
  margin: 0;
  padding-left: 24px;
  font-size: 1.08rem;
  color: #2c3e50;
  font-family: 'Quicksand', sans-serif;
}

.important-notices-list li {
  margin-bottom: 8px;
  line-height: 1.5;
}
</style>
