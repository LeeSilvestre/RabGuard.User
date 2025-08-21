<template>
  <div class="page-container">
    <div class="box-form" v-if="!showAddModal && !isMobile">
      <div class="left">
        <div class="overlay">
          <img class="logo-left" src="../assets/rabguardlogo.png" alt="hi">
          <h2 class="left-title">"Your Shield Against Rabies"</h2>
        </div>
      </div>

      <div class="right">
        <img class="logo-right" src="../assets/Logo-Health.png" alt="hi">
        <h1 class="right-title">Olongapo City</h1>
        <h2 class="right-subtitle">Animal Bite Treatment Center</h2>
        <div class="inputs">
          <br>
          <span><i class="fa-solid fa-envelope"></i></span><input v-model="username" type="text" placeholder="Username">
        </div>

        <span><i class="fa-solid fa-lock"></i></span><input v-model="password" type="password" placeholder="Password">

        <br><br>

        <div class="buttons">
          <button @click="login" class="login-button">Login</button>
          <button @click="showAddModal = true" class="login2-button">Register</button>
        </div>
      </div>
    </div>

    <div class="mobile-login" v-if="isMobile">
      <img class="mobile-logo" src="../assets/rabguardlogo.png" alt="logo">
      <h2 class="mobile-title">Olongapo City</h2>
      <p class="mobile-subtitle">Animal Bite Treatment Center</p>

      <div class="mobile-input">
        <span><i class="fa-solid fa-envelope"></i></span>
        <input v-model="username" type="text" placeholder="Username">
      </div>
      <div class="mobile-input">
        <span><i class="fa-solid fa-lock"></i></span>
        <input v-model="password" type="password" placeholder="Password">
      </div>

      <button @click="login" class="mobile-login-button">Login</button>
      <button @click="showAddModal = true" class="mobile-register-button">Register</button>
    </div>
  
    <div class="modal" v-if="showAddModal">
      <div class="modal-content">
        <div class="modal-header">
          <h2>REGISTRATION</h2>
        </div>
        <div class="form-grid">
          <!-- Row 1 -->
          <div class="form-group">
            <label for="fname">First Name <span class="required">*</span></label>
            <span class="error-message" v-if="errors.fname">{{ errors.fname }}</span>
            <input type="text" id="fname" v-model="newPatient.fname" required>
            
          </div>
      
          <div class="form-group">
            <label for="mname">Middle Name</label>
            <input type="text" id="mname" v-model="newPatient.mname">
          </div>
      
          <div class="form-group">
            <label for="lname">Last Name <span class="required">*</span></label>
            <span class="error-message" v-if="errors.lname">{{ errors.lname }}</span>
            <input type="text" id="lname" v-model="newPatient.lname" required>
           
          </div>
      
          <div class="form-group">
            <label for="extension">Suffix</label>
            <select id="extension" v-model="newPatient.extension">
              <option value="Jr.">Jr.</option>
              <option value="Sr.">Sr.</option>
              <option value="I">I</option>
              <option value="II">II</option>
              <option value="III">III</option>
              <option value="IV">IV</option>
              <option value="V">V</option>
            </select>
          </div>
      
          <!-- Row 2 -->
          <div class="form-group">
            <label for="sex">Sex at Birth <span class="required">*</span></label>
            <span class="error-message" v-if="errors.sex">{{ errors.sex }}</span>
            <select id="sex" v-model="newPatient.sex" required>
              <option value="Male">male</option>
              <option value="Female">female</option>
            </select>
           
          </div>
      
          <div class="form-group">
            <label for="contact">Contact Number <span class="required">*</span></label>
            <span class="error-message" v-if="errors.contact">{{ errors.contact }}</span>
            <input type="text" id="contact" v-model="newPatient.contact" required>
     
          </div>

          <div class="form-group">
            <label for="address" style="font-size: 13px;">Address (in Olongapo)<span class="required">*</span></label>
            <span class="error-message" v-if="errors.address">{{ errors.address }}</span>
            <select id="source" v-model="newPatient.address" required>
              <option value="Asinan">Asinan</option>
              <option value="Banicain">Banicain</option>
              <option value="Barretto">Barretto</option>
              <option value="New Cabalan">New Cabalan</option>
              <option value="Old Cabalan">Old Cabalan</option>
              <option value="East Bajac-Bajac">East Bajac-Bajac</option>
              <option value="East Tapinac">East Tapinac</option>
              <option value="Gordon Heights">Gordon Heights</option>
              <option value="New Ilalim">New Ilalim</option>
              <option value="New Kababae">New Kababae</option>
              <option value="Kalaklan">Kalaklan</option>
              <option value="New Kalalake">New Kalalake</option>
              <option value="Mabayuan">Mabayuan</option>
              <option value="Pag-Asa">Pag-Asa</option>
              <option value="Sta. Rita">Sta. Rita</option>
              <option value="West Bajac-Bajac">West Bajac-Bajac</option>
              <option value="West Tapinac">West Tapinac</option>
              <option value="Others">Others</option>
            </select>
            
          </div>
      
          <div class="form-group">
            <label for="birthdate">Birthdate <span class="required">*</span></label>
            <span class="error-message" v-if="errors.birthdate">{{ errors.birthdate }}</span>
            <input type="date" id="birthdate" v-model="newPatient.birthdate" required>            
          </div>
      
          <!-- Row 3 -->
          <div class="form-group">
            <label for="email">Email <span class="required">*</span></label>
            <span class="error-message" v-if="errors.email">{{ errors.email }}</span>
            <input type="email" id="email" v-model="newPatient.email" required>
          </div>
          
          <div class="form-group">
            <label for="username">Username <span class="required">*</span></label>
            <span class="error-message" v-if="errors.username">{{ errors.username }}</span>
            <input type="text" id="username" v-model="newPatient.username" required>
          </div>

          <div class="form-group">
            <label for="password">Password <span class="required">*</span></label>
            <span class="error-message" v-if="errors.password">{{ errors.password }}</span>
            <input type="password" id="password" v-model="newPatient.password" required>
           
          </div>

          <div class="form-group">
            <label for="repassword">Re-Enter Password <span class="required">*</span></label>
            <span class="error-message" v-if="errors.repassword">{{ errors.repassword }}</span>
            <input type="password" id="repassword" v-model="newPatient.repassword" required>
       
          </div>
        </div>
      
        <div class="button-group">
          <button type="submit" @click="validateForm" class="submit-button">REGISTER</button>
          <button class="cancel-button" @click="showAddModal = false">CANCEL</button>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
