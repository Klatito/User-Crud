<script setup>
import { ref } from 'vue'

const users = ref([
  { id: 1, name: 'Carristoteles', email: 'Carristoteles@gmail.com', rol: 'Admin', connection: 'May. 1 2025', city: 'Atenas' },
  { id: 2, name: 'Goku999', email: 'Goku999@gmail.com', rol: 'Usuario', connection: 'May. 1 2025', city: 'Vegeta' }
])

const selectedID = ref(null)

const createUserForm = ref({
  name: '',
  email: '',
  rol: '',
  city: ''
})

const editUserForm = ref({
  id: null,
  name: '',
  email: '',
  rol: '',
  city: ''
})

const setSelectedID = (id) => {
  selectedID.value = id
  const user = users.value.find(u => u.id === id)
  if (user) {
    editUserForm.value = { ...user }
  }
}

let currentId = 3

const addUser = () => {
  const newUser = {
    id: currentId,
    name: createUserForm.value.name,
    email: createUserForm.value.email,
    rol: createUserForm.value.rol,
    city: createUserForm.value.city,
    connection: 'Justo ahora'
  }
  users.value.push(newUser)
  currentId++
}

const deleteUser = (id) => {
  users.value = users.value.filter(user => user.id !== id)
}

const editUser = () => {
  const index = users.value.findIndex(user => user.id === selectedID.value)
  if (index !== -1) {
    users.value[index] = { 
      ...editUserForm.value, 
      id: selectedID.value,
      connection: 'Editado recién' 
    }
  }
}
</script>

<template>
  <div class="main-wrapper">
    <header class="app-header">
      <h1 class="title">Users list</h1>
    </header>

    <div class="content-container">
      <div class="action-bar">
        <button class="btn-primary">Añadir</button>
      </div>

      <table class="user-table">
        <thead>
          <tr>
            <th>Username</th>
            <th>Email</th>
            <th>Role</th>
            <th>Last update</th>
            <th class="text-right">Tools</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="user in users" :key="user.id" class="user-row">
            <td class="username-cell">{{ user.name }}</td>
            <td class="text-secondary">{{ user.email }}</td>
            <td>{{ user.rol }}</td>
            <td class="text-secondary">{{ user.connection }}</td>
            <td>
              <div class="tools-container">
                <button class="tool-btn" @click="deleteUser(user.id)">🗑️</button>
                <button class="tool-btn">👁️</button>
                <button class="tool-btn" @click="setSelectedID(user.id)">✏️</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>

      <hr class="divider" />

      <div class="forms-section">
        <form class="admin-form" @submit.prevent="addUser">
          <h2>Crear Datos</h2>
          <div class="form-group">
            <label>Nombre:</label> 
            <input type="text" v-model="createUserForm.name">
          </div>
          <div class="form-group">
            <label>Email:</label> 
            <input type="email" v-model="createUserForm.email">
          </div>
          <div class="form-group">
            <label>Rol:</label>
            <input type="text" v-model="createUserForm.rol">
          </div>
          <div class="form-group">
            <label>Ciudad:</label>
            <input type="text" v-model="createUserForm.city">
          </div>
          <div class="form-actions">
            <button type="submit" class="btn-primary">Añadir</button>  
            <button type="button" class="btn-ghost">Cancelar</button>
          </div>
        </form>

        <form class="admin-form" @submit.prevent="editUser">
          <h2>Editar usuario</h2>
          <div class="form-group">
            <label>Nombre:</label> 
            <input type="text" v-model="editUserForm.name">
          </div>
          <div class="form-group">
            <label>Email:</label> 
            <input type="email" v-model="editUserForm.email">
          </div>
          <div class="form-group">
            <label>Rol:</label>
            <input type="text" v-model="editUserForm.rol">
          </div>
          <div class="form-group">
            <label>Ciudad:</label>
            <input type="text" v-model="editUserForm.city">
          </div>
          <div class="form-actions">
            <button type="submit" class="btn-primary">Guardar</button>
            <button type="button" class="btn-ghost" @click="selectedID = null">Cancelar</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Base */
.main-wrapper {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #fff;
  min-height: 100vh;
  color: #333;
}

.app-header {
  padding: 20px 40px;
  border-bottom: 1.5px solid #eaeaea;
}

.title {
  font-size: 24px;
  font-weight: 700;
  margin: 0;
}

.content-container {
  padding: 20px 40px;
}

/* Acciones */
.action-bar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 10px;
}

.btn-primary {
  background: linear-gradient(90deg, #ff9b7d 0%, #ff7171 100%);
  color: white;
  border: none;
  padding: 12px 35px;
  border-radius: 25px;
  font-weight: 700;
  font-size: 16px;
  cursor: pointer;
  box-shadow: 0 4px 10px rgba(255, 113, 113, 0.2);
}

/* Tabla */
.user-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0 16px; /* Espacio entre filas */
}

.user-table th {
  text-align: left;
  padding: 0 20px;
  font-weight: 700;
  font-size: 16px;
  color: #222;
}

.user-row {
  filter: drop-shadow(0 2px 8px rgba(0,0,0,0.04));
}

.user-row td {
  background: #fff;
  padding: 20px;
  border-top: 1px solid #f0f0f0;
  border-bottom: 1px solid #f0f0f0;
}

/* Bordes redondeados de la fila */
.user-row td:first-child {
  border-left: 1px solid #f0f0f0;
  border-top-left-radius: 8px;
  border-bottom-left-radius: 8px;
}

.user-row td:last-child {
  border-right: 1px solid #f0f0f0;
  border-top-right-radius: 8px;
  border-bottom-right-radius: 8px;
}

.username-cell {
  font-weight: 500;
  font-size: 16px;
}

.text-secondary {
  color: #666;
}

.text-right { text-align: right; padding-right: 40px !important; }

/* Tools */
.tools-container {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}

.tool-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #333;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.tool-btn:hover {
  background: #f5f5f5;
}

/* Forms */
.forms-section {
  display: flex;
  gap: 40px;
  margin-top: 40px;
}

.admin-form {
  flex: 1;
  background: #f9f9f9;
  padding: 25px;
  border-radius: 12px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: 600;
}

.form-group input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
}

.form-actions {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

.btn-ghost {
  background: none;
  border: 1px solid #ddd;
  padding: 10px 20px;
  border-radius: 20px;
  cursor: pointer;
}

.divider {
  margin: 40px 0;
  border: 0;
  border-top: 1px solid #eee;
}
</style>