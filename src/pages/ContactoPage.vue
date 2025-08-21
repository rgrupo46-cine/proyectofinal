<template>
  <q-page class="contacto q-pa-md">
    <MenuComponent />

    <div>
      <h1>Preguntas frecuentes</h1>

      <h2>¿Cuánto cuesta la entrada?</h2>
      <ul>
        <li>$290</li>
      </ul>

      <h2>¿A partir de qué edad pagan los menores?</h2>
      <ul>
        <li>Desde los tres años o siempre que utilicen un asiento.</li>
      </ul>

      <h2>¿Hay 2×1?</h2>
      <ul>
        <li>
          Sí, con tarjeta MiDinero, BROU (Visa y Mastercard).
          Además con PassCard tienes 50% de descuento en tickets, pop y bebida.
        </li>
      </ul>

      <h2>¿Desde qué hora puedo comprar la entrada?</h2>
      <ul>
        <li>
          Desde 30 minutos antes de la primera función y durante todo el día
          mientras haya exhibiciones.
        </li>
      </ul>

      <h2>¿Menor de la edad apta puede entrar?</h2>
      <ul>
        <li>Sí, siempre acompañado de un adulto responsable.</li>
      </ul>
    </div>
  </q-page>
</template>

<script setup>
import MenuComponent from "components/MenuComponent.vue";
</script>

<style scoped>
.contacto {
  background-color: rgb(231, 223, 223);
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: center;
}

h1 {
  text-align: center;
}

h2 {
  color: rgb(15, 15, 15);
  text-align: left;
}

h3 {
  text-align: center;
}

ul {
  font-size: 150%;
}
</style>
