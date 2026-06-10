<script setup>
const inputStyle = defineModel('inputStyle')
const labelPosition = defineModel('labelPosition')
const formGutter = defineModel('formGutter')
const focusColor = defineModel('focusColor')
const formAccentColor = defineModel('formAccentColor')
const formCaretColor = defineModel('formCaretColor')
const formTextIndent = defineModel('formTextIndent')
const formFieldsGap = defineModel('formFieldsGap')
const blockDisabledFieldsInteraction = defineModel('blockDisabledFieldsInteraction')
const formFocusBorderColor = defineModel('formFocusBorderColor')
const formFocusTransitionSpeed = defineModel('formFocusTransitionSpeed')
const formFocusInsetShadow = defineModel('formFocusInsetShadow')
const removeNativeFocusOutline = defineModel('removeNativeFocusOutline')
const formFontFamily = defineModel('formFontFamily')
const formLetterSpacing = defineModel('formLetterSpacing')
const cleanNativeSelectors = defineModel('cleanNativeSelectors')
const restrictTextareaVertical = defineModel('restrictTextareaVertical')
const formInvalidBgColor = defineModel('formInvalidBgColor')
const formForceCaps = defineModel('formForceCaps')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Formulario</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Variante del Input</label>
      <select v-model="inputStyle" class="form-select form-select-sm">
        <option value="default">Outline (Por defecto)</option>
        <option value="filled">Filled (Bloque Gris)</option>
        <option value="underlined">Underlined (Línea Inferior)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Estructura del Label</label>
      <select v-model="labelPosition" class="form-select form-select-sm">
        <option value="vertical">Vertical (Superior)</option>
        <option value="horizontal">Horizontal (Izquierda)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Separación de Filas: {{ formGutter }}px</label>
      <input type="range" v-model.number="formGutter" min="10" max="30" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color Focus de los Inputs</label>
      <input type="color" v-model="focusColor" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Estilos de Entrada de Datos (Nuevos)</h6>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Controles Global (accent-color):</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="formAccentColor">
  </div>

  <div class="mb-2 row g-2">
    <div class="col-7">
      <label class="form-label small text-muted mb-1">Puntero Parpadeante:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="formCaretColor">
    </div>
    <div class="col-5">
      <label class="form-label small text-muted mb-1">Sangría (px):</label>
      <input type="number" class="form-control form-control-sm" min="0" max="20" v-model.number="formTextIndent">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Separación de Cuadrícula (Gap px):</label>
    <input type="range" class="form-range" min="4" max="24" v-model.number="formFieldsGap">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFormPointer" v-model="blockDisabledFieldsInteraction">
    <label class="form-check-label small text-muted" for="switchFormPointer">Bloquear Campos Funcional y Visualmente</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Color de Borde al Enfoque:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="formFocusBorderColor">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Animación:</label>
      <input type="range" class="form-range" min="0.1" max="0.6" step="0.05" v-model.number="formFocusTransitionSpeed">
    </div>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFormInsetShadow" v-model="formFocusInsetShadow">
    <label class="form-check-label small text-muted" for="switchFormInsetShadow">Sombra Inset (Hundimiento) al Enfoque</label>
  </div>
  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFormOutlineNone" v-model="removeNativeFocusOutline">
    <label class="form-check-label small text-muted" for="switchFormOutlineNone">Eliminar Borde Azul Nativo de Navegador</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Tipografía de Inputs:</label>
    <select class="form-select form-select-sm" v-model="formFontFamily">
      <option value="sans-serif">Sans-Serif Limpia</option>
      <option value="monospace">Monospace (Claves/Tokens)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado de Contraseña/Tarjeta (Letter Spacing px):</label>
    <input type="range" class="form-range" min="0" max="6" step="0.5" v-model.number="formLetterSpacing">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFormAppearance" v-model="cleanNativeSelectors">
    <label class="form-check-label small text-muted" for="switchFormAppearance">Eliminar Estilos Nativos en Selectores</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFormResizeY" v-model="restrictTextareaVertical">
    <label class="form-check-label small text-muted" for="switchFormResizeY">Permitir Estirar Áreas solo Vertical</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Fondo Estado Inválido / Error:</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="formInvalidBgColor">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchFormUppercase" v-model="formForceCaps">
    <label class="form-check-label small text-muted" for="switchFormUppercase">Forzar Mayúsculas Automáticas (RFC/DNI)</label>
  </div>
</div>

</template>