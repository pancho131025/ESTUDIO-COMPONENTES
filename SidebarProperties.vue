<script setup>
const sidebarWidth = defineModel('sidebarWidth')
const bgSidebarCustom = defineModel('bgSidebarCustom')
const textSidebarCustom = defineModel('textSidebarCustom')
const compactMode = defineModel('compactMode')
const sidebarTransitionSpeed = defineModel('sidebarTransitionSpeed')
const independentYScroll = defineModel('independentYScroll')
const useThinScrollbar = defineModel('useThinScrollbar')
const sideBorderRightWidth = defineModel('sideBorderRightWidth')
const sideBorderRightColor = defineModel('sideBorderRightColor')
const sideOverlapShadow = defineModel('sideOverlapShadow')
const sidebarBlocksGap = defineModel('sidebarBlocksGap')
const lockLabelWrapping = defineModel('lockLabelWrapping')
const useClipTextTruncate = defineModel('useClipTextTruncate')
const hideOffCanvasMobile = defineModel('hideOffCanvasMobile')
const sideWillChangeWidth = defineModel('sideWillChangeWidth')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Sidebar</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="compactMode" id="swCompactS">
      <label class="form-check-label fw-semibold text-muted" for="swCompactS">Modo Compacto (Iconos Solo)</label>
    </div>

    <div class="mb-3" v-if="!compactMode">
      <label class="form-label text-muted small fw-bold">Ancho del Sidebar: {{ sidebarWidth }}px</label>
      <input type="range" v-model.number="sidebarWidth" min="160" max="260" class="form-range">
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Colores del Menú</h6>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Menú</label>
        <input type="color" v-model="bgSidebarCustom" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Color Texto</label>
        <input type="color" v-model="textSidebarCustom" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Física Lateral Extendida (Nuevos)</h6>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Ancho Fijo (px):</label>
      <input type="number" class="form-control form-control-sm" min="60" max="320" v-model.number="sidebarWidth">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Velocidad Cierre:</label>
      <input type="range" class="form-range" min="0.1" max="0.8" step="0.05" v-model.number="sidebarTransitionSpeed">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideScroll" v-model="independentYScroll">
    <label class="form-check-label small text-muted" for="switchSideScroll">Scroll Vertical Autónomo (Overflow-Y)</label>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideThinBar" v-model="useThinScrollbar">
    <label class="form-check-label small text-muted" for="switchSideThinBar">Barra de Scroll Ultra Delgada (Thin)</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Línea de Separación Derecha:</label>
      <input type="number" class="form-control form-control-sm" min="0" max="8" v-model.number="sideBorderRightWidth">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Color:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="sideBorderRightColor">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideShadow" v-model="sideOverlapShadow">
    <label class="form-check-label small text-muted" for="switchSideShadow">Sombra Lateral Derecha de Superposición</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Distancia entre Bloques / Enlaces (px):</label>
    <input type="range" class="form-range" min="2" max="24" v-model.number="sidebarBlocksGap">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideNoWrap" v-model="lockLabelWrapping">
    <label class="form-check-label small text-muted" for="switchSideNoWrap">Bloquear Salto de Etiquetas (Nowrap)</label>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideClip" v-model="useClipTextTruncate">
    <label class="form-check-label small text-muted" for="switchSideClip">Recorte de Texto Estricto al Colapsar</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideMobileHide" v-model="hideOffCanvasMobile">
    <label class="form-check-label small text-muted" for="switchSideMobileHide">Esconder por completo en Móvil (TranslateX)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSideGPU" v-model="sideWillChangeWidth">
    <label class="form-check-label small text-muted" for="switchSideGPU">Aceleración por Hardware GPU (Will-Change)</label>
  </div>
</div>
</template>