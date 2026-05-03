
<template>
  <div class="update-container">
    <h1>Update Employee Data</h1>

    <!-- Table Wrapper -->
    <div class="table-wrapper">
      <table class="book-table">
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
            <td>{{ item.empname || item.EmpName }}</td>
<td>{{ item.empdept || item.EmpDept }}</td>
<td>{{ item.empid || item.EmpId }}</td>
<td>{{ item.empsal || item.EmpSal }}</td>
            
            <td>
              <button class="edit-btn" @click="editItem(item)">
                Edit
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Edit Form -->
    <div class="edit-box" v-if="editData.id">
      <h3>Update Data</h3>

      <input v-model="editData.EmpName" placeholder="Emp Name" />
      <input v-model="editData.EmpDept" placeholder="Emp Dept" />
      <input v-model="editData.EmpId" placeholder="Emp Id" />
      <input v-model="editData.EmpSal" placeholder="Emp Salary" />

      <button class="update-btn" @click="updateData">
        Update
      </button>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "EmployeeUpdate",

  data() {
    return {
      list: [],
      apiURL:
        "https://69f786ebdd0c226688edcb0c.mockapi.io/vaishnav/api/employee",

      editData: {
        id: null,
        EmpName: "",
        EmpDept: "",
        EmpId: "",
        EmpSal: ""
      }
    };
  },

  methods: {
    async fetchData() {
      try {
        const resp = await axios.get(this.apiURL);
        this.list = resp.data;
      } catch (err) {
        console.error(err);
      }
    },
    editItem(item) {
  this.editData = {
    id: item.id,
    EmpName: item.empname || item.EmpName,
    EmpDept: item.empdept || item.EmpDept,
    EmpId: item.empid || item.EmpId,
    EmpSal: item.empsal || item.EmpSal
  };
},

    async updateData() {
      try {
        await axios.put(`${this.apiURL}/${this.editData.id}`, {
          empname: this.editData.EmpName,
          empdept: this.editData.EmpDept,
          empid: this.editData.EmpId,
          empsal: this.editData.EmpSal
        });

        alert("Updated Successfully ✅");

        // Refresh data
        await this.fetchData();
        
        window.location.reload();  

        // Reset form
        this.editData = {
          id: null,
          EmpName: "",
          EmpDept: "",
          EmpId: "",
          EmpSal: ""
        };
      } catch (err) {
        console.error(err);
        alert("Update Failed ❌");
      }
    }
  },

  mounted() {
    this.fetchData();
  }
};
</script>

<style scoped>

/* Container */
.update-container {
  width: 100%;
  text-align: center;
  font-family: 'Poppins', sans-serif;
}

/* Heading */
h1 {
  margin-bottom: 20px;
  color: #34495e;
}

/* Table wrapper */
.table-wrapper {
  width: 100%;
  overflow-x: auto;
}

/* Table */
.book-table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

/* Header */
.book-table th {
  background: linear-gradient(135deg, #6a11cb, #2575fc);
  color: white;
  padding: 12px;
  font-size: 13px;
}

/* Cells */
.book-table td {
  padding: 10px;
  border-bottom: 1px solid #eee;
}

/* Button */
.edit-btn {
  background: linear-gradient(135deg, #ff9a00, #ff3d00);
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 20px;
  cursor: pointer;
}

/* Edit box */
.edit-box {
  margin-top: 25px;
  padding: 20px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  width: 60%;
  margin-left: auto;
  margin-right: auto;
}

/* Inputs */
.edit-box input {
  display: block;
  margin: 10px auto;
  padding: 8px;
  width: 80%;
  border-radius: 6px;
  border: 1px solid #ccc;
}

/* Update button */
.update-btn {
  background: linear-gradient(135deg, #00c853, #009624);
  color: white;
  border: none;
  padding: 10px 18px;
  border-radius: 20px;
  cursor: pointer;
}

/* Responsive */
@media (max-width: 768px) {
  .edit-box {
    width: 90%;
  }
}
</style>
