<template>
  <div class="profile-view">
    <div class="page-header">
      <div class="title-banner">
        <h1 class="page-title">
          <i class="fas fa-user page-title-icon"></i>
          Profile
        </h1>
      </div>
    </div>
    
    <div class="cards-row">
          <!-- Personal Information Card -->
          <div class="profile-card personal-info">
            <h2 class="card-header personal-header">
              <i class="fas fa-user"></i> Personal Information
            </h2>
            <div class="profile-details">
              <div class="detail">
                <i class="fas fa-user"></i> <strong>Full Name:</strong> 
                {{ loggedInPatient.fname }} {{ loggedInPatient.mname }} {{ loggedInPatient.lname }} {{ loggedInPatient.extension }}
              </div>
              <div class="detail">
                <i class="fas fa-venus-mars"></i> <strong>Sex at Birth:</strong> 
                {{ loggedInPatient.sex === 'male' ? 'Male' : 'Female' }}
              </div>
              <div class="detail">
                <i class="fas fa-birthday-cake"></i> <strong>Birthdate:</strong> 
                {{ formatDate(loggedInPatient.birthdate) }}
              </div>
              <div class="detail">
                <i class="fas fa-map-marker-alt"></i> <strong>Address:</strong> 
                {{ loggedInPatient.address }}
              </div>
              <div class="detail">
                <i class="fas fa-calendar-alt"></i> <strong>Age:</strong> 
                {{ computeAge(loggedInPatient.birthdate) }}
              </div>
            </div>
          </div>
  
          <!-- Contact Information Card -->
          <div class="profile-card contact-info">
            <div class="card-header contact-header">
              <i class="fas fa-address-book"></i> Contact Information
            </div>
            <div class="profile-details">
              <div class="detail-contact">
                <i class="fas fa-phone"></i> <strong>Contact:</strong> 0{{ loggedInPatient.contact }}
              </div>
              <div class="detail">
                <i class="fas fa-envelope"></i> <strong>Email:</strong> {{ loggedInPatient.email }}
              </div>
            </div>
            <button class="edit-button" @click="editPatient(loggedInPatient)">
              <i class="fas fa-edit"></i> Update Profile
            </button>
          </div>
        </div>
      </div>

  <!-- EDIT MODAL -->
  <div class="modal" v-if="showEditModal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>UPDATE PROFILE</h2>
      </div>
      <div class="form-columns">
        <div class="form-column">
          <div class="form-group">
            <label for="edited-fname">First Name</label>
            <input type="text" id="edited-fname" v-model="editedPatient.fname" required>
          </div>
          <div class="form-group">
            <label for="edited-lname">Last Name</label>
            <input type="text" id="edited-lname" v-model="editedPatient.lname" required>
          </div>
          <div class="form-group">
            <label for="edited-address">Address</label>
            <select type="text" id="edited-address" v-model="editedPatient.address" required>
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
          <!-- <div class="form-group">
              <label for="edited-sex">Sex at Birth</label>
              <select id="edited-sex" v-model="editedPatient.sex" required>
                <option value="male">Male</option>
                <option value="female">Female</option>
              </select>
            </div> -->
        </div>
        <!-- Right Column -->
        <div class="form-column">
          <div class="form-group">
            <label for="edited-mname">Middle Name</label>
            <input type="text" id="edited-mname" v-model="editedPatient.mname">
          </div>
          <div class="form-group">
            <label for="edited-extension">Suffix</label>
            <select id="edited-extension" v-model="editedPatient.extension">
              <option value="Jr.">Jr.</option>
              <option value="Sr.">Sr.</option>
              <option value="I">I</option>
              <option value="II">II</option>
              <option value="III">III</option>
              <option value="IV">IV</option>
              <option value="V">V</option>
            </select>
          </div>
          <div class="form-group">
            <label for="edited-contact">Contact Number</label>
            <input type="text" id="edited-contact" v-model="editedPatient.contact" required>
          </div>
          <!-- <div class="form-group">
            <label for="password">Password</label>
            <input type="text" id="password" v-model="editedPatient.password" required>
          </div> -->
        </div>
      </div>
      <div class="button-group">
        <button type="submit" @click="submitEdit" class="submit-button">UPDATE</button>
        <button class="cancel-button" @click="showEditModal = false">CANCEL</button>
      </div>
    </div>
  </div>
</template>

<script>

