<script setup>
const listSpacing = defineModel('listSpacing')
const showDivider = defineModel('showDivider')
const hoverEffectList = defineModel('hoverEffectList')
const listItemRadius = defineModel('listItemRadius')
const removeNativeListBullets = defineModel('removeNativeListBullets')
const listRowMarginBottom = defineModel('listRowMarginBottom')
const listRowBorderBottomThickness = defineModel('listRowBorderBottomThickness')
const enableRowHoverShift = defineModel('enableRowHoverShift')
const listRowHoverShiftDistance = defineModel('listRowHoverShiftDistance')
const listRowHoverBg = defineModel('listRowHoverBg')
const listRowPadding = defineModel('listRowPadding')
const rowInteractiveCursor = defineModel('rowInteractiveCursor')
const listDistributeEdges = defineModel('listDistributeEdges')
const listRowBorderRadius = defineModel('listRowBorderRadius')
const listRowCardShadow = defineModel('listRowCardShadow')
const listWillChangeTransform = defineModel('listWillChangeTransform')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos de Lista</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="showDivider" id="swDiviL">
      <label class="form-check-label fw-semibold text-muted" for="swDiviL">Línea Divisora entre Ítems</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="hoverEffectList" id="swHovEff">
      <label class="form-check-label fw-semibold text-muted" for="swHovEff">Efecto Hover (Resaltado)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Espaciado de Items (Gap): {{ listSpacing }}px</label>
      <input type="range" v-model.number="listSpacing" min="0" max="20" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Radio de Borde Ítems: {{ listItemRadius }}px</label>
      <input type="range" v-model.number="listItemRadius" min="0" max="12" class="form-range">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Diseño de Filas de Lista (Nuevos)</h6>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchListCleanStyle" v-model="removeNativeListBullets">
    <label class="form-check-label small text-muted" for="switchListCleanStyle">Eliminar Viñetas / Puntos Nativos</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Separación Filas (px):</label>
      <input type="number" class="form-control form-control-sm" min="0" max="20" v-model.number="listRowMarginBottom">
    </div>
    <div class="col-6">
      <label class="form-label small text-muted mb-1">Línea Divisoria (px):</label>
      <input type="number" class="form-control form-control-sm" min="0" max="4" v-model.number="listRowBorderBottomThickness">
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchListHoverShift" v-model="enableRowHoverShift">
    <label class="form-check-label small text-muted" for="switchListHoverShift">Iluminación y Micro-desplazamiento en Hover</label>
  </div>
  <div class="mb-2" v-if="enableRowHoverShift">
    <label class="form-label small text-muted mb-1">Desplazamiento Lateral (px):</label>
    <input type="range" class="form-range" min="1" max="15" v-model.number="listRowHoverShiftDistance">
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Fondo en Hover:</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="listRowHoverBg">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Padding Interno de Fila (px):</label>
    <input type="range" class="form-range" min="4" max="24" v-model.number="listRowPadding">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchListCursor" v-model="rowInteractiveCursor">
    <label class="form-check-label small text-muted" for="switchListCursor">Cursor de Mano Interactiva (Pointer)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchListJustify" v-model="listDistributeEdges">
    <label class="form-check-label small text-muted" for="switchListJustify">Datos a la Izquierda y Acciones a la Derecha</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Esquinas de Fila (px):</label>
      <input type="range" class="form-range" min="0" max="16" v-model.number="listRowBorderRadius">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Estilo Sombra:</label>
      <select class="form-select form-select-sm" v-model="listRowCardShadow">
        <option value="none">Plano Divisorio</option>
        <option value="0 2px 5px rgba(0,0,0,0.05)">Sombra Sutil Fila</option>
      </select>
    </div>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchListGPU" v-model="listWillChangeTransform">
    <label class="form-check-label small text-muted" for="switchListGPU">Aceleración GPU por Hardware (will-change)</label>
  </div>
</div>

</template>