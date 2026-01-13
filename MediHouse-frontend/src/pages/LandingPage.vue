<template>
  <q-page class="q-pa-md flex justify-center row full-height">
    <q-card dark bordered class="bg-blue-9 col-12 full-height">
      <q-card-section class="flex flex-center">
        <div class="text-center full-width">
          <div class="text-h3">Bienvenido a MediHouse</div>
          <div class="text-h5 q-my-md">
            Tu app personal para darle orden y seguimiento a los medicamentos de tu hogar
          </div>
        </div>
      </q-card-section>
    </q-card>

    <q-table
      title="Mis medicamentos"
      :rows="rows"
      :columns="columns"
      row-key="idMedicine"
      :loading="loading"
    >
      <template v-slot:loading>
        <q-inner-loading showing color="primary" />
      </template>
      <template v-slot:body-cell-currentAmount="props">
        <q-td :props="props">
          <q-chip
            :color="props.row.currentAmount < 10 ? 'orange' : 'transparent'"
            :text-color="props.row.currentAmount < 10 ? 'white' : 'black'"
          >
            {{ props.row.currentAmount }}
          </q-chip>
          <q-btn
            size="sm"
            round
            flat
            icon="remove"
            color="grey-7"
            :disable="props.row.currentAmount <= 0"
            @click="restarDosis(props.row)"
          >
            <q-tooltip v-if="props.row.currentAmount > 0">Registrar consumo (1 unidad)</q-tooltip>
          </q-btn>
        </q-td>
      </template>

      <template v-slot:body-cell-expirationDate="props">
        <q-td
          :props="props"
          :class="esVencido(props.row.expirationDate) ? 'text-negative text-weight-bolder' : ''"
        >
          {{ props.row.expirationDate }}
          <q-icon v-if="esVencido(props.row.expirationDate)" name="event_busy" />
        </q-td>
      </template>
    </q-table>
  </q-page>
</template>

<script setup>
import { useQuasar } from 'quasar'
import { api } from 'src/boot/axios'
import { onMounted, ref } from 'vue'

const $q = useQuasar()

const rows = ref([])
const loading = ref(false)
const columns = [
  {
    name: 'name',
    label: 'Nombre',
    field: 'name',
    align: 'left',
    sortable: true,
  },
  {
    name: 'activeIngredient',
    label: 'Ingrediente activo',
    field: 'activeIngredient',
    align: 'left',
  },
  {
    name: 'currentAmount',
    label: 'Cantidad actual',
    field: 'currentAmount',
    align: 'left',
    sortable: true,
  },
  {
    name: 'expirationDate',
    label: 'Fecha de vencimiento',
    field: 'expirationDate',
    format: (val) => new Date(val).toLocaleDateString(),
  },
]

async function fetchMedicines() {
  console.log('Fetching medicines...')
  loading.value = true
  try {
    // 1. Petición limpia con Axios
    const response = await api.get('/api/medicine')

    console.log('Respuesta recibida:', response.data)

    // Asignar los datos directamente
    rows.value = response.data
  } catch (error) {
    // Axios lanza automáticamente al catch cualquier error (404, 500, etc.)
    console.error('Detalles del error:', error.response || error)
    console.error('Mensaje amigable: ', error.message)
  } finally {
    loading.value = false
  }
}

/**
 * Determina si una fecha de medicamento ya pasó respecto a la fecha actual.
 * @param {string} dateString - Fecha en formato YYYY-MM-DD proveniente del backend.
 */
function esVencido(dateString) {
  if (!dateString) return false

  // Creamos el objeto de fecha para hoy (sin horas para comparar solo días)
  const hoy = new Date()
  hoy.setHours(0, 0, 0, 0)

  // Creamos el objeto de fecha del medicamento
  const fechaExp = new Date(dateString)

  // Si la fecha de expiración es menor a hoy, está vencido
  return fechaExp < hoy
}

/**
 * Reduce la cantidad actual de un medicamento.
 * @param {Object} medicine - El objeto de la fila (props.row)
 */
async function restarDosis(medicine) {
  // 1. Validar si es posible restar
  if (medicine.currentAmount <= 0) {
    $q.notify({ type: 'negative', message: 'Sin stock disponible' })
    return
  }

  // 2. Calcular el nuevo valor (Lógica de negocio)
  const nuevoStock = calcularResta(medicine.currentAmount, 1)

  // 3. Sincronizar con el servidor (Persistencia)
  const exito = await actualizarStock(medicine.idMedicine, nuevoStock, medicine)

  // 4. Actualizar la UI solo si el servidor confirmó
  if (exito) {
    medicine.currentAmount = nuevoStock
  }
}

/**
 * Realiza la operación matemática de resta con seguridad
 */
function calcularResta(valorActual, cantidadARestar) {
  const resultado = valorActual - cantidadARestar
  return resultado < 0 ? 0 : resultado
}

/**
 * Envía la actualización al servidor y maneja la respuesta
 */
async function actualizarStock(id, nuevoValor, objetoCompleto) {
  try {
    // Extraemos las listas que ensucian el payload y el id que ya va en la URL.
    // El resto de atributos se agrupan automáticamente en 'datosLimpios' usando el operador rest (...)
    // eslint-disable-next-line no-unused-vars
    const { usageHistoryList, alertList, idMedicine, ...datosLimpios } = objetoCompleto;

    await api.put(`/api/medicine/${id}`, {
      ...datosLimpios,
      idMedicine: id,      // Aseguramos que el ID vaya si el backend lo pide
      currentAmount: nuevoValor // Sobreescribimos con el nuevo valor
    });

    $q.notify({ color: 'positive', message: 'Sincronizado', icon: 'cloud_done' });
    return true;
  } catch (error) {
    $q.notify({ color: 'negative', message: 'Error: ' + error.message });
    return false;
  }
}
onMounted(() => {
  fetchMedicines()
})
</script>

<style lang="scss" scoped></style>