import axios from 'axios';
import { mapState } from "vuex";
import Swal from 'sweetalert2';
  export default {
    name: 'PatientsList',
    data() {
      return {
        patients: [],
        showAddModal: false,
        showEditModal: false,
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
          password: ''
        },
        editedPatient: {
          user_id: '',
          fname: '',
          mname: '',
          lname: '',
          extension: '',
          address: '',
          sex: '',
          contact: '',
          password: ''
        }
      };
    },
    computed: {
      ...mapState(["user"]),
      loggedInPatient() {
        return this.patients.find(patient => patient.user_id === this.user.user_id) || {};
      }
    },
    mounted() {
      if (!this.user) {
        this.$store.commit('setUser', null);
        this.$router.push("/");
      } else {
        this.fetchPatients();
      }
    },
    methods: {
      computeAge(birthdate) {
        if (!birthdate) return '';
        const birthDate = new Date(birthdate);
        const today = new Date();
        let age = today.getFullYear() - birthDate.getFullYear();
        const monthDiff = today.getMonth() - birthDate.getMonth();
        if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
          age--; 
        }
        return age;
      },
      formatDate(dateString) {
        const date = new Date(dateString);
        const options = { month: 'long', day: 'numeric', year: 'numeric' };
        return date.toLocaleDateString('en-US', options);
      },
      submitForm() {
        axios.post('http://192.168.18.14:8000/api/user/', this.user.user_id)
          .then(response => {
            console.log('Patient added successfully:', response.data);
            this.showAddModal = false; // Close modal after successful submission
            this.fetchPatients(); // Fetch updated patient list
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
              password: ''
            };
          })
          .catch(error => {
            console.error('Error adding patient:', error);
          });
      },
      fetchPatients() {
        axios.get('http://192.168.18.14:8000/api/user/' + this.user.user_id)
          .then(response => {
            // Check if the response contains an array or an object and handle accordingly
            if (Array.isArray(response.data)) {
              this.patients = response.data.sort((a, b) => a.id - b.id);
            } else if (typeof response.data === 'object') {
              this.patients = [response.data];  // Wrap the object in an array
            } else {
              console.error('Unexpected response structure:', response.data);
            }
          })
          .catch(error => {
            console.error('Error fetching patients:', error);
          });
      },
      editPatient(patient) {
        this.editedPatient = { ...patient };
        this.showEditModal = true;
      },
      fullName(patient) {
        let nameParts = [];
        if (patient.fname) nameParts.push(patient.fname);
        if (patient.mname) nameParts.push(patient.mname.charAt(0) + '.');
        if (patient.lname) nameParts.push(patient.lname);
        if (patient.extension) nameParts.push(patient.extension);
        return nameParts.join(' ');
      },
      submitEdit() {
      // Show SweetAlert2 confirmation dialog before updating
        Swal.fire({
          title: 'Are you sure?',
          text: 'Do you want to update your profile with these changes?',
          icon: 'warning',
          showCancelButton: true,
          confirmButtonText: 'Yes, update it!',
          cancelButtonText: 'No, cancel'
        }).then((result) => {
          if (result.isConfirmed) {
            // Proceed with the update
            axios.put(`http://127.0.0.1:8000/api/user/${this.editedPatient.user_id}`, this.editedPatient)
              .then(response => {
                Swal.fire('Updated!', 'Your profile has been updated.', response);
                this.showEditModal = false;
                this.fetchPatients();
              })
              .catch(error => {
                Swal.fire('Error!', 'There was an error updating your profile.', 'error');
                console.error('Error updating patient:', error);
              });
          }
        });
      },
      resetFormFields() {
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
          password: ''
        };
      }
    }
  }
  </script>


<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&display=swap');

.profile-view {
  padding: 20px;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 20px;
  font-family: 'Quicksand', sans-serif;
  height: 100%;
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

.cards-row {
  display: flex;
  gap: 20px;
  width: 100%;
  align-items: flex-start;
}

.profile-card {
  flex: 1;
  min-width: 0;
  background: white;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border-radius: 16px;
  padding: 25px;
  position: relative;
  transition: all 0.3s ease-in-out;
  border: 1px solid rgba(0, 0, 0, 0.05);
  height: auto;
  overflow: visible;
}

.profile-card:hover {
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.12);
  transform: translateY(-2px);
}

.profile-card.personal-info {
  height: auto;
  overflow: visible;
}

.profile-card.contact-info {
  height: auto;
  overflow: visible;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 24px;
  font-weight: 600;
  padding: 20px;
  border-radius: 12px;
  color: #fff;
  margin: -25px -25px 25px -25px;
  font-family: 'Quicksand', sans-serif;
}

.personal-header {
  background: linear-gradient(135deg, #188754 0%, #157347 100%);
}

.contact-header {
  background: linear-gradient(135deg, #1e3a8a 0%, #1a3275 100%);
}

.profile-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
  font-size: 16px;
  color: #2c3e50;
  font-family: 'Quicksand', sans-serif;
}

.detail, .detail-contact {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 10px;
  transition: all 0.2s ease;
}

.detail:hover, .detail-contact:hover {
  background: #f1f3f5;
  transform: translateX(5px);
}

.detail i, .detail-contact i {
  color: #188754;
  font-size: 20px;
  width: 24px;
  text-align: center;
}

.detail strong, .detail-contact strong {
  font-weight: 600;
  color: #1e3a8a;
  min-width: 100px;
}

.edit-button {
  background: #007bff;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 10px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 10px;
  transition: all 0.3s ease;
  position: absolute;
  bottom: 25px;
  right: 25px;
  font-family: 'Quicksand', sans-serif;
  box-shadow: 0 4px 12px rgba(0, 123, 255, 0.2);
}

.edit-button:hover {
  background: #0056b3;
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0, 123, 255, 0.3);
}

