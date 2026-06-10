<script setup>
defineProps({
  showReportHeader: Boolean,
  gridMetricsColumns: Number,
  reportTheme: String, // 'corporate' o 'minimal'
  reportAvoidPageBreak: Boolean,
  reportFontFamily: String,
  reportBorderBottom: Number,
  reportLineHeight: Number,
  reportPrintMargin: Number,
  reportPaddingBlock: Number,
  reportUseResetCounter: Boolean,
  reportColumnCount: Number,
  reportColumnGap: Number
})
</script>

<template>
  <div class="w-100 px-4" :style="{ breakInside: reportAvoidPageBreak ? 'avoid' : 'auto' }">
    <div class="p-4 rounded-3 border bg-white shadow-sm mx-auto text-start custom-analytics-sheet" 
         :style="{ 
           maxWidth: '580px', 
           fontFamily: reportFontFamily, 
           lineHeight: reportLineHeight, 
           margin: reportPrintMargin + 'px' 
         }">
      
      <div v-if="showReportHeader" class="pb-3 mb-3 d-flex justify-content-between align-items-center report-header-title" :style="{ borderBottom: reportBorderBottom + 'px solid #212529' }">
        <div>
          <h5 class="fw-bold text-dark h6 mb-0 text-uppercase">Reporte de Auditoría de Sistemas</h5>
          <span class="text-muted text-xs" style="font-size: 0.72rem;">Tecnológico Nacional de México — Redes Avanzadas</span>
        </div>
        <i class="bi bi-file-earmark-bar-graph text-muted fs-4"></i>
      </div>

      <p class="text-muted text-xs mb-3" style="font-size: 0.78rem;">
        Este documento detalla de forma automatizada las métricas de carga e interacción registradas en el servidor local. Todos los datos están consolidados según la base estructural actual.
      </p>

      <div class="row g-2 mb-3 report-multi-column-body" :style="{ columnCount: reportColumnCount, columnGap: reportColumnGap + 'px' }">
        <div v-for="n in 3" :key="n" :class="'col-' + (12 / gridMetricsColumns)">
          <div class="p-2.5 rounded text-start report-summary-block" :style="{ paddingBlock: reportPaddingBlock + 'px' }" :class="reportTheme === 'corporate' ? 'bg-light border-start border-primary border-3' : 'bg-transparent border border-dashed'">
            <span class="text-muted text-uppercase d-block" style="font-size: 0.62rem; font-weight: 700;">Métrica 0{{ n }}</span>
            <span class="fw-bold text-dark h5 mb-0" style="font-size: 1.15rem;">{{ n === 1 ? '151k' : n === 2 ? '99.8%' : 'RIPv2' }}</span>
          </div>
        </div>
      </div>

      <div class="d-flex justify-content-between align-items-center pt-2 border-top mt-4" style="font-size: 0.68rem;">
        <span class="text-muted">Generación: Sistema Automatizado Studio</span>
        <span class="text-dark fw-bold">CONFIDENCIAL</span>
      </div>

    </div>
  </div>
</template>

<style scoped>
.border-dashed {
  border: 1px dashed #ced4da;
}
</style>