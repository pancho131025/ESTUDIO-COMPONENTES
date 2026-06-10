<script setup>
const borderStyleGrid = defineModel('borderStyleGrid')
const zebraStriping = defineModel('zebraStriping')
const headerGradient = defineModel('headerGradient')
const compactPadding = defineModel('compactPadding')
const showFooter = defineModel('showFooter')
const allowColumnResize = defineModel('allowColumnResize')
const preventAccidentalSelect = defineModel('preventAccidentalSelect')
const scrollSnapType = defineModel('scrollSnapType')
const scrollSnapAlign = defineModel('scrollSnapAlign')
const isolateGridRender = defineModel('isolateGridRender')
const frozenColumnZIndex = defineModel('frozenColumnZIndex')
const gridBgTexture = defineModel('gridBgTexture')
const totalRowWeight = defineModel('totalRowWeight')
const headerTextShadow = defineModel('headerTextShadow')
const lineAcentWidth = defineModel('lineAcentWidth')
const lineAcentColor = defineModel('lineAcentColor')
const shimmerLoadingEffect = defineModel('shimmerLoadingEffect')
const inactiveRowOpacity = defineModel('inactiveRowOpacity')
const gridOverflowX = defineModel('gridOverflowX')
const gridCaretColor = defineModel('gridCaretColor')
const cssRowCounter = defineModel('cssRowCounter')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Data Grid</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="zebraStriping" id="swZebra">
      <label class="form-check-label fw-semibold text-muted" for="swZebra">Zebra Striping (Filas)</label>
    </div>
    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="headerGradient" id="swGradH">
      <label class="form-check-label fw-semibold text-muted" for="swGradH">Cabecera en Bloque Oscuro</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showFooter" id="swFoot">
      <label class="form-check-label fw-semibold text-muted" for="swFoot">Mostrar Barra de Paginación</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Modo de Bordes</label>
      <select v-model="borderStyleGrid" class="form-select form-select-sm">
        <option value="rows">Bordes solo en Filas</option>
        <option value="all">Bordes en Celdas Completas</option>
        <option value="none">Sin Bordes (Limpio)</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Padding de Fila: {{ compactPadding }}px</label>
      <input type="range" v-model.number="compactPadding" min="6" max="20" class="form-range">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Estructura Avanzada de Datos (Nuevos)</h6>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchResizeGrid" v-model="allowColumnResize">
    <label class="form-check-label small text-muted" for="switchResizeGrid">Permitir Redimensionar Columnas (Manual)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSelectGrid" v-model="preventAccidentalSelect">
    <label class="form-check-label small text-muted" for="switchSelectGrid">Prevenir Selección de Texto al Arrastrar</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Anclaje Magnético:</label>
      <select class="form-select form-select-sm" v-model="scrollSnapType">
        <option value="none">Ninguno</option>
        <option value="x mandatory">Horizontal</option>
      </select>
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Alineación:</label>
      <select class="form-select form-select-sm" v-model="scrollSnapAlign">
        <option value="none">Ninguno</option>
        <option value="start">Inicio</option>
        <option value="center">Centro</option>
      </select>
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchContainGrid" v-model="isolateGridRender">
    <label class="form-check-label small text-muted" for="switchContainGrid">Aislamiento de Renderizado (Acelerar Filtros)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Capa Z-Index para Columnas Congeladas:</label>
    <input type="number" class="form-control form-control-sm" min="1" max="100" v-model.number="frozenColumnZIndex">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchGridBgTex" v-model="gridBgTexture">
    <label class="form-check-label small text-muted" for="switchGridBgTex">Textura Sutil de Cuadrícula en Fondo</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Grosor de Fila de Totales (Font Weight):</label>
    <select class="form-select form-select-sm" v-model="totalRowWeight">
      <option value="normal">Normal (400)</option>
      <option value="600">Semibold (600)</option>
      <option value="bold">Bold (700)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTextShadowHead" v-model="headerTextShadow">
    <label class="form-check-label small text-muted" for="switchTextShadowHead">Sombra Ligera en Texto de Cabecera</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Línea Vertical Acento Principal:</label>
      <input type="number" class="form-control form-control-sm" min="0" max="10" v-model.number="lineAcentWidth">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Color:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="lineAcentColor">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchShimmer" v-model="shimmerLoadingEffect">
    <label class="form-check-label small text-muted" for="switchShimmer">Efecto Shimmer (Esqueleto de Carga)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Atenuación Visual de Filas Inactivas (Opacidad):</label>
    <input type="range" class="form-range" min="0.1" max="1" step="0.1" v-model.number="inactiveRowOpacity">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Regla de Scroll Horizontal Explícita:</label>
    <select class="form-select form-select-sm" v-model="gridOverflowX">
      <option value="auto">Automático</option>
      <option value="scroll">Scroll Forzado</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Cursor al Editar Celda:</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="gridCaretColor">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCounterInc" v-model="cssRowCounter">
    <label class="form-check-label small text-muted" for="switchCounterInc">Autonumeración Nativa de Filas (CSS)</label>
  </div>
</div>

</template>