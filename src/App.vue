<script>
import TablaCnt from './components/ContactoGrid.vue'

export default {
  components: {
    TablaCnt,
  },

  data() {
    return {
      gridColumns: ['nombre', 'apellido', 'ciudad', 'id'],
      contactos: [
        { id: 1, nombre: 'Pepito', apellido: 'Palotes', ciudad: 'Pamplona' },
        { id: 2, nombre: 'Mariana', apellido: 'Marciana', ciudad: 'Mérida' },
        { id: 3, nombre: 'Beatriz', apellido: 'Bravo', ciudad: 'Barcelona' },
      ],
      seleccion: null,
      filtro: '',
      nombre: '',
      apellido: '',
      ciudad: '',
      searchQuery: '',
      siguienteId: 4,
    }
  },

  computed: {
    contactosFiltrados() {
      if (!this.filtro) return this.contactos
      return this.contactos.filter(
        (contacto) =>
          contacto.nombre.toLowerCase().includes(this.filtro.toLowerCase()) ||
          contacto.apellido.toLowerCase().includes(this.filtro.toLowerCase()) ||
          contacto.ciudad.toLowerCase().includes(this.filtro.toLowerCase()),
      )
    },

    gridData() {
      const filtrado = this.filtro ? this.contactosFiltrados : this.contactos

      return filtrado.map((contacto) => ({
        ...contacto,
        esSeleccionado: this.seleccion && contacto.id === this.seleccion.id,
      }))
    },
  },
  watch: {
    seleccion(nuevoValor) {
      if (nuevoValor) {
        this.nombre = nuevoValor.nombre
        this.apellido = nuevoValor.apellido
        this.ciudad = nuevoValor.ciudad
      }
    },
  },

  methods: {
    nuevoID() {
      this.siguienteId++
      return this.siguienteId
    },
    validado() {
      const nombre = this.nombre.trim()
      const apellido = this.apellido.trim()
      const ciudad = this.ciudad.trim()

      return nombre && apellido && ciudad ? { nombre, apellido, ciudad } : null
    },
    seleccionarContacto(contacto) {
      this.seleccion = contacto
    },

    guardar() {
      const contacto = this.validado()
      if (contacto) {
        const nuevoContacto = {
          id: this.siguienteId,
          ...contacto,
        }
        this.contactos.push(nuevoContacto)
        this.siguienteId++
        this.nombre = this.apellido = this.ciudad = ''
      }
    },

    updt() {
      if (this.validado() && this.seleccion) {
        const i = this.contactos.findIndex((cnt) => cnt.id === this.seleccion.id)
        if (i !== -1) {
          this.contactos.splice(i, 1, {
            id: this.seleccion.id,
            nombre: this.nombre.trim(),
            apellido: this.apellido.trim(),
            ciudad: this.ciudad.trim(),
          })
          this.nombre = this.apellido = this.ciudad = ''
          this.seleccion = null
        }
      }
    },

    borrar() {
      if (this.seleccion) {
        const i = this.contactos.findIndex((cnt) => cnt.id === this.seleccion.id)
        if (i !== -1) {
          this.contactos.splice(i, 1)
          this.seleccion = this.nombre = this.apellido = this.ciudad = ''
        }
      }
    },
  },
}
</script>

<template>
  <div class="container mt-4">

  <div class="mb-3">
    <input v-model="filtro" placeholder="Filtro"  class="form-control"/>
  </div>

  <TablaCnt :data="gridData" :columns="gridColumns" :filter-key="filtro" @seleccionar="seleccionarContacto" />


  <div class="input-group-tot">
    <div class="input-group m-3">
      <span class="input-group-text">First and last name</span>
      <input type="text" aria-label="First name" v-model="nombre" class="form-control" />
      <input type="text" aria-label="Last name" v-model="apellido" class="form-control" />
    </div>
    <input
      type="text"
      v-model="ciudad"
      class="form-control m-3"
      placeholder="Ciudad"
      aria-label="ciudad"
    />
  </div>

  <div class="buttons m-4">
    <button @click="guardar" class="btn btn-success">Añadir</button>
    <button @click="updt" class="btn btn-primary m-1" :disabled="!seleccion">Editar</button>
    <button @click="borrar" class="btn btn-danger" :disabled="!seleccion">Eliminar</button>
  </div>
  <div v-if="seleccion" class="alert alert-info mt-3 mb0">
    contacto seleccionado: <strong>{{ seleccion.nombre }} {{ seleccion.apellido }}</strong>
  </div>
  </div>
</template>

