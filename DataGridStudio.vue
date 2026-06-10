<script setup>
defineProps({
  borderStyleGrid: String,
  zebraStriping: Boolean,
  headerGradient: Boolean,
  compactPadding: Number,
  showFooter: Boolean,
  allowColumnResize: Boolean,
  preventAccidentalSelect: Boolean,
  scrollSnapType: String,
  scrollSnapAlign: String,
  isolateGridRender: Boolean,
  frozenColumnZIndex: Number,
  gridBgTexture: Boolean,
  totalRowWeight: String,
  headerTextShadow: Boolean,
  lineAcentWidth: Number,
  lineAcentColor: String,
  shimmerLoadingEffect: Boolean,
  inactiveRowOpacity: Number,
  gridOverflowX: String,
  gridCaretColor: String,
  cssRowCounter: Boolean
})
</script>

<template>
  <div class="w-100 px-4">
    <div class="card shadow-sm border overflow-hidden">
      <div class="card-header bg-white border-bottom py-2 d-flex justify-content-between align-items-center">
        <div class="input-group input-group-sm w-50">
          <span class="input-group-text bg-light text-muted border-end-0"><i class="bi bi-search"></i></span>
          <input type="text" class="form-control bg-light border-start-0 text-xs" placeholder="Buscar registros..." disabled style="font-size: 0.75rem;">
        </div>
        <button class="btn btn-sm btn-outline-secondary py-1 text-xs" style="font-size: 0.75rem;" disabled>
          <i class="bi bi-funnel me-1"></i>Filtros Avanzados
        </button>
      </div>

      <div class="table-responsive" :style="{ overflowX: gridOverflowX, scrollSnapType: scrollSnapType }">
        <table 
          class="table align-middle mb-0 custom-datagrid-table"
          :class="{ 'table-striped': zebraStriping, 'table-bordered': borderStyleGrid === 'all', 'table-borderless': borderStyleGrid === 'none' }"
          :style="{ 
            contain: isolateGridRender ? 'strict' : 'none',
            backgroundImage: gridBgTexture ? 'radial-gradient(#ced4da 0.5px, transparent 0.5px)' : 'none',
            backgroundSize: '10px 10px',
            caretColor: gridCaretColor
          }"
        >
          <thead :class="headerGradient ? 'bg-dark bg-gradient text-white' : 'bg-light text-secondary'" :style="{ textShadow: headerTextShadow ? '0 1px 2px rgba(0,0,0,0.5)' : 'none' }">
            <tr style="border-bottom: 2px solid #dee2e6;">
              <th class="px-3" :style="{ padding: compactPadding + 'px 0' }"><i class="bi bi-arrow-down-up me-1 text-muted small"></i>Usuario</th>
              <th class="px-3" :style="{ padding: compactPadding + 'px 0' }">Rol</th>
              <th class="px-3" :style="{ padding: compactPadding + 'px 0' }">Último Acceso</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(user, index) in ['SombraXD', 'AlphaDev', 'BetaTester']" :key="index" 
                :class="{ 'shimmer-row': shimmerLoadingEffect }"
                :style="{ opacity: index === 2 ? inactiveRowOpacity : 1, scrollSnapAlign: scrollSnapAlign }">
              <td class="px-3 fw-semibold" :style="{ 
                padding: compactPadding + 'px 0', 
                borderLeft: `${lineAcentWidth}px solid ${lineAcentColor}`,
                userSelect: preventAccidentalSelect ? 'none' : 'auto',
                position: index === 0 ? 'sticky' : 'static',
                left: 0,
                zIndex: frozenColumnZIndex,
                backgroundColor: index === 0 ? 'inherit' : ''
              }">
                <i class="bi bi-person-circle text-primary me-2 fs-6 align-middle"></i>{{ user }}
              </td>
              <td class="px-3 text-muted" :style="{ padding: compactPadding + 'px 0' }">{{ index === 0 ? 'Administrador' : 'Desarrollador' }}</td>
              <td class="px-3" :style="{ padding: compactPadding + 'px 0' }"><span class="badge bg-light text-dark border">Hace {{ index + 1 }} h</span></td>
            </tr>
          </tbody>
        </table>
      </div>

      <div v-if="showFooter" class="card-footer bg-light py-2 border-top d-flex justify-content-between align-items-center" style="font-size: 0.75rem;">
        <span class="text-muted">Mostrando 1-3 de 151,000 registros</span>
        <div class="btn-group btn-group-sm">
          <button class="btn btn-outline-secondary py-0 px-2" disabled><i class="bi bi-chevron-left"></i></button>
          <button class="btn btn-outline-secondary py-0 px-2" disabled><i class="bi bi-chevron-right"></i></button>
        </div>
      </div>
    </div>
  </div>
</template>