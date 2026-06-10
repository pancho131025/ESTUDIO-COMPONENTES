<script setup>
const separador = defineModel('separador')
const fontSizeBread = defineModel('fontSizeBread')
const uppercaseTabs = defineModel('uppercaseTabs')
const customColorActive = defineModel('customColorActive')
const separatorContent = defineModel('separatorContent')
const underlineOnHover = defineModel('underlineOnHover')
const disableCurrentPageClicks = defineModel('disableCurrentPageClicks')
const breadcrumbGap = defineModel('breadcrumbGap')
const breadcrumbFontSize = defineModel('breadcrumbFontSize')
const enableColorDepth = defineModel('enableColorDepth')
const linkPadding = defineModel('linkPadding')
const breadTextTransform = defineModel('breadTextTransform')
const maxRouteWidth = defineModel('maxRouteWidth')
const useEllipsisTruncate = defineModel('useEllipsisTruncate')
const iconVerticalAlign = defineModel('iconVerticalAlign')
const breadTransitionDuration = defineModel('breadTransitionDuration')
const currentPageWeight = defineModel('currentPageWeight')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Breadcrumb</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="uppercaseTabs" id="swUpperB">
      <label class="form-check-label fw-semibold text-muted" for="swUpperB">Texto en Mayúsculas</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Estilo del Separador</label>
      <select v-model="separador" class="form-select form-select-sm">
        <option value="slash">Diagonal ( / )</option>
        <option value="chevron">Flecha ( › )</option>
        <option value="dot">Punto ( · )</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Tamaño de Fuente: {{ fontSizeBread }}px</label>
      <input type="range" v-model.number="fontSizeBread" min="12" max="18" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color de la Página Activa</label>
      <input type="color" v-model="customColorActive" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Estilos de Ruta (Nuevos)</h6>
  
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separador (::after content):</label>
    <select class="form-select form-select-sm" v-model="separatorContent">
      <option value="'/'">Barra oblicua ( / )</option>
      <option value="'>'">Mayor que ( > )</option>
      <option value="'→'">Flecha ( → )</option>
      <option value="'•'">Punto ( • )</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBreadUnderline" v-model="underlineOnHover">
    <label class="form-check-label small text-muted" for="switchBreadUnderline">Subrayado solo en Hover</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBreadPointer" v-model="disableCurrentPageClicks">
    <label class="form-check-label small text-muted" for="switchBreadPointer">Desactivar Clicks en Página Actual</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado entre Rutas (Gap px):</label>
    <input type="range" class="form-range" min="2" max="16" v-model.number="breadcrumbGap">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Tamaño de Fuente (px):</label>
    <input type="number" class="form-control form-control-sm" min="11" max="18" v-model.number="breadcrumbFontSize">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBreadColorDepth" v-model="enableColorDepth">
    <label class="form-check-label small text-muted" for="switchBreadColorDepth">Gama de Atenuación Profunda de Color</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Padding de Enlaces (Cómodo Móvil px):</label>
    <input type="range" class="form-range" min="2" max="12" v-model.number="linkPadding">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Capitalización Automática:</label>
    <select class="form-select form-select-sm" v-model="breadTextTransform">
      <option value="none">Original</option>
      <option value="capitalize">Capitalizado</option>
      <option value="uppercase">MAYÚSCULAS</option>
      <option value="lowercase">minúsculas</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ancho Máximo de Ruta en Móvil (px):</label>
    <input type="number" class="form-control form-control-sm" min="50" max="300" v-model.number="maxRouteWidth">
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBreadEllipsis" v-model="useEllipsisTruncate">
    <label class="form-check-label small text-muted" for="switchBreadEllipsis">Truncar con Puntos Suspendidos (...)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Alineación Vertical de Íconos:</label>
    <select class="form-select form-select-sm" v-model="iconVerticalAlign">
      <option value="middle">Middle (Centro)</option>
      <option value="text-bottom">Text-Bottom</option>
      <option value="baseline">Baseline</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Velocidad Transición Color (seg):</label>
    <input type="range" class="form-range" min="0.1" max="0.8" step="0.1" v-model.number="breadTransitionDuration">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Grosor de Página Actual:</label>
    <select class="form-select form-select-sm" v-model="currentPageWeight">
      <option value="bold">Bold (700)</option>
      <option value="600">Semibold (600)</option>
      <option value="normal">Normal (400)</option>
    </select>
  </div>
</div>

</template>