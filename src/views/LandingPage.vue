<template>
  <div id="app">
    <!-- Header -->
    <header class="header">
      <div class="logo-container">
        <img :src="logo" alt="Rabguard Logo" />
        <h1>RABGUARD</h1>
      </div>

      <!-- Navigation links (hidden on mobile) -->
      <nav class="nav" v-show="!isMobile">
        <router-link to="/" @click.prevent="scrollTo('home')">Home</router-link>
        <router-link to="/" @click.prevent="scrollTo('features')">Features</router-link>
        <router-link to="/" @click.prevent="scrollTo('about-section')">About Us</router-link>
      </nav>

      <!-- Hamburger Menu (Mobile Only) -->
       <!--
      <button class="hamburger" @click="toggleSidebar" v-show="isMobile">
        <i class="fas fa-bars"></i>
      </button>
    -->
    </header>

    <!-- Sidebar (Mobile) -->
     <!--
    <div class="sidebar" :class="{ 'active': sidebarOpen }" v-if="isMobile">
      <router-link to="/" @click="scrollTo('home')">Home</router-link>
      <router-link to="/" @click="scrollTo('home')">Home</router-link>
      <router-link to="/" @click="scrollTo('features')">Features</router-link>
      <router-link to="/" @click="scrollTo('about-section')">About Us</router-link>
      <button class="cta-button" @click="openTermsModal">Register</button>
    </div>
    -->
    <div v-if="showTermsModal" class="modal-overlay">
      <div class="modal-content">
        <div class="modal-header">
        <h2 style="color: white;">Terms and Conditions</h2>
        </div>
        <div class="terms-text">
        <p>Welcome to RabGuard. By accessing and using this system, you agree to comply with the following terms and conditions:</p>
        
        <h3>1. Data Accuracy</h3>
        <p>You are responsible for ensuring that all data entered into the system is accurate and up to date. Providing false or misleading information may result in the suspension of access.</p>
        
        <h3>2. Privacy and Security</h3>
        <p>We take data privacy seriously. Personal information collected within this system is used solely for vaccination tracking and reporting purposes. Unauthorized access, sharing, or modification of data is strictly prohibited.</p>
        
        <h3>3. System Access</h3>
        <p>Only authorized users are allowed to access this system. Do not share your login credentials with others. Any unauthorized access attempts may be logged and reported.</p>
        
        <h3>4. Compliance with Regulations</h3>
        <p>All users must comply with relevant health and data protection regulations when using this system. Violations may result in legal action.</p>
        
        <h3>5. Changes to Terms</h3>
        <p>We reserve the right to update these terms at any time. Continued use of the system after changes have been made constitutes acceptance of the revised terms.</p>
        
        <p>By clicking the "Agree and Proceed" button, you acknowledge that you have read and accepted these terms and conditions.</p>
      </div>
        <div class="terms-actions">
          <label>
            <input type="checkbox" v-model="agreedToTerms" />
            I agree to the terms and conditions
          </label>
          <div class="modal-buttons">
            <button class="cta-button" :disabled="!agreedToTerms" @click="proceedToLogin">
              Proceed to Login
            </button>
            <button class="secondary-button" @click="closeTermsModal">Cancel</button>
          </div>
        </div>
      </div>
    </div>

    <section class="home" id="home">
      <div class="home-content">
        <div class="home-text">
          <h2>ANIMAL BITE PREVENTION</h2>
          <h3>
            Our system is designed to streamline the management of animal bite patients in the  <strong>Olongapo City Animal Bite Treatment Center (ABTC)</strong> This user-friendly platform simplifies patient registration, vaccination scheduling, and medical record tracking.
          </h3>
          <button class="cta-button" @click="openTermsModal">Get Started</button> <!-- Updated CTA button -->
        </div>
      </div>
    </section>

    <section class="features" id="features">
      <h2>Features</h2>
      <div class="cards">
        <div class="card" v-for="feature in features" :key="feature.id">
          <div class="icon-container">
            <i :class="feature.icon"></i> <!-- Dynamically set the icon -->
          </div>
          <h3>{{ feature.title }}</h3>
          <p>{{ feature.description }}</p>
        </div>
      </div>
    </section>

    <section class="about-us" id="about-section">
      <div class="container">
        <div class="row about-row">
          <div class="col-lg-6 about-image-container" data-aos="fade-up" data-aos-delay="100">
            <img src="../assets/about.svg" alt="About Image" class="img-fluid about-image" />
          </div>
          <div class="col-lg-6 about-text-container" data-aos="fade-up" data-aos-delay="200">
            <div class="about-card">
              <div class="team-logos">
                <img src="../assets/gclogo.png" alt="Gapo Logo" class="team-logo left-logo" />
                <div class="heading-container">
                  <h2 class="heading">About Us</h2>
                  <h3 class="team-name">UNIFIED SYSTEM BUILDERS</h3> <!-- Team name moved inside this container -->
                </div>
                <img src="../assets/usblogo.png" alt="Unified System Builders Logo" class="team-logo right-logo" />
              </div>
              <p>
                We are a group of dedicated students from Gordon College, working on our Capstone project aimed at addressing real-world challenges in public health. Our app, the Patient Management and Vaccination Scheduling System for Animal Bite Patients, is designed to assist the Olongapo City Animal Bite Treatment Center (ABTC) in managing patient records and vaccination schedules more efficiently.
              </p>
              <p>
                Our goal is to contribute to the local community by providing a digital solution that improves patient care, enhances vaccine management, and ultimately helps in the prevention of rabies.
              </p>
              <h4>Meet the Team</h4>
              <ul class="list-unstyled ul-check primary">
                <li>Mr. Lanpher Josh Garcia</li>
                <li>Mr. Lee Silvestre</li>
                <li>Mr. Joseph David Linobo</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <footer class="footer">
      <p>&copy; 2024 Rabguard. All rights reserved.</p>
      <div class="social-container"> <!-- Added container for social links -->
        <a href="https://www.facebook.com/profile.php?id=61565599327030" target="_blank" class="social-link">
          <i class="fab fa-facebook-f"></i> <!-- Font Awesome Facebook Icon -->
        </a>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      logo: require('../assets/rabguardlogo.png'),
      sidebarOpen: false, // Sidebar visibility
      showTermsModal: false, // Modal visibility
      agreedToTerms: false, // Agreement checkbox state
      windowWidth: window.innerWidth,  // Track the window width
      features: [
        { id: 1, title: 'Request Vaccination Form', description: '"Allows users to submit requests for vaccination appointments, streamlining the process for both patients and clinic staff."', icon: 'fas fa-file-alt' },
        { id: 2, title: 'Treatment Tracking', description: '"Enables users to track their personal treatment schedules and receive notifications on upcoming vaccinations or follow-ups."', icon: 'fas fa-calendar-check' },
        { id: 3, title: 'User Profile', description: '"A personalized dashboard where users can view and update their personal information, vaccination history, and scheduled appointments."', icon: 'fas fa-user-circle' },
        { id: 4, title: 'Medical Records', description: '"Provides a comprehensive record of past appointments, treatments, and vaccinations, allowing users and administrators to review previous medical interactions and ensure that all treatments are properly documented and completed."', icon: 'fas fa-notes-medical' },
      ],
    };
  },
  computed: {
    isMobile() {
      return this.windowWidth <= 768;
    },
  },
  methods: {
    scrollTo(section) {
      const element = document.getElementById(section);
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' });
      }
      this.sidebarOpen = false;
    },
    toggleSidebar() {
      this.sidebarOpen = !this.sidebarOpen;
    },
    handleResize() {
      this.windowWidth = window.innerWidth;
    },
    openTermsModal() {
      this.showTermsModal = true;
    },
    closeTermsModal() {
      this.showTermsModal = false;
    },
    proceedToLogin() {
      this.showTermsModal = false;
      this.$router.push('/login'); // Navigate to the login page
    },
  },
  mounted() {
    window.addEventListener('resize', this.handleResize); // Listen for window resize events
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.handleResize); // Clean up event listener
  },
};
</script>

