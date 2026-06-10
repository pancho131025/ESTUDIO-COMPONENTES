<script setup>
const notiPlacement = defineModel('notiPlacement')
const notiTypeStyle = defineModel('notiTypeStyle')
const dismissible = defineModel('dismissible')
const glassmorphism = defineModel('glassmorphism')
const toastVAlign = defineModel('toastVAlign')
const toastHAlign = defineModel('toastHAlign')
const toastZIndex = defineModel('toastZIndex')
const toastMaxWidth = defineModel('toastMaxWidth')
const toastBlur = defineModel('toastBlur')
const toastRadius = defineModel('toastRadius')
const toastBorderColor = defineModel('toastBorderColor')
const toastOpacity = defineModel('toastOpacity')
const toastGap = defineModel('toastGap')
const toastPadding = defineModel('toastPadding')
const toastFontSize = defineModel('toastFontSize')
const toastInteractiveCursor = defineModel('toastInteractiveCursor')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Notificación</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="dismissible" id="swNotDsm">
      <label class="form-check-label fw-semibold text-muted" for="swNotDsm">Botón de Cierre (X)</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="glassmorphism" id="swNotGla">
      <label class="form-check-label fw-semibold text-muted" for="swNotGla">Efecto Glassmorphism (Blur)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Formato del Bloque</label>
      <select v-model="notiPlacement" class="form-select form-select-sm">
        <option value="toast">Caja Flotante (Toast)</option>
        <option value="banner">Barra Horizontal (Banner)</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Variante de Alerta</label>
      <select v-model="notiTypeStyle" class="form-select form-select-sm">
        <option value="info">Información (Azul)</option>
        <option value="warning">Advertencia (Amarillo)</option>
        <option value="danger">Crítico (Rojo)</option>
      </select>
    </div>
  </div>

    <div class="mt-3 pt-3 border-top">
    <h6 class="small text-uppercase text-secondary fw-bold mb-3">#22. Notifications / Toasts</h6>
    
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Eje Vertical:</label>
        <select class="form-select form-select-sm" v-model="toastVAlign">
          <option value="top">Top (Superior)</option>
          <option value="bottom">Bottom (Inferior)</option>
        </select>
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Eje Horizontal:</label>
        <select class="form-select form-select-sm" v-model="toastHAlign">
          <option value="right">Right (Derecha)</option>
          <option value="left">Left (Izquierda)</option>
        </select>
      </div>
    </div>
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Z-Index Capa:</label>
        <input type="number" class="form-control form-control-sm" v-model.number="toastZIndex">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Ancho Max (px):</label>
        <input type="number" class="form-control form-control-sm" min="250" max="480" v-model.number="toastMaxWidth">
      </div>
    </div>

    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Desenfoque Blur (px):</label>
        <input type="number" class="form-control form-control-sm" v-model.number="toastBlur">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Radio Esquina (px):</label>
        <input type="number" class="form-control form-control-sm" v-model.number="toastRadius">
      </div>
    </div>
    <div class="mb-2 row g-2">
      <div class="col-7">
        <label class="form-label small text-muted mb-1">Color Barra Lateral:</label>
        <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="toastBorderColor">
      </div>
      <div class="col-5">
        <label class="form-label small text-muted mb-1">Opacidad:</label>
        <input type="number" class="form-control form-control-sm" min="0" max="1" step="0.1" v-model.number="toastOpacity">
      </div>
    </div>

    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Brecha (Gap px):</label>
        <input type="number" class="form-control form-control-sm" v-model.number="toastGap">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Padding Interno:</label>
        <input type="number" class="form-control form-control-sm" v-model.number="toastPadding">
      </div>
    </div>
    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Tamaño Fuente (px):</label>
      <input type="number" class="form-control form-control-sm" min="11" max="16" v-model.number="toastFontSize">
    </div>
    <div class="form-check form-switch mb-2">
      <input class="form-check-input" type="checkbox" id="tPointer" v-model="toastInteractiveCursor">
      <label class="form-check-label small text-muted" for="tPointer">Cursor pointer (Clic para descartar)</label>
    </div>
  </div>

</template>