.edit-button i {
  font-size: 18px;
}

/* Modal Styles */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 20px;
}

.modal-content {
  background: white;
  border-radius: 16px;
  width: 100%;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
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
}

.form-columns {
  display: flex;
  gap: 20px;
  padding: 20px;
}

.form-column {
  flex: 1;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #2c3e50;
  font-size: 0.95rem;
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-size: 0.95rem;
  font-family: 'Quicksand', sans-serif;
  transition: all 0.2s ease;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: #188754;
  box-shadow: 0 0 0 3px rgba(24, 135, 84, 0.1);
}

.button-group {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 20px;
  border-top: 1px solid #e2e8f0;
}

.submit-button,
.cancel-button {
  padding: 10px 24px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.2s ease;
  font-family: 'Quicksand', sans-serif;
}

.submit-button {
  background: #007bff;
  color: white;
  border: none;
}

.submit-button:hover {
  background: #157347;
  transform: translateY(-1px);
}

.cancel-button {
  background: #f8f9fa;
  color: #2c3e50;
  border: 1px solid #e2e8f0;
}

.cancel-button:hover {
  background: #e9ecef;
  transform: translateY(-1px);
}

/* Responsive Styles */
@media (max-width: 1024px) {
  .cards-row {
  flex-direction: column;
  }

  .profile-card {
    width: 100%;
  }

  .edit-button {
    position: relative;
    bottom: auto;
    right: auto;
    margin-top: 20px;
    width: 100%;
  justify-content: center;
  }
}

@media (max-width: 768px) {
  .profile-view {
    padding: 15px;
    gap: 15px;
  }

  .title-banner {
    padding: 1.25rem 1.5rem;
  }

  .page-title {
    font-size: 24px;
}

.profile-card {
  padding: 20px;
}

.card-header {
    margin: -20px -20px 20px -20px;
  padding: 15px;
    font-size: 20px;
  }

.profile-details {
    font-size: 15px;
    gap: 15px;
}

  .detail, .detail-contact {
    padding: 12px;
    flex-wrap: wrap;
  }

  .detail strong, .detail-contact strong {
    min-width: 80px;
  }

  .form-columns {
    flex-direction: column;
    gap: 0;
    padding: 15px;
}

  .modal-header {
    padding: 15px;
    font-size: 1.1rem;
}

  .button-group {
    padding: 15px;
    flex-direction: column;
  }

  .submit-button,
  .cancel-button {
    width: 100%;
    padding: 12px;
}
}

@media (max-width: 480px) {
  .profile-view {
    padding: 10px;
  gap: 10px;
  }

  .title-banner {
    padding: 1rem;
  }

  .page-title {
    font-size: 20px;
  }

  .profile-card {
    padding: 15px;
}

.card-header {
    margin: -15px -15px 15px -15px;
    padding: 12px;
    font-size: 18px;
  }

  .profile-details {
    font-size: 14px;
    gap: 10px;
  }

  .detail, .detail-contact {
  padding: 10px;
  }

  .detail i, .detail-contact i {
    font-size: 16px;
    width: 20px;
  }

  .detail strong, .detail-contact strong {
    min-width: 70px;
    font-size: 13px;
  }

  .modal {
    padding: 4px;
  }

  .modal-content {
    max-width: none;
    width: 98vw;
    min-width: 0;
    padding: 8px 4px;
    border-radius: 10px;
    max-height: 70vh;
    overflow-y: auto;
    overflow-x: hidden;
  }

  .modal-header {
    padding: 10px 4px;
    font-size: 1rem;
    border-radius: 10px 10px 0 0;
    margin: -15px -15px 15px -15px;
  }

  .form-columns {
    flex-direction: column;
    gap: 0;
    padding: 8px 4px;
  }

  .form-group {
    margin-bottom: 12px;
  }

  .form-group label {
    font-size: 0.85rem;
    margin-bottom: 5px;
  }

  .form-group input,
  .form-group select {
    font-size: 0.85rem;
    padding: 7px 8px;
    border-radius: 7px;
  }

  .button-group {
    padding: 8px 4px;
    flex-direction: column;
    gap: 8px;
  }

  .submit-button,
  .cancel-button {
    width: 100%;
    padding: 10px;
    font-size: 0.95rem;
    border-radius: 7px;
  }
}
</style>