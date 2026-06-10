<script setup>
const sizePagi = defineModel('sizePagi')
const pagiAlignment = defineModel('pagiAlignment')
const borderRadiusPagi = defineModel('borderRadiusPagi')
const bgActivePagi = defineModel('bgActivePagi')
const textActivePagi = defineModel('textActivePagi')
const blockTextHighlight = defineModel('blockTextHighlight')
const forcePerfectSquare = defineModel('forcePerfectSquare')
const pagMinSize = defineModel('pagMinSize')
const paginationGap = defineModel('paginationGap')
const lockDisabledButtons = defineModel('lockDisabledButtons')
const pagBorderRadius = defineModel('pagBorderRadius')
const pagActiveWeight = defineModel('pagActiveWeight')
const useInnerShadowOnActive = defineModel('useInnerShadowOnActive')
const pagHoverScale = defineModel('pagHoverScale')
const cleanAccessOutline = defineModel('cleanAccessOutline')
const pagMarginTop = defineModel('pagMarginTop')
const alternateEdgeBg = defineModel('alternateEdgeBg')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Paginación</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Tamaño</label>
      <select v-model="sizePagi" class="form-select form-select-sm">
        <option value="normal">Normal (Por defecto)</option>
        <option value="sm">Pequeño (Small)</option>
        <option value="lg">Grande (Large)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Alineación</label>
      <select v-model="pagiAlignment" class="form-select form-select-sm">
        <option value="start">Izquierda</option>
        <option value="center">Centrado</option>
        <option value="end">Derecha</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Radio de Borde Extremos: {{ borderRadiusPagi }}px</label>
      <input type="range" v-model.number="borderRadiusPagi" min="0" max="16" class="form-range">
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Botón Activo</h6>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Activo</label>
        <input type="color" v-model="bgActivePagi" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Texto Activo</label>
        <input type="color" v-model="textActivePagi" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Ergonomía de Botones (Nuevos)</h6>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPagSelect" v-model="blockTextHighlight">
    <label class="form-check-label small text-muted" for="switchPagSelect">Bloquear Selección en Doble Clic</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPagSquare" v-model="forcePerfectSquare">
    <label class="form-check-label small text-muted" for="switchPagSquare">Forzar Botón Perfecto (Aspect-Ratio 1)</label>
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Tamaño Mínimo Ergonómico (px):</label>
    <input type="number" class="form-control form-control-sm" min="32" max="52" v-model.number="pagMinSize">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación entre Páginas (Gap px):</label>
    <input type="range" class="form-range" min="0" max="16" v-model.number="paginationGap">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPagPointerDisabled" v-model="lockDisabledButtons">
    <label class="form-check-label small text-muted" for="switchPagPointerDisabled">Ignorar Eventos en Botones Deshabilitados</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Curvatura de Botón (Radio px):</label>
    <input type="range" class="form-range" min="0" max="30" v-model.number="pagBorderRadius">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Grosor de Fuente de Página Activa:</label>
    <select class="form-select form-select-sm" v-model="pagActiveWeight">
      <option value="bold">Bold (700)</option>
      <option value="600">Semibold (600)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPagActiveShadow" v-model="useInnerShadowOnActive">
    <label class="form-check-label small text-muted" for="switchPagActiveShadow">Sombra Interna (Inset) al Presionar</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Micro-Escalado en Hover (scale):</label>
    <input type="range" class="form-range" min="1" max="1.15" step="0.02" v-model.number="pagHoverScale">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPagOutline" v-model="cleanAccessOutline">
    <label class="form-check-label small text-muted" for="switchPagOutline">Anillo de Enfoque Claro (Accesibilidad)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Margen de Aislamiento Superior (px):</label>
    <input type="number" class="form-control form-control-sm" min="0" max="60" v-model.number="pagMarginTop">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPagAlternateBg" v-model="alternateEdgeBg">
    <label class="form-check-label small text-muted" for="switchPagAlternateBg">Fondo Alternado para Botones Extremos</label>
  </div>
</div>

</template>