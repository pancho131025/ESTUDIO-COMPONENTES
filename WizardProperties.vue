<script setup>
const wizardStyle = defineModel('wizardStyle')
const accentWizardColor = defineModel('accentWizardColor')
const allowBackStep = defineModel('allowBackStep')

const useNativeCssCounters = defineModel('useNativeCssCounters')
const progressBarBehindNodes = defineModel('progressBarBehindNodes')
const wizardActiveNodeBg = defineModel('wizardActiveNodeBg')
const wizardPendingNodeBg = defineModel('wizardPendingNodeBg')
const wizardProgressTransitionSpeed = defineModel('wizardProgressTransitionSpeed')
const boldActiveLabelOnly = defineModel('boldActiveLabelOnly')
const wizardNodeBorderStyle = defineModel('wizardNodeBorderStyle')
const pulseActiveNode = defineModel('pulseActiveNode')
const lockFutureStepsInteraction = defineModel('lockFutureStepsInteraction')
const wizardStepsGap = defineModel('wizardStepsGap')
const futureStepsOpacity = defineModel('futureStepsOpacity')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Wizard</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="allowBackStep" id="swBackW">
      <label class="form-check-label fw-semibold text-muted" for="swBackW">Permitir Click en Pasos Previos</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Estilo del Indicador</label>
      <select v-model="wizardStyle" class="form-select form-select-sm">
        <option value="numeric">Numérico (1, 2, 3)</option>
        <option value="dots">Puntos Discretos (Dots)</option>
      </select>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color de Paso Activo</label>
      <input type="color" v-model="accentWizardColor" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Asistentes de Pasos (Nuevos)</h6>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchWizardCounters" v-model="useNativeCssCounters">
    <label class="form-check-label small text-muted" for="switchWizardCounters">Usar Contadores Automáticos Nativos CSS</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchWizardBackLine" v-model="progressBarBehindNodes">
    <label class="form-check-label small text-muted" for="switchWizardBackLine">Colocar Barra de Progreso por Detrás (Relative/Z-Index)</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Color Nodo Activo:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="wizardActiveNodeBg">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Color Pendiente:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="wizardPendingNodeBg">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Velocidad de Llenado de Barra (seg):</label>
    <input type="range" class="form-range" min="0.1" max="1" step="0.1" v-model.number="wizardProgressTransitionSpeed">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchWizardBoldActive" v-model="boldActiveLabelOnly">
    <label class="form-check-label small text-muted" for="switchWizardBoldActive">Negrita Exclusiva en la Etiqueta Activa</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Estilo de Contorno de Nodos:</label>
    <select class="form-select form-select-sm" v-model="wizardNodeBorderStyle">
      <option value="solid">Simple Sólido</option>
      <option value="double">Doble Línea Distintiva</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchWizardPulse" v-model="pulseActiveNode">
    <label class="form-check-label small text-muted" for="switchWizardPulse">Efecto de Pulso/Escala en Círculo Activo</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchWizardBlockFuture" v-model="lockFutureStepsInteraction">
    <label class="form-check-label small text-muted" for="switchWizardBlockFuture">Bloquear Saltos a Pasos Futuros (Validación)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación de Bloques de Pasos (Gap px):</label>
    <input type="range" class="form-range" min="8" max="32" v-model.number="wizardStepsGap">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Atenuación de Pasos No Disponibles (Opacity):</label>
    <input type="range" class="form-range" min="0.2" max="0.8" step="0.1" v-model.number="futureStepsOpacity">
  </div>
</div>

</template>