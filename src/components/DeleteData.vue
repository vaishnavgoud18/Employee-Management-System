<template>
  <div class="delete-container">
    <h1>Delete Data</h1>
    <div class="table-wrapper">
      <table class="Emp-table">
  <thead>
    <tr>
      <th>EmpName</th>
      <th>EmpDept</th>
      <th>EmpId</th>
      <th>EmpSal</th>
      <th>Action</th>
    </tr>
  </thead>

  <tbody>
    <tr v-for="item in list" :key="item.id">
      <td>{{ item.EmpName }}</td>
      <td>{{ item.EmpDept }}</td>
      <td>{{ item.EmpId }}</td>
      <td>{{ item.EmpSal }}</td>
      <td>
        <button class="delete-btn" @click="deleteItem(item.id)">
          Delete
        </button>
      </td>
    </tr>
  </tbody>
</table>

    </div>
    

   </div>
</template>

<script>
import axios from "axios";

export default {
  name: "EmployeeData",

  data() {
    return {
      apiURL: "https://69f786ebdd0c226688edcb0c.mockapi.io/vaishnav/api/employee",
      list: []
    };
  },

  methods: {
    async fetchData() {
      try {
        const res = await axios.get(this.apiURL);
        this.list = res.data;
      } catch (err) {
        console.error("Fetch Error:", err);
      }
    },

    async deleteItem(id) {
      if (!confirm("Are you sure you want to delete this record?")) return;

      try {
        await axios.delete(`${this.apiURL}/${id}`);
        this.fetchData(); // refresh UI after delete
      } catch (err) {
        console.error("Delete Error:", err);
      }
    }
  },

  mounted() {
    this.fetchData();
  }
};
</script>

<style scoped>
.table-wrapper {
  width: 100%;
  overflow-x: auto;
}
table {
  width: 100%;
  display: block;
  overflow-x: auto;
}
.delete-container {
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
  color: #111827;
  font-size: 28px;
  font-weight: 600;
}

/* Table */
.Emp-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 12px 25px rgba(0,0,0,0.1);
}

/* Header */
.Emp-table th {
  background: linear-gradient(135deg, #ff4b2b, #ff416c);
  color: white;
  padding: 15px;
  font-size: 13px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Cells */
.Emp-table td {
  padding: 14px;
  font-size: 14px;
  color: #374151;
}

/* Borders */
.Emp-table tr:not(:last-child) td {
  border-bottom: 1px solid #e5e7eb;
}

/* Alternate rows */
.Emp-table tr:nth-child(even) {
  background-color: #f9fafb;
}

/* Hover effect */
.Emp-table tr:hover {
  background-color: #ffe4e6;
  transition: 0.25s;
}

/* Delete button */
.delete-btn {
  background: linear-gradient(135deg, #ff416c, #ff4b2b);
  color: white;
  border: none;
  padding: 7px 14px;
  font-size: 13px;
  border-radius: 20px;
  cursor: pointer;
  transition: 0.3s;
}

/* Hover */
.delete-btn:hover {
  transform: scale(1.08);
  box-shadow: 0 5px 12px rgba(255, 65, 108, 0.4);
}

/* Responsive */
@media (max-width: 768px) {
  .container {
    width: 95%;
  }

  .Emp-table th,
  .Emp-table td {
    padding: 10px;
    font-size: 12px;
  }
}

</style>