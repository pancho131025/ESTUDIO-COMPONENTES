<script setup>
defineProps({
  timelineStyle: String, // 'left' o 'alternated'
  showIcons: Boolean,
  accentActivityColor: String,
  timelineLeft: Number,
  timelineLineWidth: Number,
  timelinePaddingLeft: Number,
  timelineCleanList: Boolean,
  timelineBgColor: String,
  timelineBorderSize: Number,
  timelineTranslateY: Number,
  timelineMarginBottom: Number,
  timelineFontWeight: String,
  timelineTextColor: String,
  timelineFadeIn: Boolean
})
</script>

<template>
  <div class="w-100 px-4">
    <div class="p-4 bg-white rounded-3 border shadow-sm mx-auto" style="max-width: 460px;">
      <h6 class="fw-bold mb-4 text-dark text-start"><i class="bi bi-clock-history text-primary me-2"></i>Historial del Sistema</h6>
      
      <div class="position-relative timeline-container px-2" :style="{ paddingLeft: timelinePaddingLeft + 'px', listStyle: timelineCleanList ? 'none' : 'disc' }">
        <div class="position-absolute bg-light timeline-line" 
             :style="{ 
               left: (timelineStyle === 'left' ? timelineLeft : 50) + (timelineStyle === 'left' ? 'px' : '%'), 
               width: timelineLineWidth + 'px',
               transform: timelineStyle === 'left' ? 'none' : 'translateX(-50%)' 
             }"></div>

        <div v-for="(act, idx) in [ {t: 'Compilación Exitosa', d: 'Se generó el código objeto desde jFlex.', h: '10:15 PM'}, {t: 'Ruta RIPv2 Actualizada', d: 'Métrica convergente en gateway SioSi.', h: '09:30 PM'} ]" :key="idx" 
          class="position-relative d-flex"
          :style="{ marginBottom: timelineMarginBottom + 'px', animation: timelineFadeIn ? 'fade-in 0.5s ease' : 'none' }"
          :class="timelineStyle === 'alternated' && idx % 2 !== 0 ? 'flex-row-reverse text-end' : 'text-start'"
        >
          <div 
            class="position-absolute rounded-circle d-flex align-items-center justify-content-center text-white shadow-sm transition-all"
            :style="{ 
              width: '24px', 
              height: '24px', 
              backgroundColor: timelineBgColor || accentActivityColor,
              left: (timelineStyle === 'left' ? (timelineLeft - 10) : 50) + (timelineStyle === 'left' ? 'px' : '%'),
              transform: (timelineStyle === 'left' ? 'none' : 'translateX(-50%)') + ` translateY(${timelineTranslateY}px)`,
              zIndex: 3,
              border: `${timelineBorderSize}px solid #ffffff`
            }"
          >
            <i v-if="showIcons" class="bi" :class="idx === 0 ? 'bi-check-circle-fill' : 'bi-router'" style="font-size: 0.65rem;"></i>
          </div>

          <div :style="{ width: timelineStyle === 'left' ? '100%' : '45%', paddingLeft: timelineStyle === 'left' ? '40px' : '0' }">
            <span class="text-muted d-block" :style="{ fontSize: '0.65rem', fontWeight: timelineFontWeight }">{{ act.h }}</span>
            <h6 class="mb-0 text-dark fw-bold small" style="font-size: 0.8rem;">{{ act.t }}</h6>
            <p class="text-xs mb-0 mt-0.5" :style="{ fontSize: '0.75rem', color: timelineTextColor }">{{ act.d }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.timeline-container {
  min-height: 120px;
}
.timeline-line {
  top: 0;
  bottom: 0;
  width: 2px;
  z-index: 1;
}
.transition-all {
  transition: all 0.2s ease;
}
</style>