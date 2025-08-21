<template>
  <div class="request-view">
    <div class="page-header">
      <div class="title-banner">
        <h1 class="page-title">
          <i class="fas fa-syringe page-title-icon"></i>
          Request
        </h1>
      </div>
    </div>
    <!--ADD MODAL-->
    <div class="modal" v-if="showAddModal">
    <div class="modal-content">
      <div class="modal-header">
      <h2>Request Vaccination Form</h2>
      </div>
      <div class="form-columns">
        <!-- Left Column -->
        <div class="form-column">

          <div class="form-group">
            <label for="lname">Date of Exposure</label>
            <input type="date" id="lname" v-model="newPatient.expdate" :max="getCurrentDate()" required>
          </div>

          <div class="form-group">
            <label for="sex">Address of Exposure</label>
            <select id="source" v-model="newPatient.expplace" required>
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
            <input v-if="newPatient.expplace == 'Others'" placeholder="Please specify" />
          </div>

          <div class="form-group">
            <label for="sex">Source of Exposure</label>
            <select id="source" v-model="newPatient.expsource" required>
              <option value="Dog">Dog</option>
              <option value="Cat">Cat</option>+
              <option value="Others">Others</option>
            </select>
          </div>

          
        </div>

        <!-- Right Column -->
        <div class="form-column">
          <div class="form-group">
            <label for="address">Type of Exposure</label>
            <select id="address" v-model="newPatient.exptype" required>
              <option value="Bite">Bite</option>
              <option value="Non-Bite">Non-Bite</option>
            </select>
          </div>

          <div class="form-group">
            <label for="email">Site of Exposure</label>
            <select id="email" v-model="newPatient.expsite" required>
              <option value="Left Hand">Left Hand</option>
              <option value="Right Hand">Right Hand</option>
              <option value="Left Arm">Left Arm</option>
              <option value="Right Arm">Right Arm</option>
              <option value="Left Leg">Left Leg</option>
              <option value="Right Leg">Right Leg</option>
              <option value="Left Foot">Left Foot</option>
              <option value="Right Foot">Right Foot</option>
              <option value="Head Part">Head Part</option>
            </select>
          </div>

          <div class="form-group">
            <label for="mname" style="font-size: 15px;">Was Wound Washed?</label>
            <select id="mname" v-model="newPatient.wash" required>
              <option value="1">Yes</option>
              <option value="0">No</option>
            </select>
          </div>
          
        </div>
      </div>

      <div class="button-group">
        <button type="submit" @click=submitForm class="submit-button">Submit</button>
        <button class="cancel-button" @click="showAddModal = false">Cancel</button>
      </div>
    </div>
  </div>
  <div v-if="hasActiveOrPendingRecord" class="button-container">
    <span class="cta-icon"><i class="fas fa-bell"></i></span>
    <span class="cta-text">You have an active or pending vaccination record.</span>
    </div>

    <div v-else class="button-container">
    <span class="cta-icon"><i class="fas fa-syringe"></i></span>
    <span class="cta-text">Request your vaccination record now!</span>
      <button class="add-button" @click="showAddModal = true">Request Vaccination Record</button>
  </div>
    </div>
</template>