<style scoped>
/* General Styles */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow-x: hidden;
}

.terms-text {
  text-align: left;
  max-height: 50vh;
  overflow-y: auto;
  padding: 10px;
  border: 1px solid #ddd;
}

.header,
.home,
.features,
.about-us,
.footer {
  width: 100%;
  box-sizing: border-box;
}
.home{
  max-height: 80%;
}
/* Header */
.header {
  position: sticky;
  top: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 5px 15px; /* Reduced padding to make the header slimmer */
  height: 100px; /* You can adjust this value if you want more control over the height */
  background: linear-gradient(145deg, #188754, #d6f6d5); /* Gradient background */
  color: white;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  width: 100%;
  transition: background 0.3s;
  font-family: 'Quicksand', sans-serif;
}

.header.scrolled {
  background: #188754; /* Darker blue when scrolled */
}
/* Logo Styles */
.logo-container {
  display: flex;
  align-items: center;
}
/* Logo Styles */
.logo-container img {
  height: 110px; /* Increased the height of the logo */
  margin-right: 10px;
}

.logo-container h1 {
  font-size: 32px; /* Slightly larger font size for "Rabguard" */
  font-weight: bold;
  margin: 0;
  margin-left: 10px; /* Space between the logo and the title */
}

/* Navigation Links */
.nav {
  display: flex;
  gap: 50px; /* Space between the links */
  justify-content: flex-end; /* Move links to the left */
  margin-top: 5px;
  flex-grow: 1; /* Make the navigation take up all available space */
  margin-right: 50px;
}

.nav a {
  color: #188754;
  text-decoration: none;
  font-weight: 1000;
  transition: color 0.3s;
  font-size: 20px;
}

.nav a:hover {
  color: white;
}

/* Register Button */
.cta-btn {
  background-color: #188754;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 5px;
  transition: background-color 0.3s, transform 0.2s;
  margin-left: auto; /* Keep the register button on the right */
  text-decoration: none;
}

.cta-btn:hover {
  background-color: #91f58d; 
  transform: scale(1.05);
  color: #188754;
}

.modal-content h2 {
  font-size: 2rem; /* Smaller size */
  margin-bottom: 10px;  
  font-family: 'Quicksand', sans-serif;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

.modal-content {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 50px rgba(0, 0, 0, 0.1);
  max-width: 700px;
  width: 90%;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.modal-header {
  background: linear-gradient(135deg, #188754 0%, #157347 100%);
  color: white;
  padding: 20px;
  border-radius: 16px 16px 0 0;
  font-size: 1.2rem;
  font-weight: 600;
  letter-spacing: 0.5px;
  text-align: center;
  font-family: 'Quicksand', sans-serif;
  margin: -25px -21px 25px -21px;
}

.modal-buttons {
  display: flex;
  justify-content: space-around;
  margin-top: 20px;
}

.modal-buttons .cta-button:disabled {
  background: #ccc;
  color: #fff;
  opacity: 1;
  cursor: not-allowed;
  min-width: 200px;
  height: 48px;
  padding: 0 38px;
  font-size: 1.15rem;
  font-weight: 700;
  border-radius: 24px;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.modal-buttons .cta-button,
.modal-buttons .secondary-button {
  min-width: 200px;
  height: 48px;
  padding: 0 38px;
  font-size: 1.15rem;
  font-weight: 700;
  border-radius: 24px;
  letter-spacing: 0.5px;
  box-sizing: border-box;
  text-align: center;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.modal-buttons .cta-button:hover,
.modal-buttons .cta-button:focus {
  background: linear-gradient(135deg, #157347 0%, #188754 100%);
  color: #fff;
  box-shadow: 0 8px 24px rgba(24, 135, 84, 0.22);
  transform: translateY(-2px) scale(1.04);
}

/* Secondary (Cancel) Button */
.modal-buttons .secondary-button {
  background: linear-gradient(135deg, #cf0000 0%, #ff5a5a 100%);
  color: #fff;
  border: none;
  min-width: 180px;
  padding: 14px 38px;
  font-size: 1.15rem;
  font-weight: 700;
  border-radius: 30px;
  letter-spacing: 0.5px;
  box-sizing: border-box;
  text-align: center;
  transition: background 0.2s, box-shadow 0.2s, transform 0.18s;
  box-shadow: 0 4px 16px rgba(207,0,0,0.12);
  outline: none;
  margin-top: 25px;
  margin-bottom: 0;
}

.modal-buttons .secondary-button:hover,
.modal-buttons .secondary-button:focus {
  background: linear-gradient(135deg, #a80000 0%, #cf0000 100%);
  color: #fff;
  box-shadow: 0 8px 24px rgba(207,0,0,0.18);
  transform: translateY(-2px) scale(1.04);
}

/* Home Section */
.home {
  display: flex;
  flex-direction: column; /* Adjust layout for better stacking */
  justify-content: center;
  align-items: center;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  min-height: 100vh;
  max-width: 100%;
  font-family: 'Roboto', sans-serif;
  background-image: url('../assets/aaaa.svg'); /* Desktop background image */
  background-repeat: no-repeat;
  background-size: cover;
  background-position: right center;
  padding: 20px; /* Add padding to prevent text from touching edges */
  text-align: center; /* Center text content */
}
/* Emphasized Text in Home Section */
.home-text strong {
  color: #188754; /* Dark blue for emphasis */
  font-weight: bold;
}
.home-content {
  display: flex;
  justify-content: flex-start; /* Align items to the left */
  align-items: center;
  width: 100%;
  max-width: 1200px;
  padding-left: 20px; /* Add padding to move it more left if needed */
  margin-top: -10%;
}

.home-text {
  max-width: 40%; /* Keep this if you want to restrict width */
  padding: 10px 0; /* Adjust vertical padding as needed */
  padding-left: 0; /* Remove left padding */
  text-align: left; /* Ensure text is left-aligned */
  margin-left: 0; /* Remove margin on the left side */
  margin-top: 0;
}

h2 {
  font-size: 4rem;
  margin-bottom: 10px;
  color: #188754; /* Blue heading */
  font-family: 'Quicksand', sans-serif;
  
}

h3 {
  font-size: 1.2rem;
  line-height: 1.5;
  color: #333;
}

.cta-button {
  display: inline-block;
  background: linear-gradient(135deg, #188754 0%, #91f58d 100%);
  color: #fff;
  padding: 14px 38px;
  border-radius: 30px;
  text-decoration: none;
  font-size: 1.15rem;
  font-weight: 700;
  margin-top: 24px;
  box-shadow: 0 4px 16px rgba(24, 135, 84, 0.18);
  transition: background 0.3s, box-shadow 0.3s, transform 0.18s;
  letter-spacing: 0.5px;
  border: none;
  outline: none;
}

.cta-button:hover, .cta-button:focus {
  background: linear-gradient(135deg, #157347 0%, #188754 100%);
  color: #fff;
  box-shadow: 0 8px 24px rgba(24, 135, 84, 0.22);
  transform: translateY(-2px) scale(1.04);
}

.hero-image {
  width: 110%;
  max-width: 700px;
  transition: transform 0.3s;
  justify-content: flex-end;
}

.hero-image:hover {
  transform: scale(1.05);
}

/* Features Section */
.features {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px;
  background: linear-gradient(145deg, #188754, #d6f6d5); /* Gradient background */
}

.features h2 {
  font-size: 2.5rem;
  margin-bottom: 20px;
  color: white;
}

.icon-container {
  font-size: 2rem;
  color: #188754;
  margin-bottom: 10px;
  text-align: center;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.card {
  background: linear-gradient(135deg, #f6fbf7 0%, #e9f7ef 100%);
  border-radius: 22px;
  box-shadow: 0 4px 24px rgba(24, 135, 84, 0.10), 0 1.5px 6px rgba(0,0,0,0.04);
  margin: 18px;
  padding: 32px 28px 28px 28px;
  width: 320px;
  max-width: 90vw;
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: box-shadow 0.25s, transform 0.18s;
  border: 1.5px solid #e6e9ef;
  position: relative;
}

.card:hover {
  box-shadow: 0 8px 32px rgba(24, 135, 84, 0.18), 0 2px 8px rgba(0,0,0,0.08);
  transform: translateY(-4px) scale(1.03);
}

.icon-container {
  background: linear-gradient(135deg, #188754 0%, #91f58d 100%);
  color: #fff;
  border-radius: 50%;
  padding: 18px 22px;
  font-size: 2.5rem;
  margin-bottom: 18px;
  box-shadow: 0 2px 8px rgba(24,135,84,0.10);
  display: flex;
  align-items: center;
  justify-content: center;
}

.card h3 {
  font-size: 1.35rem;
  font-weight: 700;
  color: #188754;
  margin: 0 0 10px 0;
  text-align: center;
  letter-spacing: 0.2px;
}

.card p {
  font-size: 1.08rem;
  color: #2c3e50;
  text-align: center;
  margin: 0;
  line-height: 1.6;
  font-weight: 500;
  font-family: 'Quicksand', sans-serif;
}

/* About Us Section */
.about-us {
  display: flex;
  justify-content: center;
  padding: 40px 0;
}

.about-row {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 20px;
}

.about-image-container {
  flex: 2;
  display: flex;
  justify-content: flex-start;
}

.about-image {
  max-width: 150%;
  height: auto;
}

.about-image:hover {
  transform: scale(1.05);
}

.about-text-container {
  flex: 1;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  font-size: 20px;
  color: black;
}

.about-card {
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  background: linear-gradient(145deg, #188754, #d6f6d5); /* Gradient background */
}

.about-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}

.heading {
  font-size: 2.3rem;
  font-weight: 900;
  color: #fff;
  margin: 0;
  letter-spacing: 1px;
  text-shadow: 0 2px 8px rgba(24, 135, 84, 0.18), 0 1px 2px rgba(0,0,0,0.18);
  text-align: center;
}
.team-logos {
  display: flex;
  justify-content: space-between; /* Space logos apart */
  align-items: center; /* Center vertically */
  margin-bottom: 20px; /* Space below the logos */
}

.team-logo {
  width: 80px; /* Set width for logos (adjust as needed) */
  height: auto; /* Maintain aspect ratio */
}

.heading-container {
  display: flex;
  flex-direction: column; /* Stack heading and team name vertically */
  align-items: center; /* Center the text */
  text-align: center; /* Center text alignment */
}

.team-name {
  font-size: 1.18rem;
  font-weight: 800;
  color: #f0f8f5;
  margin: 10px 0 0 0;
  letter-spacing: 2px;
  text-transform: uppercase;
  text-align: center;
  text-shadow: 0 1px 4px rgba(24, 135, 84, 0.15), 0 1px 2px rgba(0,0,0,0.12);
}

.about-card h4 {
  font-size: 1.18rem;
  color: #f0f8f5;
  font-weight: 800;
  margin: 22px 0 10px 0;
  text-align: center;
  letter-spacing: 1px;
  text-shadow: 0 1px 4px rgba(24, 135, 84, 0.15), 0 1px 2px rgba(0,0,0,0.12);
}

.about-card p {
  font-size: 1.08rem;
  color: #34495e;
  text-align: center;
  margin: 0 0 10px 0;
  line-height: 1.7;
  font-weight: 500;
  font-family: 'Quicksand', sans-serif;
}

.about-card ul li {
  font-size: 1.05rem;
  color: #34495e;
  margin-bottom: 6px;
  font-weight: 600;
  font-family: 'Quicksand', sans-serif;
}

/* Footer */
.footer {
  text-align: center;
  padding: 20px;
  background: linear-gradient(145deg, #188754, #d6f6d5); /* Gradient background *//* Original footer background color */
  color: white;
}

/* Social container */
.social-container {
  background-color: #f0f0f0; /* Gray background for the box */
  padding: 10px;
  border-radius: 5px; /* Rounded corners */
  display: inline-block; /* Center the box */
  margin-top: 10px; /* Space above the box */
}

/* Social link in footer */
.footer .social-link {
  color: #007bff; /* Dark blue for the icon */
  font-size: 24px; /* Size of the icon */
  transition: color 0.3s ease;
}

.footer .social-link:hover {
  color: #0056b3; /* Darker blue on hover */
}
.hamburger {
  display: none; /* Hidden by default */
  font-size: 24px;
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  z-index: 1000;
}
/* Media Queries for Responsiveness */
@media (max-width: 768px) {
  .home-content {
    flex-direction: column;
    align-items: center;
  }

  .home-text {
    max-width: 80%;
    text-align: center;
    font-size: 1rem;
  }

  .hero-image {
    max-width: 100%;
  }

  .features h2 {
    font-size: 2rem;
  }

  .card {
    width: 100%;
    max-width: 400px;
  }

  .row {
    flex-direction: column;
  }

  .about-card {
    margin-top: 30px;
    margin-left: 4%;
  }
  .home {
    background-image: url('../assets/aaaa.png');
    padding: 15px; /* Adjust padding for smaller screens */
  
  }

  .home h1 {
    font-size: 1rem; /* Adjust font size for mobile */
    word-wrap: break-word; /* Prevent text from overflowing */
  }

  .home p {
    font-size: 1rem; /* Adjust paragraph size for readability */
  }

  .features {
    margin-top: 0;
  }

  .home h2 {
    font-size: 2rem;
  }
  .home h3 {
    font-size: 1rem;
  }
}

/* Show Hamburger on Mobile Screens */
@media (max-width: 768px) {
  .hamburger {
    display: block; /* Show on mobile */
  }

  .nav {
    display: none; /* Hide desktop nav links */
  }

}
x
/* Sidebar Styles */
.sidebar {
  display: inline;
  position: fixed;
  top: 0;
  right: 0;
  width: 250px;
  height: 100%;
  background-color: #333;
  color: white;
  transition: transform 0.3s ease;
  transform: translateX(100%); /* Sidebar hidden by default */

}

.sidebar.active {
  transform: translateX(0); /* Show sidebar when active */
}

.sidebar a {
  display: block;
  color: white;
  text-decoration: none;
  padding: 10px;
  margin: 10px 0;
  margin-top: 15%;
  
  font-size: 1.2rem;

}
.sidebar a:hover {
color: white;
}

*,
*:before,
*:after {
  font-family: 'Quicksand', sans-serif !important;
}

@media (max-width: 768px) {
  .about-card {
    padding: 18px 6px 18px 6px;
    max-width: 98vw;
  }
  .heading {
    font-size: 1.3rem;
  }
  .team-logo {
    width: 48px;
    height: 48px;
  }
  .about-card p {
    font-size: 0.93rem;
  }
  .about-card h4 {
    font-size: 1rem;
  }
  .about-card ul li {
    font-size: 0.95rem;
  }
}

@media (max-width: 768px) {
  .header {
    height: 60px;
    padding: 4px 8px;
  }
  .logo-container img {
    height: 40px;
    margin-right: 6px;
  }
  .logo-container h1 {
    font-size: 1.1rem;
    margin-left: 4px;
  }
  .logo-container {
    flex-direction: row;
    align-items: center;
    min-width: 0;
  }
  /* ...existing mobile styles... */
}

@media (max-width: 768px) {
  .modal-content {
    max-width: 98vw;
    width: 98vw;
    padding: 10px 6px;
    border-radius: 10px;
    font-size: 0.97rem;
    box-sizing: border-box;
    max-height: 90vh;
    overflow-y: auto;
  }
  .modal-content h2 {
    font-size: 1.1rem;
    margin-bottom: 8px;
  }
  .terms-text {
    font-size: 0.95rem;
    padding: 6px;
    max-height: 38vh;
  }
  .terms-actions label {
    font-size: 0.95rem;
  }
  .modal-buttons {
    flex-direction: column;
    gap: 8px;
    margin-top: 12px;
  }
  .modal-buttons .cta-button,
  .modal-buttons .secondary-button {
    width: 100%;
    font-size: 1rem;
    padding: 10px;
  }
}
</style>