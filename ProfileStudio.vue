<script setup>
defineProps({
  avatarSize: Number,
  profileCardAlignment: String, // 'center' o 'left'
  showStatusIndicator: Boolean,
  bgHeaderProfile: String,
  profileFlexDir: String,
  profileTextAlign: String,
  profileGap: Number,
  profileObjectFit: String,
  profileBorderThickness: Number,
  profileNegativeMargin: Number,
  profileBgPosition: String,
  profileRoleFontSize: Number,
  profileLetterSpacing: Number
})
</script>

<template>
  <div class="w-100 px-4">
    <div class="card shadow-sm border rounded-3 mx-auto overflow-hidden text-start" style="max-width: 340px;">
      <div style="height: 60px;" :style="{ backgroundColor: bgHeaderProfile, backgroundPosition: profileBgPosition }"></div>
      
      <div class="card-body pt-0 px-3 pb-3 position-relative" 
           :class="profileCardAlignment === 'center' ? 'text-center' : ''"
           :style="{ 
             display: 'flex', 
             flexDirection: profileFlexDir, 
             gap: profileGap + 'px', 
             textAlign: profileTextAlign 
           }">
        <div 
          class="position-relative d-inline-block bg-white p-1 rounded-circle mb-2"
          :style="{ marginTop: '-' + profileNegativeMargin + 'px' }"
        >
          <div 
            class="rounded-circle bg-dark text-white d-flex align-items-center justify-content-center fw-bold text-uppercase border"
            :style="{ width: avatarSize + 'px', height: avatarSize + 'px', fontSize: (avatarSize * 0.35) + 'px', objectFit: profileObjectFit, borderWidth: profileBorderThickness + 'px !important' }"
          >
            SX
          </div>
          <span 
            v-if="showStatusIndicator"
            class="position-absolute bottom-0 end-0 bg-success rounded-circle border border-white border-2" 
            style="width: 14px; height: 14px;"
          ></span>
        </div>

        <h6 class="fw-bold text-dark mb-0">SombraXD</h6>
        <p class="text-muted text-xs mb-2" 
           :style="{ fontSize: profileRoleFontSize + 'px', letterSpacing: profileLetterSpacing + 'px' }">
          Ingeniería en Sistemas Computacionales
        </p>
        
        <div class="d-flex gap-1.5 justify-content-center flex-wrap pt-2 border-top mt-2" :class="profileCardAlignment === 'left' ? 'justify-content-start' : ''">
          <span class="badge bg-light text-dark border px-2 py-1 text-xs" style="font-size: 0.65rem;"><i class="bi bi-git me-1"></i>8086 Dev</span>
          <span class="badge bg-light text-dark border px-2 py-1 text-xs" style="font-size: 0.65rem;"><i class="bi bi-layer-forward me-1"></i>Vue3</span>
        </div>
      </div>
    </div>
  </div>
</template>