<script setup>
const timelineStyle = defineModel('timelineStyle')
const showIcons = defineModel('showIcons')
const accentActivityColor = defineModel('accentActivityColor')
const timelineLeft = defineModel('timelineLeft')
const timelineLineWidth = defineModel('timelineLineWidth')
const timelinePaddingLeft = defineModel('timelinePaddingLeft')
const timelineCleanList = defineModel('timelineCleanList')
const timelineBgColor = defineModel('timelineBgColor')
const timelineBorderSize = defineModel('timelineBorderSize')
const timelineTranslateY = defineModel('timelineTranslateY')
const timelineMarginBottom = defineModel('timelineMarginBottom')
const timelineFontWeight = defineModel('timelineFontWeight')
const timelineTextColor = defineModel('timelineTextColor')
const timelineFadeIn = defineModel('timelineFadeIn')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Activity</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showIcons" id="swActIco">
      <label class="form-check-label fw-semibold text-muted" for="swActIco">Mostrar Iconos en Nodos</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Disposición de Nodos</label>
      <select v-model="timelineStyle" class="form-select form-select-sm">
        <option value="left">Alineado a la Izquierda</option>
        <option value="alternated">Alternado (Centro)</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color del Nodo</label>
      <input type="color" v-model="accentActivityColor" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

    <div class="mt-3 pt-3 border-top">
    <h6 class="small text-uppercase text-secondary fw-bold mb-3">#21. Activity Timelines</h6>
    
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Posición Left Línea (px):</label>
        <input type="number" class="form-control form-control-sm" v-model.number="timelineLeft">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Ancho Línea (px):</label>
        <input type="number" class="form-control form-control-sm" v-model.number="timelineLineWidth">
      </div>
    </div>
    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Padding-Left Contenedor (px):</label>
      <input type="range" class="form-range" min="16" max="60" v-model.number="timelinePaddingLeft">
    </div>
    <div class="form-check form-switch mb-2">
      <input class="form-check-input" type="checkbox" id="tlListStyle" v-model="timelineCleanList">
      <label class="form-check-label small text-muted" for="tlListStyle">Remover viñetas (list-style: none)</label>
    </div>

    <div class="mb-2 row g-2">
      <div class="col-7">
        <label class="form-label small text-muted mb-1">Color Hito (Status):</label>
        <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="timelineBgColor">
      </div>
      <div class="col-5">
        <label class="form-label small text-muted mb-1">Borde Hito (px):</label>
        <input type="number" class="form-control form-control-sm" min="1" max="8" v-model.number="timelineBorderSize">
      </div>
    </div>
    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Ajuste Vertical Hito (translateY px):</label>
      <input type="range" class="form-range" min="-15" max="15" v-model.number="timelineTranslateY">
    </div>

    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Separación Bloques (margin-bottom px):</label>
      <input type="number" class="form-control form-control-sm" min="12" max="40" v-model.number="timelineMarginBottom">
    </div>
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Grosor Fecha:</label>
        <select class="form-select form-select-sm" v-model="timelineFontWeight">
          <option value="bold">Bold (Negrita)</option>
          <option value="normal">Normal</option>
        </select>
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Color Bitácora:</label>
        <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="timelineTextColor">
      </div>
    </div>
    <div class="form-check form-switch mb-2">
      <input class="form-check-input" type="checkbox" id="tlFade" v-model="timelineFadeIn">
      <label class="form-check-label small text-muted" for="tlFade">Habilitar Animación fade-in secuencial</label>
    </div>
  </div>

</template>