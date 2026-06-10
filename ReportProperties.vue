<script setup>
const showReportHeader = defineModel('showReportHeader')
const gridMetricsColumns = defineModel('gridMetricsColumns')
const reportTheme = defineModel('reportTheme')
const reportAvoidPageBreak = defineModel('reportAvoidPageBreak')
const reportFontFamily = defineModel('reportFontFamily')
const reportBorderBottom = defineModel('reportBorderBottom')
const reportLineHeight = defineModel('reportLineHeight')
const reportPrintMargin = defineModel('reportPrintMargin')
const reportPaddingBlock = defineModel('reportPaddingBlock')
const reportUseResetCounter = defineModel('reportUseResetCounter')
const reportColumnCount = defineModel('reportColumnCount')
const reportColumnGap = defineModel('reportColumnGap')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Report</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showReportHeader" id="swRepHea">
      <label class="form-check-label fw-semibold text-muted" for="swRepHea">Mostrar Encabezado Formal</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Columnas Resumen: {{ gridMetricsColumns }}</label>
      <select v-model.number="gridMetricsColumns" class="form-select form-select-sm">
        <option :value="3">3 Columnas Distribuidas</option>
        <option :value="1">1 Columna (Lista)</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Estilo del Tema</label>
      <select v-model="reportTheme" class="form-select form-select-sm">
        <option value="corporate">Corporativo (Bloques Sólidos)</option>
        <option value="minimal">Minimalista (Líneas Discretas)</option>
      </select>
    </div>
  </div>

    <div class="mt-3 pt-3 border-top">
    <h6 class="small text-uppercase text-secondary fw-bold mb-3">#24. Reports & Analytics</h6>
    
    <div class="form-check form-switch mb-2">
      <input class="form-check-input" type="checkbox" id="repBreak" v-model="reportAvoidPageBreak">
      <label class="form-check-label small text-muted" for="repBreak">Evitar cortes en mitad de gráficos (PDF)</label>
    </div>
    <div class="mb-2 row g-2">
      <div class="col-7">
        <label class="form-label small text-muted mb-1">Tipografía Reporte:</label>
        <select class="form-select form-select-sm" v-model="reportFontFamily">
          <option value="Georgia, serif">Georgia (Formal)</option>
          <option value="'Courier New', monospace">Courier (Datos)</option>
          <option value="Arial, sans-serif">Arial</option>
        </select>
      </div>
      <div class="col-5">
        <label class="form-label small text-muted mb-1">Línea Divisoria:</label>
        <input type="number" class="form-control form-control-sm" min="1" max="6" v-model.number="reportBorderBottom">
      </div>
    </div>

    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Interlineado:</label>
        <input type="number" class="form-control form-control-sm" min="1.2" max="2.2" step="0.1" v-model.number="reportLineHeight">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Margen Carta (px):</label>
        <input type="number" class="form-control form-control-sm" min="10" max="60" v-model.number="reportPrintMargin">
      </div>
    </div>
    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Padding Bloque Resumen (px):</label>
      <input type="range" class="form-range" min="8" max="40" v-model.number="reportPaddingBlock">
    </div>

    <div class="form-check form-switch mb-2">
      <input class="form-check-input" type="checkbox" id="repReset" v-model="reportUseResetCounter">
      <label class="form-check-label small text-muted" for="repReset">Autonumeración Dinámica ("Sección X")</label>
    </div>
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Columnas Prensa:</label>
        <input type="number" class="form-control form-control-sm" min="1" max="3" v-model.number="reportColumnCount">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Separación (Gap px):</label>
        <input type="number" class="form-control form-control-sm" min="8" max="40" v-model.number="reportColumnGap">
      </div>
    </div>
  </div>
</template>