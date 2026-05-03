<template>
  <div id="app">
    <header class="header">
      <img alt="Vue logo" src="./assets/logo.png">
      <h1>Employee Management System</h1>
    </header>

    <div class="container">
      <div class="card"><EmployeeComp /></div>
      <div class="card"><EmployeeGet /></div>
      <div class="card"><EmployeeUpdate /></div>
      <div class="card"><DeleteData /></div>
    </div>
  </div>
</template>

<script> 
import EmployeeComp from './components/EmployeeComp.vue';
import EmployeeGet from './components/EmployeeGet.vue' ;
import EmployeeUpdate from './components/EmployeeUpdate.vue';
 import DeleteData from './components/DeleteData.vue' ;
 export default { name: 'App', 
 components: { EmployeeComp, EmployeeGet, EmployeeUpdate, DeleteData } 
}
  </script>


<style scoped>

body {
  margin: 0;
  background: #f4f7fb;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* App root */
#app {
  text-align: center;
}

/* Header */
.header {
  background: linear-gradient(135deg, #42b983, #2c3e50);
  color: white;
  padding: 20px;
  border-radius: 0 0 20px 20px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

.header img {
  width: 80px;
}

.header h1 {
  margin: 10px 0 0;
  font-size: 24px;
}

/* Container layout */

.container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

/* Card styling */
.card {
  background: white;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 6px 15px rgba(0,0,0,0.1);
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
}

/* Buttons */
button {
  background: #42b983;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #2c3e50;
}

/* Inputs */
input {
  padding: 8px;
  margin: 5px;
  border-radius: 6px;
  border: 1px solid #ccc;
  width: 80%;
}

/* Responsive */
@media (max-width: 600px) {
  .header h1 {
    font-size: 18px;
  }
}
</style>