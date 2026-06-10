<script setup>
defineProps({
  striped: Boolean,
  hover: Boolean,
  bordered: Boolean,
  smallTable: Boolean,
  paddingCelda: Number,
  colorCabecera: String,
  textoCabecera: String,
  colorBorde: String,
  captionSide: String,
  hideEmptyCells: Boolean,
  tableLayoutFixed: Boolean,
  verticalAlign: String,
  preventCellWrap: Boolean,
  textEllipsis: Boolean,
  stickyHeader: Boolean,
  borderCollapseMode: String,
  borderSpacing: Number,
  rowPointerCursor: Boolean,
  tabularNumbers: Boolean,
  scrollPaddingTop: Number,
  outlineOffset: Number,
  tableAccentColor: String,
  innerRowShadow: Boolean
})
</script>

<template>
  <div class="table-responsive w-100 px-4">
    <table 
      class="table custom-table align-middle"
      :class="{ 
        'table-striped': striped,
        'table-hover': hover,
        'table-bordered': bordered,
        'table-sm': smallTable
      }"
      :style="{ 
        '--custom-border-color': colorBorde,
        captionSide: captionSide,
        tableLayout: tableLayoutFixed ? 'fixed' : 'auto',
        borderCollapse: borderCollapseMode,
        borderSpacing: borderSpacing + 'px',
        accentColor: tableAccentColor
      }"
    >
      <thead :style="{ 
        backgroundColor: colorCabecera, 
        color: textoCabecera,
        position: stickyHeader ? 'sticky' : 'static',
        top: 0,
        zIndex: 1
      }">
        <tr>
          <th class="py-2 px-3"># ID</th>
          <th class="py-2 px-3">Proyecto</th>
          <th class="py-2 px-3">Estado</th>
          <th class="py-2 px-3">Progreso</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="i in 3" :key="i" :style="{ cursor: rowPointerCursor ? 'pointer' : 'default' }">
          <td :style="{ 
            padding: paddingCelda + 'px 16px',
            verticalAlign: verticalAlign,
            whiteSpace: preventCellWrap ? 'nowrap' : 'normal',
            textOverflow: textEllipsis ? 'ellipsis' : 'clip',
            fontVariantNumeric: tabularNumbers ? 'tabular-nums' : 'normal',
            visibility: (i === 2 && hideEmptyCells) ? 'hidden' : 'visible',
            boxShadow: innerRowShadow ? 'inset 0 0 10px rgba(0,0,0,0.1)' : 'none',
            outlineOffset: outlineOffset + 'px'
          }">#00{{ i }}</td>
          <td :style="{ padding: paddingCelda + 'px 16px', verticalAlign: verticalAlign }" class="fw-semibold">Estudio Web v{{ i }}.0</td>
          <td :style="{ padding: paddingCelda + 'px 16px', verticalAlign: verticalAlign }">
            <span class="badge" :class="i === 3 ? 'bg-warning text-dark' : 'bg-success'">
              {{ i === 3 ? 'En Progreso' : 'Completado' }}
            </span>
          </td>
          <td :style="{ padding: paddingCelda + 'px 16px' }">
            <div class="progress" style="height: 6px;">
              <div class="progress-bar bg-primary" :style="{ width: (i * 30) + '%' }"></div>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.custom-table {
  border-collapse: collapse;
}
.custom-table thead {
  border-bottom: 2px solid var(--custom-border-color);
}
.custom-table th, .custom-table td {
  border-color: var(--custom-border-color) !important;
}
</style>