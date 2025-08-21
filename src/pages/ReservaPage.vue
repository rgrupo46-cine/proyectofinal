<template>
  <q-page class="flex flex-center">
    <q-card class="q-pa-lg shadow-3" style="width: 500px; max-width: 95vw;">
      <q-card-section>
        <h2 class="text-center q-mb-md">🎟️ Reserva tu Entrada</h2>
      </q-card-section>

      <q-form @submit.prevent="onConfirmar" class="q-gutter-md">

        <!-- Fecha -->
        <q-input
          v-model="fecha"
          label="📅 Fecha"
          outlined
          dense
          readonly
          :rules="[val => !!val || 'Seleccione una fecha']"
        >
          <template v-slot:append>
            <q-icon name="event" class="cursor-pointer" @click="abrirFecha = true" />
          </template>
        </q-input>

        <q-dialog v-model="abrirFecha">
          <q-card>
            <q-date v-model="fecha" mask="YYYY-MM-DD" />
            <q-card-actions align="right">
              <q-btn flat label="Cerrar" color="primary" v-close-popup />
            </q-card-actions>
          </q-card>
        </q-dialog>

        <!-- Hora -->
        <q-input
          v-model="hora"
          label="⏰ Hora"
          outlined
          dense
          readonly
          :rules="[val => !!val || 'Seleccione una hora']"
        >
          <template v-slot:append>
            <q-icon name="schedule" class="cursor-pointer" @click="abrirHora = true" />
          </template>
        </q-input>

        <q-dialog v-model="abrirHora">
          <q-card>
            <q-time v-model="hora" format24h />
            <q-card-actions align="right">
              <q-btn flat label="Cerrar" color="primary" v-close-popup />
            </q-card-actions>
          </q-card>
        </q-dialog>

        <!-- Selección de Asientos -->
        <div>
          <h5 class="text-center q-mt-md q-mb-sm">🪑 Selecciona tus Asientos</h5>
          <div class="row justify-center q-gutter-sm">
            <q-btn
              v-for="(asiento, i) in asientos"
              :key="i"
              :label="'A' + asiento"
              outline
              color="primary"
              :class="{ 'bg-primary text-white': seleccionados.includes(asiento) }"
              @click="toggleAsiento(asiento)"
            />
          </div>
        </div>

        <!-- Botón Confirmar -->
        <div class="text-center q-mt-lg">
          <q-btn
            type="submit"
            label="Confirmar Reserva"
            color="positive"
            unelevated
            icon="check"
          />
        </div>

        <!-- Mensaje -->
        <div v-if="mensaje" class="text-center q-mt-md text-primary">
          {{ mensaje }}
        </div>

      </q-form>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const fecha = ref('')
const hora = ref('')
const abrirFecha = ref(false)
const abrirHora = ref(false)

const asientos = ref([1, 2, 3, 4, 5, 6, 7, 8]) // antes era {{#each asientos}}
const seleccionados = ref([])

const mensaje = ref('')

const toggleAsiento = (asiento) => {
  if (seleccionados.value.includes(asiento)) {
    seleccionados.value = seleccionados.value.filter(a => a !== asiento)
  } else {
    seleccionados.value.push(asiento)
  }
}

const onConfirmar = () => {
  if (!fecha.value || !hora.value || seleccionados.value.length === 0) {
    mensaje.value = 'Por favor seleccione fecha, hora y al menos un asiento.'
    return
  }
  mensaje.value = `✅ Reserva confirmada: ${fecha.value} - ${hora.value}, Asientos: ${seleccionados.value.join(', ')}`
}
</script>
