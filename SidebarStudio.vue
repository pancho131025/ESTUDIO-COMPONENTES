<script setup>
defineProps({
  sidebarWidth: Number,
  bgSidebarCustom: String,
  textSidebarCustom: String,
  compactMode: Boolean,
  sidebarTransitionSpeed: Number,
  independentYScroll: Boolean,
  useThinScrollbar: Boolean,
  sideBorderRightWidth: Number,
  sideBorderRightColor: String,
  sideOverlapShadow: Boolean,
  sidebarBlocksGap: Number,
  lockLabelWrapping: Boolean,
  useClipTextTruncate: Boolean,
  hideOffCanvasMobile: Boolean,
  sideWillChangeWidth: Boolean
})
</script>

<template>
  <div class="w-100 d-flex justify-content-center py-2">
    <div 
      class="rounded-3 border d-flex flex-column transition-all custom-sidebar"
      :style="{ 
        width: compactMode ? '70px' : sidebarWidth + 'px', 
        backgroundColor: bgSidebarCustom, 
        color: textSidebarCustom,
        height: '280px',
        transitionDuration: sidebarTransitionSpeed + 's',
        overflowY: independentYScroll ? 'auto' : 'hidden',
        scrollbarWidth: useThinScrollbar ? 'thin' : 'auto',
        borderRight: `${sideBorderRightWidth}px solid ${sideBorderRightColor}`,
        boxShadow: sideOverlapShadow ? '4px 0 12px rgba(0,0,0,0.2)' : 'none',
        willChange: sideWillChangeWidth ? 'width' : 'auto'
      }"
    >
      <div class="p-3 border-bottom border-opacity-10 d-flex align-items-center" :class="{ 'justify-content-center': compactMode }">
        <i class="bi bi-fire text-warning fs-4"></i>
        <span v-if="!compactMode" class="ms-2 fw-bold text-nowrap">Sombra App</span>
      </div>

      <div class="p-2 flex-grow-1" :style="{ gap: sidebarBlocksGap + 'px' }">
        <ul class="nav flex-column" :style="{ gap: sidebarBlocksGap + 'px' }">
          <li v-for="(item, i) in [ {n: 'Inicio', icon: 'bi-house'}, {n: 'Analíticas', icon: 'bi-bar-chart'}, {n: 'Ajustes', icon: 'bi-gear'} ]" :key="i" class="nav-item mb-1">
            <a 
              href="#" 
              @click.prevent 
              class="nav-link py-2 rounded d-flex align-items-center text-opacity-75 text-reset" 
              :class="[ i === 0 ? 'bg-white bg-opacity-10 fw-bold' : '', compactMode ? 'justify-content-center' : '' ]"
            >
              <i class="bi" :class="item.icon"></i>
              <span v-if="!compactMode" 
                    class="ms-3 small sidebar-menu-link-text" 
                    :style="{ 
                      whiteSpace: lockLabelWrapping ? 'nowrap' : 'normal',
                      overflow: useClipTextTruncate ? 'hidden' : 'visible' 
                    }">{{ item.n }}</span>
            </a>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.transition-all {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
</style>