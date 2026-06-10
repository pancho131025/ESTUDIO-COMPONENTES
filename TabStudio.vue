<script setup>
import { ref } from 'vue'

defineProps({
  tabVariant: String,
  alignTabs: String,
  activeTabColor: String,
  borderRadiusTabs: Number,
  borderBottomColor: String,
  elevateTabOnHover: Boolean,
  distributeEqually: Boolean,
  tabGap: Number,
  lockHorizontalTabs: Boolean,
  tabTextDecoration: String,
  smoothTabScroll: Boolean,
  innerTopGlow: Boolean,
  paddingBlock: Number,
  activeFontWeight: String,
  tabLetterSpacing: Number,
  disabledTabOpacity: Number,
  tabPanelTransition: Number,
  tabMinimalistMode: Boolean,
  tabMaterialDesignCaps: Boolean
})

const pestañaSeleccionada = ref(1)
</script>

<template>
  <div class="w-100 px-5">
    <ul 
      class="nav mb-3 custom-tab-nav"
      :class="[
        tabVariant === 'pills' ? 'nav-pills' : 'nav-tabs',
        alignTabs === 'center' ? 'justify-content-center' : alignTabs === 'end' ? 'justify-content-end' : ''
      ]"
      :style="{ 
        borderBottom: tabMinimalistMode ? 'none' : '2px solid ' + borderBottomColor,
        gap: tabGap + 'px',
        flexWrap: lockHorizontalTabs ? 'nowrap' : 'wrap'
      }"
    >
      <li v-for="i in 3" :key="i" class="nav-item">
        <button 
          class="nav-link border-0 px-4 py-2 text-xs fw-semibold transition-all"
          :class="{ 
            'active text-white shadow-sm': pestañaSeleccionada === i, 
            'text-secondary bg-transparent': pestañaSeleccionada !== i,
            'tab-elevate': elevateTabOnHover 
          }"
          :style="pestañaSeleccionada === i ? { 
            backgroundColor: activeTabColor, 
            borderRadius: borderRadiusTabs + 'px',
            fontWeight: activeFontWeight,
            paddingBlock: paddingBlock + 'px',
            textDecoration: tabTextDecoration,
            boxShadow: innerTopGlow ? 'inset 0 3px 0 rgba(255,255,255,0.3)' : ''
          } : { 
            borderRadius: borderRadiusTabs + 'px',
            opacity: disabledTabOpacity,
            paddingBlock: paddingBlock + 'px'
          }"
          @click="pestañaSeleccionada = i"
        >
          <i class="bi me-2" :class="i === 1 ? 'bi-info-circle' : i === 2 ? 'bi-gear' : 'bi-shield-check'"></i>Tab 0{{ i }}
        </button>
      </li>
    </ul>

    <div class="p-4 bg-white rounded-3 border shadow-sm" :style="{ transition: 'opacity ' + tabPanelTransition + 's' }">
      <div v-if="pestañaSeleccionada === 1">
        <h6 class="fw-bold text-dark mb-2">Información General</h6>
        <p class="text-muted mb-0 small">Estás visualizando el primer bloque de contenido del tab. La variante visual reacciona a tus inputs a la derecha.</p>
      </div>
      <div v-else-if="pestañaSeleccionada === 2">
        <h6 class="fw-bold text-dark mb-2">Configuración del Sistema</h6>
        <p class="text-muted mb-0 small">Este es el panel número dos. El radio de borde y los colores se heredan del panel inspector en tiempo real.</p>
      </div>
      <div v-else-if="pestañaSeleccionada === 3">
        <h6 class="fw-bold text-dark mb-2">Seguridad y Permisos</h6>
        <p class="text-muted mb-0 small">Tercera sección estructurada. Todo el renderizado y transiciones se computan dinámicamente.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}
</style>