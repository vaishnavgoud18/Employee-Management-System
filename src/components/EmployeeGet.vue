<template>
    <div class="get-container">
        <h1>Employee Data</h1>
      <table class="Employee-Data">
  <thead>
    <tr>
      <th>EmpName</th>
      <th>EmpDept</th>
      <th>Empid</th>
      <th>EmpSal</th>
    </tr>
  </thead>

  <tbody>
    <tr v-for="item in list" :key="item.id">
      <td>{{ item.EmpName }}</td>
      <td>{{ item.EmpDept }}</td>
      <td>{{ item.EmpId }}</td>
      <td>{{ item.EmpSal }}</td>
    </tr>
  </tbody>
</table>

       

            
        </div>

</template>

<script>
import axios from 'axios';

export default {
    name: "EmployeeData",
    data() {
        return {
            list: []
        }
    },
   mounted() {
    axios.get('https://69f786ebdd0c226688edcb0c.mockapi.io/vaishnav/api/employee')
        .then((resp) => {
            this.list = resp.data;
        })
        .catch(err => console.error(err));
}
}
</script>

<style scoped>
.get-container {
  width: 100%;
  padding: 10px;
}

/* Container */
.container {
  width: 85%;
  margin: 50px auto;
  text-align: center;
  font-family: 'Poppins', sans-serif;
}

/* Heading */
h1 {
  margin-bottom: 30px;
  color: #1e293b;
  font-size: 30px;
  font-weight: 600;
}

/* Table */
.Employee-Data {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 12px 30px rgba(0,0,0,0.1);
}

/* Header */
.Employee-Data th {
  background: #111827;
  color: #fff;
  padding: 15px;
  font-size: 13px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Cells */
.Employee-Data td {
  padding: 14px;
  font-size: 14px;
  color: #374151;
}

/* Row borders */
.Employee-Data tr:not(:last-child) td {
  border-bottom: 1px solid #e5e7eb;
}

/* Alternate rows */
.Employee-Data tr:nth-child(even) {
  background-color: #f9fafb;
}

/* Hover */
.Employee-Data tr:hover {
  background-color: #eef2ff;
  cursor: pointer;
  transition: 0.25s ease;
}

/* Smooth row animation */
.Employee-Data tr {
  transition: all 0.2s ease-in-out;
}

/* Responsive */
@media (max-width: 768px) {
  .container {
    width: 95%;
  }

  .Employee-Data th,
  .Employee-Data td {
    padding: 10px;
    font-size: 12px;
  }
}
table {
  width: 100%;
  display: block;
  overflow-x: auto;
}

</style>