<script setup>
import { ref } from 'vue'

defineProps({
  activo: String
})
const emit = defineEmits(['cambiar-componente'])

const seleccionar = (id) => {
  emit('cambiar-componente', id)
}

// Controlamos el estado del acordeón de forma nativa con Vue
const seccionAbierta = ref('presentacion')

const toggleSeccion = (seccion) => {
  if (seccionAbierta.value === seccion) {
    seccionAbierta.value = '' // Si vuelven a dar clic a la abierta, se cierra
  } else {
    seccionAbierta.value = seccion // Si dan clic a otra, se abre esa
  }
}
</script>

<template>
  <div class="p-3 h-100 overflow-auto">
    <div class="d-flex align-items-center gap-2 mb-3 pb-2 border-bottom text-secondary">
      <i class="bi bi-grid-1x2-fill text-primary"></i>
      <span class="fw-bold small text-uppercase tracking-wider">Catálogo Estudio</span>
    </div>

    <div class="accordion accordion-flush" id="menuCatalogo">
      <div class="accordion-item border-0">
        <h2 class="accordion-header">
          <button 
            class="accordion-button px-2 py-3 text-dark fw-semibold bg-transparent shadow-none" 
            type="button" 
            :class="{ 'collapsed': seccionAbierta !== 'presentacion' }"
            @click="toggleSeccion('presentacion')"
          >
            <i class="bi bi-collection-fill me-2 text-muted"></i> Presentación
          </button>
        </h2>
        <div class="accordion-collapse collapse" :class="{ 'show': seccionAbierta === 'presentacion' }">
          <div class="list-group list-group-flush ps-3 pt-1">
            <button @click="seleccionar('card')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'card' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Cards (Tarjetas)
            </button>
            <button @click="seleccionar('dashboard')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'dashboard' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Dashboards
            </button>
            <button @click="seleccionar('table')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'table' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Tables (Tablas)
            </button>
            <button @click="seleccionar('datagrid')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'datagrid' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Data Grids
            </button>
            <button @click="seleccionar('chart')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'chart' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Charts / Graphs
            </button>
            <button @click="seleccionar('accordion')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'accordion' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Accordions
            </button>
            <button @click="seleccionar('tabs')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'tabs' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Tabs (Pestañas)
            </button>
            <button @click="seleccionar('carousel')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'carousel' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Carousels
            </button>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0">
        <h2 class="accordion-header">
          <button 
            class="accordion-button px-2 py-3 text-dark fw-semibold bg-transparent shadow-none" 
            type="button" 
            :class="{ 'collapsed': seccionAbierta !== 'navegacion' }"
            @click="toggleSeccion('navegacion')"
          >
            <i class="bi bi-compass-fill me-2 text-muted"></i> Navegación
          </button>
        </h2>
        <div class="accordion-collapse collapse" :class="{ 'show': seccionAbierta === 'navegacion' }">
          <div class="list-group list-group-flush ps-3 pt-1">
            <button @click="seleccionar('breadcrumb')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'breadcrumb' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Breadcrumb
            </button>
            <button @click="seleccionar('navbar')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'navbar' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Navbar
            </button>
            <button @click="seleccionar('pagination')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'pagination' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Pagination
            </button>
            <button @click="seleccionar('sidebar')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'sidebar' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Sidebar
            </button>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0">
        <h2 class="accordion-header">
          <button 
            class="accordion-button px-2 py-3 text-dark fw-semibold bg-transparent shadow-none" 
            type="button" 
            :class="{ 'collapsed': seccionAbierta !== 'interaccion' }"
            @click="toggleSeccion('interaccion')"
          >
            <i class="bi bi-cursor-fill me-2 text-muted"></i> Interacción
          </button>
        </h2>
        <div class="accordion-collapse collapse" :class="{ 'show': seccionAbierta === 'interaccion' }">
          <div class="list-group list-group-flush ps-3 pt-1">
            <button @click="seleccionar('dialog')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'dialog' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Dialogs
            </button>
            <button @click="seleccionar('form')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'form' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Forms (Formularios)
            </button>
            <button @click="seleccionar('modal')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'modal' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Modals
            </button>
            <button @click="seleccionar('searchbar')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'searchbar' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Search Bars
            </button>
            <button @click="seleccionar('wizard')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'wizard' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Wizards (Pasos)
            </button>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0">
        <h2 class="accordion-header">
          <button 
            class="accordion-button px-2 py-3 text-dark fw-semibold bg-transparent shadow-none" 
            type="button" 
            :class="{ 'collapsed': seccionAbierta !== 'datos' }"
            @click="toggleSeccion('datos')"
          >
            <i class="bi bi-database-fill me-2 text-muted"></i> Gestión de Datos
          </button>
        </h2>
        <div class="accordion-collapse collapse" :class="{ 'show': seccionAbierta === 'datos' }">
          <div class="list-group list-group-flush ps-3 pt-1">
            <button @click="seleccionar('crud')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'crud' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Crud Operations
            </button>
            <button @click="seleccionar('filter')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'filter' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Advanced Filters
            </button>
            <button @click="seleccionar('list')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'list' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> List Views
            </button>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0">
        <h2 class="accordion-header">
          <button 
            class="accordion-button collapsed px-2 py-3 text-dark fw-semibold bg-transparent shadow-none" 
            type="button" 
            :class="{ 'collapsed': seccionAbierta !== 'informativo' }"
            @click="toggleSeccion('informativo')"
          >
            <i class="bi bi-info-circle-fill me-2 text-muted"></i> Informativos
          </button>
        </h2>
        <div class="accordion-collapse collapse" :class="{ 'show': seccionAbierta === 'informativo' }">
          <div class="list-group list-group-flush ps-3 pt-1">
            <button @click="seleccionar('activity')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'activity' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Activity Timelines
            </button>
            <button @click="seleccionar('notification')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'notification' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Notifications (Alertas)
            </button>
            <button @click="seleccionar('profile')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'profile' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> User Profiles
            </button>
            <button @click="seleccionar('report')" :class="['list-group-item list-group-item-action border-0 rounded-2 mb-1 small d-flex align-items-center gap-2', activo === 'report' ? 'active bg-primary' : '']">
              <i class="bi bi-circle-fill" style="font-size: 0.4rem;"></i> Reports & Analytics
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>