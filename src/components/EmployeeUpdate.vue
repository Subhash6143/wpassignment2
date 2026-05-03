<template>
  <div class="container border rounded p-3 mb-4">
    <h1>Update Employee Data</h1>

    <div class="table-responsive">
    <table class="book-table table table-bordered table-hover">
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
          <button class="btn btn-warning btn-sm" @click="editItem(item)">Edit</button>
        </td>
      </tr>
      </tbody>
    </table>
    </div>

    <div class="edit-box mt-3" v-if="editData.id">
      <h3>Update Data</h3>

      <input class="form-control mb-2" v-model="editData.EmpName" placeholder="Emp Name" />
      <input class="form-control mb-2" v-model="editData.EmpDept" placeholder="Emp Dept" />
      <input class="form-control mb-2" v-model="editData.EmpId" placeholder="Emp Id" />
      <input class="form-control mb-2" v-model="editData.EmpSal" placeholder="Emp Salary" />

      <button class="btn btn-success" @click="updateData">Update</button>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "DataUpdate",

  data() {
    return {
      list: [],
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
        const resp = await axios.get(
          "https://69eb240f97482ad5c527316f.mockapi.io/Employees"
        );
        this.list = resp.data;
      } catch (err) {
        console.error(err);
      }
    },

    editItem(item) {
      this.editData = {
        id: item.id,
        EmpName: item.EmpName,
        EmpDept: item.EmpDept,
        EmpId: item.EmpId,
        EmpSal: item.EmpSal
      };
    },

    async updateData() {
      try {
        console.log("Updating ID:", this.editData.id);

        await axios.put(
          `https://69eb240f97482ad5c527316f.mockapi.io/Employees/${this.editData.id}`,
          this.editData
        );

        await this.fetchData();

        this.editData = {
          id: null,
          EmpName: "",
          EmpDept: "",
          EmpId: "",
          EmpSal: ""
        };
      } catch (err) {
        console.error(err);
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
  width: 70%;
  margin: 40px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 20px;
  color: #2c3e50;
}

.book-table {
  width: 100%;
  border-collapse: collapse;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.book-table th {
  background-color: #3498db;
  color: white;
  padding: 12px;
}

.book-table td {
  padding: 10px;
  border-bottom: 1px solid #ddd;
}

.book-table tr:nth-child(even) {
  background-color: #f9f9f9;
}

.book-table tr:hover {
  background-color: #f1f1f1;
}

.edit-btn {
  background-color: #f39c12;
  color: white;
  border: none;
  padding: 6px 12px;
  cursor: pointer;
  border-radius: 4px;
}

.edit-btn:hover {
  background-color: #d68910;
}

.edit-box {
  margin-top: 30px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #fafafa;
}

.edit-box input {
  display: block;
  margin: 10px auto;
  padding: 8px;
  width: 60%;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.update-btn {
  background-color: #2ecc71;
  color: white;
  border: none;
  padding: 8px 16px;
  cursor: pointer;
  border-radius: 4px;
}

.update-btn:hover {
  background-color: #27ae60;
}
</style>