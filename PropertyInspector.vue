<script setup>
// Contenedor modular derecho para controles de propiedades
</script>

<template>
  <div class="h-100 d-flex flex-column overflow-hidden">
    <div class="bg-light border-bottom px-3 py-2 d-flex align-items-center gap-2 flex-shrink-0" style="height: 41px;">
      <i class="bi bi-sliders text-primary"></i>
      <span class="text-muted small fw-bold text-uppercase" style="font-size: 0.7rem; letter-spacing: 0.5px;">Panel de Propiedades</span>
    </div>
    <div class="flex-grow-1 p-3 overflow-auto bg-white">
      <slot></slot>
    </div>
  </div>
</template>