<template>
  <q-page class="fondo q-pa-md">
    <MenuComponent />

    <div class="q-mt-lg">
      <h1 class="text-center">Reserva tu entrada</h1>

      <q-form @submit.prevent="reservar" class="q-gutter-md q-mx-auto" style="max-width: 400px;">
        <q-input v-model="nombre" label="Nombre" filled />
        <q-input v-model="email" label="Email" type="email" filled />
        <q-input v-model="fecha" label="Fecha" type="date" filled />
        <q-input v-model="hora" label="Hora" type="time" filled />

        <div class="text-center">
          <q-btn type="submit" color="primary" label="Reservar" />
        </div>
      </q-form>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from "vue";
import { useQuasar } from "quasar";
import { io } from "socket.io-client";
import MenuComponent from "components/MenuComponent.vue";

const $q = useQuasar();
const socket = io("http://localhost:3000");

const nombre = ref("");
const email = ref("");
const fecha = ref("");
const hora = ref("");

const reservar = () => {
  if (!nombre.value || !email.value || !fecha.value || !hora.value) {
    $q.notify({ type: "negative", message: "Completa todos los campos" });
    return;
  }

  const reserva = {
    nombre: nombre.value,
    email: email.value,
    fecha: fecha.value,
    hora: hora.value,
  };

  socket.emit("nueva_reserva", reserva);

  $q.notify({ type: "positive", message: "Reserva enviada correctamente" });

  nombre.value = "";
  email.value = "";
  fecha.value = "";
  hora.value = "";
};
</script>

<style scoped>
.fondo {
  background-color: rgb(223, 228, 231);
  min-height: 100vh;
}
</style>
