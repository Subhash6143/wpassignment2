<template>
  <div class="container border rounded p-3 mb-4">
    <h1>Add Employee</h1>

    <form class="form-box bg-light p-4 rounded" @submit.prevent="postData">
      <div class="mb-3">
        <label class="form-label">Employee Name</label>
        <input type="text" class="form-control" v-model="employee.EmpName" placeholder="Enter name">
      </div>

      <div class="mb-3">
        <label class="form-label">Employee Department</label>
        <input type="text" class="form-control" v-model="employee.EmpDept" placeholder="Enter department">
      </div>

      <div class="mb-3">
        <label class="form-label">Employee ID</label>
        <input type="number" class="form-control" v-model="employee.EmpId" placeholder="Enter ID">
      </div>

      <div class="mb-3">
        <label class="form-label">Employee Salary</label>
        <input type="number" class="form-control" v-model="employee.EmpSal" placeholder="Enter salary">
      </div>

      <button type="submit" class="btn btn-primary w-100">ADD</button>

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
            axios.post("https://69eb240f97482ad5c527316f.mockapi.io/Employees", this.employee)
                .then(res => console.log(res.data))
                .catch(err => console.log(err));
        }
    }
}
</script>

<style scoped>
.container {
  width: 40%;
  margin: 60px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 20px;
  color: #2c3e50;
}
.form-control {
  border: 2px solid #3498db !important;
  border-radius: 6px;
}

.form-control:focus {
  border-color: #2980b9;
  box-shadow: none;
}
.form-box {
  padding: 25px;
  border-radius: 10px;
  background-color: #fafafa;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-align: left;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #34495e;
}
.in{
  border: #2980b9;
}
.form-group input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-size: 14px;
}

.form-group input:focus {
  border-color: #3498db;
  outline: none;
}

.add-btn {
  width: 100%;
  margin-top: 10px;
  background-color: #3498db;
  color: white;
  border: none;
  padding: 10px;
  font-size: 15px;
  border-radius: 5px;
  cursor: pointer;
}

.add-btn:hover {
  background-color: #2980b9;
}
</style>