<script>
import { mapState } from "vuex";
import axios from 'axios';
import Swal from 'sweetalert2';
  export default {
    name: 'NewPatients',
    data() {
      return {
        availableUsers: [],
        patients: [],
        showAddModal: false,
        showEditModal: false,
        newPatient: { 
          user_id: '',
          expdate: '',
          exptype: '',
          expplace: '',
          expsource: '',
          expsite: '',
          wash: '',
        },
        editedPatient: {
          vacc_id: '',
          user_id: '',
          expcateg: '',
          day0: '',
          expdate: '',
          expplace: '',
          expsource: '',
          expsite: '',
          wash: '',
        }
      };
    },
    computed: {
      ...mapState(["user"]),
      loggedInPatient() {
        return this.patients.find(patient => patient.user_id === this.user.user_id) || {};
      },
      hasActiveOrPendingRecord() {
        // Filter records to find only those belonging to the logged-in user
        const userRecords = this.patients.filter(patient => patient.user_id === this.user.user_id);
        // Check if any of the user's records have a status not equal to 4
        return userRecords.some(patient => patient.status !== 4);
      }
    },
    mounted() {
      if (!this.user) {
        this.$store.commit('setUser', null);
        this.$router.push("/");
      } else {
      this.newPatient.user_id = this.user.user_id;
      this.fetchPatients();
      this.fetchAvailableUsers();
      }
    },
    methods: {
      fetchAvailableUsers() {
        axios.get('http://192.168.18.14:8000/api/user')
          .then(response => {
            // Store the fetched users in availableUsers
            this.availableUsers = response.data;
          })
          .catch(error => {
            console.error('Error fetching available users:', error);
          });
      },
      userFullName(user) {
        return `${user.fname} ${user.mname} ${user.lname}`;
      },
      formatDate(dateString) {
        const date = new Date(dateString);
        const options = { month: 'long', day: 'numeric', year: 'numeric' };
        return date.toLocaleDateString('en-US', options);
      },
      getCurrentDate() {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, '0'); // Add leading zero if needed
      const day = String(now.getDate()).padStart(2, '0'); // Add leading zero if needed
      return `${year}-${month}-${day}`; // Format: YYYY-MM-DD
    },
      getFutureDate(days) {
        const now = new Date();
        const futureDate = new Date(now.setDate(now.getDate() + days));
        const monthNames = ["January", "February", "March", "April", "May", "June",
        "July", "August", "September", "October", "November", "December"];
        const month = monthNames[futureDate.getMonth()];
        const day = futureDate.getDate();
        const year = futureDate.getFullYear();
        return `${month} ${day}, ${year}`;
      },
      calculateAge(birthdate) {
        const today = new Date();
        const birthDate = new Date(birthdate);
        let age = today.getFullYear() - birthDate.getFullYear();
        const monthDiff = today.getMonth() - birthDate.getMonth();
        if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
          age--;
        }
        return age;
      },
      submitForm() {
        Swal.fire({
          title: 'Are you sure?',
          text: 'Do you want to submit this vaccination request?',
          icon: 'warning',
          showCancelButton: true,
          confirmButtonText: 'Yes, submit it!',
          cancelButtonText: 'No, cancel',
          reverseButtons: true
        }).then((result) => {
          if (result.isConfirmed) {
            if (this.newPatient.expsource === 'Others') {
              this.newPatient.expsource = this.newPatient.otherSource;
              delete this.newPatient.otherSource;
            }
            this.newPatient.expplace = this.user.address;
            axios.post('http://192.168.18.14:8000/api/record', this.newPatient)
              .then(response => {
                console.log('Record added successfully:', response.data);
                this.showAddModal = false; // Close modal after successful submission
                this.fetchPatients(); // Fetch updated patient list
                // Reset form fields if needed
                this.newPatient = {
                  user_id: '',
                  expdate: '',
                  exptype: '',
                  expsource: '',
                  expplace: '',
                  expsite: '',
                  wash: '',
                  otherSource: '',
                };
              })
              .catch(error => {
                console.error('Error adding record:', error);
              });
          }
        });
      },
      fetchPatients() {
        axios.get('http://192.168.18.14:8000/api/record')
          .then((response) => {
            const recordData = response.data;
            console.log('Fetched record data:', recordData);

            const userIds = recordData.map(patient => patient.user_id);
            axios.get('http://192.168.18.14:8000/api/user', { params: { ids: userIds }})
              .then((userResponse) => {
                const userData = userResponse.data;
                console.log('Fetched user data:', userData);

                const patients = recordData.map(record => {
                  const user = userData.find(user => user.user_id === record.user_id);
                  return {
                    ...record,
                    fname: user.fname,
                    mname: user.mname,
                    lname: user.lname,
                    extension: user.extension,
                    birthdate: user.birthdate,
                    address: user.address,
                    contact: user.contact,
                    sex: user.sex
                  };
                });
                console.log('Processed patients:', patients);
                this.patients = patients;
              })
              .catch(error => {
                console.error('Error fetching user data:', error);
              });
          })
          .catch(error => {
            console.error('Error fetching record data:', error);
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
        axios.put(`http://192.168.18.14:8000/api/record/${this.editedPatient.vacc_id}`, {expcateg: this.editedPatient.expcateg})
          .then(response => {
            console.log('Record updated successfully:', response.data);
            this.showEditModal = false;
            this.fetchPatients();
          })
          .catch(error => {
            console.error('Error updating record:', error);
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
*,
*:before,
*:after {
  font-family: 'Quicksand', sans-serif !important;
}
.request-view {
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
  margin: -25px -25px 25px -25px;
}

@media (max-width: 768px) {
  .request-view {
    padding: 15px;
    gap: 15px;
  }
  .title-banner {
    padding: 1.25rem 1.5rem;
  }
  .page-title {
    font-size: 24px;
  }

  .patients-container {
    display: flex;
    justify-content: center;
  }
}

.edit-button-container {
  align-self: flex-end;
  font-family: 'Product Sans', sans-serif;
}
.modal {
  display: flex;
  align-items: center;
  justify-content: center;
  position: fixed;
  z-index: 1;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  font-family: 'Quicksand', sans-serif;
}

.modal-content {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
  max-width: 400px; /* Adjust the maximum width as needed */
  width: 100%;
  font-family: 'Quicksand', sans-serif;
  position: relative;  /* Ensures close button is positioned relative to modal content */
  text-align: left;
}

.close {
  position: absolute;
  top: 10px;
  font-family: 'Quicksand', sans-serif;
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
  font-family: 'Quicksand', sans-serif;
  cursor: pointer;
}

.submit-button:hover {
  background-color: #185c3c;
}

.button-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  margin-top: 30px;
  width: 100%;
}

.add-button {
  background: linear-gradient(135deg, #188754 0%, #157347 100%);
  color: #fff;
  border: none;
  padding: 16px 40px;
  border-radius: 12px;
  font-size: 1.2rem;
  font-weight: 700;
  font-family: 'Quicksand', sans-serif;
  box-shadow: 0 4px 16px rgba(24, 135, 84, 0.15);
  cursor: pointer;
  transition: background 0.3s, box-shadow 0.3s, transform 0.2s;
  outline: none;
  margin: 0 auto;
  display: block;
}

.add-button:hover, .add-button:focus {
  background: linear-gradient(135deg, #157347 0%, #188754 100%);
  box-shadow: 0 8px 24px rgba(24, 135, 84, 0.22);
  transform: translateY(-2px) scale(1.03);
}

@media (max-width: 480px) {
  .request-view {
    padding: 10px;
    gap: 10px;
  }
  .title-banner {
    padding: 1rem;
  }
  .page-title {
    font-size: 20px;
  }
}

.bg-title {
  z-index: -1;
  position: absolute;
  opacity: 10%;
  top: 0;
  right: 0;
  margin: 0;
  font-size: 100px;
  font-family: Impact, fantasy;
  margin-right: 10px;
}
.top-container {
  display: flex;
  margin: 0.5rem;
  padding-top: 2%;
  position: relative;
  margin-left: 15%;
}

.patient {
  display: flex;
  align-items: center;
  flex: 1;
}

.patient .text {
  margin-left: 1rem;
  color: var(--dark);
  font-size: 1.5rem;
  font-weight: 900;
  font-size: 30px;
  letter-spacing: 6px;
}

.patient i {
  color: var(--dark);
  font-size: 3rem;
  position: relative;
}

hr {
  flex-basis: 100%;
  border: none;
  border-top: 1px solid #ddd;
  margin: 2.5rem 0 0 0;
}

.patient-info-wrapper {
  display: flex;
  flex-direction: column;
}
.id-info { 
  margin-top: 10px;
  display: flex;
  flex-direction: column;
}
.id-info div {
  margin-top: 5px; /* Adjust spacing between IDs */
}
.text-info {
  flex-basis: 100%;
}
.image-container {
  display: flex;
  align-items: center;
}
.image-container {
  width: 150px; /* Adjust width as needed */
  height: auto; /* Adjust height as needed */
  overflow: hidden;
  justify-content: flex-start;
  flex-direction: column;
  margin-right: 10px;
}

.patient-image {
  width: 100%; /* Make the image fill its container */
  height: auto; /* Maintain aspect ratio */
}
.patients-container {
  display: flex;
  flex-wrap: wrap;
  font-family: 'Product Sans', sans-serif;
  justify-content: center;
}

.patient-box {
  width: 40%; /* Each box takes up 50% of the container width */
  padding: 10px;
  box-sizing: border-box; /* Include padding in the width calculation */
}

.patient-info {
  display: flex;
  align-items: flex-start;
  border-radius: 5px;
  padding: 10px;
  margin-bottom: 10px;
  background-color: #FBFBFB;
  text-align: left;
}
@media (max-width: 768px) {
  .patients-container {
    display: flex;
    justify-content: center;
  }
}

.edit-button-container {
  align-self: flex-end;
  font-family: 'Product Sans', sans-serif;
}
.modal {
  display: flex;
  align-items: center;
  justify-content: center;
  position: fixed;
  z-index: 1;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  font-family: 'Quicksand', sans-serif;
}

.modal-content {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
  max-width: 400px; /* Adjust the maximum width as needed */
  width: 100%;
  font-family: 'Quicksand', sans-serif;
  position: relative;  /* Ensures close button is positioned relative to modal content */
  text-align: left;
}

.close {
  position: absolute;
  top: 10px;
  font-family: 'Quicksand', sans-serif;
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
  font-family: 'Quicksand', sans-serif;
  cursor: pointer;
}

.submit-button:hover {
  background-color: #185c3c;
}

.button-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  margin-top: 30px;
  width: 100%;
}

.add-button {
  background: linear-gradient(135deg, #188754 0%, #157347 100%);
  color: #fff;
  border: none;
  padding: 16px 40px;
  border-radius: 12px;
  font-size: 1.2rem;
  font-weight: 700;
  font-family: 'Quicksand', sans-serif;
  box-shadow: 0 4px 16px rgba(24, 135, 84, 0.15);
  cursor: pointer;
  transition: background 0.3s, box-shadow 0.3s, transform 0.2s;
  outline: none;
  margin: 0 auto;
  display: block;
}

.add-button:hover, .add-button:focus {
  background: linear-gradient(135deg, #157347 0%, #188754 100%);
  box-shadow: 0 8px 24px rgba(24, 135, 84, 0.22);
  transform: translateY(-2px) scale(1.03);
}

@media (max-width: 480px) {
  .add-button {
    padding: 12px 20px;
    font-size: 1rem;
    border-radius: 10px;
  }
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
  font-family: 'Quicksand', sans-serif;
}

.edit-button:hover{
  background-color: #12225c;
}
.patients-list-container {
  padding: 20px;
  font-family: 'Product Sans', sans-serif;
}

.title-container {
  display: flex;
  align-items: center;
  font-family: 'Product Sans', sans-serif;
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
  font-family: 'Product Sans', sans-serif;
}

.form-columns {
  display: flex;
}

.form-column {
  flex: 1;
  padding-right: 20px;
  font-family: 'Product Sans', sans-serif;
}

.form-columns {
  display: flex;
  font-family: 'Product Sans', sans-serif;
}

.form-column {
  flex: 1;
  padding-right: 20px;
  font-family: 'Product Sans', sans-serif;
}

.form-group {
  margin-bottom: 20px;
  font-family: 'Quicksand', sans-serif;
}

.label {
  font-weight: bold;
  margin-bottom: 5px;
  display: block;
  font-family: 'Quicksand', sans-serif;
}

input[type="text"],
input[type="email"],
input[type="password"],
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  box-sizing: border-box;
  font-family: 'Quicksand', sans-serif;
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
  font-family: 'Quicksand', sans-serif;
}

.button-group {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
  font-family: 'Quicksand', sans-serif;
}

.cancel-button,
.submit-button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
  font-family: 'Quicksand', sans-serif;
}

.cancel-button {
  background-color: #ccc;
  color: #333;
  font-family: 'Quicksand', sans-serif;
}

.submit-button {
  background-color: #188754;
  color: white;
  font-family: 'Quicksand', sans-serif;
  margin-right: 4px;
}

.submit-button:hover {
  background-color: #185c3c;
}
table {
  width: 100%;
  border-collapse: collapse;
  font-family: 'Product Sans', sans-serif;
}

th, td {
  padding: 8px;
  text-align: center;
  border-bottom: 1px solid #ddd;
}

th {
  background-color: #1e3a8a;
  color: white;
}
@media (max-width: 768px) {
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
}

.cta-icon {
  font-size: 2.5rem;
  color: #188754;
  margin-bottom: 10px;
  display: block;
}

.cta-text {
  display: block;
  font-size: 1.35rem;
  font-weight: 700;
  color: #1e3a8a;
  margin-bottom: 18px;
  letter-spacing: 0.5px;
  text-shadow: 0 2px 8px rgba(24, 135, 84, 0.08);
}

@media (max-width: 480px) {
  .cta-icon {
    font-size: 2rem;
  }
  .cta-text {
    font-size: 1.1rem;
    margin-bottom: 14px;
  }
}

.modal,
.modal-content,
.modal-header,
.form-group label,
.form-group input,
.form-group select,
.submit-button,
.cancel-button {
  font-family: 'Quicksand', sans-serif !important;
}

@media (max-width: 480px) {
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
    background: linear-gradient(135deg, #188754 0%, #157347 100%);
    color: white;
    padding: 20px;
    border-radius: 16px 16px 0 0;
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: 0.5px;
    text-align: center;
    font-family: 'Quicksand', sans-serif;
    margin: -20px -25px 25px -20px;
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