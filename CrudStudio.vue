<script setup>
defineProps({
  actionBtnStyle: String,
  showAvatar: Boolean,
  tableCompact: Boolean,
  accentCrudColor: String,
  useAdvancedGridLayout: Boolean,
  crudGap: Number,
  crudPadding: Number,
  crudFitViewport: Boolean,
  crudBorderRadius: Number,
  crudBorderThickness: Number,
  crudBgColor: String,
  crudIsolationShadow: Boolean,
  crudAlignToolbarItems: Boolean,
  crudViewTransitionSpeed: Number,
  restrictCrudBtnSelection: Boolean,
  crudMinWidth: Number,
  useContainLayoutOptim: Boolean
})
</script>

<template>
  <div class="w-100 px-4 custom-crud-wrapper" :style="{ minWidth: crudMinWidth + 'px', contain: useContainLayoutOptim ? 'layout' : 'none' }">
    <div class="mx-auto" 
         :style="{ 
           maxWidth: '640px',
           padding: crudPadding + 'px',
           gap: crudGap + 'px',
           backgroundColor: crudBgColor,
           borderRadius: crudBorderRadius + 'px',
           border: `${crudBorderThickness}px solid #dee2e6`,
           boxShadow: crudIsolationShadow ? '0 10px 25px rgba(0,0,0,0.1)' : 'none',
           height: crudFitViewport ? '350px' : 'auto',
           display: useAdvancedGridLayout ? 'grid' : 'block',
           transition: `all ${crudViewTransitionSpeed}s ease-in-out`
         }"
         :class="{ 'shadow-sm': !crudIsolationShadow }">
         
      <div class="d-flex justify-content-between align-items-center mb-3">
        <h6 class="fw-bold mb-0 text-dark"><i class="bi bi-database-gear text-primary me-2"></i>Usuarios API</h6>
        <button class="btn btn-sm text-white text-xs px-2.5 py-1" :style="{ backgroundColor: accentCrudColor }">
          <i class="bi bi-plus-lg me-1"></i>Nuevo Registro
        </button>
      </div>

      <div class="table-responsive border rounded overflow-hidden">
        <table class="table mb-0 align-middle text-start" :class="{ 'table-sm': tableCompact }">
          <thead class="table-light text-xs" style="font-size: 0.75rem;">
            <tr>
              <th class="ps-3">ID</th>
              <th>Usuario</th>
              <th>Rol</th>
              <th class="text-end pe-3">Acciones</th>
            </tr>
          </thead>
          <tbody class="text-xs" style="font-size: 0.8rem;">
            <tr v-for="(user, idx) in [ {id: '01', name: 'SombraXD', role: 'Admin'}, {id: '02', name: 'DevTecNM', role: 'Developer'} ]" :key="idx">
              <td class="ps-3 text-muted fw-bold">{{ user.id }}</td>
              <td>
                <div class="d-flex align-items-center gap-2">
                  <div v-if="showAvatar" class="rounded-circle bg-secondary bg-opacity-10 d-flex align-items-center justify-content-center fw-bold text-muted text-uppercase" style="width: 24px; height: 24px; font-size: 0.65rem;">
                    {{ user.name[0] }}
                  </div>
                  <span class="fw-semibold text-dark">{{ user.name }}</span>
                </div>
              </td>
              <td><span class="badge bg-light text-secondary border px-2 py-0.5">{{ user.role }}</span></td>
              <td class="text-end pe-3">
                <div class="d-inline-flex gap-1">
                  <button class="btn btn-xs py-0.5 px-1.5" :class="actionBtnStyle === 'icon' ? 'btn-outline-primary border-0' : 'btn-light border'">
                    <i class="bi bi-pencil-square" :class="actionBtnStyle === 'text' ? 'me-1' : ''"></i>
                    <span v-if="actionBtnStyle === 'text'" style="font-size: 0.7rem;">Editar</span>
                  </button>
                  <button class="btn btn-xs py-0.5 px-1.5" :class="actionBtnStyle === 'icon' ? 'btn-outline-danger border-0' : 'btn-danger bg-opacity-10 text-danger border-0'">
                    <i class="bi bi-trash3" :class="actionBtnStyle === 'text' ? 'me-1' : ''"></i>
                    <span v-if="actionBtnStyle === 'text'" style="font-size: 0.7rem;">Borrar</span>
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>