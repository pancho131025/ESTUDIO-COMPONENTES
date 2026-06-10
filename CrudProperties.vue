<script setup>
const actionBtnStyle = defineModel('actionBtnStyle')
const showAvatar = defineModel('showAvatar')
const tableCompact = defineModel('tableCompact')
const accentCrudColor = defineModel('accentCrudColor')
const useAdvancedGridLayout = defineModel('useAdvancedGridLayout')
const crudGap = defineModel('crudGap')
const crudPadding = defineModel('crudPadding')
const crudFitViewport = defineModel('crudFitViewport')
const crudBorderRadius = defineModel('crudBorderRadius')
const crudBorderThickness = defineModel('crudBorderThickness')
const crudBgColor = defineModel('crudBgColor')
const crudIsolationShadow = defineModel('crudIsolationShadow')
const crudAlignToolbarItems = defineModel('crudAlignToolbarItems')
const crudViewTransitionSpeed = defineModel('crudViewTransitionSpeed')
const restrictCrudBtnSelection = defineModel('restrictCrudBtnSelection')
const crudMinWidth = defineModel('crudMinWidth')
const useContainLayoutOptim = defineModel('useContainLayoutOptim')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos CRUD</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="showAvatar" id="swShowAv">
      <label class="form-check-label fw-semibold text-muted" for="swShowAv">Mostrar Avatar Visual</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="tableCompact" id="swTabComp">
      <label class="form-check-label fw-semibold text-muted" for="swTabComp">Tabla Compacta</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Estilo de Botones de Acción</label>
      <select v-model="actionBtnStyle" class="form-select form-select-sm">
        <option value="icon">Solo Iconos discretos</option>
        <option value="text">Icono + Texto explícito</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color Botón Primario</label>
      <input type="color" v-model="accentCrudColor" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Estructura Panel CRUD (Nuevos)</h6>
  
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCrudGrid" v-model="useAdvancedGridLayout">
    <label class="form-check-label small text-muted" for="switchCrudGrid">Habilitar Layout Grid Estructural (Areas)</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Espaciado General (Gap px):</label>
      <input type="number" class="form-control form-control-sm" min="4" max="24" v-model.number="crudGap">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Padding Módulo (px):</label>
      <input type="number" class="form-control form-control-sm" min="8" max="32" v-model.number="crudPadding">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCrudFitHeight" v-model="crudFitViewport">
    <label class="form-check-label small text-muted" for="switchCrudFitHeight">Ajustar al Alto Total del Lienzo (100% + Internal Scrolls)</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Radio Esquinas:</label>
      <input type="range" class="form-range" min="0" max="24" v-model.number="crudBorderRadius">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Borde (px):</label>
      <input type="number" class="form-control form-control-sm" min="0" max="4" v-model.number="crudBorderThickness">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Fondo Neutro Módulo:</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="crudBgColor">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCrudShadow" v-model="crudIsolationShadow">
    <label class="form-check-label small text-muted" for="switchCrudShadow">Sombra de Contorno (Aislamiento)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCrudAlign" v-model="crudAlignToolbarItems">
    <label class="form-check-label small text-muted" for="switchCrudAlign">Centrar Verticalmente Controles de Barra</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Velocidad Alternancia de Vista (Tarjetas/Tablas seg):</label>
    <input type="range" class="form-range" min="0.1" max="0.8" step="0.05" v-model.number="crudViewTransitionSpeed">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCrudSelect" v-model="restrictCrudBtnSelection">
    <label class="form-check-label small text-muted" for="switchCrudSelect">Permitir Copiar Celdas pero Bloquear Botones</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ancho Mínimo de Prevención (px):</label>
    <input type="number" class="form-control form-control-sm" min="500" max="1200" step="50" v-model.number="crudMinWidth">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCrudContain" v-model="useContainLayoutOptim">
    <label class="form-check-label small text-muted" for="switchCrudContain">Optimizar Pintado al Alterar Filas (Contain: layout)</label>
  </div>
</div>

</template>