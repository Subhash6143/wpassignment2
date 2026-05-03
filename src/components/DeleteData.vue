<template>
  <div class="container border rounded p-3 mb-4">
    <h1>Delete Data</h1>

    <div class="table-responsive">
    <table class="Emp-table table table-striped table-bordered table-sm">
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
          <button class="btn btn-danger btn-sm" @click="deleteItem(item.id)">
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
      apiURL: "https://69eb240f97482ad5c527316f.mockapi.io/Employees",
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
.container {
  width: 75%;
  margin: 40px auto;
  text-align: center;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  margin-bottom: 25px;
  color: #2c3e50;
  font-size: 26px;
}

.Emp-table {
  width: 100%;
  border-collapse: collapse;
  background: #fff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.Emp-table th {
  background-color: #34495e;
  color: white;
  padding: 14px;
  font-size: 14px;
  text-transform: uppercase;
}

.Emp-table td {
  padding: 12px;
  border-bottom: 1px solid #e6e6e6;
  font-size: 14px;
  color: #333;
}

.Emp-table tr:nth-child(even) {
  background-color: #f7f7f7;
}

.delete-btn {
  background-color: #e74c3c;
  color: white;
  border: none;
  padding: 6px 12px;
  font-size: 13px;
  border-radius: 4px;
  cursor: pointer;
}

.delete-btn:hover {
  background-color: #c0392b;
}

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