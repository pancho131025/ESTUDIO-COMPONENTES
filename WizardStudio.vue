<script setup>
import { ref } from 'vue'

defineProps({
  wizardStyle: String, // 'numeric' o 'dots'
  accentWizardColor: String,
  allowBackStep: Boolean,
  useNativeCssCounters: Boolean,
  progressBarBehindNodes: Boolean,
  wizardActiveNodeBg: String,
  wizardPendingNodeBg: String,
  wizardProgressTransitionSpeed: Number,
  boldActiveLabelOnly: Boolean,
  wizardNodeBorderStyle: String,
  pulseActiveNode: Boolean,
  lockFutureStepsInteraction: Boolean,
  wizardStepsGap: Number,
  futureStepsOpacity: Number
})

const pasoActual = ref(1)
</script>

<template>
  <div class="w-100 px-4">
    <div class="p-4 bg-white rounded-3 border shadow-sm mx-auto" style="max-width: 520px;">
      
      <div class="d-flex justify-content-between align-items-center mb-4 position-relative px-2 custom-wizard-stepper" :style="{ gap: wizardStepsGap + 'px' }">
        <div class="position-absolute start-0 end-0 top-50 translate-y-50 bg-light wizard-progress-bar-back" :style="{ height: '3px', zIndex: progressBarBehindNodes ? 1 : 3 }">
          <div class="h-100 transition-all" :style="{ backgroundColor: accentWizardColor, width: pasoActual === 1 ? '0%' : pasoActual === 2 ? '50%' : '100%', transitionDuration: wizardProgressTransitionSpeed + 's' }"></div>
        </div>

        <div v-for="step in 3" :key="step" class="position-relative wizard-step-node" 
             :class="{ 'active': pasoActual === step, 'pending': pasoActual < step }" 
             :style="{ zIndex: 5, opacity: pasoActual < step ? futureStepsOpacity : 1 }">
          <button 
            class="btn rounded-circle d-flex align-items-center justify-content-center p-0 transition-all shadow-sm" 
            :class="{ 'wizard-pulse': pulseActiveNode && pasoActual === step }"
            :style="[
              pasoActual >= step ? { backgroundColor: wizardActiveNodeBg || accentWizardColor, color: '#ffffff' } : { backgroundColor: wizardPendingNodeBg || '#f8f9fa', color: '#6c757d' },
              { width: '32px', height: '32px', borderStyle: wizardNodeBorderStyle, pointerEvents: (pasoActual < step && lockFutureStepsInteraction) ? 'none' : 'auto' }
            ]"
            @click="step <= pasoActual || allowBackStep ? pasoActual = step : null"
          >
            <i v-if="pasoActual > step" class="bi bi-check-lg text-xs"></i>
            <span v-else-if="wizardStyle === 'numeric'" class="fw-bold small" style="font-size: 0.8rem;">{{ step }}</span>
            <span v-else class="bi bi-circle-fill" style="font-size: 0.45rem;"></span>
          </button>
        </div>
      </div>

      <div class="p-3 bg-light rounded border min-vh-25 mb-3 text-start">
        <div v-if="pasoActual === 1">
          <h6 class="fw-bold text-dark small mb-1">Paso 1: Origen del Envío</h6>
          <p class="text-muted text-xs mb-0">Selecciona el código postal y estado desde donde saldrá la mercancía de SioSi Envíos.</p>
        </div>
        <div v-else-if="pasoActual === 2">
          <h6 class="fw-bold text-dark small mb-1">Paso 2: Datos de Cubitaje</h6>
          <p class="text-muted text-xs mb-0">Ingresa las dimensiones físicas del paquete, peso estimado en KG y empaque protector requerido.</p>
        </div>
        <div v-else-if="pasoActual === 3">
          <h6 class="fw-bold text-dark small mb-1">Paso 3: Confirmación y Pago</h6>
          <p class="text-muted text-xs mb-0">Revisa la cotización generada por las paqueterías autorizadas antes de imprimir la guía.</p>
        </div>
      </div>

      <div class="d-flex justify-content-between mt-3">
        <button class="btn btn-sm btn-light border text-xs" :disabled="pasoActual === 1 || !allowBackStep" @click="pasoActual--">
          <i class="bi bi-arrow-left me-1"></i>Atrás
        </button>
        <button class="btn btn-sm text-white text-xs" :style="{ backgroundColor: accentWizardColor }" @click="pasoActual < 3 ? pasoActual++ : pasoActual = 1">
          {{ pasoActual === 3 ? 'Finalizar' : 'Siguiente' }}<i class="bi bi-arrow-right ms-1"></i>
        </button>
      </div>

    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.3s ease;
}
.min-vh-25 {
  min-height: 80px;
}
</style>