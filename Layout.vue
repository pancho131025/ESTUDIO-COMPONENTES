<script setup>
// Layout base con tres columnas y distribución limpia de pantalla completa
</script>

<template>
  <div class="d-flex flex-column vh-100 overflow-hidden bg-light select-none">
    <header class="navbar navbar-dark bg-dark shadow-sm px-3 flex-shrink-0" style="height: 56px;">
      <a class="navbar-brand d-flex align-items-center fw-bold gap-2" href="#">
        <i class="bi bi-cpu-fill text-warning"></i> ESTUDIO DE COMPONENTES
      </a>
      <span class="badge bg-secondary opacity-75 style-label">v1.0.0</span>
    </header>

    <div class="d-flex flex-grow-1 overflow-hidden" style="height: calc(100vh - 56px);">
      <aside class="bg-white border-end h-100 flex-shrink-0 shadow-sm" style="width: 280px;">
        <slot name="sidebar-menu"></slot>
      </aside>

      <main class="d-flex flex-column h-100 flex-grow-1 bg-light border-end overflow-hidden">
        <slot name="workspace-canvas"></slot>
      </main>

      <aside class="bg-white h-100 flex-shrink-0 shadow-sm overflow-auto" style="width: 360px;">
        <slot name="property-inspector"></slot>
      </aside>
    </div>
  </div>
</template>

<style scoped>
.select-none { user-select: none; }
.style-label { font-size: 0.7rem; letter-spacing: 0.5px; }
</style>