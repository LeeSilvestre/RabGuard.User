<template>
  <div class="vaccine-view">
    <div class="page-header">
      <div class="title-banner">
        <h1 class="page-title">
          <i class="fas fa-syringe page-title-icon"></i>
          Vaccine Record
        </h1>
        <button class="download-button download-desktop" @click="downloadPDF">
          <i class="fas fa-download download-icon"></i>
          Download PDF
        </button>
      </div>
    </div>
    <div v-if="filteredPatients.length === 0" class="no-data-container">
      <i class="fas fa-folder-open no-data-icon"></i>
      <div class="no-data-text">No Vaccination Record</div>
    </div>
    <div v-else class="patients-container">
      <div
        class="patient-box"
        v-for="(patient, index) in filteredPatients"
        :key="index"
      >
        <div class="patient-summary" @click="toggleExpand(index)">
          <div class="image-container">
            <img class="patient-image" src="../assets/profile.jpg" alt="Profile Image">
          </div>
          <div class="summary-info">
            <div class="summary-main">
              <span class="summary-name">{{ fullName(patient) }}</span>
              <span class="summary-age">Age: {{ calculateAge(patient.birthdate) }}</span>
            </div>
            <div class="summary-id">VACC ID: {{ patient.vacc_id }}</div>
          </div>
          <button class="expand-btn" :aria-expanded="expandedIndex === index">
            <i :class="expandedIndex === index ? 'fas fa-chevron-up' : 'fas fa-chevron-down'"></i>
          </button>
        </div>
        <transition name="expand-fade">
          <div v-if="expandedIndex === index" class="patient-details">
            <div class="info-section personal-section">
              <div class="section-title"><i class="fas fa-user"></i> Personal Information</div>
              <div class="info-row"><strong>Address:</strong> {{ patient.address }}</div>
              <div class="info-row"><strong>Sex at Birth:</strong> {{ patient.sex === 'male' ? 'M' : 'F' }}</div>
              <div class="info-row"><strong>Contact:</strong> 0{{ patient.contact }}</div>
            </div>
            <div class="info-section medical-section">
              <div class="section-title"><i class="fas fa-notes-medical"></i> Medical Information</div>
              <div class="info-row"><strong>Date of Exposure:</strong> {{ formatDate(patient.expdate) }}</div>
              <div class="info-row"><strong>Place of Exposure:</strong> {{ patient.expplace }}</div>
              <div class="info-row"><strong>Type of Exposure:</strong> {{ patient.exptype }}</div>
              <div class="info-row"><strong>Source of Exposure:</strong> {{ patient.expsource }}</div>
              <div class="info-row"><strong>Category of Exposure:</strong> {{ patient.expcateg }}</div>
              <div class="info-row"><strong>Site of Exposure:</strong> {{ patient.expsite }}</div>
              <div class="info-row"><strong>Washing of Bite Wound:</strong> {{ patient.wash === 0 ? 'NO' : 'YES' }}</div>
            </div>
            <div class="info-section schedule-section">
              <div class="section-title"><i class="fas fa-calendar-alt"></i> Schedules</div>
              <div class="info-row"><strong>Day 0:</strong> {{ formatDate(patient.date0) }}<i class="fas fa-check"></i></div>
              <div class="info-row"><strong>Day 3:</strong> {{ formatDate(patient.date3) }}<template v-if="patient.day3 === 1"><i class="fas fa-check"></i></template></div>
              <div class="info-row"><strong>Day 7:</strong> {{ formatDate(patient.date7) }}<template v-if="patient.day7 === 1"><i class="fas fa-check"></i></template></div>
              <div class="info-row"><strong>Day 28:</strong> {{ formatDate(patient.date28) }}<template v-if="patient.day28 === 1"><i class="fas fa-check"></i></template></div>
            </div>
          </div>
        </transition>
      </div>
    </div>
    <!-- Floating Download Button for Mobile -->
    <button class="download-fab" @click="downloadPDF">
      <i class="fas fa-download"></i>
    </button>
  </div>
</template>

<script>
import axios from 'axios';
import { mapState } from "vuex";
import jsPDF from 'jspdf';
import autoTable from 'jspdf-autotable';
import logo from '../assets/Logo-Health.png'; // Adjust the path based on your project structure

