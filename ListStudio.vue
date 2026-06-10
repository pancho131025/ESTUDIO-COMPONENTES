<script setup>
defineProps({
  listSpacing: Number,
  showDivider: Boolean,
  hoverEffectList: Boolean,
  listItemRadius: Number,
  removeNativeListBullets: Boolean,
  listRowMarginBottom: Number,
  listRowBorderBottomThickness: Number,
  enableRowHoverShift: Boolean,
  listRowHoverShiftDistance: Number,
  listRowHoverBg: String,
  listRowPadding: Number,
  rowInteractiveCursor: Boolean,
  listDistributeEdges: Boolean,
  listRowBorderRadius: Number,
  listRowCardShadow: String,
  listWillChangeTransform: Boolean
})
</script>

<template>
  <div class="w-100 px-5">
    <div class="p-3 bg-white rounded-3 border shadow-sm mx-auto custom-list-view-wrapper" style="max-width: 460px;">
      <ul class="mb-0 d-flex flex-column" :style="{ gap: listSpacing + 'px', listStyle: removeNativeListBullets ? 'none' : 'disc', paddingLeft: removeNativeListBullets ? '0' : '20px' }">
        <li 
          v-for="(item, index) in [ { t: 'Guía #151000 generada', d: 'Base de datos SEPOMEX sincronizada', h: 'Hace 2 min' }, { t: 'Fallo de conexión RIPv2', d: 'Verificar timeout en router regional', h: 'Hace 10 min' } ]" 
          :key="index"
          class="text-start d-flex align-items-start transition-all list-row-item"
          :class="[
            showDivider ? 'border-bottom' : '',
            hoverEffectList ? 'list-item-hover' : ''
          ]"
          :style="{ 
            borderRadius: (listRowBorderRadius || listItemRadius) + 'px',
            marginBottom: listRowMarginBottom + 'px',
            borderBottomWidth: listRowBorderBottomThickness + 'px',
            padding: listRowPadding + 'px',
            cursor: rowInteractiveCursor ? 'pointer' : 'default',
            justifyContent: listDistributeEdges ? 'space-between' : 'flex-start',
            boxShadow: listRowCardShadow,
            willChange: listWillChangeTransform ? 'transform' : 'auto',
            '--hover-bg': listRowHoverBg,
            '--hover-shift': enableRowHoverShift ? listRowHoverShiftDistance + 'px' : '0px'
          }"
        >
          <div>
            <h6 class="mb-0 text-dark fw-bold small" style="font-size: 0.82rem;">{{ item.t }}</h6>
            <p class="text-muted text-xs mb-0 mt-0.5" style="font-size: 0.75rem;">{{ item.d }}</p>
          </div>
          <span class="text-muted text-xs text-nowrap ms-2" style="font-size: 0.68rem; font-weight: 500;">
            <i class="bi bi-clock me-1"></i>{{ item.h }}
          </span>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.2s ease;
}
.list-item-hover:hover {
  background-color: #f8f9fa;
  cursor: pointer;
}
</style>