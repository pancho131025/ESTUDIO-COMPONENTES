<script setup>
defineProps({
  bgNavbar: String,
  textNavbarColor: String,
  navbarSticky: Boolean,
  brandBold: Boolean,
  navSpacing: Number,
  navbarPosition: String,
  navbarBlur: Number,
  navbarZIndex: Number,
  navbarHeight: Number,
  navbarJustify: String,
  navbarBorderBottomWidth: Number,
  navbarBorderColor: String,
  navbarFloatingShadow: Boolean,
  allowScrollShrink: Boolean,
  navbarPaddingInline: Number,
  collapseOnSmallScreens: Boolean,
  navbarGradientActive: Boolean,
  navbarMaxWidth: Number
})
</script>

<template>
  <div class="w-100 px-4">
    <nav 
      class="navbar navbar-expand-lg rounded-3 border" 
      :class="{ 'sticky-top': navbarSticky }"
      :style="{ 
        backgroundColor: bgNavbar, 
        color: textNavbarColor,
        position: navbarPosition,
        backdropFilter: `blur(${navbarBlur}px)`,
        zIndex: navbarZIndex,
        height: navbarHeight + 'px',
        justifyContent: navbarJustify,
        borderBottom: `${navbarBorderBottomWidth}px solid ${navbarBorderColor}`,
        boxShadow: navbarFloatingShadow ? '0 4px 12px rgba(0,0,0,0.1)' : 'none',
        paddingInline: navbarPaddingInline + 'px',
        maxWidth: navbarMaxWidth + 'px'
      }"
    >
      <div class="container-fluid px-3">
        <a class="navbar-brand m-0 p-0" href="#" :style="{ color: textNavbarColor }" :class="{ 'fw-bold fs-5': brandBold, 'fs-5': !brandBold }" @click.prevent>
          <i class="bi bi-cpu-fill text-primary me-2"></i>SombraStudio
        </a>

        <div class="collapse navbar-collapse d-flex justify-content-end">
          <ul class="navbar-nav mb-2 mb-lg-0 align-items-center">
            <li v-for="(link, i) in ['Dashboard', 'Componentes', 'Ajustes']" :key="i" class="nav-item">
              <a 
                class="nav-link text-xs px-2 py-1 transition-all" 
                :class="i === 0 ? 'fw-bold opacity-100' : 'opacity-75'"
                :style="{ color: textNavbarColor, margin: `0 ${navSpacing}px` }" 
                href="#" 
                @click.prevent
              >
                {{ link }}
              </a>
            </li>
            <li class="nav-item ms-2">
              <button class="btn btn-sm btn-primary py-1 px-3 text-xs">Salir</button>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.2s ease;
}
.nav-link:hover {
  opacity: 1 !important;
}
</style>