export default {
  name: 'NewPatients',
  data() {
    return {
      patients: [],
      expandedIndex: null,
    };
  },
  computed: {
    ...mapState(["user"]),
    filteredPatients() {
      return this.patients.filter(patient => patient.user_id === this.user.user_id && (patient.status == 1 || patient.status == 3 || patient.status == 2));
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
    formatDate(dateString) {
      const date = new Date(dateString);
      const options = { month: 'long', day: 'numeric', year: 'numeric' };
      return date.toLocaleDateString('en-US', options);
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
    fullName(patient) {
      let nameParts = [];
      if (patient.fname) nameParts.push(patient.fname);
      if (patient.mname) nameParts.push(patient.mname.charAt(0) + '.');
      if (patient.lname) nameParts.push(patient.lname);
      if (patient.extension) nameParts.push(patient.extension);
      return nameParts.join(' ');
    },
    downloadPDF() {
  const doc = new jsPDF("p", "mm", "a4");

  const primaryColor = [0, 102, 204]; // Dark blue color
  const lightGray = [240, 240, 240]; // Light gray for sections

  // Adding logo and header
  doc.addImage(logo, 'PNG', 10, 10, 30, 30);
  doc.setFontSize(18);
  doc.setTextColor(...primaryColor);
  doc.text('Animal Bite Treatment Center', 50, 20);
  doc.setFontSize(12);
  doc.text('Olongapo City, Zambales', 50, 27);
  doc.text('Patient Vaccination Record', 50, 34);

  // Line Separator
  doc.setDrawColor(...primaryColor);
  doc.setLineWidth(0.5);
  doc.line(10, 40, 200, 40);

  let yPos = 45;

  // Loop through patients
  this.filteredPatients.forEach((patient, index) => {
    if (index > 0) {
      doc.addPage();
      yPos = 45;
    }

    // Patient Info Section
    doc.setFontSize(12);
    doc.setFillColor(...lightGray);
    doc.rect(10, yPos, 190, 10, 'F');
    doc.setTextColor(0);
    doc.text(`Patient Information`, 12, yPos + 7);
    yPos += 15;

    const patientDetails = [
      { label: 'VACC ID:', value: patient.vacc_id },
      { label: 'Name:', value: this.fullName(patient) },
      { label: 'Age:', value: this.calculateAge(patient.birthdate) },
      { label: 'Address:', value: patient.address },
      { label: 'Sex at Birth:', value: patient.sex === 'male' ? 'Male' : 'Female' },
      { label: 'Contact:', value: `0${patient.contact}` },
    ];

    patientDetails.forEach((detail) => {
      doc.setFont('helvetica', 'bold');
      doc.text(`${detail.label}`, 12, yPos);
      doc.setFont('helvetica', 'normal');
      doc.text(`${detail.value}`, 50, yPos);
      yPos += 8;
    });

    // Exposure Info Table
    autoTable(doc, {
      startY: yPos + 5,
      head: [['Date of Exposure', 'Place', 'Type', 'Source', 'Category', 'Site', 'Washing']],
      body: [[
        this.formatDate(patient.expdate),
        patient.expplace,
        patient.exptype,
        patient.expsource,
        patient.expcateg,
        patient.expsite,
        patient.wash === 0 ? 'No' : 'Yes'
      ]],
      theme: 'grid',
      headStyles: { fillColor: primaryColor },
      alternateRowStyles: { fillColor: lightGray },
    });

    yPos = doc.previousAutoTable.finalY + 10;

    // Vaccination Schedule Section
    doc.setFontSize(12);
    doc.setFillColor(...lightGray);
    doc.rect(10, yPos, 190, 10, 'F');
    doc.text('Vaccination Schedules:', 12, yPos + 7);
    yPos += 15;

    const schedules = [
      { day: 'Day 0', date: this.formatDate(patient.date0), completed: true },
      { day: 'Day 3', date: this.formatDate(patient.date3), completed: patient.day3 === 1 },
      { day: 'Day 7', date: this.formatDate(patient.date7), completed: patient.day7 === 1 },
      { day: 'Day 28', date: this.formatDate(patient.date28), completed: patient.day28 === 1 },
    ];

    schedules.forEach(schedule => {
      doc.text(
        `${schedule.day}: ${schedule.date}`,
        12,
        yPos
      );
      if (schedule.completed) {
        doc.circle(90, yPos - 2, 2, 'F'); // Completed symbol
      } else {
        doc.setDrawColor(255, 0, 0);
        doc.circle(90, yPos - 2, 2); // Not completed outline
      }
      yPos += 8;
    });

    yPos += 10;

    // Footer
    doc.setFontSize(10);
    doc.setTextColor(150);
  });

  doc.save('Patient_Vaccination_Record.pdf');
},
    fetchPatients() {
      axios.get('http://192.168.18.14:8000/api/record/')
        .then((response) => {
          const recordData = response.data;
          const userIds = recordData.map(patient => patient.user_id);
          axios.get('http://192.168.18.14:8000/api/user', { params: { ids: userIds }})
            .then((userResponse) => {
              const userData = userResponse.data;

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
    toggleExpand(index) {
      this.expandedIndex = this.expandedIndex === index ? null : index;
    },
  }
};
</script>

<style scoped>
.vaccine-view {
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
  display: flex;
  justify-content: space-between;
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
  .vaccine-view {
    padding: 15px;
    gap: 15px;
  }
  .title-banner {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
    padding: 1.25rem 1.5rem;
  }
  .page-title {
    font-size: 24px;
  }
  .download-button {
    width: 100%;
    padding: 12px 0;
    font-size: 0.95rem;
    margin-top: 8px;
  }
}

@media (max-width: 480px) {
  .vaccine-view {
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
.patients-list-container {
  position: relative;
  padding-top: 60px; /* Ensures space at the top for the button */
}

.download-button {
  background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
  color: #fff;
  border: none;
  border-radius: 24px;
  padding: 14px 36px;
  font-size: 1.15rem;
  font-weight: 700;
  font-family: 'Quicksand', sans-serif;
  box-shadow: 0 4px 16px rgba(0, 123, 255, 0.13);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 12px;
  transition: background 0.3s, box-shadow 0.3s, transform 0.2s;
  outline: none;
  margin: 0;
  position: static;
}
.download-button:hover, .download-button:focus {
  background: linear-gradient(135deg, #0056b3 0%, #007bff 100%);
  box-shadow: 0 8px 24px rgba(0, 123, 255, 0.22);
  transform: translateY(-2px) scale(1.04);
}
.download-icon {
  font-size: 1.3em;
  color: #fff;
  margin-right: 4px;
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
  background: #fff;
  box-shadow: 0 4px 24px rgba(24, 135, 84, 0.10), 0 1.5px 6px rgba(0,0,0,0.04);
  border-radius: 18px;
  padding: 28px 24px 20px 24px;
  margin: 24px 12px 0 0;
  width: 60%;
  min-width: 320px;
  max-width: 600px;
  border: none;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.25s, transform 0.18s;
  overflow: hidden;
  cursor: pointer;
}
.patient-box:hover {
  box-shadow: 0 8px 32px rgba(24, 135, 84, 0.18), 0 2px 8px rgba(0,0,0,0.08);
  transform: translateY(-4px) scale(1.015);
}
.patient-info {
  display: flex;
  align-items: flex-start;
  border-radius: 12px;
  padding: 0;
  margin-bottom: 0;
  background-color: transparent;
  text-align: left;
  gap: 18px;
}
.image-container {
  width: 90px;
  min-width: 90px;
  height: 90px;
  border-radius: 50%;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(24, 135, 84, 0.10);
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f7f8f9;
  margin-right: 10px;
  flex-direction: column;
}
.patient-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}
.text-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 1.05rem;
  color: #2c3e50;
  font-family: 'Quicksand', sans-serif;
}
.id-info {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.id-info div {
  margin-top: 2px;
  font-size: 0.98rem;
}
@media (max-width: 1024px) {
  .patient-box {
    width: 90%;
    max-width: 100%;
    margin: 18px auto 0 auto;
    padding: 22px 10px 16px 0;
  }
}
@media (max-width: 768px) {
  .patient-box {
    width: 100%;
    max-width: 100%;
    margin: 14px 0 0 0;
    padding: 18px 0 12px 0;
  }
  .patient-info {
    flex-direction: column;
    gap: 10px;
  }
  .image-container {
    margin: 0 auto 10px auto;
  }
  .summary-main {
    font-size: 1rem;
  }
  .summary-name {
    font-size: 1.05rem;
  }
  .summary-age {
    font-size: 0.95rem;
  }
  .summary-id {
    font-size: 0.9rem;
  }
  .info-row {
    font-size: 0.93rem;
  }
  .section-title {
    font-size: 0.98rem;
  }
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
  font-family: 'Product Sans', sans-serif;
}

.label {
  font-weight: bold;
  margin-bottom: 5px;
  display: block;
  font-family: 'Product Sans', sans-serif;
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
  font-family: 'Product Sans', sans-serif;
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
  font-family: 'Product Sans', sans-serif;
}

.button-group {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
  font-family: 'Product Sans', sans-serif;
}

.cancel-button,
.submit-button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
  font-family: 'Product Sans', sans-serif;
}

.cancel-button {
  background-color: #ccc;
  color: #333;
  font-family: 'Product Sans', sans-serif;
}

.submit-button {
  background-color: #1e3a8a;
  color: white;
  font-family: 'Product Sans', sans-serif;
}

.submit-button:hover {
  background-color: #12225c;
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
@media (max-width: 1024px) {
  .download-button {
    bottom: 15px;
    right: 15px;
    padding: 8px 15px; /* Smaller padding for tablets and smaller screens */
    font-size: 0.9rem;  /* Smaller text size */
  }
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
    margin-right: 30%;
  }

  .patient-box {
    width: 120%; /* Full width on smaller screens */
  }
  .download-button {
    bottom: auto;
    position:absolute;
    top: 5%;
  margin: 20px auto;  /* Center horizontally if inside a block container */
  display: inline-block; /* Or block, depending on layout */
  }

}
.patient-summary {
  display: flex;
  align-items: center;
  gap: 18px;
  padding: 0 0 0 0;
  min-height: 90px;
  position: relative;
}
.summary-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.summary-main {
  display: flex;
  align-items: center;
  gap: 18px;
  font-size: 1.15rem;
  font-weight: 700;
  color: #188754;
  font-family: 'Quicksand', sans-serif;
}
.summary-name {
  font-size: 1.18rem;
  font-weight: 700;
  color: #1e3a8a;
}
.summary-age {
  font-size: 1.05rem;
  color: #555;
  font-weight: 700;
}
.summary-id {
  font-size: 0.98rem;
  color: #888;
  font-weight: 700;
}
.expand-btn {
  background: none;
  border: none;
  color: #188754;
  font-size: 1.3rem;
  cursor: pointer;
  margin-left: 10px;
  transition: color 0.2s;
  outline: none;
  display: flex;
  align-items: center;
}
.expand-btn:focus, .expand-btn:hover {
  color: #157347;
}
.patient-details {
  padding: 18px 0 0 0;
  animation: fadeIn 0.3s;
}
.expand-fade-enter-active, .expand-fade-leave-active {
  transition: all 0.3s cubic-bezier(.4,0,.2,1);
}
.expand-fade-enter-from, .expand-fade-leave-to {
  opacity: 0;
  max-height: 0;
  transform: scaleY(0.95);
}
.expand-fade-enter-to, .expand-fade-leave-from {
  opacity: 1;
  max-height: 1000px;
  transform: scaleY(1);
}
.info-section {
  background: #f8f9fa;
  border-radius: 10px;
  padding: 16px 18px;
  margin-bottom: 16px;
  box-shadow: 0 1px 4px rgba(24,135,84,0.04);
}
.section-title {
  font-size: 1.08rem;
  font-weight: 700;
  color: #188754;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: 'Quicksand', sans-serif;
}
.info-row {
  font-size: 1rem;
  color: #2c3e50;
  margin-bottom: 6px;
  font-family: 'Quicksand', sans-serif;
}
.schedule-section .info-row {
  margin-bottom: 4px;
}
.no-data-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 320px;
  height: 40vh;
  width: 100%;
  text-align: center;
  margin: 0 auto;
}
.no-data-icon {
  font-size: 3.2rem;
  color: #b0b8c1;
  margin-bottom: 16px;
}
.no-data-text {
  font-size: 1.45rem;
  font-weight: 700;
  color: #6c757d;
  font-family: 'Quicksand', sans-serif;
  letter-spacing: 0.5px;
}
.download-desktop {
  display: inline-flex;
}
.download-fab {
  display: none;
}
@media (max-width: 768px) {
  .download-desktop {
    display: none !important;
  }
  .download-fab {
    display: flex;
    position: fixed;
    right: 18px;
    bottom: 18px;
    z-index: 3000;
    background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
    color: #fff;
    border: none;
    border-radius: 50%;
    width: 56px;
    height: 56px;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 16px rgba(0,123,255,0.18);
    font-size: 1.7rem;
    cursor: pointer;
    transition: background 0.3s, box-shadow 0.3s, transform 0.2s;
  }
  .download-fab:active, .download-fab:focus, .download-fab:hover {
    background: linear-gradient(135deg, #0056b3 0%, #007bff 100%);
    box-shadow: 0 8px 24px rgba(0,123,255,0.22);
    transform: translateY(-2px) scale(1.07);
  }
}
</style>