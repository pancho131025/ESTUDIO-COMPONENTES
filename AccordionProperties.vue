<script setup>
const radiusAcc = defineModel('radiusAcc')
const colorActiveBg = defineModel('colorActiveBg')
const colorActiveText = defineModel('colorActiveText')
const colorBgHeader = defineModel('colorBgHeader')
const fontSizeAcc = defineModel('fontSizeAcc')
const transitionHeightOnly = defineModel('transitionHeightOnly')
const accordionMaxHeight = defineModel('accordionMaxHeight')
const focusOutlineWidth = defineModel('focusOutlineWidth')
const focusOutlineColor = defineModel('focusOutlineColor')
const arrowRotation = defineModel('arrowRotation')
const roundOuterEdges = defineModel('roundOuterEdges')
const accordionMarginBottom = defineModel('accordionMarginBottom')
const scrollMarginTop = defineModel('scrollMarginTop')
const paddingInline = defineModel('paddingInline')
const headerGradientActive = defineModel('headerGradientActive')
const shadowOnlyWhenOpen = defineModel('shadowOnlyWhenOpen')
const hideOverflowOnAnimate = defineModel('hideOverflowOnAnimate')
const expandedFontSize = defineModel('expandedFontSize')
const accordionCursor = defineModel('accordionCursor')
const accordionBorderStyle = defineModel('accordionBorderStyle')
const customListIcon = defineModel('customListIcon')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Acordeón</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Border Radius: {{ radiusAcc }}px</label>
      <input type="range" v-model.number="radiusAcc" min="0" max="24" class="form-range">
    </div>
    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Tamaño de Fuente: {{ fontSizeAcc }}px</label>
      <input type="range" v-model.number="fontSizeAcc" min="12" max="20" class="form-range">
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Tematización</h6>
    <div class="mb-2">
      <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Header Inactivo</label>
      <input type="color" v-model="colorBgHeader" class="form-control form-control-color w-100 p-1">
    </div>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Cabecera Activa</label>
        <input type="color" v-model="colorActiveBg" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Texto Cabecera Activa</label>
        <input type="color" v-model="colorActiveText" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Comportamiento Dinámico (Nuevos)</h6>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTransProp" v-model="transitionHeightOnly">
    <label class="form-check-label small text-muted" for="switchTransProp">Transición Exclusiva para Altura (Height)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Límite de Altura Máxima (px):</label>
    <input type="number" class="form-control form-control-sm" min="100" max="1000" v-model.number="accordionMaxHeight">
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Grosor de Enfoque Teclado:</label>
      <input type="number" class="form-control form-control-sm" min="0" max="6" v-model.number="focusOutlineWidth">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Color:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="focusOutlineColor">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Rotación de la Flecha Indicadora (°):</label>
    <input type="range" class="form-range" min="0" max="180" step="90" v-model.number="arrowRotation">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchRoundExt" v-model="roundOuterEdges">
    <label class="form-check-label small text-muted" for="switchRoundExt">Curvatura Solo en Primer y Último Bloque</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación entre Bloques (Margin px):</label>
    <input type="range" class="form-range" min="0" max="20" v-model.number="accordionMarginBottom">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Margen de Centrado de Pantalla (px):</label>
    <input type="number" class="form-control form-control-sm" min="0" max="100" v-model.number="scrollMarginTop">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado Horizontal Interno (px):</label>
    <input type="range" class="form-range" min="8" max="32" v-model.number="paddingInline">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchGradHead" v-model="headerGradientActive">
    <label class="form-check-label small text-muted" for="switchGradHead">Degradado en Encabezado Activo</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchShadowOpen" v-model="shadowOnlyWhenOpen">
    <label class="form-check-label small text-muted" for="switchShadowOpen">Sombra Flotante Exclusiva al Abrirse</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchAnimOverflow" v-model="hideOverflowOnAnimate">
    <label class="form-check-label small text-muted" for="switchAnimOverflow">Ocultar Contenido en Animación</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Tamaño de Fuente Expandido (rem):</label>
    <input type="range" class="form-range" min="0.9" max="1.5" step="0.05" v-model.number="expandedFontSize">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Tipo de Cursor en Cabecera:</label>
    <select class="form-select form-select-sm" v-model="accordionCursor">
      <option value="pointer">Interactivo (Pointer)</option>
      <option value="help">Ayuda (Help)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Estilo de Línea Divisoria:</label>
    <select class="form-select form-select-sm" v-model="accordionBorderStyle">
      <option value="solid">Sólida</option>
      <option value="dashed">Punteada (Dashed)</option>
      <option value="dotted">Puntos Finos (Dotted)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCustomIcon" v-model="customListIcon">
    <label class="form-check-label small text-muted" for="switchCustomIcon">Iconografía Estilo Lista Personalizada</label>
  </div>
</div>
</template>