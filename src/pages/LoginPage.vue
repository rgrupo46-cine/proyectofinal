<template>
  <q-page class="flex flex-center fondo-login">
    <div class="full-width" style="max-width: 400px;">
      <!-- Menú -->
      <MenuComponent />

      <!-- Card de Login -->
      <q-card class="q-pa-lg shadow-3">
        <q-card-section>
          <div class="text-h5 text-center text-primary">Iniciar Sesión</div>
        </q-card-section>

        <q-card-section>
          <q-input
            filled
            v-model="email"
            label="Correo electrónico"
            type="email"
            lazy-rules
            :rules="[val => !!val || 'El email es obligatorio']"
          />
          <q-input
            filled
            v-model="password"
            label="Contraseña"
            type="password"
            class="q-mt-md"
            lazy-rules
            :rules="[val => !!val || 'La contraseña es obligatoria']"
          />
        </q-card-section>

        <q-card-actions align="center">
          <q-btn
            label="Ingresar"
            color="primary"
            class="full-width"
            @click="login"
          />
        </q-card-actions>

        <q-card-section class="text-center text-caption">
          ¿No tienes cuenta?
          <q-btn
            flat
            dense
            color="secondary"
            label="Regístrate"
            @click="$router.push('/registro')"
          />
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import MenuComponent from "src/components/MenuComponent.vue";

const email = ref("")
const password = ref("")

const login = () => {
  if (!email.value || !password.value) {
    this.$q.notify({
      type: "negative",
      message: "Completa todos los campos"
    })
    return
  }
  // Aquí harías la llamada a tu backend (API REST, Firebase, etc.)
  console.log("Iniciando sesión con:", email.value, password.value)
}
</script>

<style scoped>
.fondo-login {
  background: url("/fondoLogin.jpg") no-repeat center center;
  background-size: cover;
  min-height: 100vh;
}
</style>
