<script setup>
// Declaramos las propiedades que el App.vue le va a inyectar
defineProps({
  titulo: String,
  contenido: String,
  textoBoton: String,
  borderRadius: Number,
  padding: Number,
  shadowStyle: String,
  bgCard: String,
  textCardColor: String,
  bgBtn: String,
  textBtnColor: String,
  // Props adicionales para estilos avanzados
  backdropBlur: Number,
  hoverScale: Boolean,
  borderLeftWidth: Number,
  borderLeftColor: String,
  aspectRatio: String,
  boxReflect: Boolean,
  letterSpacing: Number,
  backgroundBlendMode: String,
  textTransform: String,
  lineHeight: Number,
  outlineWidth: Number,
  transitionDuration: Number,
  maskGradient: Boolean,
  clipPathStyle: String,
  wordBreakAll: Boolean
})
</script>

<template>
  <div class="custom-card mx-auto" 
       :style="{
         backgroundColor: bgCard,
         color: textCardColor,
         borderRadius: borderRadius + 'px',
         padding: padding + 'px',
         backdropFilter: `blur(${backdropBlur}px)`,
         borderLeft: `${borderLeftWidth}px solid ${borderLeftColor}`,
         aspectRatio: aspectRatio,
         webkitBoxReflect: boxReflect ? 'below 4px linear-gradient(transparent, rgba(0,0,0,0.15))' : 'none',
         backgroundBlendMode: backgroundBlendMode,
         clipPath: clipPathStyle !== 'none' ? clipPathStyle : 'none',
         wordBreak: wordBreakAll ? 'break-all' : 'normal',
         outline: outlineWidth > 0 ? `${outlineWidth}px solid rgba(13,110,253,0.5)` : 'none',
         transition: `all ${transitionDuration}s ease`,
         webkitMaskImage: maskGradient ? 'linear-gradient(to bottom, black 80%, transparent)' : 'none'
       }"
       :class="[shadowStyle, { 'card-hover-effect': hoverScale }]"
       style="width: 100%; max-width: 330px;">
       
    <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400" class="img-fluid rounded mb-3" alt="Product">
    
    <div class="p-0">
      <h5 class="fw-bold mb-2 m-0" 
          :style="{ 
            color: textCardColor, 
            letterSpacing: letterSpacing + 'px', 
            textTransform: textTransform 
          }">{{ titulo }}</h5>
      <p class="small mb-3" :style="{ color: textCardColor === '#212529' ? '#6c757d' : textCardColor, lineHeight: lineHeight }">
        {{ contenido }}
      </p>
      <button class="btn w-100 custom-card-btn" :style="{ backgroundColor: bgBtn, borderColor: bgBtn, color: textBtnColor }">
        {{ textoBoton }}
      </button>
    </div>
  </div>
</template>

<style scoped>
/* Estilos base obligatorios para evitar conflictos */
.custom-card {
  border: 1px solid rgba(0,0,0,.125);
  box-sizing: border-box;
}
.card-hover-effect:hover {
  transform: scale(1.02);
}
.custom-card-btn {
  font-weight: 600;
  border-radius: 6px;
  padding: 8px 16px;
}
</style>