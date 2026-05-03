<template>
  <div id="app" class="container py-4">

    <div class="custom-header text-center py-4 rounded mb-4 shadow">
  <img 
    alt="Vue logo" 
    src="./assets/logo.png" 
    class="mb-2"
    style="width:80px"
  >
  <h2 class="fw-bold mb-1">Employee Management System</h2>
</div>

    <div class="row g-4">
      <div class="col-12 col-md-6">
        <EmployeeComp />
      </div>
      <div class="col-12 col-md-6">
        <EmployeeGet />
      </div>
      <div class="col-12 col-md-6">
        <EmployeeUpdate />
      </div>
      <div class="col-12 col-md-6">
        <DeleteData />
      </div>
    </div>

  </div>
</template>

<script>
import EmployeeComp from './components/EmployeeComp.vue'
import EmployeeGet from './components/EmployeeGet.vue'
import EmployeeUpdate from './components/EmployeeUpdate.vue'
import DeleteData from './components/DeleteData.vue'

export default {
  name: 'App',
  components: {
    EmployeeComp,
    EmployeeGet,
    EmployeeUpdate,
    DeleteData
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}
</style>