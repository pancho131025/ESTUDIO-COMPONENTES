<script setup>
defineProps({
  radiusAcc: Number,
  colorActiveBg: String,
  colorActiveText: String,
  colorBgHeader: String,
  fontSizeAcc: Number,
  transitionHeightOnly: Boolean,
  accordionMaxHeight: Number,
  focusOutlineWidth: Number,
  focusOutlineColor: String,
  arrowRotation: Number,
  roundOuterEdges: Boolean,
  accordionMarginBottom: Number,
  scrollMarginTop: Number,
  paddingInline: Number,
  headerGradientActive: Boolean,
  shadowOnlyWhenOpen: Boolean,
  hideOverflowOnAnimate: Boolean,
  expandedFontSize: Number,
  accordionCursor: String,
  accordionBorderStyle: String,
  customListIcon: Boolean
})
</script>

<template>
  <div class="w-100 px-5" :style="{ '--acc-radius': radiusAcc + 'px' }">
    <div class="accordion custom-accordion" id="studioAccordionExample">
      
      <div v-for="i in 2" :key="i" 
           class="accordion-item overflow-hidden" 
           :style="{ 
             marginBottom: accordionMarginBottom + 'px',
             borderStyle: accordionBorderStyle,
             scrollMarginTop: scrollMarginTop + 'px'
           }">
        <h2 class="accordion-header">
          <button 
            class="accordion-button py-3" 
            :class="{ 'collapsed': i !== 1 }"
            type="button" 
            data-bs-toggle="collapse" 
            :data-bs-target="'#collapseAcc-' + i" 
            :style="{ 
              fontSize: fontSizeAcc + 'px',
              '--active-bg': colorActiveBg,
              '--active-text': colorActiveText,
              '--normal-bg': colorBgHeader,
              paddingInline: paddingInline + 'px',
              cursor: accordionCursor,
              background: (i === 1 && headerGradientActive) ? 'linear-gradient(to right, ' + colorActiveBg + ', white)' : '',
              outline: focusOutlineWidth + 'px solid ' + focusOutlineColor
            }"
          >
            Sección Desplegable #{{ i }}
          </button>
        </h2>
        <div 
          :id="'collapseAcc-' + i" 
          class="accordion-collapse collapse" 
          :class="{ 'show': i === 1 }"
          data-bs-parent="#studioAccordionExample"
          :style="{ 
            maxHeight: accordionMaxHeight + 'px',
            transitionProperty: transitionHeightOnly ? 'max-height' : 'all',
            overflow: hideOverflowOnAnimate ? 'hidden' : 'visible'
          }"
        >
          <div class="accordion-body bg-white text-secondary" 
               :style="{ fontSize: expandedFontSize + 'rem' }">
            <i v-if="customListIcon" class="bi bi-arrow-right-short me-1"></i>
            Este es el cuerpo interno del acordeón compuesto. Toda la tipografía y radios responden de inmediato a tus ajustes.
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
.accordion-item {
  border-radius: var(--acc-radius) !important;
}
.accordion-button:not(.collapsed) {
  background-color: var(--active-bg) !important;
  color: var(--active-text) !important;
}
.accordion-button.collapsed {
  background-color: var(--normal-bg) !important;
}
</style>