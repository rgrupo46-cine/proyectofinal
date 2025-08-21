<template>
  <q-page padding class="bg-grey-2">

    <!-- Menú -->
    <menu-component />

    <!-- Slider -->
    <slider-component />

    <!-- Tienda -->
    <tienda-component />

    <!-- Sección Estrenos -->
    <section class="q-pa-xl bg-grey-1">
      <div class="text-center q-mb-xl">
        <h2 class="text-h4 text-primary">¡Próximos Estrenos!</h2>
        <h4 class="text-subtitle2">Cartelera</h4>
      </div>

      <div class="row q-col-gutter-lg">

        <!-- Película 1 -->
        <div class="col-12 col-md-6">
          <q-card flat bordered>
            <q-img src="/sonrie.jpg" ratio="16/9">
              <div class="absolute-bottom bg-dark text-white text-subtitle1 q-pa-sm">
                Sonríe 2 - Duración: 2h 10m
              </div>
            </q-img>
            <q-card-section>
              <div class="text-h6">Descripción</div>
              <p>
                La estrella del pop mundial Skye Riley está a punto de embarcarse en una nueva gira mundial
                cuando empieza a experimentar una serie de sucesos cada vez más aterradores...
              </p>
              <ul>
                <li>Género: Terror - Suspenso</li>
                <li>Calificación: Apta +18</li>
              </ul>
            </q-card-section>
            <q-card-actions align="right">
              <q-btn color="primary" label="Reservar" to="/reservar" />
            </q-card-actions>
          </q-card>
        </div>

        <!-- Película 2 -->
        <div class="col-12 col-md-6">
          <q-card flat bordered>
            <q-img src="/rompercirculo.jpg" ratio="16/9">
              <div class="absolute-bottom bg-dark text-white text-subtitle1 q-pa-sm">
                Romper el Círculo - Duración: 2h 10m
              </div>
            </q-img>
            <q-card-section>
              <div class="text-h6">Descripción</div>
              <p>
                Lily Bloom es una mujer que se sobrepone a una infancia traumática para embarcarse en una nueva vida...
              </p>
              <ul>
                <li>Género: Romance - Drama</li>
                <li>Calificación: Apta +18</li>
              </ul>
            </q-card-section>
            <q-card-actions align="right">
              <q-btn color="primary" label="Reservar" to="/reservar" />
            </q-card-actions>
          </q-card>
        </div>

        <!-- Película 3 -->
        <div class="col-12 col-md-6">
          <q-card flat bordered>
            <q-img src="/guason1.jpg" ratio="16/9">
              <div class="absolute-bottom bg-dark text-white text-subtitle1 q-pa-sm">
                El Guasón 2 - Duración: 2h 20m
              </div>
            </q-img>
            <q-card-section>
              <div class="text-h6">Descripción</div>
              <p>
                Arthur Fleck se encuentra institucionalizado en Arkham esperando juicio por sus crímenes como Guasón...
              </p>
              <ul>
                <li>Género: Crimen - Drama</li>
                <li>Calificación: Apta +18</li>
              </ul>
            </q-card-section>
            <q-card-actions align="right">
              <q-btn color="primary" label="Reservar" to="/reservar" />
            </q-card-actions>
          </q-card>
        </div>

        <!-- Película 4 -->
        <div class="col-12 col-md-6">
          <q-card flat bordered>
            <q-img src="/robot.jpg" ratio="16/9">
              <div class="absolute-bottom bg-dark text-white text-subtitle1 q-pa-sm">
                Robot Salvaje - Duración: 1h 45m
              </div>
            </q-img>
            <q-card-section>
              <div class="text-h6">Descripción</div>
              <p>
                Sigue la historia de un robot llamado Roz, que naufraga en una isla deshabitada y debe aprender a adaptarse...
              </p>
              <ul>
                <li>Género: Animación</li>
                <li>Calificación: Apta para todo público</li>
              </ul>
            </q-card-section>
            <q-card-actions align="right">
              <q-btn color="primary" label="Reservar" to="/reservar" />
            </q-card-actions>
          </q-card>
        </div>

      </div>
    </section>

  </q-page>
</template>

<script setup>
import MenuComponent from "components/MenuComponent.vue"
import SliderComponent from "components/SliderComponent.vue"
import TiendaComponent from "components/TiendaComponent.vue"
</script>
