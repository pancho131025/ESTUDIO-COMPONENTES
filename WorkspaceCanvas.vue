<script setup>
defineProps({
  activeComponent: String
})
</script>

<template>
  <div class="d-flex flex-column h-100 p-3 overflow-hidden gap-3">
    <div class="flex-grow-1 bg-white border border-light shadow-sm rounded-3 d-flex flex-column position-relative" style="min-height: 1px;">
      <div class="bg-light border-bottom px-3 py-2 d-flex justify-content-between align-items-center flex-shrink-0">
        <span class="text-muted small fw-bold text-uppercase" style="font-size: 0.7rem; letter-spacing: 0.5px;">
          <i class="bi bi-eye-fill me-1 text-primary"></i> Vista Previa del Componente
        </span>
        <span class="badge bg-dark text-uppercase" style="font-size: 0.65rem;">{{ activeComponent }}</span>
      </div>
      
      <div class="flex-grow-1 p-4 overflow-auto d-flex align-items-start justify-content-start bg-light bg-opacity-25">
        <div class="w-100 d-flex justify-content-center flex-shrink-0" style="min-width: max-content;">
        <slot></slot>
        </div>
      </div>
    </div>

    <div class="flex-shrink-0" style="height: 220px;">
      <slot name="footer"></slot>
    </div>
  </div>
</template>