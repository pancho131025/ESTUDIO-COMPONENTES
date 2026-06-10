<script setup>
defineProps({
  filterLayout: String, // 'sidebar' o 'topbar'
  showBadgeCount: Boolean,
  tagVariantStyle: String,
  borderColorFilter: String,
  filterPanelLayoutWidth: String,
  filterControlsGap: Number,
  filterPadding: Number,
  allowAdvancedCollapse: Boolean,
  filterCollapseDuration: Number,
  filterBgColor: String,
  filterBorderRadius: Number,
  filterBorderBottomThickness: Number,
  filterVerticalAlign: String,
  filterFontSize: Number,
  filterInsetShadowDepth: Boolean,
  filterFreezeOnLoading: Boolean
})
</script>

<template>
  <div class="w-100 px-4">
    <div 
      class="border mx-auto text-start custom-filter-panel"
      :class="filterLayout === 'topbar' ? 'd-flex align-items-center justify-content-between flex-wrap gap-3' : ''"
      :style="{ 
        maxWidth: filterLayout === 'topbar' ? '640px' : filterPanelLayoutWidth, 
        borderColor: borderColorFilter + ' !important',
        padding: filterPadding + 'px',
        gap: filterControlsGap + 'px',
        backgroundColor: filterBgColor,
        borderRadius: filterBorderRadius + 'px',
        borderBottomWidth: filterBorderBottomThickness + 'px',
        alignItems: filterVerticalAlign,
        boxShadow: filterInsetShadowDepth ? 'inset 0 2px 4px rgba(0,0,0,0.06)' : '0 2px 4px rgba(0,0,0,0.05)',
        opacity: filterFreezeOnLoading ? '0.6' : '1',
        pointerEvents: filterFreezeOnLoading ? 'none' : 'auto'
      }"
    >
      <div :class="filterLayout === 'topbar' ? 'mb-0' : 'mb-3 border-bottom pb-2'">
        <span class="text-dark small fw-bold text-uppercase" style="font-size: 0.72rem;">
          <i class="bi bi-funnel-fill me-1 text-primary"></i> <span :style="{ fontSize: filterFontSize + 'px' }">Filtrar Por</span>
        </span>
      </div>

      <div :class="filterLayout === 'topbar' ? 'd-flex align-items-center gap-3 mb-0' : 'd-flex flex-column gap-2 mb-3'">
        <div>
          <label class="text-muted text-xs d-block mb-1" style="font-size: 0.7rem; font-weight: 700;">ESTADO</label>
          <select class="form-select form-select-sm text-xs py-1" style="min-width: 120px;">
            <option>Todos</option>
            <option>Activos</option>
            <option>En Pausa</option>
          </select>
        </div>

        <div>
          <label class="text-muted text-xs d-block mb-1" style="font-size: 0.7rem; font-weight: 700;">CATEGORÍA</label>
          <div v-if="filterLayout === 'sidebar'" class="form-check small text-xs">
            <input class="form-check-input" type="checkbox" checked id="ckF1">
            <label class="form-check-label text-muted" for="ckF1">Envíos Locales</label>
          </div>
          <select v-else class="form-select form-select-sm text-xs py-1" style="min-width: 120px;">
            <option>Todos los envíos</option>
          </select>
        </div>
      </div>

      <div :class="filterLayout === 'topbar' ? 'w-100 border-top pt-2 mt-1' : 'border-top pt-2'">
        <div class="d-flex gap-1 align-items-center flex-wrap">
          <span 
            class="badge text-xs py-1 px-2 d-inline-flex align-items-center gap-1"
            :class="tagVariantStyle === 'filled' ? 'bg-primary text-white' : 'bg-primary bg-opacity-10 text-primary border border-primary border-opacity-25'"
            style="font-size: 0.68rem;"
          >
            Activos <span v-if="showBadgeCount" class="bg-dark bg-opacity-25 rounded px-1" style="font-size: 0.6rem;">12</span>
            <i class="bi bi-x ms-0.5 cursor-pointer"></i>
          </span>
          <button class="btn btn-link p-0 text-decoration-none text-xs text-muted ms-auto" style="font-size: 0.7rem;">Limpiar</button>
        </div>
      </div>

    </div>
  </div>
</template>