<script setup>
defineProps({
  autoPlay: Boolean,
  intervaloCambio: Number,
  mostrarIndicadores: Boolean,
  estiloFlechas: String,
  scrollSnapMandatory: Boolean,
  carouselSmoothScroll: Boolean,
  carouselAspectRatio: String,
  carouselObjectFit: String,
  blockCarouselSelect: Boolean,
  touchActionPanX: Boolean,
  inactiveGrayscale: Number,
  inactiveSlideScale: Number,
  inactiveSlideOpacity: Number,
  carouselOuterShadow: Boolean,
  blockClicksOnMoving: Boolean,
  hideNativeScrollbars: Boolean,
  carouselIsolateLayers: Boolean,
  preserve3DContext: Boolean,
  pauseAutoplayOnHover: Boolean
})
</script>

<template>
  <div class="w-100 px-5 custom-carousel-wrapper" 
       :style="{ 
         aspectRatio: carouselAspectRatio, 
         boxShadow: carouselOuterShadow ? '0 10px 30px rgba(0,0,0,0.2)' : 'none',
         scrollbarWidth: hideNativeScrollbars ? 'none' : 'auto',
         transformStyle: preserve3DContext ? 'preserve-3d' : 'flat'
       }">
    <div 
      id="studioCarousel" 
      class="carousel slide shadow rounded-3 overflow-hidden carousel-track-viewport" 
      :class="{ 'carousel-dark': estiloFlechas === 'flecha' }"
      :data-bs-ride="autoPlay ? 'carousel' : 'false'"
      :data-bs-interval="intervaloCambio"
      style="max-width: 500px; margin: 0 auto;"
      :style="{ scrollSnapType: scrollSnapMandatory ? 'x mandatory' : 'none', scrollBehavior: carouselSmoothScroll ? 'smooth' : 'auto', touchAction: touchActionPanX ? 'pan-x' : 'auto', userSelect: blockCarouselSelect ? 'none' : 'auto' }"
    >
      <div v-if="mostrarIndicadores" class="carousel-indicators">
        <button type="button" data-bs-target="#studioCarousel" data-bs-slide-to="0" class="active" aria-current="true"></button>
        <button type="button" data-bs-target="#studioCarousel" data-bs-slide-to="1"></button>
      </div>

      <div class="carousel-inner">
        <div class="carousel-item active carousel-slide-item" :style="{ objectFit: carouselObjectFit, isolation: carouselIsolateLayers ? 'isolate' : 'auto', pointerEvents: blockClicksOnMoving ? 'none' : 'auto' }">
          <div class="d-flex flex-column align-items-center justify-content-center text-white p-5 text-center" 
               style="height: 250px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"
               :style="{ opacity: 1 }">
            <h4 class="fw-bold">Slide Número Uno</h4>
            <p class="small opacity-75">Layout totalmente responsivo.</p>
          </div>
        </div>
        <div class="carousel-item carousel-slide-item" :style="{ opacity: inactiveSlideOpacity, filter: `grayscale(${inactiveGrayscale}%)`, transform: `scale(${inactiveSlideScale})` }">
          <div class="d-flex flex-column align-items-center justify-content-center text-white p-5 text-center" 
               style="height: 250px; background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);">
            <h4 class="fw-bold text-dark">Slide Número Dos</h4>
            <p class="small text-dark opacity-75">Muta y cambia según tus preferencias.</p>
          </div>
        </div>
      </div>

      <button class="carousel-control-prev" type="button" data-bs-target="#studioCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true" :style="{ filter: `drop-shadow(0px 2px 4px ${controlColor})` }"></span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#studioCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true" :style="{ filter: `drop-shadow(0px 2px 4px ${controlColor})` }"></span>
      </button>
    </div>
  </div>
</template>