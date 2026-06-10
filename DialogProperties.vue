<script setup>
const dialogType = defineModel('dialogType')
const dialogTitle = defineModel('dialogTitle')
const dialogOpened = defineModel('dialogOpened')
const borderRadiusDialog = defineModel('borderRadiusDialog')
const okBtnColor = defineModel('okBtnColor')
const dialogMaxWidth = defineModel('dialogMaxWidth')
const dialogPadding = defineModel('dialogPadding')
const dialogBorderRadius = defineModel('dialogBorderRadius')
const dialogDeepShadow = defineModel('dialogDeepShadow')
const dialogElasticPop = defineModel('dialogElasticPop')
const dialogCloseOpacity = defineModel('dialogCloseOpacity')
const dialogDiscardScale = defineModel('dialogDiscardScale')
const dialogBackdropBlur = defineModel('dialogBackdropBlur')
const dialogCenterText = defineModel('dialogCenterText')
const dialogLineHeight = defineModel('dialogLineHeight')
const dialogStatusTheme = defineModel('dialogStatusTheme')
const dialogButtonsGap = defineModel('dialogButtonsGap')
const dialogTitleSize = defineModel('dialogTitleSize')
const blockDialogBtnSelection = defineModel('blockDialogBtnSelection')
const dialogIsolateContext = defineModel('dialogIsolateContext')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Dialog</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="dialogOpened" id="swDiagOp">
      <label class="form-check-label fw-semibold text-primary" for="swDiagOp">🟢 Mostrar Diálogo</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Título del Diálogo</label>
      <input type="text" v-model="dialogTitle" class="form-control form-control-sm text-xs">
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Variante de Intención</label>
      <select v-model="dialogType" class="form-select form-select-sm">
        <option value="success">Éxito (Success)</option>
        <option value="warning">Advertencia (Warning)</option>
        <option value="danger">Peligro Crítico (Danger)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Radio de Borde: {{ borderRadiusDialog }}px</label>
      <input type="range" v-model.number="borderRadiusDialog" min="4" max="24" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color Botón de Acción</label>
      <input type="color" v-model="okBtnColor" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Cajas de Diálogo (Nuevos)</h6>
  
  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Ancho Máximo (px):</label>
      <input type="number" class="form-control form-control-sm" min="280" max="600" v-model.number="dialogMaxWidth">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Padding Interno (px):</label>
      <input type="number" class="form-control form-control-sm" min="12" max="40" v-model.number="dialogPadding">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Curvatura de Caja (Radio px):</label>
    <input type="range" class="form-range" min="0" max="32" v-model.number="dialogBorderRadius">
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchDialogShadow" v-model="dialogDeepShadow">
    <label class="form-check-label small text-muted" for="switchDialogShadow">Sombras Profundas Multimapa (Elevación)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchDialogPop" v-model="dialogElasticPop">
    <label class="form-check-label small text-muted" for="switchDialogPop">Efecto de Rebote Elástico (Pop)</label>
  </div>
  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Opacidad Cierre:</label>
      <input type="range" class="form-range" min="0" max="1" step="0.1" v-model.number="dialogCloseOpacity">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Escala Descarte:</label>
      <input type="range" class="form-range" min="0.7" max="1" step="0.05" v-model.number="dialogDiscardScale">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Desenfoque de Fondo (Backdrop Blur px):</label>
    <input type="range" class="form-range" min="0" max="20" v-model.number="dialogBackdropBlur">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchDialogCenter" v-model="dialogCenterText">
    <label class="form-check-label small text-muted" for="switchDialogCenter">Centrar Contenido de Alerta</label>
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Interlineado Explicativo (Line-Height):</label>
    <input type="range" class="form-range" min="1.2" max="1.8" step="0.1" v-model.number="dialogLineHeight">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Línea de Alerta Superior (Estado):</label>
    <select class="form-select form-select-sm" v-model="dialogStatusTheme">
      <option value="none">Sin Línea</option>
      <option value="#dc3545">Error / Peligro (Rojo)</option>
      <option value="#ffc107">Advertencia (Amarillo)</option>
      <option value="#198754">Éxito / Confirmación (Verde)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación de Botones (Gap px):</label>
    <input type="range" class="form-range" min="4" max="24" v-model.number="dialogButtonsGap">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Tamaño Título de Alerta (rem):</label>
    <input type="range" class="form-range" min="1.1" max="2" step="0.1" v-model.number="dialogTitleSize">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchDialogSelect" v-model="blockDialogBtnSelection">
    <label class="form-check-label small text-muted" for="switchDialogSelect">Bloquear Selección en Botones</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchDialogIsolate" v-model="dialogIsolateContext">
    <label class="form-check-label small text-muted" for="switchDialogIsolate">Garantizar Flote Supremo (Isolation)</label>
  </div>
</div>

</template>