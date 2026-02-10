<script>
import ListItem from './components/ListItem.vue';
import AlertComponent from './components/AlertComponent.vue';
// Con OPTIONS API

// CRUD -> Create - Read - Update - Delete
export default {
  name: 'App',
  data() {
    return {
      usuarios: [],
      usuario: {
        nombre: '',
        id: ''
      },
      mensajeAlert: '',
      showAlert: false
    }
  },
  methods: {
    createUser() {
      if (this.usuario.nombre === '') {
        alert('Debes ingresar un nombre')
        return
      }

      this.usuario.id = crypto.randomUUID()
      this.usuarios.push(this.usuario)

      this.usuario = { nombre: '', id: '' }
      this.mensajeAlert = 'Usuario agregado con éxito'
      this.showAlert = true
    },
    deleteUser(id) {
      if (confirm('¿Estás seguro de eliminar al usuario?')) {
        // this.usuarios = this.usuarios.filter(usuario => usuario.id !== id)
        const index = this.usuarios.findIndex(usuario => usuario.id === id)
        this.usuarios.splice(index, 1)
      }
    },
    editUser(id, nuevoNombre) {
      this.usuarios = this.usuarios.map(usuario => {
        if (usuario.id === id) {
          return { ...usuario, nombre: nuevoNombre }
        }
        return usuario
      })
    }
  },
  components: {
    ListItem,
    AlertComponent
  }
}
</script>

<template>
  <main class="container my-5">
    <AlertComponent v-if="showAlert" :mensaje="mensajeAlert" />
    <section class="mb-4">
      <h2>Agregar usuario</h2>
      <form @submit.prevent="createUser">
        <div class="mb-3">
          <label for="nombre" class="form-label">Nombre</label>
          <input type="text" name="nombre" id="nombre" class="form-control" v-model="usuario.nombre">
        </div>
        <button type="submit" class="btn btn-primary"><i class="bi bi-person-plus" aria-hidden="true"></i>
          Agregar</button>
      </form>
    </section>

    <section>
      <h2>Lista de usuarios</h2>
      <ul class="list-group list-group-flush">
        <ListItem v-for="usuario in usuarios" :key="usuario.id" :usuario="usuario" @delete="deleteUser"
          @edit="editUser" />
      </ul>
    </section>
  </main>
</template>

<style scoped>
form {
  max-width: 400px;
}
</style>
