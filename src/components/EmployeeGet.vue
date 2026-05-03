<template>
    <div class="container border rounded p-3 mb-4">
      <h1>Employee Data</h1>
      <div class="table-responsive">
        <table class="Employee-Data table table-striped table-hover">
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
        axios.get('https://69eb240f97482ad5c527316f.mockapi.io/Employees')
            .then((resp) => {
                this.list = resp.data;
            })
            .catch(err => console.error(err));
    }
}
</script>

<style scoped>
.container {
  width: 75%;
  margin: 40px auto;
  text-align: center;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  margin-bottom: 25px;
  color: #2c3e50;
  font-size: 28px;
  letter-spacing: 1px;
}

.Employee-Data {
  width: 100%;
  border-collapse: collapse;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
  background: #fff;
}

.Employee-Data th {
  background: linear-gradient(135deg, #3498db, #2c3e50);
  color: white;
  padding: 14px;
  text-transform: uppercase;
  font-size: 14px;
  letter-spacing: 0.5px;
}

.Employee-Data td {
  padding: 12px;
  border-bottom: 1px solid #eee;
  font-size: 14px;
  color: #333;
}
.Employee-Data tr:nth-child(even) {
  background-color: #f8fafc;
}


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
</style>