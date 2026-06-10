<script setup>
const tipoGrafico = defineModel('tipoGrafico')
const colorPrimario = defineModel('colorPrimario')
const mostrarRejilla = defineModel('mostrarRejilla')
const grosorLinea = defineModel('grosorLinea')
const animarCarga = defineModel('animarCarga')

const strokeDasharray = defineModel('strokeDasharray')
const strokeDashoffset = defineModel('strokeDashoffset')
const strokeWidth = defineModel('strokeWidth')
const strokeLinecap = defineModel('strokeLinecap')
const svgFillColor = defineModel('svgFillColor')
const transformOrigin = defineModel('transformOrigin')
const svgDropShadow = defineModel('svgDropShadow')
const transitionTiming = defineModel('transitionTiming')
const ignoreGridClicks = defineModel('ignoreGridClicks')
const nonScalingStroke = defineModel('nonScalingStroke')
const chartObjectFit = defineModel('chartObjectFit')
const colorInterpolation = defineModel('colorInterpolation')
const shapeRendering = defineModel('shapeRendering')
const pixelatedExport = defineModel('pixelatedExport')
const chartMixBlendMode = defineModel('chartMixBlendMode')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Gráfico</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="mostrarRejilla" id="swGrid">
      <label class="form-check-label fw-semibold text-muted" for="swGrid">Mostrar Líneas de Guía</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Grosor de Línea: {{ grosorLinea }}px</label>
      <input type="range" v-model.number="grosorLinea" min="1" max="10" class="form-range">
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="animarCarga" id="swAnim">
      <label class="form-check-label fw-semibold text-muted" for="swAnim">Animar al Cargar</label>
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color de las Barras</label>
      <input type="color" v-model="colorPrimario" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

  <div class="mt-3 pt-3 border-top">
  <h6 class="small text-uppercase text-secondary fw-bold mb-3">Manipulación de Gráficos SVG (Nuevos)</h6>
  
  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Patrón de Guiones (stroke-dasharray):</label>
    <select class="form-select form-select-sm" v-model="strokeDasharray">
      <option value="none">Línea Sólida</option>
      <option value="5,5">Guiones Medios (5,5)</option>
      <option value="1,4">Puntos Espaciados (1,4)</option>
      <option value="10,5,2,5">Mixto Complejo</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Desplazamiento / Animación (stroke-dashoffset):</label>
    <input type="range" class="form-range" min="0" max="100" v-model.number="strokeDashoffset">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Grosor de Líneas (stroke-width):</label>
    <input type="number" class="form-control form-control-sm" min="1" max="12" v-model.number="strokeWidth">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Terminación de Líneas (stroke-linecap):</label>
    <select class="form-select form-select-sm" v-model="strokeLinecap">
      <option value="butt">Recto (Butt)</option>
      <option value="round">Redondeado (Round)</option>
      <option value="square">Cuadrado (Square)</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Color de Relleno Interno (fill):</label>
    <input type="color" class="form-control form-control-sm form-control-color w-100" v-model="svgFillColor">
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Punto de Pivote de Animación:</label>
    <select class="form-select form-select-sm" v-model="transformOrigin">
      <option value="center">Centro</option>
      <option value="bottom">Base Inferior</option>
      <option value="left">Extremo Izquierdo</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchSvgShadow" v-model="svgDropShadow">
    <label class="form-check-label small text-muted" for="switchSvgShadow">Sombra de Silueta Exacta (Filter)</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Curva de Animación de Barras:</label>
    <select class="form-select form-select-sm" v-model="transitionTiming">
      <option value="linear">Lineal</option>
      <option value="ease-in-out">Suave Inicio/Fin</option>
      <option value="cubic-bezier(0.68, -0.6f, 0.32, 1.6)">Efecto Rebote (Cubic)</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchPointerEv" v-model="ignoreGridClicks">
    <label class="form-check-label small text-muted" for="switchPointerEv">Ignorar Clicks en Rejilla de Fondo</label>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchVectorEff" v-model="nonScalingStroke">
    <label class="form-check-label small text-muted" for="switchVectorEff">Mantener Grosor de Línea Constante</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Ajuste de Lienzo (object-fit):</label>
    <select class="form-select form-select-sm" v-model="chartObjectFit">
      <option value="fill">Rellenar (Fill)</option>
      <option value="contain">Contener Proporciones</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Interpolación de Degradados:</label>
    <select class="form-select form-select-sm" v-model="colorInterpolation">
      <option value="sRGB">Estándar sRGB</option>
      <option value="linearRGB">Alta Precisión Lineal</option>
    </select>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Renderizado de Formas SVG:</label>
    <select class="form-select form-select-sm" v-model="shapeRendering">
      <option value="auto">Automático</option>
      <option value="crispEdges">Bordes Nítidos (Pixel Perfect)</option>
      <option value="geometricPrecision">Curvas Suaves de Precisión</option>
    </select>
  </div>

  <div class="form-check form-switch mb-2">
    <input class="form-check-input" type="checkbox" id="switchImgRendering" v-model="pixelatedExport">
    <label class="form-check-label small text-muted" for="switchImgRendering">Evitar Pixelado en Exportaciones Bitmaps</label>
  </div>

  <div class="mb-2">
    <label class="form-label small text-muted mb-1">Fusión de Gráficos Superpuestos:</label>
    <select class="form-select form-select-sm" v-model="chartMixBlendMode">
      <option value="normal">Normal</option>
      <option value="multiply">Multiplicar Fondo</option>
      <option value="screen">Pantalla (Screen)</option>
    </select>
  </div>
</div>

</template>