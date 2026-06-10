<script setup>
const tabVariant = defineModel('tabVariant')
const alignTabs = defineModel('alignTabs')
const activeTabColor = defineModel('activeTabColor')
const borderRadiusTabs = defineModel('borderRadiusTabs')
const borderBottomColor = defineModel('borderBottomColor')
const elevateTabOnHover = defineModel('elevateTabOnHover')
const distributeEqually = defineModel('distributeEqually')
const tabGap = defineModel('tabGap')
const lockHorizontalTabs = defineModel('lockHorizontalTabs')
const tabTextDecoration = defineModel('tabTextDecoration')
const smoothTabScroll = defineModel('smoothTabScroll')
const innerTopGlow = defineModel('innerTopGlow')
const paddingBlock = defineModel('paddingBlock')
const activeFontWeight = defineModel('activeFontWeight')
const tabLetterSpacing = defineModel('tabLetterSpacing')
const disabledTabOpacity = defineModel('disabledTabOpacity')
const tabPanelTransition = defineModel('tabPanelTransition')
const tabMinimalistMode = defineModel('tabMinimalistMode')
const tabMaterialDesignCaps = defineModel('tabMaterialDesignCaps')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Pestañas</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Variante de Diseño</label>
      <select v-model="tabVariant" class="form-select form-select-sm">
        <option value="pills">Pills (Botones Flotantes)</option>
        <option value="tabs">Tabs (Línea Clásica)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Alineación Horizontal</label>
      <select v-model="alignTabs" class="form-select form-select-sm">
        <option value="start">Izquierda (Default)</option>
        <option value="center">Centrado</option>
        <option value="end">Derecha</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Radio de Borde (Tabs): {{ borderRadiusTabs }}px</label>
      <input type="range" v-model.number="borderRadiusTabs" min="0" max="20" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color del Tab Activo</label>
      <input type="color" v-model="activeTabColor" class="form-control form-control-color w-100 p-1">
    </div>
  </div>
  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Estilos de Navegación Pestañas (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Línea Conectora Base:</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="borderBottomColor">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchElevateTab" v-model="elevateTabOnHover">
    <label class="form-check-label small text-muted" for="switchElevateTab">Elevar Pestaña al pasar el Mouse</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchJustifyTabs" v-model="distributeEqually">
    <label class="form-check-label small text-muted" for="switchJustifyTabs">Distribuir Ancho de Forma Equitativa</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación entre Pestañas (Gap px):</label>
    <input type="range" class="form-range" min="0" max="24" v-model.number="tabGap">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBlockWrap" v-model="lockHorizontalTabs">
    <label class="form-check-label small text-muted" for="switchBlockWrap">Bloquear Salto de Línea (Forzar Fila)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Línea Decorativa bajo Texto:</label>
    <select class="form-select form-select-sm" v-model="tabTextDecoration">
      <option value="none">Sin Decoración</option>
      <option value="underline">Subrayado Simple</option>
      <option value="overline">Línea Superior</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSmoothTabScroll" v-model="smoothTabScroll">
    <label class="form-check-label small text-muted" for="switchSmoothTabScroll">Desplazamiento Horizontal Suave</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchInnerTabGlow" v-model="innerTopGlow">
    <label class="form-check-label small text-muted" for="switchInnerTabGlow">Línea de Brillo Superior Interna</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado Vertical Táctil (px):</label>
    <input type="range" class="form-range" min="6" max="24" v-model.number="paddingBlock">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Grosor de Fuente Activa:</label>
    <select class="form-select form-select-sm" v-model="activeFontWeight">
      <option value="normal">Normal (400)</option>
      <option value="600">Semibold (600)</option>
      <option value="bold">Bold (700)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado de Letras Moderno (px):</label>
    <input type="range" class="form-range" min="0" max="4" step="0.5" v-model.number="tabLetterSpacing">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Opacidad de Pestaña Inactiva:</label>
    <input type="range" class="form-range" min="0.2" max="1" step="0.1" v-model.number="disabledTabOpacity">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Duración de Desvanecimiento de Panel (s):</label>
    <input type="range" class="form-range" min="0.1" max="1" step="0.1" v-model.number="tabPanelTransition">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTabNoBorders" v-model="tabMinimalistMode">
    <label class="form-check-label small text-muted" for="switchTabNoBorders">Modo Minimalista (Sin Bordes Divisores)</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchTabUppercase" v-model="tabMaterialDesignCaps">
    <label class="form-check-label small text-muted" for="switchTabUppercase">Forzar Mayúsculas (Material Design)</label>
  </div>
</div>
</template>