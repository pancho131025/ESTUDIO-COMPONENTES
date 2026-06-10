<script setup>
defineProps({
  separador: String,
  fontSizeBread: Number,
  uppercaseTabs: Boolean,
  customColorActive: String,
  separatorContent: String,
  underlineOnHover: Boolean,
  disableCurrentPageClicks: Boolean,
  breadcrumbGap: Number,
  breadcrumbFontSize: Number,
  enableColorDepth: Boolean,
  linkPadding: Number,
  breadTextTransform: String,
  maxRouteWidth: Number,
  useEllipsisTruncate: Boolean,
  iconVerticalAlign: String,
  breadTransitionDuration: Number,
  currentPageWeight: String
})
</script>

<template>
  <div class="w-100 px-5">
    <nav aria-label="breadcrumb" class="p-3 bg-white rounded-3 border shadow-sm" :style="{ fontSize: (breadcrumbFontSize || fontSizeBread) + 'px' }">
      <ol class="breadcrumb mb-0 align-items-center" 
          :class="{ 'text-uppercase': uppercaseTabs }" 
          :style="{ gap: breadcrumbGap + 'px' }">
        <li class="breadcrumb-item" :style="{ '--breadcrumb-separator': separatorContent }">
          <a href="#" 
             class="text-secondary d-inline-flex align-items-center breadcrumb-link" 
             :class="{ 'underline-hover': underlineOnHover, 'depth-attenuated': enableColorDepth }"
             :style="{ padding: linkPadding + 'px', verticalAlign: iconVerticalAlign, transition: `color ${breadTransitionDuration}s` }"
             @click.prevent>
            <i class="bi bi-house-door-fill me-1"></i>Inicio
          </a>
        </li>
        <li class="breadcrumb-item">
          <a href="#" class="text-decoration-none text-secondary" @click.prevent>Proyectos</a>
        </li>
        <li class="breadcrumb-item">
          <a href="#" class="text-decoration-none text-secondary" @click.prevent>SioSi Envíos</a>
        </li>
        <li class="breadcrumb-item active d-flex align-items-center" 
            aria-current="page" 
            :style="{ 
              color: customColorActive, 
              fontWeight: currentPageWeight,
              pointerEvents: disableCurrentPageClicks ? 'none' : 'auto' 
            }">
          <span class="breadcrumb-route-text" 
                :style="{ maxWidth: maxRouteWidth + 'px', overflow: useEllipsisTruncate ? 'hidden' : 'visible', textOverflow: useEllipsisTruncate ? 'ellipsis' : 'clip' }">
            Producción
          </span>
        </li>
      </ol>
    </nav>
  </div>
</template>

<style scoped>
/* Inyectamos el separador dinámico mediante CSS */
.breadcrumb-item + .breadcrumb-item::before {
  content: var(--breadcrumb-separator, v-bind('separador === "slash" ? "\'/\'" : separador === "chevron" ? "\'›\'" : "\'·\'"')) !important;
}
.breadcrumb-link {
  text-decoration: none;
}
.underline-hover:hover {
  text-decoration: underline !important;
}
.depth-attenuated {
  opacity: 0.7;
}
.breadcrumb-route-text {
  white-space: nowrap;
}
</style>