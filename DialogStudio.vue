<script setup>
defineProps({
  dialogType: String,
  dialogTitle: String,
  dialogOpened: Boolean,
  borderRadiusDialog: Number,
  okBtnColor: String,
  dialogMaxWidth: Number,
  dialogPadding: Number,
  dialogBorderRadius: Number,
  dialogDeepShadow: Boolean,
  dialogElasticPop: Boolean,
  dialogCloseOpacity: Number,
  dialogDiscardScale: Number,
  dialogBackdropBlur: Number,
  dialogCenterText: Boolean,
  dialogLineHeight: Number,
  dialogStatusTheme: String,
  dialogButtonsGap: Number,
  dialogTitleSize: Number,
  blockDialogBtnSelection: Boolean,
  dialogIsolateContext: Boolean
})

const emit = defineEmits(['close'])
</script>

<template>
  <div class="w-100 px-5 text-center">
    <div v-if="!dialogOpened" class="p-4 bg-white rounded-3 border text-muted">
      <i class="bi bi-window-stack text-primary fs-3 d-block mb-2"></i>
      <p class="small mb-0">El diálogo está oculto. Actívalo desde el panel de propiedades para probarlo.</p>
    </div>

    <div v-else class="custom-dialog-box bg-white border mx-auto position-relative" 
         :style="{ 
           maxWidth: dialogMaxWidth + 'px', 
           padding: dialogPadding + 'px', 
           borderRadius: (dialogBorderRadius || borderRadiusDialog) + 'px',
           boxShadow: dialogDeepShadow ? '0 20px 25px -5px rgba(0,0,0,0.2)' : 'none',
           textAlign: dialogCenterText ? 'center' : 'left',
           lineHeight: dialogLineHeight,
           borderTop: dialogStatusTheme !== 'none' ? `5px solid ${dialogStatusTheme}` : '1px solid #dee2e6',
           isolation: dialogIsolateContext ? 'isolate' : 'auto'
         }"
         :class="{ 'elastic-pop': dialogElasticPop }">
      <div class="mb-3">
        <span class="p-3 rounded-circle d-inline-flex mb-3" :class="dialogType === 'danger' ? 'bg-danger bg-opacity-10 text-danger' : dialogType === 'warning' ? 'bg-warning bg-opacity-10 text-warning' : 'bg-success bg-opacity-10 text-success'">
          <i class="bi fs-3" :class="dialogType === 'danger' ? 'bi-exclamation-octagon' : dialogType === 'warning' ? 'bi-exclamation-triangle' : 'bi-check-circle'"></i>
        </span>
        <h5 class="fw-bold text-dark mb-1" :style="{ fontSize: dialogTitleSize + 'rem' }">{{ dialogTitle }}</h5>
        <p class="text-muted text-xs px-2 mb-0" style="font-size: 0.8rem;">¿Estás seguro de proceder con esta acción? Los cambios se aplicarán inmediatamente en el servidor.</p>
      </div>

      <div class="d-flex justify-content-center" :style="{ gap: dialogButtonsGap + 'px', userSelect: blockDialogBtnSelection ? 'none' : 'auto' }">
        <button class="btn btn-sm btn-light border text-xs px-3 py-1.5" @click="emit('close')">Cancelar</button>
        <button 
          class="btn btn-sm text-white text-xs px-3 py-1.5" 
          :style="{ backgroundColor: okBtnColor }"
          @click="emit('close')"
        >
          Confirmar
        </button>
      </div>
    </div>
  </div>
</template>