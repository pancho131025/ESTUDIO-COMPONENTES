<script setup>
defineProps({
  inputStyle: String,
  labelPosition: String,
  formGutter: Number,
  focusColor: String,
  formAccentColor: String,
  formCaretColor: String,
  formTextIndent: Number,
  formFieldsGap: Number,
  blockDisabledFieldsInteraction: Boolean,
  formFocusBorderColor: String,
  formFocusTransitionSpeed: Number,
  formFocusInsetShadow: Boolean,
  removeNativeFocusOutline: Boolean,
  formFontFamily: String,
  formLetterSpacing: Number,
  cleanNativeSelectors: Boolean,
  restrictTextareaVertical: Boolean,
  formInvalidBgColor: String,
  formForceCaps: Boolean
})
</script>

<template>
  <div class="w-100 px-5" :style="{ accentColor: formAccentColor, fontFamily: formFontFamily }">
    <div class="p-4 bg-white rounded-3 border shadow-sm mx-auto" 
         :style="{ 
           maxWidth: '480px', 
           display: 'flex', 
           flexDirection: 'column', 
           gap: formFieldsGap + 'px' 
         }">
      <h6 class="fw-bold mb-3 border-bottom pb-2 text-dark"><i class="bi bi-card-list me-1 text-primary"></i> Registro SioSi Envíos</h6>
      
      <form @submit.prevent>
        <div class="row" :style="{ rowGap: formGutter + 'px' }">
          <div class="col-12" :class="labelPosition === 'horizontal' ? 'd-sm-flex align-items-center gap-3' : ''">
            <label class="form-label text-muted small fw-semibold mb-1" :style="labelPosition === 'horizontal' ? { minWidth: '90px', marginBottom: '0 !important' } : {}">Nombre</label>
            <input 
              type="text" 
              class="form-control form-control-sm text-xs custom-input form-input-control" 
              :class="inputStyle === 'underlined' ? 'border-top-0 border-start-0 border-end-0 rounded-0 px-1' : inputStyle === 'filled' ? 'bg-light border-0' : ''"
              placeholder="Ej. SombraXD"
              :style="{ 
                caretColor: formCaretColor, 
                textIndent: formTextIndent + 'px', 
                letterSpacing: formLetterSpacing + 'px',
                textTransform: formForceCaps ? 'uppercase' : 'none'
              }"
            >
          </div>
          <div class="col-12" :class="labelPosition === 'horizontal' ? 'd-sm-flex align-items-center gap-3' : ''">
            <label class="form-label text-muted small fw-semibold mb-1" :style="labelPosition === 'horizontal' ? { minWidth: '90px', marginBottom: '0 !important' } : {}">Correo</label>
            <input 
              type="email" 
              class="form-control form-control-sm text-xs custom-input" 
              :class="inputStyle === 'underlined' ? 'border-top-0 border-start-0 border-end-0 rounded-0 px-1' : inputStyle === 'filled' ? 'bg-light border-0' : ''"
              placeholder="developer@tecnm.com"
            >
          </div>

          <div class="col-12 text-end mt-2">
            <button class="btn btn-sm btn-primary py-1.5 px-4 text-xs">Enviar Datos</button>
          </div>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
/* Injectamos el color de foco dinámico mediante CSS nativo */
.custom-input:focus {
  border-color: v-bind('focusColor') !important;
  box-shadow: 0 0 0 0.25rem v-bind('focusColor + "25"') !important;
  outline: none;
}
</style>