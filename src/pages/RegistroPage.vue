<template>
  <q-page class="flex flex-center">
    <MenuBar />
    <div class="q-pa-md" style="max-width: 400px; width: 100%;">
      <h2 class="text-center">Registro</h2>

      <q-input v-model="nombre" label="Nombre" outlined class="q-mb-md" />
      <q-input v-model="email" label="Email" type="email" outlined class="q-mb-md" />
      <q-input v-model="password" label="Contraseña" type="password" outlined class="q-mb-md" />

      <q-btn label="Registrar" color="primary" class="full-width" @click="registrar" />
    </div>
  </q-page>
</template>

<script setup>
import { ref } from "vue"
import { useQuasar } from "quasar"
import MenuBar from "src/components/MenuBar.vue"

const $q = useQuasar()

const nombre = ref("")
const email = ref("")
const password = ref("")

const registrar = () => {
  if (!nombre.value || !email.value || !password.value) {
    $q.notify({
      type: "negative",
      message: "Completa todos los campos"
    })
    return
  }

  $q.notify({
    type: "positive",
    message: "Registro exitoso 🎉"
  })
}
</script>
