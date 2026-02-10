<template>
  <div class="alert alert-success" role="alert">
    {{ mensaje }}
  </div>
</template>

<script>
export default {
  name: 'AlertComponent',
  props: {
    mensaje: {
      type: String,
      required: true
    }
  },
  data: function () {
    return {}
  },
  // computed: {},
  //methods: {},
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped></style>