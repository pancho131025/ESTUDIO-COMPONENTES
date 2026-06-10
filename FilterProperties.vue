<script setup>
const filterLayout = defineModel('filterLayout')
const showBadgeCount = defineModel('showBadgeCount')
const tagVariantStyle = defineModel('tagVariantStyle')
const borderColorFilter = defineModel('borderColorFilter')
const filterPanelLayoutWidth = defineModel('filterPanelLayoutWidth')
const filterControlsGap = defineModel('filterControlsGap')
const filterPadding = defineModel('filterPadding')
const allowAdvancedCollapse = defineModel('allowAdvancedCollapse')
const filterCollapseDuration = defineModel('filterCollapseDuration')
const filterBgColor = defineModel('filterBgColor')
const filterBorderRadius = defineModel('filterBorderRadius')
const filterBorderBottomThickness = defineModel('filterBorderBottomThickness')
const filterVerticalAlign = defineModel('filterVerticalAlign')
const filterFontSize = defineModel('filterFontSize')
const filterInsetShadowDepth = defineModel('filterInsetShadowDepth')
const filterFreezeOnLoading = defineModel('filterFreezeOnLoading')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Filtros</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showBadgeCount" id="swBdgCnt">
      <label class="form-check-label fw-semibold text-muted" for="swBdgCnt">Contador en Tags (Badge)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Disposición de Panel</label>
      <select v-model="filterLayout" class="form-select form-select-sm">
        <option value="sidebar">Barra Lateral (Vertical)</option>
        <option value="topbar">Barra Superior (Horizontal)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Variante de los Tags</label>
      <select v-model="tagVariantStyle" class="form-select form-select-sm">
        <option value="subtle">Sutil (Opaco + Borde)</option>
        <option value="filled">Relleno Sólido (Filled)</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color Borde Contenedor</label>
      <input type="color" v-model="borderColorFilter" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Panel de Filtros (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Estrategia de Ancho Panel:</label>
    <select class="form-select form-select-sm" v-model="filterPanelLayoutWidth">
      <option value="100%">Barra Superior Adaptativa (100%)</option>
      <option value="280px">Bloque Lateral Fijo (280px)</option>
    </select>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Separación (Gap px):</label>
      <input type="number" class="form-control form-control-sm" min="2" max="20" v-model.number="filterControlsGap">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Padding (px):</label>
      <input type="number" class="form-control form-control-sm" min="4" max="24" v-model.number="filterPadding">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFilterCollapse" v-model="allowAdvancedCollapse">
    <label class="form-check-label small text-muted" for="switchFilterCollapse">Colapso y Despliegue Avanzado Suave</label>
  </div>
  <div class="mb-2" v-if="allowAdvancedCollapse">
    <label class="form-label small text-muted mb-1">Duración Despliegue (seg):</label>
    <input type="range" class="form-range" min="0.1" max="0.8" step="0.05" v-model.number="filterCollapseDuration">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Fondo del Panel:</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="filterBgColor">
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Curvatura Bloque:</label>
      <input type="range" class="form-range" min="0" max="16" v-model.number="filterBorderRadius">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Divisor Inf (px):</label>
      <input type="number" class="form-control form-control-sm" min="0" max="6" v-model.number="filterBorderBottomThickness">
    </div>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Alineación Eje:</label>
      <select class="form-select form-select-sm" v-model="filterVerticalAlign">
        <option value="center">Center (Centrado)</option>
        <option value="flex-end">Flex-End (Abajo)</option>
      </select>
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Letra Letreros (px):</label>
      <input type="number" class="form-control form-control-sm" min="11" max="16" v-model.number="filterFontSize">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFilterInsetShadow" v-model="filterInsetShadowDepth">
    <label class="form-check-label small text-muted" for="switchFilterInsetShadow">Sombra Interna (Inset) de Profundidad</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFilterLoadingState" v-model="filterFreezeOnLoading">
    <label class="form-check-label small text-muted" for="switchFilterLoadingState">Simular Estado Inactivo / Carga (Bloqueo de Clicks)</label>
  </div>
</div>

</template>