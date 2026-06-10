<script setup>
const striped = defineModel('striped')
const hover = defineModel('hover')
const bordered = defineModel('bordered')
const smallTable = defineModel('smallTable')
const paddingCelda = defineModel('paddingCelda')
const colorCabecera = defineModel('colorCabecera')
const textoCabecera = defineModel('textoCabecera')
const colorBorde = defineModel('colorBorde')
const captionSide = defineModel('captionSide')
const hideEmptyCells = defineModel('hideEmptyCells')
const tableLayoutFixed = defineModel('tableLayoutFixed')
const verticalAlign = defineModel('verticalAlign')
const preventCellWrap = defineModel('preventCellWrap')
const textEllipsis = defineModel('textEllipsis')
const stickyHeader = defineModel('stickyHeader')
const borderCollapseMode = defineModel('borderCollapseMode')
const borderSpacing = defineModel('borderSpacing')
const rowPointerCursor = defineModel('rowPointerCursor')
const tabularNumbers = defineModel('tabularNumbers')
const scrollPaddingTop = defineModel('scrollPaddingTop')
const outlineOffset = defineModel('outlineOffset')
const tableAccentColor = defineModel('tableAccentColor')
const innerRowShadow = defineModel('innerRowShadow')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Tabla</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="striped" id="swStriped">
      <label class="form-check-label fw-semibold text-muted" for="swStriped">Filas Alternas (Striped)</label>
    </div>
    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="hover" id="swHover">
      <label class="form-check-label fw-semibold text-muted" for="swHover">Efecto Hover</label>
    </div>
    <div class="form-check form-switch mb-2 small">
      <input class="form-check-input" type="checkbox" v-model="bordered" id="swBordered">
      <label class="form-check-label fw-semibold text-muted" for="swBordered">Bordes Visibles</label>
    </div>
    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="smallTable" id="swSmall">
      <label class="form-check-label fw-semibold text-muted" for="swSmall">Diseño Compacto (Small)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Padding Celda (Vertical): {{ paddingCelda }}px</label>
      <input type="range" v-model.number="paddingCelda" min="4" max="24" class="form-range">
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Colores personalizados</h6>
    <div class="row g-2">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Cabecera</label>
        <input type="color" v-model="colorCabecera" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Texto Cabecera</label>
        <input type="color" v-model="textoCabecera" class="form-control form-control-color w-100 p-1">
      </div>
      <div class="col-10">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Color de Bordes</label>
        <input type="color" v-model="colorBorde" class="form-control form-control-color w-100 p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Diseño Tabular Avanzado (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ubicación del Título (Caption):</label>
    <select class="form-select form-select-sm" v-model="captionSide">
      <option value="top">Arriba de la tabla</option>
      <option value="bottom">Abajo de la tabla</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchEmpty" v-model="hideEmptyCells">
    <label class="form-check-label small text-muted" for="switchEmpty">Ocultar Celdas Vacías</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchLayoutFixed" v-model="tableLayoutFixed">
    <label class="form-check-label small text-muted" for="switchLayoutFixed">Ancho de Columnas Estricto (Fixed)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Alineación Vertical en Celda:</label>
    <select class="form-select form-select-sm" v-model="verticalAlign">
      <option value="middle">Al Centro (Middle)</option>
      <option value="top">Arriba (Top)</option>
      <option value="bottom">Abajo (Bottom)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchNoWrap" v-model="preventCellWrap">
    <label class="form-check-label small text-muted" for="switchNoWrap">Evitar Saltos de Línea en Celdas</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchEllipsis" v-model="textEllipsis">
    <label class="form-check-label small text-muted" for="switchEllipsis">Agregar Puntos Suspendidos (...) al Desbordar</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSticky" v-model="stickyHeader">
    <label class="form-check-label small text-muted" for="switchSticky">Fijar Cabecera al Hacer Scroll</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Modo de Bordes de Celda:</label>
    <select class="form-select form-select-sm" v-model="borderCollapseMode">
      <option value="collapse">Colapsados (Unidos)</option>
      <option value="separate">Separados</option>
    </select>
  </div>
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación de Celdas (Borders px):</label>
    <input type="range" class="form-range" min="0" max="15" v-model.number="borderSpacing">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchCursorRow" v-model="rowPointerCursor">
    <label class="form-check-label small text-muted" for="switchCursorRow">Cursor tipo Mano (Pointer) en Filas</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTabularNums" v-model="tabularNumbers">
    <label class="form-check-label small text-muted" for="switchTabularNums">Alinear Números (Formato Contable)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ajuste de Margen de Scroll Superior (px):</label>
    <input type="number" class="form-control form-control-sm" min="0" max="100" v-model.number="scrollPaddingTop">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Distancia Indicador Enfoque (Offset px):</label>
    <input type="range" class="form-range" min="0" max="10" v-model.number="outlineOffset">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Checkbox Interno Nativo:</label>
    <input type="color" class="form-control form-control-color w-100" v-model="tableAccentColor">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchShadowRow" v-model="innerRowShadow">
    <label class="form-check-label small text-muted" for="switchShadowRow">Sombra Interna en Fila Seleccionada</label>
  </div>
</div>
</template>