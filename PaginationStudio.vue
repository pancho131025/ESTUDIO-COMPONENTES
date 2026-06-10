<script setup>
defineProps({
  sizePagi: String,
  pagiAlignment: String,
  borderRadiusPagi: Number,
  bgActivePagi: String,
  textActivePagi: String,
  blockTextHighlight: Boolean,
  forcePerfectSquare: Boolean,
  pagMinSize: Number,
  paginationGap: Number,
  lockDisabledButtons: Boolean,
  pagBorderRadius: Number,
  pagActiveWeight: String,
  useInnerShadowOnActive: Boolean,
  pagHoverScale: Number,
  cleanAccessOutline: Boolean,
  pagMarginTop: Number,
  alternateEdgeBg: Boolean
})
</script>

<template>
  <div class="w-100 px-5">
    <nav aria-label="Page navigation example" :style="{ marginTop: pagMarginTop + 'px' }">
      <ul 
        class="pagination mb-0 custom-pagination" 
        :class="[
          sizePagi === 'lg' ? 'pagination-lg' : sizePagi === 'sm' ? 'pagination-sm' : '',
          pagiAlignment === 'center' ? 'justify-content-center' : pagiAlignment === 'end' ? 'justify-content-end' : ''
        ]"
        :style="{ gap: paginationGap + 'px', userSelect: blockTextHighlight ? 'none' : 'auto' }"
      >
        <li class="page-item" :class="{ 'disabled': lockDisabledButtons }">
          <a class="page-link text-secondary pagination-item-btn" href="#" @click.prevent 
             :style="{ 
               borderRadius: (pagBorderRadius || borderRadiusPagi) + 'px', 
               minWidth: pagMinSize + 'px',
               aspectRatio: forcePerfectSquare ? '1' : 'auto',
               backgroundColor: alternateEdgeBg ? '#f8f9fa' : ''
             }">
            <span aria-hidden="true">&laquo;</span>
          </a>
        </li>
        <li v-for="page in 3" :key="page" class="page-item" :class="{ 'active': page === 2 }">
          <a 
            class="page-link pagination-item-btn" 
            :class="page === 2 ? 'border-0' : 'text-secondary'"
            :style="page === 2 ? { 
              backgroundColor: bgActivePagi, 
              color: textActivePagi, 
              fontWeight: pagActiveWeight,
              boxShadow: useInnerShadowOnActive ? 'inset 0 2px 4px rgba(0,0,0,0.2)' : 'none',
              borderRadius: (pagBorderRadius || borderRadiusPagi) + 'px',
              minWidth: pagMinSize + 'px'
            } : { borderRadius: (pagBorderRadius || borderRadiusPagi) + 'px', minWidth: pagMinSize + 'px' }"
            href="#" 
            @click.prevent
          >
            {{ page }}
          </a>
        </li>
        <li class="page-item">
          <a class="page-link text-secondary" href="#" @click.prevent :style="{ borderRadius: '0 ' + borderRadiusPagi + 'px ' + borderRadiusPagi + 'px 0' }">
            <span aria-hidden="true">&raquo;</span>
          </a>
        </li>
      </ul>
    </nav>
  </div>
</template>