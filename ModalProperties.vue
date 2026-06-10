<script setup>
const modalTitle = defineModel('modalTitle')
const modalOpened = defineModel('modalOpened')
const modalSizeWidth = defineModel('modalSizeWidth')
const showHeaderBorder = defineModel('showHeaderBorder')
const bgModalHeader = defineModel('bgModalHeader')
const modalZIndex = defineModel('modalZIndex')
const modalIndependentScroll = defineModel('modalIndependentScroll')
const blockBehindScroll = defineModel('blockBehindScroll')
const modalMaxHeight = defineModel('modalMaxHeight')
const modalPerfectCenter = defineModel('modalPerfectCenter')
const modalBackdropBg = defineModel('modalBackdropBg')
const modalBackdropOpacity = defineModel('modalBackdropOpacity')
const modalBackdropBlur = defineModel('modalBackdropBlur')
const modalSlideUpEntrance = defineModel('modalSlideUpEntrance')
const modalTransitionDuration = defineModel('modalTransitionDuration')
const modalWidthSize = defineModel('modalWidthSize')
const modalBorderRadius = defineModel('modalBorderRadius')
const modalBorderThickness = defineModel('modalBorderThickness')
const modalMassiveShadow = defineModel('modalMassiveShadow')
const modalCustomCloseCursor = defineModel('modalCustomCloseCursor')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Modal</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="modalOpened" id="swModOp">
      <label class="form-check-label fw-semibold text-success" for="swModOp">🟢 Desplegar Modal</label>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showHeaderBorder" id="swBorHead">
      <label class="form-check-label fw-semibold text-muted" for="swBorHead">Línea de División Superior</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Título del Modal</label>
      <input type="text" v-model="modalTitle" class="form-control form-control-sm text-xs">
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Ancho de Ventana: {{ modalSizeWidth }}px</label>
      <input type="range" v-model.number="modalSizeWidth" min="320" max="500" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Fondo del Header</label>
      <input type="color" v-model="bgModalHeader" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Ventanas Emergentes Supremanas (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Z-Index de Capa Suprema:</label>
    <input type="number" class="form-control form-control-sm" min="1000" max="9999" step="100" v-model.number="modalZIndex">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchModalScrollY" v-model="modalIndependentScroll">
    <label class="form-check-label small text-muted" for="switchModalScrollY">Scroll Vertical Exclusivo (Overflow-Y)</label>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchModalOverscroll" v-model="blockBehindScroll">
    <label class="form-check-label small text-muted" for="switchModalOverscroll">Bloquear Scroll de Página Trasera</label>
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Altura Máxima Restrictiva (vh):</label>
    <input type="range" class="form-range" min="50" max="95" v-model.number="modalMaxHeight">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchModalCenter" v-model="modalPerfectCenter">
    <label class="form-check-label small text-muted" for="switchModalCenter">Habilitar Centrado Perfecto en Pantalla</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Color de Capa Capucha:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="modalBackdropBg">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Opacidad:</label>
      <input type="range" class="form-range" min="0.1" max="0.9" step="0.1" v-model.number="modalBackdropOpacity">
    </div>
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Desenfoque de Fondo Trasero (Blur px):</label>
    <input type="range" class="form-range" min="0" max="25" v-model.number="modalBackdropBlur">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchModalSlide" v-model="modalSlideUpEntrance">
    <label class="form-check-label small text-muted" for="switchModalSlide">Animación de Entrada Elegante (Slide-Up)</label>
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Duración Desvanecimiento (seg):</label>
    <input type="range" class="form-range" min="0.1" max="0.8" step="0.05" v-model.number="modalTransitionDuration">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Variante de Ancho Contenedor:</label>
    <select class="form-select form-select-sm" v-model="modalWidthSize">
      <option value="400px">Pequeño (S - 400px)</option>
      <option value="600px">Medio (M - 600px)</option>
      <option value="850px">Grande (L - 850px)</option>
      <option value="95%">Ultra Ancho (XL - 95%)</option>
    </select>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Radio Esquinas:</label>
      <input type="range" class="form-range" min="0" max="24" v-model.number="modalBorderRadius">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Contorno (px):</label>
      <input type="number" class="form-control form-control-sm" min="0" max="4" v-model.number="modalBorderThickness">
    </div>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchModalMassShadow" v-model="modalMassiveShadow">
    <label class="form-check-label small text-muted" for="switchModalMassShadow">Activar Sombra Perimetral Masiva</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchModalCloseCursor" v-model="modalCustomCloseCursor">
    <label class="form-check-label small text-muted" for="switchModalCloseCursor">Cursor Distintivo en Botón de Salida</label>
  </div>
</div>
</template>