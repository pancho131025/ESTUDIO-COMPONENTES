<script setup>
defineProps({
  barRoundness: Number,
  showClearBtn: Boolean,
  showSearchIcon: Boolean,
  bgSearchInput: String,
  borderColorSearch: String,
  searchBorderRadius: Number,
  searchPaddingLeft: Number,
  searchPaddingRight: Number,
  expandWidthOnFocus: Boolean,
  searchExpandShadow: Boolean,
  searchFontSize: Number,
  searchFontWeight: String,
  pureWhiteOnType: Boolean,
  searchUseEllipsis: Boolean,
  searchCaretColor: String,
  searchPlaceholderColor: String,
  searchBorderStyle: String
})
</script>

<template>
  <div class="w-100 px-5 custom-search-container">
    <div class="p-4 bg-white rounded-3 border shadow-sm mx-auto" style="max-width: 500px;">
      <div class="input-group border transition-all shadow-inner-sm" 
           :style="{ 
             borderRadius: (searchBorderRadius || barRoundness) + 'px', 
             borderColor: borderColorSearch + ' !important',
             borderStyle: searchBorderStyle
           }">
        <span v-if="showSearchIcon" class="input-group-text bg-transparent border-0 text-muted px-3">
          <i class="bi bi-search"></i>
        </span>
        
        <input 
          type="text" 
          class="form-control border-0 bg-transparent text-xs py-2 shadow-none search-input-field" 
          placeholder="Buscar registros en SEPOMEX..."
          :style="{ 
            backgroundColor: bgSearchInput,
            paddingLeft: searchPaddingLeft + 'px',
            paddingRight: searchPaddingRight + 'px',
            fontSize: searchFontSize + 'px',
            fontWeight: searchFontWeight,
            caretColor: searchCaretColor,
            textOverflow: searchUseEllipsis ? 'ellipsis' : 'clip'
          }"
        >

        <button v-if="showClearBtn" class="btn btn-link bg-transparent border-0 text-muted px-2 py-0 align-middle shadow-none" type="button">
          <i class="bi bi-x-circle-fill"></i>
        </button>
        
        <button class="btn btn-primary px-3 text-xs fw-semibold" :style="{ borderRadius: `0 ${barRoundness}px ${barRoundness}px 0` }">
          Buscar
        </button>
      </div>

      <div class="mt-2 px-2 d-flex gap-1 align-items-center flex-wrap" style="font-size: 0.7rem;">
        <span class="text-muted">Tendencias:</span>
        <span class="badge bg-light text-dark border-dashed px-2 py-1 rounded-pill">Veracruz</span>
        <span class="badge bg-light text-dark border-dashed px-2 py-1 rounded-pill">Código 92000</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.2s ease-in-out;
}
.border-dashed {
  border: 1px dashed #dee2e6;
}
</style>