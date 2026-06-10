<script setup>
defineProps({
  kpiColumnas: Number,
  bgKpis: String,
  textKpis: String,
  shadowKpis: String,
  accentColor: String,
  // Props adicionales para estilos avanzados
  gridGap: Number,
  gridAutoRows: Number,
  containerQueries: Boolean,
  placeItems: String,
  bgFixed: Boolean,
  preventOverscroll: Boolean,
  scrollbarGutterStable: Boolean,
  columnRuleWidth: Number,
  columnRuleColor: String,
  perspective3D: Number,
  optimizeGPU: Boolean,
  maxLayoutWidth: Number,
  isolateContext: Boolean,
  blockUserSelect: Boolean,
  touchPanX: Boolean,
  lazyRenderContent: Boolean
})
</script>

<template>
  <div class="w-100 px-4 custom-dashboard"
       :style="{
         display: 'grid',
         gap: gridGap + 'px',
         gridAutoRows: gridAutoRows + 'px',
         containerType: containerQueries ? 'inline-size' : 'normal',
         placeItems: placeItems,
         backgroundAttachment: bgFixed ? 'fixed' : 'scroll',
         overscrollBehavior: preventOverscroll ? 'contain' : 'auto',
         scrollbarGutter: scrollbarGutterStable ? 'stable' : 'auto',
         columnRule: `${columnRuleWidth}px solid ${columnRuleColor}`,
         perspective: perspective3D + 'px',
         maxWidth: maxLayoutWidth + 'px',
         isolation: isolateContext ? 'isolate' : 'auto',
         userSelect: blockUserSelect ? 'none' : 'auto',
         touchAction: touchPanX ? 'pan-x' : 'auto',
         contentVisibility: lazyRenderContent ? 'auto' : 'visible'
       }">
    <div class="row g-3 mb-4" style="grid-column: 1 / -1;">
      <div 
        v-for="i in 4" 
        :key="i" 
        :class="'col-12 col-md-' + (12 / kpiColumnas)"
      >
        <div 
          class="p-3 rounded-3" 
          :class="shadowKpis"
          :style="{ 
            backgroundColor: bgKpis, 
            color: textKpis, 
            borderLeft: '4px solid ' + accentColor,
            willChange: optimizeGPU ? 'transform, opacity' : 'auto'
          }"
        >
          <div class="d-flex justify-content-between align-items-center">
            <div>
              <p class="text-muted small text-uppercase mb-1 fw-bold">Métrica 0{{ i }}</p>
              <h4 class="mb-0 fw-bold">{{ i * 124 + 50 }}</h4>
            </div>
            <i class="bi fs-2" :class="i % 2 === 0 ? 'bi-graph-up-arrow text-success' : 'bi-activity text-primary'"></i>
          </div>
        </div>
      </div>
    </div>

    <div class="bg-white p-3 rounded-3 border text-center text-muted shadow-sm" style="grid-column: 1 / -1;">
      <p class="small fw-semibold mb-0"><i class="bi bi-window-sidebar me-1 text-secondary"></i> Área Principal del Tablero</p>
    </div>
  </div>
</template>