<script setup>
const autoPlay = defineModel('autoPlay')
const intervaloCambio = defineModel('intervaloCambio')
const mostrarIndicadores = defineModel('mostrarIndicadores')
const estiloFlechas = defineModel('estiloFlechas')

const scrollSnapMandatory = defineModel('scrollSnapMandatory')
const carouselSmoothScroll = defineModel('carouselSmoothScroll')
const carouselAspectRatio = defineModel('carouselAspectRatio')
const carouselObjectFit = defineModel('carouselObjectFit')
const blockCarouselSelect = defineModel('blockCarouselSelect')
const touchActionPanX = defineModel('touchActionPanX')
const inactiveGrayscale = defineModel('inactiveGrayscale')
const inactiveSlideScale = defineModel('inactiveSlideScale')
const inactiveSlideOpacity = defineModel('inactiveSlideOpacity')
const carouselOuterShadow = defineModel('carouselOuterShadow')
const blockClicksOnMoving = defineModel('blockClicksOnMoving')
const hideNativeScrollbars = defineModel('hideNativeScrollbars')
const carouselIsolateLayers = defineModel('carouselIsolateLayers')
const preserve3DContext = defineModel('preserve3DContext')
const pauseAutoplayOnHover = defineModel('pauseAutoplayOnHover')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Carousel</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="mostrarIndicadores" id="swInd">
      <label class="form-check-label fw-semibold text-muted" for="swInd">Mostrar Puntos Guía</label>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="autoPlay" id="swAutoP">
      <label class="form-check-label fw-semibold text-muted" for="swAutoP">Reproducción Automática</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Estilo de Flechas</label>
      <select v-model="estiloFlechas" class="form-select form-select-sm">
        <option value="circulo">Circular Moderno</option>
        <option value="flecha">Flecha Minimalista</option>
      </select>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Física y Deslizamiento (Nuevos)</h6>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchScrollSnap" v-model="scrollSnapMandatory">
    <label class="form-check-label small text-muted" for="switchScrollSnap">Anclaje Magnético Fluido (Snap)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSmoothScroll" v-model="carouselSmoothScroll">
    <label class="form-check-label small text-muted" for="switchSmoothScroll">Desplazamiento Suave Automatizado</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Proporción de Imagen (Aspect Ratio):</label>
    <select class="form-select form-select-sm" v-model="carouselAspectRatio">
      <option value="16/9">Panorámico (16:9)</option>
      <option value="21/9">Ultra-Wide (21:9)</option>
      <option value="4/3">Estándar (4:3)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ajuste de Relleno de Imagen:</label>
    <select class="form-select form-select-sm" v-model="carouselObjectFit">
      <option value="cover">Recortar Inteligente (Cover)</option>
      <option value="contain">Ajustar Completa (Contain)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBlockDragSelect" v-model="blockCarouselSelect">
    <label class="form-check-label small text-muted" for="switchBlockDragSelect">Prevenir Selección Azulada al Arrastrar</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTouchPanX" v-model="touchActionPanX">
    <label class="form-check-label small text-muted" for="switchTouchPanX">Optimizar Gestos Móviles Horizontales</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Filtro de Escala de Grises Inactivos (%):</label>
    <input type="range" class="form-range" min="0" max="100" v-model.number="inactiveGrayscale">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Escala de Diapositiva Secundaria:</label>
    <input type="range" class="form-range" min="0.7" max="1" step="0.05" v-model.number="inactiveSlideScale">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Opacidad de Diapositivas Secundarias:</label>
    <input type="range" class="form-range" min="0.3" max="1" step="0.1" v-model.number="inactiveSlideOpacity">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCarouselShadow" v-model="carouselOuterShadow">
    <label class="form-check-label small text-muted" for="switchCarouselShadow">Sombra de Destacado Perimetral</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBlockMoveClick" v-model="blockClicksOnMoving">
    <label class="form-check-label small text-muted" for="switchBlockMoveClick">Deshabilitar Clicks en Movimiento</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchHideNativeScroll" v-model="hideNativeScrollbars">
    <label class="form-check-label small text-muted" for="switchHideNativeScroll">Ocultar Barras de Scroll Nativas</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCarouselIsolate" v-model="carouselIsolateLayers">
    <label class="form-check-label small text-muted" for="switchCarouselIsolate">Aislar Capas (Prevenir Títulos Encimados)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCarousel3D" v-model="preserve3DContext">
    <label class="form-check-label small text-muted" for="switchCarousel3D">Habilitar Contexto Tridimensional (3D Cube)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPauseOnHover" v-model="pauseAutoplayOnHover">
    <label class="form-check-label small text-muted" for="switchPauseOnHover">Pausar Autoplay al Pasar el Mouse</label>
  </div>
</div>
</template>