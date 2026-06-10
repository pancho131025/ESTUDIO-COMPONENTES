<script setup>
defineProps({
  tipoGrafico: String,
  colorPrimario: String,
  mostrarRejilla: Boolean,
  grosorLinea: Number,
  animarCarga: Boolean,
  strokeDasharray: String,
  strokeDashoffset: Number,
  strokeWidth: Number,
  strokeLinecap: String,
  svgFillColor: String,
  transformOrigin: String,
  svgDropShadow: Boolean,
  transitionTiming: String,
  ignoreGridClicks: Boolean,
  nonScalingStroke: Boolean,
  chartObjectFit: String,
  colorInterpolation: String,
  shapeRendering: String,
  pixelatedExport: Boolean,
  chartMixBlendMode: String
})
</script>

<template>
  <div class="w-100 px-5" :style="{ pointerEvents: ignoreGridClicks ? 'none' : 'auto' }">
    <div class="p-4 bg-white rounded-3 border shadow-sm position-relative">
      <div  
        class="d-flex align-items-end justify-content-around pt-4 border-bottom border-start custom-chart-svg"
        :class="{ 'bg-grid-lines': mostrarRejilla, 'chart-animated': animarCarga }"
        :style="{ 
          height: '200px',
          objectFit: chartObjectFit,
          colorInterpolation: colorInterpolation,
          shapeRendering: shapeRendering,
          mixBlendMode: chartMixBlendMode
        }"
      >
        <div 
          v-for="(val, index) in [45, 85, 60, 100, 30, 75]" 
          :key="index"
          class="w-100 mx-2 text-center"
        >
          <div 
            class="chart-bar transition-all"
            :style="{ 
              height: val + '%', 
              backgroundColor: colorPrimario,
              border: `${strokeWidth}px ${strokeLinecap} ${colorPrimario}`,
              borderStyle: strokeDasharray !== 'none' ? 'dashed' : 'solid',
              fill: svgFillColor,
              transformOrigin: transformOrigin,
              filter: svgDropShadow ? 'drop-shadow(0 4px 6px rgba(0,0,0,0.3))' : 'none',
              transition: `all 0.5s ${transitionTiming}`,
              vectorEffect: nonScalingStroke ? 'non-scaling-stroke' : 'none',
              imageRendering: pixelatedExport ? 'pixelated' : 'auto'
            }"
          ></div>
          <span class="text-muted text-xs d-block mt-2" style="font-size: 0.7rem;">Eje {{ index + 1 }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
.bg-grid-lines {
  background-image: linear-gradient(rgba(0, 0, 0, 0.05) 1px, transparent 1px);
  background-size: 100% 25px;
}
</style>