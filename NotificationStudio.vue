<script setup>
defineProps({
  notiPlacement: String, // 'toast' o 'banner'
  notiTypeStyle: String, // 'info', 'warning', 'danger'
  dismissible: Boolean,
  glassmorphism: Boolean,
  toastVAlign: String,
  toastHAlign: String,
  toastZIndex: Number,
  toastMaxWidth: Number,
  toastBlur: Number,
  toastRadius: Number,
  toastBorderColor: String,
  toastOpacity: Number,
  toastGap: Number,
  toastPadding: Number,
  toastFontSize: Number,
  toastInteractiveCursor: Boolean
})
</script>

<template>
  <div class="w-100 px-5">
    <div  
      class="border shadow-sm text-start transition-all custom-toast-alert"
      :class="[
        notiPlacement === 'toast' ? 'mx-auto shadow' : 'w-100',
        glassmorphism ? 'bg-blur' : 'bg-white'
      ]"
      :style="{ 
        maxWidth: notiPlacement === 'toast' ? toastMaxWidth + 'px' : '100%',
        borderLeft: `5px solid ${toastBorderColor || (notiTypeStyle === 'danger' ? '#dc3545' : notiTypeStyle === 'warning' ? '#ffc107' : '#0d6efd')}`,
        backdropFilter: `blur(${toastBlur}px)`,
        borderRadius: toastRadius + 'px',
        opacity: toastOpacity,
        gap: toastGap + 'px',
        padding: toastPadding + 'px',
        fontSize: toastFontSize + 'px',
        cursor: toastInteractiveCursor ? 'pointer' : 'default',
        zIndex: toastZIndex
      }"
    >
      <div class="d-flex align-items-start gap-2.5">
        <span :class="notiTypeStyle === 'danger' ? 'text-danger' : notiTypeStyle === 'warning' ? 'text-warning' : 'text-primary'">
          <i class="bi fs-5" :class="notiTypeStyle === 'danger' ? 'bi-shield-slash' : notiTypeStyle === 'warning' ? 'bi-exclamation-triangle' : 'bi-bell-fill'"></i>
        </span>
        
        <div class="flex-grow-1">
          <h6 class="mb-0 text-dark fw-bold small" style="font-size: 0.82rem;">Alerta Crítica Automática</h6>
          <p class="text-muted text-xs mb-0 mt-0.5" style="font-size: 0.75rem;">Modo de hora pico extendido a ambos semáforos activos en la unidad.</p>
        </div>

        <button v-if="dismissible" class="btn-close" style="font-size: 0.65rem; padding: 0; margin-top: 2px;"></button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.3s ease;
}
.bg-blur {
  background: rgba(255, 255, 255, 0.75) !important;
  backdrop-filter: blur(8px);
}
</style>