<script setup>
// Recibimos las variables mediante v-model bidireccional desde App.vue
const titulo = defineModel('titulo')
const contenido = defineModel('contenido')
const textoBoton = defineModel('textoBoton')
const borderRadius = defineModel('borderRadius')
const padding = defineModel('padding')
const shadowStyle = defineModel('shadowStyle')
const bgCard = defineModel('bgCard')
const textCardColor = defineModel('textCardColor')
const bgBtn = defineModel('bgBtn')
const textBtnColor = defineModel('textBtnColor')

// Modelos para Estilos Avanzados
const backdropBlur = defineModel('backdropBlur')
const hoverScale = defineModel('hoverScale')
const borderLeftWidth = defineModel('borderLeftWidth')
const borderLeftColor = defineModel('borderLeftColor')
const aspectRatio = defineModel('aspectRatio')
const boxReflect = defineModel('boxReflect')
const letterSpacing = defineModel('letterSpacing')
const backgroundBlendMode = defineModel('backgroundBlendMode')
const textTransform = defineModel('textTransform')
const lineHeight = defineModel('lineHeight')
const outlineWidth = defineModel('outlineWidth')
const transitionDuration = defineModel('transitionDuration')
const maskGradient = defineModel('maskGradient')
const clipPathStyle = defineModel('clipPathStyle')
const wordBreakAll = defineModel('wordBreakAll')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Card</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Título</label>
      <input type="text" v-model="titulo" class="form-control form-control-sm">
    </div>
    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Contenido</label>
      <textarea v-model="contenido" class="form-control form-control-sm" rows="2"></textarea>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Border Radius: {{ borderRadius }}px</label>
      <input type="range" v-model.number="borderRadius" min="0" max="30" class="form-range">
    </div>
    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Padding Interno: {{ padding }}px</label>
      <input type="range" v-model.number="padding" min="10" max="40" class="form-range">
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Sombra (Box Shadow)</label>
      <select v-model="shadowStyle" class="form-select form-select-sm">
        <option value="shadow-none">Sin Sombra</option>
        <option value="shadow-sm">Sombra Suave</option>
        <option value="shadow">Sombra Media</option>
        <option value="shadow-lg">Sombra Intensa</option>
      </select>
    </div>

    <h6 class="text-secondary fw-bold small mt-4 mb-2 border-bottom pb-1">Colores</h6>
    <div class="row g-2 mb-3">
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Tarjeta</label>
        <input type="color" v-model="bgCard" class="form-control form-control-color w-100 btn-sm p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Texto General</label>
        <input type="color" v-model="textCardColor" class="form-control form-control-color w-100 btn-sm p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Fondo Botón</label>
        <input type="color" v-model="bgBtn" class="form-control form-control-color w-100 btn-sm p-1">
      </div>
      <div class="col-6">
        <label class="form-label text-muted text-xs mb-1" style="font-size: 0.75rem;">Texto Botón</label>
        <input type="color" v-model="textBtnColor" class="form-control form-control-color w-100 btn-sm p-1">
      </div>
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Estilos Avanzados (Nuevos)</h6>
  
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Efecto Glassmorphism (Blur):</label>
    <input type="range" class="form-range" min="0" max="20" v-model.number="backdropBlur">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchScale" v-model="hoverScale">
    <label class="form-check-label small text-muted" for="switchScale">Efecto Escalado Suave (Hover)</label>
  </div>

  <div class="mb-2 row g-2">
    <div class="col-8">
      <label class="form-label small text-muted mb-1">Grosor Borde Izquierdo:</label>
      <input type="number" class="form-control form-control-sm" min="0" max="20" v-model.number="borderLeftWidth">
    </div>
    <div class="col-4">
      <label class="form-label small text-muted mb-1">Color:</label>
      <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="borderLeftColor">
    </div>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Proporciones Exactas:</label>
    <select class="form-select form-select-sm" v-model="aspectRatio">
      <option value="auto">Automático</option>
      <option value="16/9">16:9 (Video)</option>
      <option value="4/3">4:3 (Estándar)</option>
      <option value="1/1">1:1 (Cuadrado)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchReflect" v-model="boxReflect">
    <label class="form-check-label small text-muted" for="switchReflect">Reflejo Vertical Estilo Apple</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Espaciado de Letras (Título):</label>
    <input type="range" class="form-range" min="-1" max="10" step="0.5" v-model.number="letterSpacing">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Fusión de Fondo (Color/Mix):</label>
    <select class="form-select form-select-sm" v-model="backgroundBlendMode">
      <option value="normal">Normal</option>
      <option value="multiply">Multiply</option>
      <option value="screen">Screen</option>
      <option value="overlay">Overlay</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Transformación de Texto (Título):</label>
    <select class="form-select form-select-sm" v-model="textTransform">
      <option value="none">Ninguno</option>
      <option value="uppercase">MAYÚSCULAS</option>
      <option value="lowercase">minúsculas</option>
      <option value="capitalize">Capitalizado</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Interlineado Cuerpo (Line Height):</label>
    <input type="range" class="form-range" min="1" max="2.5" step="0.1" v-model.number="lineHeight">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Grosor de Outline Externo:</label>
    <input type="number" class="form-control form-control-sm" min="0" max="10" v-model.number="outlineWidth">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Velocidad de Efecto Hover (segundos):</label>
    <input type="range" class="form-range" min="0.1" max="1.5" step="0.1" v-model.number="transitionDuration">
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchMask" v-model="maskGradient">
    <label class="form-check-label small text-muted" for="switchMask">Máscara con Desvanecido Inferior</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Cortes Geométricos (Esquinas):</label>
    <select class="form-select form-select-sm" v-model="clipPathStyle">
      <option value="none">Recto Estándar</option>
      <option value="polygon(0% 0%, 100% 0%, 100% 85%, 85% 100%, 0% 100%)">Esquina Cortada</option>
      <option value="polygon(10% 0%, 90% 0%, 100% 100%, 0% 100%)">Trapecio</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchBreak" v-model="wordBreakAll">
    <label class="form-check-label small text-muted" for="switchBreak">Forzar Ruptura de Palabras Largas</label>
  </div>
</div>
</template>

<style scoped>
.form-control-color { height: 35px; }
</style>