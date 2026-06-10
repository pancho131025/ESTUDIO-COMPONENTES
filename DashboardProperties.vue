<script setup>
const kpiColumnas = defineModel('kpiColumnas')
const bgKpis = defineModel('bgKpis')
const textKpis = defineModel('textKpis')
const shadowKpis = defineModel('shadowKpis')
const accentColor = defineModel('accentColor')

// Modelos para Rejilla y GPU (Evita errores de referencia)
const gridGap = defineModel('gridGap')
const gridAutoRows = defineModel('gridAutoRows')
const containerQueries = defineModel('containerQueries')
const placeItems = defineModel('placeItems')
const bgFixed = defineModel('bgFixed')
const preventOverscroll = defineModel('preventOverscroll')
const scrollbarGutterStable = defineModel('scrollbarGutterStable')
const columnRuleWidth = defineModel('columnRuleWidth')
const columnRuleColor = defineModel('columnRuleColor')
const perspective3D = defineModel('perspective3D')
const optimizeGPU = defineModel('optimizeGPU')
const maxLayoutWidth = defineModel('maxLayoutWidth')
const isolateContext = defineModel('isolateContext')
const blockUserSelect = defineModel('blockUserSelect')
const touchPanX = defineModel('touchPanX')
const lazyRenderContent = defineModel('lazyRenderContent')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Dashboard</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Columnas en Grid (Escritorio)</label>
      <select v-model.number="kpiColumnas" class="form-select form-select-sm">
        <option :value="4">3 Columnas</option>
        <option :value="3">4 Columnas</option>
        <option :value="6">2 Columnas</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Sombra de Tarjetas</label>
      <select v-model="shadowKpis" class="form-select form-select-sm">
        <option value="shadow-none border">Sin Sombra (Con Borde)</option>
        <option value="shadow-sm">Sombra Suave</option>
        <option value="shadow">Sombra Media</option>
      </select>
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Colores del Panel</h6>
    <div class="mb-2">
      <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Color de Acento Lateral</label>
      <input type="color" v-model="accentColor" class="form-control form-control-color w-100 p-1">
    </div>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo KPIs</label>
        <input type="color" v-model="bgKpis" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Texto KPIs</label>
        <input type="color" v-model="textKpis" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Rejilla y GPU (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado Rejilla (Gap px):</label>
    <input type="range" class="form-range" min="0" max="40" v-model.number="gridGap">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Altura Fila Automática (px):</label>
    <input type="number" class="form-control form-control-sm" min="100" max="400" v-model.number="gridAutoRows">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchContainer" v-model="containerQueries">
    <label class="form-check-label small text-muted" for="switchContainer">Habilitar Container Queries (Responsivo)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Alineación Bidireccional (Widgets):</label>
    <select class="form-select form-select-sm" v-model="placeItems">
      <option value="stretch">Estirar Completo (Stretch)</option>
      <option value="center">Centrado Absoluto</option>
      <option value="start">Alineado al Inicio</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBgAttach" v-model="bgFixed">
    <label class="form-check-label small text-muted" for="switchBgAttach">Fondo del Dashboard Fijo (Parallax)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchOverscroll" v-model="preventOverscroll">
    <label class="form-check-label small text-muted" for="switchOverscroll">Bloquear Scroll del Padre (Overscroll)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchGutter" v-model="scrollbarGutterStable">
    <label class="form-check-label small text-muted" for="switchGutter">Reservar Espacio Estable para Scrollbar</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Grosor Líneas Divisorias:</label>
      <input type="number" class="form-control form-control-sm" min="0" max="10" v-model.number="columnRuleWidth">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Color:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="columnRuleColor">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Profundidad 3D (Perspective px):</label>
    <input type="range" class="form-range" min="0" max="1000" step="50" v-model.number="perspective3D">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchGPU" v-model="optimizeGPU">
    <label class="form-check-label small text-muted" for="switchGPU">Optimizar Métricas por Hardware (GPU)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ancho Máximo del Contenedor (px):</label>
    <input type="number" class="form-control form-control-sm" min="400" max="1600" v-model.number="maxLayoutWidth">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchIsolation" v-model="isolateContext">
    <label class="form-check-label small text-muted" for="switchIsolation">Aislamiento Visual de Capas (Isolation)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSelect" v-model="blockUserSelect">
    <label class="form-check-label small text-muted" for="switchSelect">Bloquear Selección de Texto en KPIs</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTouch" v-model="touchPanX">
    <label class="form-check-label small text-muted" for="switchTouch">Optimizar Gestos Táctiles Móviles</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPerformance" v-model="lazyRenderContent">
    <label class="form-check-label small text-muted" for="switchPerformance">Rendimiento Extremo (Content-Visibility)</label>
  </div>
</div>

</template>