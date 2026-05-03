<template>
    <div class="form-container">
        <h1>Employees Form</h1>
        <form @submit.prevent="postData">
            Employee Name:
            <input type="text" placeholder="Employee Name" v-model="employee.EmpName"><br><br>

            Employee Department:
            <input type="text" placeholder="Employee Department" v-model="employee.EmpDept"><br><br>

            Employee Id:
            <input type="number" placeholder="Employee Id" v-model="employee.EmpId"><br><br>

            Employee Salary:
            <input type="number" placeholder="Employee salary" v-model="employee.EmpSal"><br><br>

            <button type="submit">ADD</button>
        </form>
    </div>
</template>

<script>
import axios from 'axios';

export default {
    name: "employeeComp",
    data() {
        return {
            employee: {
                EmpName: null,
                EmpDept: null,
                EmpId: 0,
                EmpSal: 0
            }
        }
    },
    methods: {
  postData() {
    console.log("Button clicked"); // check if working

    axios.post(
      "https://69f786ebdd0c226688edcb0c.mockapi.io/vaishnav/api/employee",
      this.employee
    )
    .then(res => {
      console.log(res.data);

      alert("Employee Added Successfully ✅");

      // 🔥 Clear form after adding
      this.employee = {
        EmpName: "",
        EmpDept: "",
        EmpId: "",
        EmpSal: ""
      };
    })
    .catch(err => {
      console.error(err);
      alert("Error adding data ❌");
    });
  }
}
}
</script>
<style scoped>
.form-container {
  display: flex;
  justify-content: center;
}


form {
  background: white;
  padding: 30px;
  border-radius: 10px;
}

/* Page center */
.container {
  width: 100%;
  min-height: 80vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f1f5f9;
}

/* Form box */
form {
  background: white;
  padding: 30px 40px;
  border-radius: 15px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
  width: 350px;
  text-align: left;
}

/* Heading */


h1 {
  text-align: center;
  margin-bottom: 20px;
  color: #1e293b;
}

/* Labels spacing */
form br {
  display: none;
}

/* Inputs */
input {
  width: 100%;
  padding: 10px;
  margin: 8px 0 18px;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
  transition: 0.3s;
}

/* Input focus */
input:focus {
  border-color: #6366f1;
  outline: none;
  box-shadow: 0 0 6px rgba(99,102,241,0.4);
}

/* Button */
button {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 25px;
  background: linear-gradient(135deg, #6366f1, #4f46e5);
  color: white;
  font-size: 14px;
  cursor: pointer;
  transition: 0.3s;
}

/* Button hover */
button:hover {
  transform: scale(1.05);
}

/* Responsive */
@media (max-width: 500px) {
  form {
    width: 90%;
    padding: 20px;
  }
}

</style>