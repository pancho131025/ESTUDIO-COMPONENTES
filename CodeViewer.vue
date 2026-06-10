<script setup>
defineProps({
  code: String
})
</script>

<template>
  <div class="bg-dark text-white p-3 rounded-3 shadow-sm h-100 d-flex flex-column">
    <div class="border-bottom border-secondary pb-2 mb-2 flex-shrink-0 d-flex justify-content-between align-items-center">
      <span class="text-warning small fw-bold">
        <i class="bi bi-code-slash me-1"></i> CSS Generado (Tiempo Real)
      </span>
      <span class="badge bg-secondary text-uppercase opacity-75" style="font-size: 0.6rem;">CSS Puro</span>
    </div>
    <pre class="m-0 flex-grow-1 overflow-auto text-success small-code font-monospace"><code>{{ code }}</code></pre>
  </div>
</template>

<style scoped>
.small-code { font-size: 0.82rem; line-height: 1.4; color: #a6e22e !important; }
pre::-webkit-scrollbar { width: 6px; height: 6px; }
pre::-webkit-scrollbar-thumb { background: #444; border-radius: 4px; }
</style>