import axios from 'axios';
import { mapMutations } from "vuex";
import Swal from 'sweetalert2';
import bcrypt from 'bcryptjs';
export default {
  data() {
    return {
      showAddModal: false,
      username: '',
      password: '',
      user_fname: '',
      matchUser: undefined,
      isMobile: window.innerWidth < 768,
      newPatient: { 
          fname: '',
          mname: '',
          lname: '',
          extension: '',
          address: '',
          sex: '',
          birthdate: '',
          contact: '',
          email: '',
          password: '',
          username: '',
          repassword: ''
        },
      errors: {}
    };
  },
  mounted() {
    window.addEventListener("resize", this.checkMobile);

    // Check if email verification flag is in the URL
    if (this.$route.query.emailVerified === "true") {
      Swal.fire({
        icon: "success",
        title: "Email Verified!",
        text: "Your email has been successfully verified. You can now log in.",
        confirmButtonText: "OK"
      });

      // Remove the query parameter to avoid showing the alert again on refresh
      this.$router.replace({ query: {} });
    }
  },

  beforeUnmount() {
    window.removeEventListener("resize", this.checkMobile);
  },

  methods: {
    ...mapMutations(["setUser"]),

    checkMobile() {
      this.isMobile = window.innerWidth < 768;
    },

    async login() {
      try {
        const response = await axios.get('http://192.168.18.14:8000/api/user');
        const users = response.data;

        const user = users.find(user => user.username === this.username);

        if (user) {
          // Check if password is correct
          if (await this.checkPassword(user.password, this.password)) {
            // Check if user is verified
            if (user.is_verified === 1) {
              Swal.fire({
                toast: true,
                position: "top-end",
                icon: "success",
                title: `Welcome ${user.fname}!`,
                timer: 1500,
                showConfirmButton: false,
                customClass: {
                  popup: 'smaller-toast'
                }
              });
              this.setUser(user);
              this.$router.push('/dashboard');
            } else {
              Swal.fire({
                icon: "error",
                title: "Oops...",
                text: "Your account is not verified yet. Please check your email to verify your account."
              });
            }
          } else {
            Swal.fire({
              icon: "error",
              title: "Oops...",
              text: "Invalid Username or Password!"
            });
          }
        } else {
          Swal.fire({
            icon: "error",
            title: "Oops...",
            text: "User not found!"
          });
        }
      } catch (error) {
        console.error('An error occurred while logging in:', error);
        Swal.fire({
          icon: "error",
          title: "Oops...",
          text: "Something went wrong!"
        });
      }
    },
    async checkPassword(hashedPassword, inputPassword) {
      try {
        console.log('Hash in DB:', hashedPassword);
        const match = await bcrypt.compare(inputPassword, hashedPassword);
        console.log('Password match:', match);
        return match;
      } catch (error) {
        console.error("Password check failed:", error);
        return false;
      }
    },
    validateForm() {
      this.errors = {}; // Clear previous errors
      const today = new Date();
      const birthDate = new Date(this.newPatient.birthdate);
      let age = today.getFullYear() - birthDate.getFullYear();
      const m = today.getMonth() - birthDate.getMonth();
      if (m < 0 || (m === 0 && today.getDate() < birthDate.getDate())) {
        age--; // Subtract 1 from age if the birthday hasn't occurred yet this year
      }

      // Required field checks
      if (!this.newPatient.fname) this.errors.fname = "This is required.";
      if (!this.newPatient.lname) this.errors.lname = "This is required.";
      if (!this.newPatient.sex) this.errors.sex = "This is required.";
      if (!this.newPatient.address) this.errors.address = "This is required.";
      if (!this.newPatient.contact) this.errors.contact = "This is required.";
      if (!this.newPatient.birthdate) this.errors.birthdate = "This is required.";
      if (!this.newPatient.email) this.errors.email = "This is required.";
      if (!this.newPatient.username) this.errors.username = "This is required.";
      if (!this.newPatient.password) this.errors.password = "This is required.";
      if (!this.newPatient.repassword) this.errors.repassword = "This is required.";

      // Age validation
      if (age < 18) {
        this.errors.birthdate = "Age must be 18 or older."; // Update error message for birthdate
      }

      // Password validation
      const passwordRegex = /^(?=.*[!@#$%^&*])[A-Za-z\d!@#$%^&*]{8,}$/;
      if (this.newPatient.password && !passwordRegex.test(this.newPatient.password)) {
        this.errors.password = "Password Invalid";
      }

      // Check if passwords match
      if (this.newPatient.password !== this.newPatient.repassword) {
        this.errors.repassword = "Passwords don't match.";
      }

      // If no errors, proceed to form submission
      if (Object.keys(this.errors).length === 0) {
        this.submitForm();
      }
    },
    submitForm() {
      delete this.newPatient.repassword;

      Swal.fire({
        title: 'Registering...',
        text: 'Please wait while we process your registration.',
        icon: 'info',
        imageWidth: 100,
        imageHeight: 100,
        showConfirmButton: false,
        allowOutsideClick: false,
        didOpen: () => {
          Swal.showLoading();
        }
      });


      axios.post('http://192.168.18.14:8000/api/user', this.newPatient)
        .then(response => {
          console.log('Patient added successfully:', response.data);
          this.showAddModal = false; // Close modal after successful submission
          Swal.fire({
            icon: 'success',
            title: 'Registration successful',
            text: 'Confirm you email to validate your account.'
          });
          // Reset form fields if needed
          this.newPatient = {
            fname: '',
            mname: '',
            lname: '',
            extension: '',
            address: '',
            sex: '',
            birthdate: '',
            contact: '',
            email: '',
            password: '',
            username: ''
          };
        })
        .catch(error => {
          console.error('Error adding patient:', error);
          Swal.fire({
            icon: 'error',
            title: 'Error',
            text: 'There was an issue with registration. Please try again.'
          });
        });
    }
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600&family=Playfair+Display:ital@1&display=swap');

h1.right-title{
  font-family: 'Quicksand', sans-serif;
  margin-left: 150px;
}

h2.right-subtitle{
  font-family: 'Quicksand', sans-serif;
  margin-left: 90px;
}

.smaller-toast .swal2-popup {
  width: 250px !important;
  height: 100px !important;
}
.error-message {
  color: red;
  font-size: 0.875rem;
  margin-top: 5px;
  display: block;
}

.modal {
  display: flex;
  align-items: center;
  position: fixed;
  z-index: 1;
  width: 100%;
  height: 500%;
  left: 25%;
}

.form-columns {
  display: flex;
  gap: 20px; /* Add spacing between columns */
  flex-wrap: wrap; /* Allow wrapping on smaller screens */
}

.form-column {
  flex: 1;
  padding-right: 20px;
}

.form-columns {
  display: flex;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  text-align: left;
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 5px;
  display: block;
}

input[type="text"],
input[type="email"],
input[type="password"],
input[type="date"],
select {
  width: 100%; /* Ensure inputs span the full width */
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  box-sizing: border-box;
}

select {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="%23333" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="6 9 12 15 18 9"></polygon></svg>');
  background-repeat: no-repeat;
  background-position: right 10px center;
  background-size: 14px;
}

input[type="date"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  box-sizing: border-box;
  appearance: none;
}



.modal-header {
  background-color: #339933; /* Green background */
  color: white; /* Text color for contrast */
  padding: 1px; /* Space inside the header */
  border-top-left-radius: 8px; /* Rounded corners */
  border-top-right-radius: 8px;
  font-size: 1.2rem;
  letter-spacing: 1.5px;
  font-weight: bold;
  text-align: center; /* Center the header text */
  margin: -20px;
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

.form-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr); /* 4 columns */
  grid-gap: 20px; /* Spacing between items */
  margin-top: 20px;
}

.form-group {
  margin-bottom: 10px;
}

.required {
  color: red;
  margin-left: 1px;
}

.logo-left{
  margin-top: 60px;
  height: 15rem;
  width: 15rem;
  transition: 0.2s ease-out;
  border-radius: 5rem;
  margin-left: 40px;
}

.logo-right{
  height: 9rem;
  width: 9rem;
  transition: 0.2s ease-out;
  align-self: center;
  border-radius: 5rem;
  margin-left: 180px;
}

body {
  background-image: white;
  background-size: cover;
  background-repeat: no-repeat;
  background-attachment: fixed;
  font-family: "Open Sans", sans-serif;
  color: #333333;
}

.button-group {
  display: flex;
  justify-content: flex-end;
  gap: 10px; /* Add spacing between buttons */
}


.cancel-button,
.submit-button {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
  transition: background-color 0.3s;
  border-radius: 5px;
  font-weight: bold;
}

.cancel-button {
  background-color: #ccc;
  color: #333;
}

.submit-button {
  background-color: #0f6c44;
  color: white;
}

.submit-button:hover {
  background-color: #188754;
}

.cancel-button:hover {
  background-color: #aaaaaa;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-family: 'Product Sans', sans-serif;
}
.close {
  position: absolute;
  top: 10px;
  cursor: pointer;
}

.close:hover {
  color: #333; /* Change color on hover if desired */
}

.submit-button {
  background-color: #188754;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.submit-button:hover {
  background-color: #0f6c44;
}

.add-button {
  margin-left: auto;
  margin-right: 10px;
  background-color: #188754;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 5px;
}

.add-button:hover {
  background-color: #0f6c44;
}

.edit-button {
  margin-left: auto;
  margin-right: 10px;
  background-color: #188754;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 5px;
}

.edit-button:hover{
  background-color: #0f6c44;
}
.patients-list-container {
  padding: 20px;
}

.title-container {
  display: flex;
  align-items: center;
}

.title-container i {
  margin-right: 20px; /* Adjust this value as needed */
}

.title {
  margin-left: 10px; 
}

.table-container {
  overflow-x: auto;
  text-align: center;
}

th, td {
  padding: 8px;
  text-align: center;
  border-bottom: 1px solid #ddd;
}

.box-form {
  margin: 0;
  width: 60%;
  background: #FFFFFF;
  border-radius: 10px;
  overflow: hidden;
  display: flex;
  flex: 1 1 100%;
  align-items: stretch;
  justify-content: space-between;
  box-shadow: 0 0 20px 6px #090b6f85;
}
@media (max-width: 980px) {
  .box-form {
    flex-flow: wrap;
    text-align: center;
    align-content: center;
    align-items: center;
  }
}
.left-title {
  font-family: 'Product Sans', sans-serif;
  font-size: 24px;
  font-style: italic;
  margin-top: 20px;
  color: #f0f0f0;
}
.box-form div {
  height: auto;
}
.box-form .left {
  color: #FFFFFF;
  background-size: cover;
  background-repeat: no-repeat;
  overflow: hidden;
}
.box-form .left .overlay {
  padding: 30px;
  width: 100%;
  height: 100%;
  background-color:#339933;
  overflow: hidden;
  box-sizing: border-box;
}
.box-form .left .overlay h1 {
  font-size: 10vmax;
  line-height: 1;
  font-weight: 900;
  margin-top: 40px;
  margin-bottom: 20px;
}
.box-form .left .overlay span p {
  margin-top: 30px;
  font-weight: 900;
}
.box-form .left .overlay span a {
  background: #3b5998;
  color: #FFFFFF;
  margin-top: 10px;
  padding: 14px 50px;
  border-radius: 100px;
  display: inline-block;
  box-shadow: 0 3px 6px 1px #042d4657;
}
.box-form .left .overlay span a:last-child {
  background: #1dcaff;
  margin-left: 30px;
}
.box-form .right {
  width:60%;
  padding: 40px;
  overflow: hidden;
}
@media (max-width: 980px) {
  .box-form .right {
    width: 100%;
  }
}
.box-form .right h5 {
  font-size: 6vmax;
  line-height: 0;
}
.box-form .right p {
  font-size: 14px;
  color: #B0B3B9;
}
.box-form .right .inputs {
  overflow: hidden;
}
.box-form .right input {
  width: 80%;
  padding: 10px;
  margin-top: 25px;
  font-size: 16px;
  border: none;
  outline: none;
  border-bottom: 2px solid #B0B3B9;
}
.box-form .right .buttons {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-left: 50px;
}
.box-form .right .remember-me--forget-password input {
  margin: 0;
  margin-right: 7px;
  width: auto;
}

.login-button {
  color: #fff;
  font-size: 20px;
  padding: 12px 35px;
  border-radius: 20px;
  display: inline-block;
  border: 0;
  outline: 0;
  background-color: #0f6c44;
  transition: background-image 0.3s;
  text-decoration: none;
  opacity: 90%;
  margin-right: 40px;
  width: 50%;

}

.login-button:hover {
opacity: 100%;
}
.login2-button {
  color: #fff;
  font-size: 20px;
  padding: 12px 35px;
  border-radius: 20px;
  display: inline-block;
  border: 0;
  outline: 0;
  background-color: #339933;
  transition: background-image 0.3s;
  text-decoration: none;
  opacity: 90%;
  margin-right: 40px;
  width: 50%;
}

.login2-button:hover {
opacity: 100%;
}

/* Background image for the entire page */
.page-container {
  background-image: url('../assets/abtc-bg.png');
  background-size: cover; /* Ensures it covers the entire container */
  background-position: center; /* Centers the image */
  background-repeat: no-repeat; /* Prevents repeating */
  height: 100vh; /* Full viewport height */
  width: 100vw; /* Full viewport width */
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0;
}

/* Styling for the form container */
.box-form {
  background: #FFFFFF;
  border-radius: 10px;
  box-shadow: 0 0 20px 6px #090b6f85;
  width: 100%;
  max-width: 1000px; /* Maximum width of the form */
  box-sizing: border-box; /* Ensure padding is included in width */
  overflow: hidden; /* Hide any overflow */
  margin-left: 20px;
}

@media (max-width: 768px) {
  .modal-content {
    max-width: 100%; /* Full screen for smaller devices */
  }

  .form-columns {
    flex-direction: column; /* Stack columns vertically */
  }
}

.mobile-login {
  display: flex;
  flex-direction: column;
  align-items: center;
  max-width: 350px;
  margin: 50px auto;
  padding: 20px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.mobile-logo {
  width: 100px;
  height: 100px;
  border-radius: 50%;
}

.mobile-title {
  font-size: 20px;
  font-weight: bold;
  margin-top: 10px;
}

.mobile-subtitle {
  font-size: 14px;
  color: gray;
}

.mobile-input {
  display: flex;
  align-items: center;
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  margin-top: 10px;
}

.mobile-input input {
  width: 100%;
  border: none;
  outline: none;
  padding: 8px;
}

.mobile-login-button, .mobile-register-button {
  width: 100%;
  padding: 12px;
  margin-top: 10px;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  cursor: pointer;
}

.mobile-login-button {
  background: #339933;
  color: white;
}

.mobile-register-button {
  background: #ccc;
  color: black;
}

/* Additional style tweaks for responsiveness */
@media (max-width: 980px) {
  .box-form {
    width: 90%; /* Make the form take up more of the viewport on small screens */
  }
}

</style>