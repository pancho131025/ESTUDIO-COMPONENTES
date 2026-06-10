<script setup>
const barRoundness = defineModel('barRoundness')
const showClearBtn = defineModel('showClearBtn')
const showSearchIcon = defineModel('showSearchIcon')
const bgSearchInput = defineModel('bgSearchInput')
const borderColorSearch = defineModel('borderColorSearch')

const searchBorderRadius = defineModel('searchBorderRadius')
const searchPaddingLeft = defineModel('searchPaddingLeft')
const searchPaddingRight = defineModel('searchPaddingRight')
const expandWidthOnFocus = defineModel('expandWidthOnFocus')
const searchExpandShadow = defineModel('searchExpandShadow')
const searchFontSize = defineModel('searchFontSize')
const searchFontWeight = defineModel('searchFontWeight')
const pureWhiteOnType = defineModel('pureWhiteOnType')
const searchUseEllipsis = defineModel('searchUseEllipsis')
const searchCaretColor = defineModel('searchCaretColor')
const searchPlaceholderColor = defineModel('searchPlaceholderColor')
const searchBorderStyle = defineModel('searchBorderStyle')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos SearchBar</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="showSearchIcon" id="swSerIco">
      <label class="form-check-label fw-semibold text-muted" for="swSerIco">Mostrar Icono Lupa</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showClearBtn" id="swClearB">
      <label class="form-check-label fw-semibold text-muted" for="swClearB">Botón Borrar Rápido (X)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Radio de Borde: {{ barRoundness }}px</label>
      <input type="range" v-model.number="barRoundness" min="0" max="30" class="form-range">
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Paleta Visual</h6>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Borde Contenedor</label>
        <input type="color" v-model="borderColorSearch" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Barras de Búsqueda (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Estilo de Esquinas (Border Radius px):</label>
    <input type="range" class="form-range" min="0" max="40" v-model.number="searchBorderRadius">
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Espacio Izq Lupa (px):</label>
      <input type="number" class="form-control form-control-sm" min="20" max="55" v-model.number="searchPaddingLeft">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Espacio Der Cierre (px):</label>
      <input type="number" class="form-control form-control-sm" min="20" max="55" v-model.number="searchPaddingRight">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSearchExpand" v-model="expandWidthOnFocus">
    <label class="form-check-label small text-muted" for="switchSearchExpand">Expandir Ancho Horizontal al Enfocar</label>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSearchGlow" v-model="searchExpandShadow">
    <label class="form-check-label small text-muted" for="switchSearchGlow">Expandir Sombra Perimetral al Hacer Clic</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Tamaño Letra (px):</label>
      <input type="number" class="form-control form-control-sm" min="12" max="22" v-model.number="searchFontSize">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Grosor:</label>
      <select class="form-select form-select-sm" v-model="searchFontWeight">
        <option value="normal">Normal</option>
        <option value="600">Semibold</option>
      </select>
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSearchPureWhite" v-model="pureWhiteOnType">
    <label class="form-check-label small text-muted" for="switchSearchPureWhite">Fondo Blanco Puro Exclusivo al Escribir</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSearchEllipsis" v-model="searchUseEllipsis">
    <label class="form-check-label small text-muted" for="switchSearchEllipsis">Cortar Búsquedas con Puntos Suspendidos</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Color Puntero:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="searchCaretColor">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Color Placeholder:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="searchPlaceholderColor">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Estilo de Contorno Divisor:</label>
    <select class="select form-select form-select-sm" v-model="searchBorderStyle">
      <option value="solid">Sólido Sutil</option>
      <option value="none">Invisible Moderno (None)</option>
    </select>
  </div>
</div>
</template>