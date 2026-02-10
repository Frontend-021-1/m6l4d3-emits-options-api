<template>
  <li class="list-group-item">
    <span class="pe-2" v-if="!editing">{{ usuario.nombre }}</span>
    <!-- Sección para editar usuario -->
    <input type="text" v-if="editing" v-model="nuevoNombre" @keyup.enter="handleEdit">
    <button class="btn btn-outline-warning btn-sm rounded-circle" @click="editing = !editing">
      <i class="bi bi-pencil-square"></i>
    </button>
    <!-- Sección para eliminar usuario -->
    <button class="btn btn-outline-danger btn-sm rounded-circle" aria-label="Eliminar" @click="handleDelete">
      <i class="bi bi-trash" aria-hidden="true"></i>
    </button>
  </li>
</template>

<script>
export default {
  name: 'ListItem',
  props: {
    usuario: {
      type: Object,
      required: true
    }
  },
  data: function () {
    return {
      editing: false,
      nuevoNombre: this.usuario.nombre
    }
  },
  // computed: {},
  methods: {
    handleDelete() {
      // console.log('Intentando eliminar al usuario', this.usuario.id)
      this.$emit('delete', this.usuario.id)
    },
    handleEdit() {
      console.log(this.usuario.id)
      this.$emit('edit', this.usuario.id, this.nuevoNombre)
      this.editing = false
    }
  },
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped>
.form-control {
  max-width: 400px;
}
</style>