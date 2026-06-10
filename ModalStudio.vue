<script setup>
defineProps({
  modalTitle: String,
  modalOpened: Boolean,
  modalSizeWidth: Number,
  showHeaderBorder: Boolean,
  bgModalHeader: String,
  modalZIndex: Number,
  modalIndependentScroll: Boolean,
  blockBehindScroll: Boolean,
  modalMaxHeight: Number,
  modalPerfectCenter: Boolean,
  modalBackdropBg: String,
  modalBackdropOpacity: Number,
  modalBackdropBlur: Number,
  modalSlideUpEntrance: Boolean,
  modalTransitionDuration: Number,
  modalWidthSize: String,
  modalBorderRadius: Number,
  modalBorderThickness: Number,
  modalMassiveShadow: Boolean,
  modalCustomCloseCursor: Boolean
})

const emit = defineEmits(['close'])
</script>

<template>
  <div class="w-100 px-4 text-center">
    <div v-if="!modalOpened" class="p-4 bg-white rounded-3 border text-muted">
      <i class="bi bi-fullscreen text-secondary fs-3 d-block mb-2"></i>
      <p class="small mb-0">La ventana modal está cerrada. Actívala a la derecha para inspeccionarla.</p>
    </div>

    <div v-else class="custom-modal-container card mx-auto text-start overflow-hidden" 
         :style="{ 
           width: modalWidthSize || (modalSizeWidth + 'px'), 
           maxWidth: '100%',
           maxHeight: modalMaxHeight + 'vh',
           overflowY: modalIndependentScroll ? 'auto' : 'hidden',
           borderRadius: modalBorderRadius + 'px',
           border: `${modalBorderThickness}px solid rgba(0,0,0,0.1)`,
           boxShadow: modalMassiveShadow ? '0 25px 50px -12px rgba(0,0,0,0.4)' : 'none',
           transition: `opacity ${modalTransitionDuration}s ease`
         }"
         :class="{ 'slide-up': modalSlideUpEntrance }">
      <div 
        class="p-3 d-flex justify-content-between align-items-center" 
        :class="{ 'border-bottom': showHeaderBorder }"
        :style="{ backgroundColor: bgModalHeader }"
      >
        <h6 class="mb-0 fw-bold d-flex align-items-center text-dark">
          <i class="bi bi-folder-plus text-primary me-2"></i>{{ modalTitle }}
        </h6>
        <button class="btn-close" style="font-size: 0.75rem;" @click="emit('close')"></button>
      </div>

      <div class="p-3 bg-white">
        <p class="text-muted small mb-0">Este es el cuerpo interno del modal. Soporta inyección de grids complejos, imágenes o componentes anidados dentro del flujo de la interfaz.</p>
      </div>

      <div class="p-2 bg-light border-top d-flex justify-content-end gap-2">
        <button class="btn btn-xs btn-outline-secondary py-1 px-2 text-xs" @click="emit('close')">Cerrar</button>
        <button class="btn btn-xs btn-primary py-1 px-2 text-xs" @click="emit('close')">Guardar</button>
      </div>
    </div>
  </div>
</template>