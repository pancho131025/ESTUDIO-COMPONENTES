<script setup>
const avatarSize = defineModel('avatarSize')
const profileCardAlignment = defineModel('profileCardAlignment')
const showStatusIndicator = defineModel('showStatusIndicator')
const bgHeaderProfile = defineModel('bgHeaderProfile')
const profileFlexDir = defineModel('profileFlexDir')
const profileTextAlign = defineModel('profileTextAlign')
const profileGap = defineModel('profileGap')
const profileObjectFit = defineModel('profileObjectFit')
const profileBorderThickness = defineModel('profileBorderThickness')
const profileNegativeMargin = defineModel('profileNegativeMargin')
const profileBgPosition = defineModel('profileBgPosition')
const profileRoleFontSize = defineModel('profileRoleFontSize')
const profileLetterSpacing = defineModel('profileLetterSpacing')

const emit = defineEmits(['exportar'])
</script>

<template>
  <div class="p-3">
    <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
      <h6 class="text-primary fw-bold mb-0 small"><i class="bi bi-sliders me-1"></i> Estilos Profile</h6>
      <button @click="emit('exportar')" class="btn btn-sm btn-success py-1 px-2 text-xs" style="font-size: 0.75rem;">
        <i class="bi bi-download me-1"></i> Exportar .css
      </button>
    </div>

    <div class="form-check form-switch mb-3 small">
      <input class="form-check-input" type="checkbox" v-model="showStatusIndicator" id="swProSta">
      <label class="form-check-label fw-semibold text-muted" for="swProSta">Indicador de Estado (Online)</label>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Alineación de Información</label>
      <select v-model="profileCardAlignment" class="form-select form-select-sm">
        <option value="left">Izquierda (Default)</option>
        <option value="center">Centrado (Card)</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label text-muted small fw-bold">Tamaño de Avatar: {{ avatarSize }}px</label>
      <input type="range" v-model.number="avatarSize" min="50" max="80" class="form-range">
    </div>

    <div class="mb-2">
      <label class="form-label text-muted small fw-bold">Color del Banner Superior</label>
      <input type="color" v-model="bgHeaderProfile" class="form-control form-control-color w-100 p-1">
    </div>
  </div>

    <div class="mt-3 pt-3 border-top">
    <h6 class="small text-uppercase text-secondary fw-bold mb-3">#23. User Profiles</h6>
    
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Orientación Card:</label>
        <select class="form-select form-select-sm" v-model="profileFlexDir">
          <option value="column">Column (Vertical)</option>
          <option value="row">Row (Horizontal)</option>
        </select>
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Alineación Texto:</label>
        <select class="form-select form-select-sm" v-model="profileTextAlign">
          <option value="center">Center</option>
          <option value="left">Left</option>
        </select>
      </div>
    </div>
    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Separación Campos (Gap px):</label>
      <input type="number" class="form-control form-control-sm" min="4" max="24" v-model.number="profileGap">
    </div>

    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Ajuste Foto (Fit):</label>
        <select class="form-select form-select-sm" v-model="profileObjectFit">
          <option value="cover">Cover</option>
          <option value="contain">Contain</option>
        </select>
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Anillo Avatar (px):</label>
        <input type="number" class="form-control form-control-sm" min="0" max="8" v-model.number="profileBorderThickness">
      </div>
    </div>
    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Montaje s/ Banner (Margin Top Negativo px):</label>
      <input type="range" class="form-range" min="0" max="80" v-model.number="profileNegativeMargin">
    </div>

    <div class="mb-2">
      <label class="form-label small text-muted mb-1">Posición Portada:</label>
      <select class="form-select form-select-sm" v-model="profileBgPosition">
        <option value="center">Center</option>
        <option value="top">Top</option>
      </select>
    </div>
    <div class="mb-2 row g-2">
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Escala Letra Cargo (px):</label>
        <input type="number" class="form-control form-control-sm" min="12" max="18" v-model.number="profileRoleFontSize">
      </div>
      <div class="col-6">
        <label class="form-label small text-muted mb-1">Espaciado Letras:</label>
        <input type="number" class="form-control form-control-sm" min="0" max="4" step="0.5" v-model.number="profileLetterSpacing">
      </div>
    </div>
  </div>

</template>