<script setup>
const bgNavbar = defineModel('bgNavbar')
const textNavbarColor = defineModel('textNavbarColor')
const navbarSticky = defineModel('navbarSticky')
const brandBold = defineModel('brandBold')
const navSpacing = defineModel('navSpacing')
const navbarPosition = defineModel('navbarPosition')
const navbarBlur = defineModel('navbarBlur')
const navbarZIndex = defineModel('navbarZIndex')
const navbarHeight = defineModel('navbarHeight')
const navbarJustify = defineModel('navbarJustify')
const navbarBorderBottomWidth = defineModel('navbarBorderBottomWidth')
const navbarBorderColor = defineModel('navbarBorderColor')
const navbarFloatingShadow = defineModel('navbarFloatingShadow')
const allowScrollShrink = defineModel('allowScrollShrink')
const navbarPaddingInline = defineModel('navbarPaddingInline')
const collapseOnSmallScreens = defineModel('collapseOnSmallScreens')
const navbarGradientActive = defineModel('navbarGradientActive')
const navbarMaxWidth = defineModel('navbarMaxWidth')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Navbar</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="navbarSticky" id="swStickyN">
      <label class="form-check-label fw-semibold text-muted" for="swStickyN">Fijar al Desplazar (Sticky)</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="brandBold" id="swBoldN">
      <label class="form-check-label fw-semibold text-muted" for="swBoldN">Logotipo en Negrita (Bold)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Separación de Links: {{ navSpacing }}px</label>
      <input type="range" v-model.number="navSpacing" min="4" max="20" class="form-range">
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Colores de la barra</h6>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Navbar</label>
        <input type="color" v-model="bgNavbar" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Color del Texto</label>
        <input type="color" v-model="textNavbarColor" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Posicionamiento y Layout (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Estrategia de Posición:</label>
    <select class="form-select form-select-sm" v-model="navbarPosition">
      <option value="static">Estática Estándar (Static)</option>
      <option value="fixed">Fijada en Tope (Fixed)</option>
      <option value="sticky">Pegajosa al Scroll (Sticky)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Efecto Esmerilado Fondo (Blur px):</label>
    <input type="range" class="form-range" min="0" max="25" v-model.number="navbarBlur">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Prioridad de Capa (Z-Index):</label>
    <input type="number" class="form-control form-control-sm" min="10" max="2000" step="10" v-model.number="navbarZIndex">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Altura Estricta de Barra (px):</label>
    <input type="number" class="form-control form-control-sm" min="45" max="90" v-model.number="navbarHeight">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Distribución de Enlaces:</label>
    <select class="form-select form-select-sm" v-model="navbarJustify">
      <option value="space-between">Extremos (Space-Between)</option>
      <option value="space-around">Dispersos (Space-Around)</option>
      <option value="center">Todo Al Centro</option>
    </select>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Línea Divisoria Inferior:</label>
      <input type="number" class="form-control form-control-sm" min="0" max="8" v-model.number="navbarBorderBottomWidth">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Color:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="navbarBorderColor">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchNavShadow" v-model="navbarFloatingShadow">
    <label class="form-check-label small text-muted" for="switchNavShadow">Sombra Flotante de Profundidad</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchNavShrink" v-model="allowScrollShrink">
    <label class="form-check-label small text-muted" for="switchNavShrink">Animación de Encogimiento Sutil</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Márgenes Laterales Internos (px):</label>
    <input type="range" class="form-range" min="8" max="48" v-model.number="navbarPaddingInline">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchNavWrap" v-model="collapseOnSmallScreens">
    <label class="form-check-label small text-muted" for="switchNavWrap">Permitir Flex-Wrap (Colapso Móvil)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchNavGrad" v-model="navbarGradientActive">
    <label class="form-check-label small text-muted" for="switchNavGrad">Fondo Moderno en Degradado</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ancho Contenedor Máximo (px):</label>
    <input type="number" class="form-control form-control-sm" min="1000" max="1800" step="50" v-model.number="navbarMaxWidth">
  </div>
</div>
</template>