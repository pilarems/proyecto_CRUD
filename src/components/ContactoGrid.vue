<script>
export default {
  props: {
    data: Array,
    columns: Array,
    filterKey: String,
  },
  data() {
    return {
      sortKey: '',
      sortOrden: this.columns.reduce((o, key) => {
        o[key] = 1
        return o
      }, {}),
    }
  },
  computed: {
    filteredData() {
      const sortKey = this.sortKey
      const filterKey = this.filterKey && this.filterKey.toLowerCase()
      const orden = this.sortOrden[sortKey] || 1
      let data = this.data

      if (filterKey) {
        data = data.filter((row) => {
          return Object.keys(row).some((key) => {
            return String(row[key]).toLowerCase().includes(filterKey)
          })
        })
      }
      if (sortKey) {
        data = data.slice().sort((a, b) => {
          a = a[sortKey]
          b = b[sortKey]
          return (a === b ? 0 : a > b ? 1 : -1) * orden
        })
      }
      return data
    },
  },
  methods: {
    sortBy(key) {
      this.sortKey = key
      this.sortOrden[key] = this.sortOrden[key] * -1
    },
    mayus(str) {
      return str.charAt(0).toUpperCase() + str.slice(1)
    },
    seleccionarFila(contacto) {
      this.$emit('seleccionar', contacto)
    },
  },
}
</script>

<template>
  <table v-if="filteredData.length">
    <thead>
      <tr>
        <th
          v-for="key in columns"
          :key="`th-${key}`"
          @click="sortBy(key)"
          :class="{ active: sortKey === key }"
        >
          {{ mayus(key) }}
          <span class="arrow" :class="sortOrden[key] > 0 ? 'asc' : 'dsc'"></span>
        </th>
      </tr>
    </thead>
    <tbody>
      <tr
        v-for="(entry, index) in filteredData"
        :key="`row-${entry.id || index}`"
        @click="seleccionarFila(entry)"
        class="{'table-info': entry.esSeleccionado, 'selected-row: entry.esSeleccionado'}"
        style="cursor: pointer"
      >
        <td v-for="key in columns" :key="`cell-${entry.id || index}-${key}`">
          {{ entry[key] }}
        </td>
      </tr>
    </tbody>
  </table>
  <p v-else>Este contaco no ha sido registrado</p>
</template>

<style>
table {
  border: 2px solid #42b983;
  border-radius: 3px;
  background-color: #fff;
}

th {
  background-color: #42b983;
  color: rgba(255, 255, 255, 0.66);
  cursor: pointer;
  user-select: none;
}

td {
  background-color: #f9f9f9;
}

th,
td {
  min-width: 120px;
  padding: 10px 20px;
}

th.active {
  color: #fff;
}

th.active .arrow {
  opacity: 1;
}

.arrow {
  display: inline-block;
  vertical-align: middle;
  width: 0;
  height: 0;
  margin-left: 5px;
  opacity: 0.66;
}

.arrow.asc {
  border-left: 4px solid transparent;
  border-right: 4px solid transparent;
  border-bottom: 4px solid #fff;
}

.arrow.dsc {
  border-left: 4px solid transparent;
  border-right: 4px solid transparent;
  border-top: 4px solid #fff;
}
</style>
