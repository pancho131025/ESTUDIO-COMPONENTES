<script setup>
import { ref, computed } from 'vue'
import Layout from './shared/Layout.vue'
import SidebarMenu from './shared/SidebarMenu.vue'
import WorkspaceCanvas from './shared/WorkspaceCanvas.vue'
import CodeViewer from './shared/CodeViewer.vue'
import PropertyInspector from './shared/PropertyInspector.vue'

// IMPORTACIONES DE COMPONENTES DEL ESTUDIO (STUDIO & PROPERTIES)
import CardStudio from './modules/1_presentation/CardStudio.vue'; import CardProperties from './modules/1_presentation/CardProperties.vue'
import TableStudio from './modules/1_presentation/TableStudio.vue'; import TableProperties from './modules/1_presentation/TableProperties.vue'
import AccordionStudio from './modules/1_presentation/AccordionStudio.vue'; import AccordionProperties from './modules/1_presentation/AccordionProperties.vue'
import DashboardStudio from './modules/1_presentation/DashboardStudio.vue'; import DashboardProperties from './modules/1_presentation/DashboardProperties.vue'
import ChartStudio from './modules/1_presentation/ChartStudio.vue'; import ChartProperties from './modules/1_presentation/ChartProperties.vue'
import CarouselStudio from './modules/1_presentation/CarouselStudio.vue'; import CarouselProperties from './modules/1_presentation/CarouselProperties.vue'
import DataGridStudio from './modules/1_presentation/DataGridStudio.vue'; import DataGridProperties from './modules/1_presentation/DataGridProperties.vue'
import TabStudio from './modules/1_presentation/TabStudio.vue'; import TabProperties from './modules/1_presentation/TabProperties.vue'
import BreadcrumbStudio from './modules/2_navigation/BreadcrumbStudio.vue'; import BreadcrumbProperties from './modules/2_navigation/BreadcrumbProperties.vue'
import NavbarStudio from './modules/2_navigation/NavbarStudio.vue'; import NavbarProperties from './modules/2_navigation/NavbarProperties.vue'
import PaginationStudio from './modules/2_navigation/PaginationStudio.vue'; import PaginationProperties from './modules/2_navigation/PaginationProperties.vue'
import SidebarStudio from './modules/2_navigation/SidebarStudio.vue'; import SidebarProperties from './modules/2_navigation/SidebarProperties.vue'
import DialogStudio from './modules/3_interaction/DialogStudio.vue'; import DialogProperties from './modules/3_interaction/DialogProperties.vue'
import FormStudio from './modules/3_interaction/FormStudio.vue'; import FormProperties from './modules/3_interaction/FormProperties.vue'
import ModalStudio from './modules/3_interaction/ModalStudio.vue'; import ModalProperties from './modules/3_interaction/ModalProperties.vue'
import SearchBarStudio from './modules/3_interaction/SearchBarStudio.vue'; import SearchBarProperties from './modules/3_interaction/SearchBarProperties.vue'
import WizardStudio from './modules/3_interaction/WizardStudio.vue'; import WizardProperties from './modules/3_interaction/WizardProperties.vue'
import CrudStudio from './modules/4_data_management/CrudStudio.vue'; import CrudProperties from './modules/4_data_management/CrudProperties.vue'
import FilterStudio from './modules/4_data_management/FilterStudio.vue'; import FilterProperties from './modules/4_data_management/FilterProperties.vue'
import ListStudio from './modules/4_data_management/ListStudio.vue'; import ListProperties from './modules/4_data_management/ListProperties.vue'
import ActivityStudio from './modules/5_informative/ActivityStudio.vue'; import ActivityProperties from './modules/5_informative/ActivityProperties.vue'
import NotificationStudio from './modules/5_informative/NotificationStudio.vue'; import NotificationProperties from './modules/5_informative/NotificationProperties.vue'
import ProfileStudio from './modules/5_informative/ProfileStudio.vue'; import ProfileProperties from './modules/5_informative/ProfileProperties.vue'
import ReportStudio from './modules/5_informative/ReportStudio.vue'; import ReportProperties from './modules/5_informative/ReportProperties.vue'

const componenteActivo = ref('card')

// --- REPOSITORIO DE DATOS REACTIVOS ---
const cardData = ref({ 
  titulo: 'Zapatillas Runner X', contenido: 'Diseño aerodinámico con amortiguación premium para tus entrenamientos diarios.', textoBoton: 'Comprar Ahora', borderRadius: 12, padding: 20, shadowStyle: 'shadow', bgCard: '#ffffff', textCardColor: '#212529', bgBtn: '#0d6efd', textBtnColor: '#ffffff',
  // Nuevas propiedades
  backdropBlur: 0, hoverScale: false, borderLeftWidth: 0, borderLeftColor: '#0d6efd', aspectRatio: 'auto', boxReflect: false, letterSpacing: 0, backgroundBlendMode: 'normal', textTransform: 'none', lineHeight: 1.5, outlineWidth: 0, transitionDuration: 0.3, maskGradient: false, clipPathStyle: 'none', wordBreakAll: false
})

const dashboardData = ref({ 
  kpiColumnas: 3, bgKpis: '#ffffff', textKpis: '#212529', shadowKpis: 'shadow-sm', accentColor: '#0d6efd',
  // Nuevas propiedades
  gridGap: 16, gridAutoRows: 150, containerQueries: false, placeItems: 'stretch', bgFixed: false, preventOverscroll: false, scrollbarGutterStable: false, columnRuleWidth: 0, columnRuleColor: '#dee2e6', perspective3D: 0, optimizeGPU: false, maxLayoutWidth: 1200, isolateContext: false, blockUserSelect: false, touchPanX: false, lazyRenderContent: false
})

const tableData = ref({ 
  striped: true, hover: true, bordered: true, smallTable: false, paddingCelda: 12, colorCabecera: '#212529', textoCabecera: '#ffffff', colorBorde: '#dee2e6',
  // Nuevas propiedades
  captionSide: 'top', hideEmptyCells: false, tableLayoutFixed: false, verticalAlign: 'middle', preventCellWrap: false, textEllipsis: false, stickyHeader: false, borderCollapseMode: 'collapse', borderSpacing: 0, rowPointerCursor: false, tabularNumbers: false, scrollPaddingTop: 0, outlineOffset: 0, tableAccentColor: '#0d6efd', innerRowShadow: false
})

const dataGridData = ref({ 
  borderStyleGrid: 'rows', zebraStriping: true, headerGradient: false, compactPadding: 10, showFooter: true,
  // Nuevas propiedades
  allowColumnResize: false, preventAccidentalSelect: false, scrollSnapType: 'none', scrollSnapAlign: 'none', isolateGridRender: false, frozenColumnZIndex: 2, gridBgTexture: false, totalRowWeight: 'normal', headerTextShadow: false, lineAcentWidth: 0, lineAcentColor: '#0d6efd', shimmerLoadingEffect: false, inactiveRowOpacity: 1, gridOverflowX: 'auto', gridCaretColor: '#0d6efd', cssRowCounter: false
})

const chartData = ref({ 
  tipoGrafico: 'linea', colorPrimario: '#0d6efd', mostrarRejilla: true, grosorLinea: 3, animarCarga: true,
  // Nuevas propiedades
  strokeDasharray: 'none', strokeDashoffset: 0, strokeWidth: 3, strokeLinecap: 'butt', svgFillColor: 'transparent', transformOrigin: 'center', svgDropShadow: false, transitionTiming: 'linear', ignoreGridClicks: false, nonScalingStroke: false, chartObjectFit: 'fill', colorInterpolation: 'sRGB', shapeRendering: 'auto', pixelatedExport: false, chartMixBlendMode: 'normal'
})

const accordionData = ref({ 
  multiApertura: false, colorEncabezado: '#f8f9fa', colorTextoEncabezado: '#212529', paddingInterno: 16,
  // Nuevas propiedades
  transitionHeightOnly: false, accordionMaxHeight: 500, focusOutlineWidth: 0, focusOutlineColor: '#0d6efd', arrowRotation: 180, roundOuterEdges: false, accordionMarginBottom: 0, scrollMarginTop: 0, paddingInline: 16, headerGradientActive: false, shadowOnlyWhenOpen: false, hideOverflowOnAnimate: false, expandedFontSize: 1, accordionCursor: 'pointer', accordionBorderStyle: 'solid', customListIcon: false
})

const tabData = ref({ 
  tabVariant: 'line', alignTabs: 'start', activeTabColor: '#0d6efd', borderRadiusTabs: 6,
  // Nuevas propiedades
  borderBottomColor: '#dee2e6', elevateTabOnHover: false, distributeEqually: false, tabGap: 4, lockHorizontalTabs: false, tabTextDecoration: 'none', smoothTabScroll: false, innerTopGlow: false, paddingBlock: 12, activeFontWeight: 'normal', tabLetterSpacing: 0, disabledTabOpacity: 0.5, tabPanelTransition: 0.3, tabMinimalistMode: false, tabMaterialDesignCaps: false
})

const carouselData = ref({ 
  autoPlay: true, intervaloCambio: 3000, mostrarIndicadores: true, estiloFlechas: 'circulo',
  // Nuevas propiedades
  scrollSnapMandatory: false, carouselSmoothScroll: false, carouselAspectRatio: '16/9', carouselObjectFit: 'cover', blockCarouselSelect: false, touchActionPanX: false, inactiveGrayscale: 0, inactiveSlideScale: 1, inactiveSlideOpacity: 1, carouselOuterShadow: false, blockClicksOnMoving: false, hideNativeScrollbars: false, carouselIsolateLayers: false, preserve3DContext: false, pauseAutoplayOnHover: false
})

const breadcrumbData = ref({ 
  ejemploRuta: 'Inicio / Proyectos / Base de datos SEPOMEX', colorTexto: '#6c757d',
  // Nuevas propiedades
  separatorContent: "'/'", underlineOnHover: true, disableCurrentPageClicks: true, breadcrumbGap: 8, breadcrumbFontSize: 14, enableColorDepth: false, linkPadding: 4, breadTextTransform: 'none', maxRouteWidth: 150, useEllipsisTruncate: false, iconVerticalAlign: 'middle', breadTransitionDuration: 0.2, currentPageWeight: 'bold'
})

const navbarData = ref({ 
  colorNavbarBg: '#ffffff', colorEnlaces: '#212529', logoTexto: 'SioSi System',
  // Nuevas propiedades
  navbarPosition: 'static', navbarBlur: 0, navbarZIndex: 1000, navbarHeight: 60, navbarJustify: 'space-between', navbarBorderBottomWidth: 1, navbarBorderColor: '#dee2e6', navbarFloatingShadow: false, allowScrollShrink: false, navbarPaddingInline: 24, collapseOnSmallScreens: false, navbarGradientActive: false, navbarMaxWidth: 1400
})

const paginationData = ref({ 
  paginaActual: 1, totalPaginas: 5, colorActivoBtn: '#0d6efd',
  // Nuevas propiedades
  blockTextHighlight: true, forcePerfectSquare: false, pagMinSize: 38, paginationGap: 4, lockDisabledButtons: true, pagBorderRadius: 4, pagActiveWeight: 'bold', useInnerShadowOnActive: false, pagHoverScale: 1.05, cleanAccessOutline: true, pagMarginTop: 16, alternateEdgeBg: false
})

const sidebarData = ref({ 
  colapsado: false, colorSidebarBg: '#212529', colorIconos: '#ffffff',
  // Nuevas propiedades
  sidebarWidth: 260, sidebarTransitionSpeed: 0.3, independentYScroll: true, useThinScrollbar: false, sideBorderRightWidth: 1, sideBorderRightColor: '#343a40', sideOverlapShadow: false, sidebarBlocksGap: 8, lockLabelWrapping: true, useClipTextTruncate: false, hideOffCanvasMobile: false, sideWillChangeWidth: false
})

const dialogData = ref({
  dialogMaxWidth: 420, dialogPadding: 24, dialogBorderRadius: 16, dialogDeepShadow: true, dialogElasticPop: true, dialogCloseOpacity: 0, dialogDiscardScale: 0.85, dialogBackdropBlur: 5, dialogCenterText: true, dialogLineHeight: 1.5, dialogStatusTheme: '#dc3545', dialogButtonsGap: 12, dialogTitleSize: 1.5, blockDialogBtnSelection: true, dialogIsolateContext: true
})

const formData = ref({
  formAccentColor: '#0d6efd', formCaretColor: '#0d6efd', formTextIndent: 4, formFieldsGap: 12, blockDisabledFieldsInteraction: true, formFocusBorderColor: '#0d6efd', formFocusTransitionSpeed: 0.2, formFocusInsetShadow: false, removeNativeFocusOutline: true, formFontFamily: 'sans-serif', formLetterSpacing: 0, cleanNativeSelectors: true, restrictTextareaVertical: true, formInvalidBgColor: '#fff5f5', formForceCaps: false
})

const modalData = ref({
  modalZIndex: 2000, modalIndependentScroll: true, blockBehindScroll: true, modalMaxHeight: 85, modalPerfectCenter: true, modalBackdropBg: '#000000', modalBackdropOpacity: 0.5, modalBackdropBlur: 8, modalSlideUpEntrance: true, modalTransitionDuration: 0.3, modalWidthSize: '600px', modalBorderRadius: 12, modalBorderThickness: 0, modalMassiveShadow: true, modalCustomCloseCursor: false
})

const searchBarData = ref({
  searchBorderRadius: 30, searchPaddingLeft: 40, searchPaddingRight: 40, expandWidthOnFocus: false, searchExpandShadow: true, searchFontSize: 15, searchFontWeight: 'normal', pureWhiteOnType: true, searchUseEllipsis: true, searchCaretColor: '#212529', searchPlaceholderColor: '#6c757d', searchBorderStyle: 'solid'
})

const wizardData = ref({
  useNativeCssCounters: true, progressBarBehindNodes: true, wizardActiveNodeBg: '#0d6efd', wizardPendingNodeBg: '#dee2e6', wizardProgressTransitionSpeed: 0.4, boldActiveLabelOnly: true, wizardNodeBorderStyle: 'solid', pulseActiveNode: true, lockFutureStepsInteraction: true, wizardStepsGap: 16, futureStepsOpacity: 0.4
})

const crudData = ref({
  useAdvancedGridLayout: true, crudGap: 16, crudPadding: 20, crudFitViewport: false, crudBorderRadius: 12, crudBorderThickness: 1, crudBgColor: '#f8f9fa', crudIsolationShadow: true, crudAlignToolbarItems: true, crudViewTransitionSpeed: 0.3, restrictCrudBtnSelection: true, crudMinWidth: 750, useContainLayoutOptim: true
})

const filterData = ref({
  filterPanelLayoutWidth: '100%', filterControlsGap: 12, filterPadding: 14, allowAdvancedCollapse: true, filterCollapseDuration: 0.3, filterBgColor: '#f1f3f5', filterBorderRadius: 8, filterBorderBottomThickness: 1, filterVerticalAlign: 'center', filterFontSize: 13, filterInsetShadowDepth: false, filterFreezeOnLoading: false
})

const listRowData = ref({
  removeNativeListBullets: true, listRowMarginBottom: 8, listRowBorderBottomThickness: 1, enableRowHoverShift: true, listRowHoverShiftDistance: 4, listRowHoverBg: '#e9ecef', listRowPadding: 12, rowInteractiveCursor: true, listDistributeEdges: true, listRowBorderRadius: 6, listRowCardShadow: '0 2px 5px rgba(0,0,0,0.05)', listWillChangeTransform: false
})

const activityData = ref({
  timelineLeft: 12, timelineLineWidth: 3, timelinePaddingLeft: 32, timelineCleanList: true,
  timelineBgColor: '#20c997', timelineBorderSize: 4, timelineTranslateY: 2, timelineMarginBottom: 24,
  timelineFontWeight: 'bold', timelineTextColor: '#6c757d', timelineFadeIn: true
})

const notificationData = ref({
  toastVAlign: 'top', toastHAlign: 'right', toastZIndex: 9999, toastMaxWidth: 350,
  toastBlur: 8, toastRadius: 10, toastBorderColor: '#dc3545', toastOpacity: 1,
  toastGap: 12, toastPadding: 16, toastFontSize: 13, toastInteractiveCursor: true
})

const profileData = ref({
  profileFlexDir: 'column', profileTextAlign: 'center', profileGap: 12, profileObjectFit: 'cover',
  profileBorderThickness: 3, profileNegativeMargin: 48, profileBgPosition: 'center',
  profileRoleFontSize: 14, profileLetterSpacing: 1
})

const reportData = ref({
  reportAvoidPageBreak: true, reportFontFamily: 'Georgia, serif', reportBorderBottom: 2,
  reportLineHeight: 1.6, reportPrintMargin: 30, reportPaddingBlock: 20,
  reportUseResetCounter: true, reportColumnCount: 2, reportColumnGap: 24
})

/*const cardData = ref({ titulo: 'Zapatillas Runner X', contenido: 'Diseño aerodinámico con amortiguación premium para tus entrenamientos diarios.', textoBoton: 'Comprar Ahora', borderRadius: 12, padding: 20, shadowStyle: 'Sombra Media', bgCard: '#ffffff', textCardColor: '#212529', bgBtn: '#0d6efd', textBtnColor: '#ffffff' })
const tableData = ref({ striped: true, hover: true, bordered: true, smallTable: false, paddingCelda: 12, colorCabecera: '#212529', textoCabecera: '#ffffff', colorBorde: '#dee2e6' })
const accordionData = ref({ radiusAcc: 8, colorActiveBg: '#e7f1ff', colorActiveText: '#0d6efd', colorBgHeader: '#f8f9fa', fontSizeAcc: 16 })
const dashboardData = ref({ kpiColumnas: 3, bgKpis: '#ffffff', textKpis: '#212529', shadowKpis: 'Sombra Suave', accentColor: '#0d6efd' })
const chartData = ref({ alturaBarras: 200, colorBarras: '#0d6efd', radioBarras: 6, mostrarGrid: true })
const carouselData = ref({ controlColor: '#000000', mostrarIndicadores: true, darkTheme: false })
const dataGridData = ref({ borderStyleGrid: 'rows', zebraStriping: true, headerGradient: false, compactPadding: 10, showFooter: true })
const tabsData = ref({ tabVariant: 'pills', alignTabs: 'start', activeTabColor: '#0d6efd', borderRadiusTabs: 6 })
const breadcrumbData = ref({ separador: 'chevron', fontSizeBread: 14, uppercaseTabs: false, customColorActive: '#0d6efd' })
const navbarData = ref({ bgNavbar: '#ffffff', textNavbarColor: '#212529', navbarSticky: false, brandBold: true, navSpacing: 8 })
const paginationData = ref({ sizePagi: 'normal', pagiAlignment: 'start', borderRadiusPagi: 4, bgActivePagi: '#0d6efd', textActivePagi: '#ffffff' })
const sidebarData = ref({ sidebarWidth: 240, bgSidebarCustom: '#212529', textSidebarCustom: '#ffffff', compactMode: false })
const dialogData = ref({ dialogType: 'warning', dialogTitle: '¿Eliminar Repositorio?', dialogOpened: true, borderRadiusDialog: 12, okBtnColor: '#dc3545' })
const formData = ref({ inputStyle: 'default', labelPosition: 'vertical', formGutter: 16, focusColor: '#0d6efd' })
const modalData = ref({ modalTitle: 'Agregar Configuración', modalOpened: true, modalSizeWidth: 420, showHeaderBorder: true, bgModalHeader: '#f8f9fa' })
const searchBarData = ref({ barRoundness: 20, showClearBtn: true, showSearchIcon: true, bgSearchInput: 'transparent', borderColorSearch: '#ced4da' })
const wizardData = ref({ wizardStyle: 'numeric', accentWizardColor: '#0d6efd', allowBackStep: true })
const crudData = ref({ actionBtnStyle: 'icon', showAvatar: true, tableCompact: false, accentCrudColor: '#0d6efd' })
const filterData = ref({ filterLayout: 'sidebar', showBadgeCount: true, tagVariantStyle: 'subtle', borderColorFilter: '#dee2e6' })
const listData = ref({ listSpacing: 8, showDivider: true, hoverEffectList: true, listItemRadius: 4 })
const activityData = ref({ timelineStyle: 'left', showIcons: true, accentActivityColor: '#0d6efd' })
const notificationData = ref({ notiPlacement: 'toast', notiTypeStyle: 'info', dismissible: true, glassmorphism: false })
const profileData = ref({ avatarSize: 60, profileCardAlignment: 'left', showStatusIndicator: true, bgHeaderProfile: '#0d6efd' })
const reportData = ref({ showReportHeader: true, gridMetricsColumns: 3, reportTheme: 'corporate' })
*/

// --- COMPOSITOR DINÁMICO DE CSS REAL PARA LAS 5 SECCIONES ---
const cssEnTiempoReal = computed(() => {
  let shadowMapping = { 'shadow-none': 'none', 'shadow-sm': '0 .125rem .25rem rgba(0,0,0,.075)', 'shadow': '0 .5rem 1rem rgba(0,0,0,.15)', 'shadow-lg': '0 1rem 3rem rgba(0,0,0,.175)' }
  
  if (componenteActivo.value === 'card') {
    return `.custom-card {\n  background-color: ${cardData.value.bgCard};\n  color: ${cardData.value.textCardColor};\n  border-radius: ${cardData.value.borderRadius}px;\n  padding: ${cardData.value.padding}px;\n  box-shadow: ${shadowMapping[cardData.value.shadowStyle] || 'none'};\n  backdrop-filter: blur(${cardData.value.backdropBlur}px);\n  border-left: ${cardData.value.borderLeftWidth}px solid ${cardData.value.borderLeftColor};\n  aspect-ratio: ${cardData.value.aspectRatio};\n  -webkit-box-reflect: ${cardData.value.boxReflect ? 'below 4px linear-gradient(transparent, rgba(0,0,0,0.15))' : 'none'};\n  background-blend-mode: ${cardData.value.backgroundBlendMode};\n  clip-path: ${cardData.value.clipPathStyle};\n  word-break: ${cardData.value.wordBreakAll ? 'break-all' : 'normal'};\n  outline: ${cardData.value.outlineWidth}px solid rgba(13,110,253,0.5);\n  transition: transform ${cardData.value.transitionDuration}s ease;\n  mask-image: ${cardData.value.maskGradient ? 'linear-gradient(to bottom, black 80%, transparent)' : 'none'};\n}\n.custom-card:hover {\n  transform: ${cardData.value.hoverScale ? 'scale(1.02)' : 'none'};\n}\n.custom-card-title {\n  letter-spacing: ${cardData.value.letterSpacing}px;\n  text-transform: ${cardData.value.textTransform};\n}\n.custom-card-body {\n  line-height: ${cardData.value.lineHeight};\n}\n.custom-card-btn {\n  background-color: ${cardData.value.bgBtn};\n  color: ${cardData.value.textBtnColor};\n}`
  }
  
  if (componenteActivo.value === 'dashboard') {
    return `.custom-dashboard {\n  display: grid;\n  gap: ${dashboardData.value.gridGap}px;\n  grid-auto-rows: ${dashboardData.value.gridAutoRows}px;\n  container-type: ${dashboardData.value.containerQueries ? 'inline-size' : 'normal'};\n  place-items: ${dashboardData.value.placeItems};\n  background-attachment: ${dashboardData.value.bgFixed ? 'fixed' : 'scroll'};\n  overscroll-behavior: ${dashboardData.value.preventOverscroll ? 'contain' : 'auto'};\n  scrollbar-gutter: ${dashboardData.value.scrollbarGutterStable ? 'stable' : 'auto'};\n  column-rule: ${dashboardData.value.columnRuleWidth}px solid ${dashboardData.value.columnRuleColor};\n  perspective: ${dashboardData.value.perspective3D}px;\n  max-width: ${dashboardData.value.maxLayoutWidth}px;\n  isolation: ${dashboardData.value.isolateContext ? 'isolate' : 'auto'};\n  user-select: ${dashboardData.value.blockUserSelect ? 'none' : 'auto'};\n  touch-action: ${dashboardData.value.touchPanX ? 'pan-x' : 'auto'};\n  content-visibility: ${dashboardData.value.lazyRenderContent ? 'auto' : 'visible'};\n}\n.kpi-card {\n  background-color: ${dashboardData.value.bgKpis};\n  color: ${dashboardData.value.textKpis};\n  box-shadow: ${shadowMapping[dashboardData.value.shadowKpis] || 'none'};\n  border-left: 4px solid ${dashboardData.value.accentColor};\n  will-change: ${dashboardData.value.optimizeGPU ? 'transform, opacity' : 'auto'};\n}`
  }
  
  if (componenteActivo.value === 'table') {
    return `.custom-table {\n  caption-side: ${tableData.value.captionSide};\n  table-layout: ${tableData.value.tableLayoutFixed ? 'fixed' : 'auto'};\n  border-collapse: ${tableData.value.borderCollapseMode};\n  border-spacing: ${tableData.value.borderSpacing}px;\n  scroll-padding-top: ${tableData.value.scrollPaddingTop}px;\n  accent-color: ${tableData.value.tableAccentColor};\n}\n.custom-table th {\n  background-color: ${tableData.value.colorCabecera};\n  color: ${tableData.value.textoCabecera};\n  position: ${tableData.value.stickyHeader ? 'sticky' : 'static'};\n  top: 0;\n}\n.custom-table td {\n  padding: ${tableData.value.paddingCelda}px;\n  border-color: ${tableData.value.colorBorde};\n  vertical-align: ${tableData.value.verticalAlign};\n  white-space: ${tableData.value.preventCellWrap ? 'nowrap' : 'normal'};\n  text-overflow: ${tableData.value.textEllipsis ? 'ellipsis' : 'clip'};\n  outline-offset: ${tableData.value.outlineOffset}px;\n}\n.custom-table tr {\n  cursor: ${tableData.value.rowPointerCursor ? 'pointer' : 'default'};\n}\n.custom-table tr:font-variant-numeric {\n  font-variant-numeric: ${tableData.value.tabularNumbers ? 'tabular-nums' : 'normal'};\n}\n.custom-table tr:active {\n  box-shadow: ${tableData.value.innerRowShadow ? 'inset 0 0 8px rgba(0,0,0,0.15)' : 'none'};\n}\n.custom-table td:empty {\n  visibility: ${tableData.value.hideEmptyCells ? 'hidden' : 'visible'};\n}`
  }
  
  if (componenteActivo.value === 'datagrid') {
    return `.custom-datagrid {\n  scroll-snap-type: ${dataGridData.value.scrollSnapType};\n  contain: ${dataGridData.value.isolateGridRender ? 'strict' : 'none'};\n  overflow-x: ${dataGridData.value.gridOverflowX};\n  counter-reset: ${dataGridData.value.cssRowCounter ? 'row-counter' : 'none'};\n}\n.datagrid-header {\n  text-shadow: ${dataGridData.value.headerTextShadow ? '1px 1px 2px rgba(0,0,0,0.2)' : 'none'};\n  user-select: ${dataGridData.value.preventAccidentalSelect ? 'none' : 'auto'};\n  resize: ${dataGridData.value.allowColumnResize ? 'horizontal' : 'none'};\n}\n.datagrid-cell {\n  padding: ${dataGridData.value.compactPadding}px;\n  scroll-snap-align: ${dataGridData.value.scrollSnapAlign};\n  caret-color: ${dataGridData.value.gridCaretColor};\n  border-inline-start: ${dataGridData.value.lineAcentWidth}px solid ${dataGridData.value.lineAcentColor};\n}\n.datagrid-row-inactive {\n  opacity: ${dataGridData.value.inactiveRowOpacity};\n}\n.datagrid-row-total {\n  font-weight: ${dataGridData.value.totalRowWeight};\n}\n.datagrid-frozen-col {\n  position: sticky;\n  left: 0;\n  z-index: ${dataGridData.value.frozenColumnZIndex};\n}\n.datagrid-shimmer-loading {\n  animation: ${dataGridData.value.shimmerLoadingEffect ? 'shimmer-pulse 1.5s infinite linear' : 'none'};\n}\n.datagrid-row-inc::before {\n  content: ${dataGridData.value.cssRowCounter ? 'counter(row-counter)' : '""'};\n  counter-increment: row-counter;\n}`
  }

  if (componenteActivo.value === 'chart') {
    return `.custom-chart-svg {\n  object-fit: ${chartData.value.chartObjectFit};\n  color-interpolation: ${chartData.value.colorInterpolation};\n  shape-rendering: ${chartData.value.shapeRendering};\n  image-rendering: ${chartData.value.pixelatedExport ? 'pixelated' : 'auto'};\n  mix-blend-mode: ${chartData.value.chartMixBlendMode};\n}\n.chart-line-path {\n  stroke-dasharray: ${chartData.value.strokeDasharray};\n  stroke-dashoffset: ${chartData.value.strokeDashoffset}px;\n  stroke-width: ${chartData.value.strokeWidth}px;\n  stroke-linecap: ${chartData.value.strokeLinecap};\n  fill: ${chartData.value.svgFillColor};\n  transform-origin: ${chartData.value.transformOrigin};\n  filter: ${chartData.value.svgDropShadow ? 'drop-shadow(0px 4px 3px rgba(0,0,0,0.3))' : 'none'};\n  transition: all 0.5s ${chartData.value.transitionTiming};\n  vector-effect: ${chartData.value.nonScalingStroke ? 'non-scaling-stroke' : 'none'};\n}\n.chart-grid-floor {\n  pointer-events: ${chartData.value.ignoreGridClicks ? 'none' : 'auto'};\n}`
  }

  if (componenteActivo.value === 'accordion') {
    return `.custom-accordion-item {\n  margin-bottom: ${accordionData.value.accordionMarginBottom}px;\n  scroll-margin-top: ${accordionData.value.scrollMarginTop}px;\n  border-style: ${accordionData.value.accordionBorderStyle};\n  box-shadow: ${accordionData.value.shadowOnlyWhenOpen ? 'var(--open-shadow, none)' : 'none'};\n}\n.custom-accordion-item:first-of-type, .custom-accordion-item:last-of-type {\n  border-radius: ${accordionData.value.roundOuterEdges ? '8px' : '0px'};\n}\n.accordion-header-btn {\n  padding-inline: ${accordionData.value.paddingInline}px;\n  cursor: ${accordionData.value.accordionCursor};\n  background: ${accordionData.value.headerGradientActive ? 'linear-gradient(to right, #f8f9fa, #e9ecef)' : 'transparent'};\n}\n.accordion-header-btn:focus {\n  outline: ${accordionData.value.focusOutlineWidth}px solid ${accordionData.value.focusOutlineColor};\n}\n.accordion-arrow-icon {\n  transform: rotate(${accordionData.value.arrowRotation}deg);\n  transition: transform 0.3s ease;\n}\n.accordion-body-collapse {\n  max-height: ${accordionData.value.accordionMaxHeight}px;\n  transition-property: ${accordionData.value.transitionHeightOnly ? 'max-height' : 'all'};\n  overflow: ${accordionData.value.hideOverflowOnAnimate ? 'hidden' : 'visible'};\n  font-size: ${accordionData.value.expandedFontSize}rem;\n  list-style-type: ${accordionData.value.customListIcon ? 'square' : 'initial'};\n}`
  }

  if (componenteActivo.value === 'tabs') {
    return `.custom-tab-nav {\n  border-bottom: 2px solid ${tabData.value.borderBottomColor};\n  gap: ${tabData.value.tabGap}px;\n  white-space: ${tabData.value.lockHorizontalTabs ? 'nowrap' : 'normal'};\n  scroll-behavior: ${tabData.value.smoothTabScroll ? 'smooth' : 'auto'};\n  border-style: ${tabData.value.tabMinimalistMode ? 'none' : 'solid'};\n}\n.tab-trigger-btn {\n  flex-grow: ${tabData.value.distributeEqually ? '1' : '0'};\n  padding-block: ${tabData.value.paddingBlock}px;\n  letter-spacing: ${tabData.value.tabLetterSpacing}px;\n  text-transform: ${tabData.value.tabMaterialDesignCaps ? 'uppercase' : 'none'};\n  transition: all 0.2s ease;\n}\n.tab-trigger-btn:hover {\n  transform: ${tabData.value.elevateTabOnHover ? 'translateY(-3px)' : 'none'};\n}\n.tab-trigger-btn.active {\n  font-weight: ${tabData.value.activeFontWeight};\n  text-decoration: ${tabData.value.tabTextDecoration};\n  box-shadow: ${tabData.value.innerTopGlow ? 'inset 0 3px 0 #0d6efd' : 'none'};\n}\n.tab-trigger-btn.disabled {\n  opacity: ${tabData.value.disabledTabOpacity};\n}\n.custom-tab-panel {\n  transition: opacity ${tabData.value.tabPanelTransition}s ease-in-out;\n}`
  }

  if (componenteActivo.value === 'carousel') {
    return `.custom-carousel-wrapper {\n  aspect-ratio: ${carouselData.value.carouselAspectRatio};\n  box-shadow: ${carouselData.value.carouselOuterShadow ? '0 10px 25px rgba(0,0,0,0.2)' : 'none'};\n  scrollbar-width: ${carouselData.value.hideNativeScrollbars ? 'none' : 'auto'};\n  isolation: ${carouselData.value.carouselIsolateLayers ? 'isolate' : 'auto'};\n  transform-style: ${carouselData.value.preserve3DContext ? 'preserve-3d' : 'flat'};\n}\n.carousel-track-viewport {\n  scroll-snap-type: ${carouselData.value.scrollSnapMandatory ? 'x mandatory' : 'none'};\n  scroll-behavior: ${carouselData.value.carouselSmoothScroll ? 'smooth' : 'auto'};\n  touch-action: ${carouselData.value.touchActionPanX ? 'pan-x' : 'auto'};\n  user-select: ${carouselData.value.blockCarouselSelect ? 'none' : 'auto'};\n}\n.carousel-slide-item {\n  object-fit: ${carouselData.value.carouselObjectFit};\n  pointer-events: ${carouselData.value.blockClicksOnMoving ? 'none' : 'auto'};\n  animation-play-state: ${carouselData.value.pauseAutoplayOnHover ? 'paused' : 'running'};\n  transition: all 0.4s ease;\n}\n.carousel-slide-item.inactive {\n  filter: grayscale(${carouselData.value.inactiveGrayscale}%);\n  transform: scale(${carouselData.value.inactiveSlideScale});\n  opacity: ${carouselData.value.inactiveSlideOpacity};\n}`
  }

  if (componenteActivo.value === 'breadcrumb') {
    return `.custom-breadcrumbs {\n  display: inline-flex;\n  align-items: center;\n  gap: ${breadcrumbData.value.breadcrumbGap}px;\n  font-size: ${breadcrumbData.value.breadcrumbFontSize}px;\n}\n.breadcrumb-link {\n  padding: ${breadcrumbData.value.linkPadding}px;\n  text-transform: ${breadcrumbData.value.breadTextTransform};\n  vertical-align: ${breadcrumbData.value.iconVerticalAlign};\n  transition: color ${breadcrumbData.value.breadTransitionDuration}s ease;\n}\n.breadcrumb-link:hover {\n  text-decoration: ${breadcrumbData.value.underlineOnHover ? 'underline' : 'none'};\n}\n.breadcrumb-link.historical {\n  color: ${breadcrumbData.value.enableColorDepth ? 'rgba(108, 117, 125, 0.65)' : 'inherit'};\n}\n.breadcrumb-link.current-page {\n  font-weight: ${breadcrumbData.value.currentPageWeight};\n  pointer-events: ${breadcrumbData.value.disableCurrentPageClicks ? 'none' : 'auto'};\n}\n.breadcrumb-route-text {\n  display: inline-block;\n  max-width: ${breadcrumbData.value.maxRouteWidth}px;\n  overflow: ${breadcrumbData.value.useEllipsisTruncate ? 'hidden' : 'visible'};\n  text-overflow: ${breadcrumbData.value.useEllipsisTruncate ? 'ellipsis' : 'clip'};\n  white-space: nowrap;\n}\n.breadcrumb-item::after {\n  content: ${breadcrumbData.value.separatorContent};\n  margin-left: ${breadcrumbData.value.breadcrumbGap}px;\n}`
  }

  if (componenteActivo.value === 'navbar') {
    return `.custom-navbar {\n  position: ${navbarData.value.navbarPosition};\n  top: 0; left: 0;\n  z-index: ${navbarData.value.navbarZIndex};\n  height: ${navbarData.value.navbarHeight}px;\n  display: flex;\n  align-items: center;\n  justify-content: ${navbarData.value.navbarJustify};\n  padding-inline: ${navbarData.value.navbarPaddingInline}px;\n  border-bottom: ${navbarData.value.navbarBorderBottomWidth}px solid ${navbarData.value.navbarBorderColor};\n  box-shadow: ${navbarData.value.navbarFloatingShadow ? '0 4px 12px rgba(0,0,0,0.08)' : 'none'};\n  backdrop-filter: blur(${navbarData.value.navbarBlur}px);\n  background: ${navbarData.value.navbarGradientActive ? 'linear-gradient(135deg, ' + navbarData.value.colorNavbarBg + ', #f8f9fa)' : navbarData.value.colorNavbarBg};\n  flex-wrap: ${navbarData.value.collapseOnSmallScreens ? 'wrap' : 'nowrap'};\n  transition: all 0.3s ease;\n}\n.navbar-container-limit {\n  width: 100%;\n  max-width: ${navbarData.value.navbarMaxWidth}px;\n  line-height: ${navbarData.value.navbarHeight}px;\n}\n.navbar-shrinked {\n  height: ${navbarData.value.allowScrollShrink ? 'calc(' + navbarData.value.navbarHeight + 'px - 15px)' : navbarData.value.navbarHeight + 'px'};\n}`
  }

  if (componenteActivo.value === 'pagination') {
    return `.custom-pagination {\n  display: inline-flex;\n  align-items: center;\n  gap: ${paginationData.value.paginationGap}px;\n  margin-top: ${paginationData.value.pagMarginTop}px;\n  user-select: ${paginationData.value.blockTextHighlight ? 'none' : 'auto'};\n}\n.pagination-item-btn {\n  min-width: ${paginationData.value.pagMinSize}px;\n  border-radius: ${paginationData.value.pagBorderRadius}px;\n  text-align: center;\n  transition: transform 0.2s cubic-bezier(0.2, 0.8, 0.2, 1), background-color 0.2s ease;\n  aspect-ratio: ${paginationData.value.forcePerfectSquare ? '1' : 'auto'};\n}\n.pagination-item-btn:hover {\n  transform: scale(${paginationData.value.pagHoverScale});\n}\n.pagination-item-btn:focus {\n  outline: ${paginationData.value.cleanAccessOutline ? '3px solid rgba(13,110,253,0.4)' : 'none'};\n}\n.pagination-item-btn.active {\n  font-weight: ${paginationData.value.pagActiveWeight};\n}\n.pagination-item-btn.active:active {\n  box-shadow: ${paginationData.value.useInnerShadowOnActive ? 'inset 0 2px 4px rgba(0,0,0,0.2)' : 'none'};\n}\n.pagination-item-btn.disabled {\n  pointer-events: ${paginationData.value.lockDisabledButtons ? 'none' : 'auto'};\n}\n.pagination-edge-control {\n  background-color: ${paginationData.value.alternateEdgeBg ? '#e9ecef' : 'transparent'};\n}`
  }

  if (componenteActivo.value === 'sidebar') {
    return `.custom-sidebar {\n  width: ${sidebarData.value.sidebarWidth}px;\n  min-width: ${sidebarData.value.sidebarWidth}px;\n  height: 100vh;\n  position: sticky;\n  top: 0; left: 0;\n  display: flex;\n  flex-direction: column;\n  gap: ${sidebarData.value.sidebarBlocksGap}px;\n  border-right: ${sidebarData.value.sideBorderRightWidth}px solid ${sidebarData.value.sideBorderRightColor};\n  box-shadow: ${sidebarData.value.sideOverlapShadow ? '4px 0 15px rgba(0,0,0,0.15)' : 'none'};\n  overflow-y: ${sidebarData.value.independentYScroll ? 'auto' : 'hidden'};\n  scrollbar-width: ${sidebarData.value.useThinScrollbar ? 'thin' : 'auto'};\n  transition: width ${sidebarData.value.sidebarTransitionSpeed}s cubic-bezier(0.4, 0, 0.2, 1);\n  will-change: ${sidebarData.value.sideWillChangeWidth ? 'width' : 'auto'};\n}\n.sidebar-menu-link-text {\n  white-space: ${sidebarData.value.lockLabelWrapping ? 'nowrap' : 'normal'};\n  text-overflow: ${sidebarData.value.useClipTextTruncate ? 'clip' : 'ellipsis'};\n  overflow: hidden;\n}\n@media (max-width: 768px) {\n  .custom-sidebar {\n    transform: ${sidebarData.value.hideOffCanvasMobile ? 'translateX(-100%)' : 'none'};\n  }\n}`
  }
  
  if (componenteActivo.value === 'dialog') {
    return `.custom-dialog-overlay {\n  position: fixed; inset: 0;\n  z-index: 9999;\n  display: flex; align-items: center; justify-content: center;\n  backdrop-filter: blur(${dialogData.value.dialogBackdropBlur}px);\n  isolation: ${dialogData.value.dialogIsolateContext ? 'isolate' : 'auto'};\n}\n.custom-dialog-box {\n  max-width: ${dialogData.value.dialogMaxWidth}px;\n  padding: ${dialogData.value.dialogPadding}px;\n  border-radius: ${dialogData.value.dialogBorderRadius}px;\n  text-align: ${dialogData.value.dialogCenterText ? 'center' : 'left'};\n  border-top: 5px solid ${dialogData.value.dialogStatusTheme};\n  box-shadow: ${dialogData.value.dialogDeepShadow ? '0 20px 25px -5px rgba(0,0,0,0.2), 0 10px 10px -5px rgba(0,0,0,0.1)' : 'none'};\n  animation: ${dialogData.value.dialogElasticPop ? 'dialogPopAnim 0.4s cubic-bezier(0.34, 1.56, 0.64, 1)' : 'none'};\n  line-height: ${dialogData.value.dialogLineHeight};\n}\n.dialog-title {\n  font-size: ${dialogData.value.dialogTitleSize}rem;\n}\n.dialog-btn-group {\n  display: flex;\n  gap: ${dialogData.value.dialogButtonsGap}px;\n  user-select: ${dialogData.value.blockDialogBtnSelection ? 'none' : 'auto'};\n}\n@keyframes dialogPopAnim {\n  0% { transform: scale(${dialogData.value.dialogDiscardScale}); opacity: ${dialogData.value.dialogCloseOpacity}; }\n  100% { transform: scale(1); opacity: 1; }\n}`
  }

  if (componenteActivo.value === 'form') {
    return `.custom-form-wrapper {\n  accent-color: ${formData.value.formAccentColor};\n  display: flex; flex-direction: column;\n  row-gap: ${formData.value.formFieldsGap}px;\n  font-family: ${formData.value.formFontFamily}, sans-serif;\n}\n.form-input-control {\n  caret-color: ${formData.value.formCaretColor};\n  text-indent: ${formData.value.formTextIndent}px;\n  letter-spacing: ${formData.value.formLetterSpacing}px;\n  text-transform: ${formData.value.formForceCaps ? 'uppercase' : 'none'};\n  appearance: ${formData.value.cleanNativeSelectors ? 'none' : 'auto'};\n  transition: all ${formData.value.formFocusTransitionSpeed}s ease-in-out;\n}\n.form-input-control:focus {\n  outline: ${formData.value.removeNativeFocusOutline ? 'none' : 'auto'};\n  border-color: ${formData.value.formFocusBorderColor};\n  box-shadow: ${formData.value.formFocusInsetShadow ? 'inset 0 2px 4px rgba(0,0,0,0.15)' : 'none'};\n}\n.form-input-control:invalid {\n  background-color: ${formData.value.formInvalidBgColor};\n}\n.form-input-control:disabled {\n  pointer-events: ${formData.value.blockDisabledFieldsInteraction ? 'none' : 'auto'};\n}\n.form-textarea-control {\n  resize: ${formData.value.restrictTextareaVertical ? 'vertical' : 'both'};\n}`
  }

  if (componenteActivo.value === 'modal') {
    return `.custom-modal-overlay {\n  position: fixed; inset: 0;\n  z-index: ${modalData.value.modalZIndex};\n  display: ${modalData.value.modalPerfectCenter ? 'flex' : 'block'};\n  align-items: center; justify-content: center;\n  background-color: ${modalData.value.modalBackdropBg}80;\n  backdrop-filter: blur(${modalData.value.modalBackdropBlur}px);\n  overscroll-behavior: ${modalData.value.blockBehindScroll ? 'contain' : 'auto'};\n}\n.custom-modal-container {\n  width: ${modalData.value.modalWidthSize};\n  max-height: ${modalData.value.modalMaxHeight}vh;\n  overflow-y: ${modalData.value.modalIndependentScroll ? 'auto' : 'hidden'};\n  border: ${modalData.value.modalBorderThickness}px solid rgba(255,255,255,0.1);\n  border-radius: ${modalData.value.modalBorderRadius}px;\n  box-shadow: ${modalData.value.modalMassiveShadow ? '0 25px 50px -12px rgba(0,0,0,0.4)' : 'none'};\n  animation: ${modalData.value.modalSlideUpEntrance ? 'modalSlideUp 0.35s cubic-bezier(0.16, 1, 0.3, 1)' : 'none'};\n  transition: opacity ${modalData.value.modalTransitionDuration}s ease;\n}\n.modal-close-btn {\n  cursor: ${modalData.value.modalCustomCloseCursor ? 'not-allowed' : 'pointer'};\n}\n@keyframes modalSlideUp {\n  0% { transform: translateY(30px); opacity: 0; }\n  100% { transform: translateY(0); opacity: 1; }\n}`
  }

  if (componenteActivo.value === 'searchbar') {
    return `.custom-search-container {\n  width: 100%;\n  position: relative;\n}\n.search-input-field {\n  width: 100%;\n  border-radius: ${searchBarData.value.searchBorderRadius}px;\n  padding-left: ${searchBarData.value.searchPaddingLeft}px;\n  padding-right: ${searchBarData.value.searchPaddingRight}px;\n  font-size: ${searchBarData.value.searchFontSize}px;\n  font-weight: ${searchBarData.value.searchFontWeight};\n  caret-color: ${searchBarData.value.searchCaretColor};\n  border-style: ${searchBarData.value.searchBorderStyle};\n  text-overflow: ${searchBarData.value.searchUseEllipsis ? 'ellipsis' : 'clip'};\n  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);\n}\n.search-input-field:focus {\n  box-shadow: ${searchBarData.value.searchExpandShadow ? '0 0 0 4px rgba(13,110,253,0.25)' : 'none'};\n  width: ${searchBarData.value.expandWidthOnFocus ? '105%' : '100%'};\n}\n.search-input-field:not(:placeholder-shown) {\n  background-color: ${searchBarData.value.pureWhiteOnType ? '#ffffff' : 'inherit'};\n}\n.search-input-field::placeholder {\n  color: ${searchBarData.value.searchPlaceholderColor};\n}`
  }

  if (componenteActivo.value === 'wizard') {
    return `.custom-wizard-stepper {\n  display: flex;\n  justify-content: space-between;\n  position: relative;\n  gap: ${wizardData.value.wizardStepsGap}px;\n  counter-reset: ${wizardData.value.useNativeCssCounters ? 'wizard-step' : 'none'};\n}\n.wizard-progress-bar-back {\n  position: ${wizardData.value.progressBarBehindNodes ? 'absolute' : 'static'};\n  top: 50%; left: 0; right: 0;\n  height: 4px; z-index: 1;\n  transition: width ${wizardData.value.wizardProgressTransitionSpeed}s ease-in-out;\n}\n.wizard-step-node {\n  position: relative;\n  z-index: 5;\n  border-style: ${wizardData.value.wizardNodeBorderStyle};\n}\n.wizard-step-node.active {\n  background-color: ${wizardData.value.wizardActiveNodeBg};\n  animation: ${wizardData.value.pulseActiveNode ? 'wizardPulseNode 1.5s infinite alternate' : 'none'};\n}\n.wizard-step-node.pending {\n  background-color: ${wizardData.value.wizardPendingNodeBg};\n  opacity: ${wizardData.value.futureStepsOpacity};\n  pointer-events: ${wizardData.value.lockFutureStepsInteraction ? 'none' : 'auto'};\n}\n.wizard-label {\n  text-align: center;\n  font-weight: ${wizardData.value.boldActiveLabelOnly ? 'bold' : 'normal'};\n}\n.wizard-step-node::before {\n  ${wizardData.value.useNativeCssCounters ? "counter-increment: wizard-step; content: counter(wizard-step);" : ""}\n}\n@keyframes wizardPulseNode {\n  0% { transform: scale(1); }\n  100% { transform: scale(1.08); }\n}`
  }

    if (componenteActivo.value === 'crud') {
    return `.custom-crud-container {\n  display: ${crudData.value.useAdvancedGridLayout ? 'grid' : 'block'};\n  grid-template-areas: "header header" "sidebar content";\n  gap: ${crudData.value.crudGap}px;\n  padding: ${crudData.value.crudPadding}px;\n  height: ${crudData.value.crudFitViewport ? '100%' : 'auto'};\n  overflow: ${crudData.value.crudFitViewport ? 'hidden' : 'visible'};\n  border-radius: ${crudData.value.crudBorderRadius}px;\n  border: ${crudData.value.crudBorderThickness}px solid #dee2e6;\n  background-color: ${crudData.value.crudBgColor};\n  box-shadow: ${crudData.value.crudIsolationShadow ? '0 4px 20px rgba(0,0,0,0.05)' : 'none'};\n  min-width: ${crudData.value.crudMinWidth}px;\n  contain: ${crudData.value.useContainLayoutOptim ? 'layout' : 'none'};\n}\n.crud-toolbar {\n  display: flex;\n  align-items: ${crudData.value.crudAlignToolbarItems ? 'center' : 'stretch'};\n}\n.crud-view-toggleable {\n  transition: all ${crudData.value.crudViewTransitionSpeed}s ease-in-out;\n}\n.crud-interactive-elements {\n  user-select: ${crudData.value.restrictCrudBtnSelection ? 'none' : 'auto'};\n}`
  }

  if (componenteActivo.value === 'filter') {
    return `.custom-filter-panel {\n  display: flex;\n  flex-wrap: wrap;\n  width: ${filterData.value.filterPanelLayoutWidth};\n  gap: ${filterData.value.filterControlsGap}px;\n  padding: ${filterData.value.filterPadding}px;\n  background-color: ${filterData.value.filterBgColor};\n  border-radius: ${filterData.value.filterBorderRadius}px;\n  border-bottom: ${filterData.value.filterBorderBottomThickness}px solid #ced4da;\n  align-items: ${filterData.value.filterVerticalAlign};\n  box-shadow: ${filterData.value.filterInsetShadowDepth ? 'inset 0 2px 4px rgba(0,0,0,0.06)' : 'none'};\n  opacity: ${filterData.value.filterFreezeOnLoading ? '0.6' : '1'};\n  pointer-events: ${filterData.value.filterFreezeOnLoading ? 'none' : 'auto'};\n  max-height: ${filterData.value.allowAdvancedCollapse ? '500px' : 'none'};\n  transition: max-height ${filterData.value.filterCollapseDuration}s cubic-bezier(0.4, 0, 0.2, 1);\n  overflow: hidden;\n}\n.filter-label-text {\n  font-size: ${filterData.value.filterFontSize}px;\n}`
  }

  if (componenteActivo.value === 'list') {
    return `.custom-list-view-wrapper {\n  display: flex;\n  flex-direction: column;\n  list-style: ${listRowData.value.removeNativeListBullets ? 'none' : 'disc'};\n}\n.list-row-item {\n  display: flex;\n  align-items: center;\n  justify-content: ${listRowData.value.listDistributeEdges ? 'space-between' : 'flex-start'};\n  margin-bottom: ${listRowData.value.listRowMarginBottom}px;\n  border-bottom: ${listRowData.value.listRowBorderBottomThickness}px solid #e9ecef;\n  padding: ${listRowData.value.listRowPadding}px;\n  cursor: ${listRowData.value.rowInteractiveCursor ? 'pointer' : 'default'};\n  border-radius: ${listRowData.value.listRowBorderRadius}px;\n  box-shadow: ${listRowData.value.listRowCardShadow};\n  overflow: hidden;\n  transition: transform 0.25s cubic-bezier(0.25, 0.46, 0.45, 0.94), background-color 0.2s ease;\n  will-change: ${listRowData.value.listWillChangeTransform ? 'transform' : 'auto'};\n}\n.list-row-item:hover {\n  background-color: ${listRowData.value.listRowHoverBg};\n  transform: ${listRowData.value.enableRowHoverShift ? 'translateX(' + listRowData.value.listRowHoverShiftDistance + 'px)' : 'none'};\n}`
  }

  if (componenteActivo.value === 'activity') {
    return `.custom-timeline-container {\n  position: relative;\n  list-style: ${activityData.value.timelineCleanList ? 'none' : 'disc'};\n  padding-left: ${activityData.value.timelinePaddingLeft}px;\n}\n.custom-timeline-container::before {\n  content: "";\n  position: absolute;\n  left: ${activityData.value.timelineLeft}px;\n  width: ${activityData.value.timelineLineWidth}px;\n  background-color: #dee2e6;\n  top: 0;\n  bottom: 0;\n}\n.timeline-event-row {\n  position: relative;\n  margin-bottom: ${activityData.value.timelineMarginBottom}px;\n  animation: ${activityData.value.timelineFadeIn ? 'fade-in 0.5s ease forwards' : 'none'};\n}\n.timeline-node-bullet {\n  position: absolute;\n  left: -${activityData.value.timelinePaddingLeft - activityData.value.timelineLeft}px;\n  width: 16px;\n  height: 16px;\n  border-radius: 50%;\n  border: ${activityData.value.timelineBorderSize}px solid #ffffff;\n  background-color: ${activityData.value.timelineBgColor};\n  transform: translateY(${activityData.value.timelineTranslateY}px);\n}\n.timeline-event-timestamp {\n  font-weight: ${activityData.value.timelineFontWeight};\n}\n.timeline-event-description {\n  color: ${activityData.value.timelineTextColor};\n}\n@keyframes fade-in {\n  from { opacity: 0; transform: translateY(5px); }\n  to { opacity: 1; transform: translateY(0); }\n}`;
  }

  if (componenteActivo.value === 'notification') {
    return `.custom-toast-alert {\n  position: fixed;\n  ${notificationData.value.toastVAlign}: 20px;\n  ${notificationData.value.toastHAlign}: 20px;\n  z-index: ${notificationData.value.toastZIndex};\n  max-width: ${notificationData.value.toastMaxWidth}px;\n  backdrop-filter: blur(${notificationData.value.toastBlur}px);\n  border-left: 5px solid ${notificationData.value.toastBorderColor};\n  box-shadow: 0 12px 30px rgba(0,0,0,0.12);\n  display: flex;\n  align-items: center;\n  gap: ${notificationData.value.toastGap}px;\n  border-radius: ${notificationData.value.toastRadius}px;\n  cursor: ${notificationData.value.toastInteractiveCursor ? 'pointer' : 'default'};\n  opacity: ${notificationData.value.toastOpacity};\n  padding: ${notificationData.value.toastPadding}px;\n  font-size: ${notificationData.value.toastFontSize}px;\n  animation: slide-in 0.35s cubic-bezier(0.16, 1, 0.3, 1);\n}\n@keyframes slide-in {\n  from { transform: translateX(50px); opacity: 0; }\n  to { transform: translateX(0); opacity: 1; }\n}`;
  }

  if (componenteActivo.value === 'profile') {
    return `.custom-profile-card {\n  display: flex;\n  flex-direction: ${profileData.value.profileFlexDir};\n  gap: ${profileData.value.profileGap}px;\n  text-align: ${profileData.value.profileTextAlign};\n}\n.profile-avatar-picture {\n  border-radius: 50%;\n  aspect-ratio: 1 / 1;\n  object-fit: ${profileData.value.profileObjectFit};\n  border: ${profileData.value.profileBorderThickness}px solid #ffffff;\n  box-shadow: 0 4px 10px rgba(0,0,0,0.1);\n  margin-top: -${profileData.value.profileNegativeMargin}px;\n  transition: all 0.3s ease;\n}\n.profile-avatar-picture:hover {\n  transform: scale(1.04);\n  filter: brightness(1.05);\n}\n.profile-banner-hero {\n  background-size: cover;\n  background-position: ${profileData.value.profileBgPosition};\n  height: 160px;\n}\n.profile-role-badge {\n  display: inline-block;\n  font-size: ${profileData.value.profileRoleFontSize}px;\n  letter-spacing: ${profileData.value.profileLetterSpacing}px;\n}`;
  }

  if (componenteActivo.value === 'report') {
    return `.custom-analytics-sheet {\n  page-break-inside: avoid;\n  display: block;\n  font-family: ${reportData.value.reportFontFamily};\n  line-height: ${reportData.value.reportLineHeight};\n  margin: ${reportData.value.reportPrintMargin}px;\n  box-shadow: 0 4px 25px rgba(0,0,0,0.05);\n  background: #ffffff;\n  counter-reset: ${reportData.value.reportUseResetCounter ? 'section' : 'none'};\n}\n.report-header-title {\n  text-transform: uppercase;\n  border-bottom: ${reportData.value.reportBorderBottom}px solid #212529;\n}\n.report-summary-block {\n  padding-block: ${reportData.value.reportPaddingBlock}px;\n  color: #212529;\n}\n.report-section-node::before {\n  content: ${reportData.value.reportUseResetCounter ? '"Sección " counter(section) " "' : '""'};\n  counter-increment: section;\n}\n.report-narrative-paragraph {\n  text-align: justify;\n}\n.report-multi-column-body {\n  column-count: ${reportData.value.reportColumnCount};\n  column-gap: ${reportData.value.reportColumnGap}px;\n}`;
  }

  return `/* Estilos CSS dinámicos listos para exportar para: .componente-${componenteActivo.value} */\n.componente-${componenteActivo.value} {\n  transition: all 0.2s ease-in-out;\n}`

})
//const cssEnTiempoReal = computed(() => {
//  let shadowMapping = { 'Ninguna': 'none', 'Sombra Suave': '0 .125rem .25rem rgba(0,0,0,.075)', 'Sombra Media': '0 .5rem 1rem rgba(0,0,0,.15)', 'Sombra Intensa': '0 1rem 3rem rgba(0,0,0,.175)' }
//  
//  if (componenteActivo.value === 'card') {
//    return `.custom-card {\n  background-color: ${cardData.value.bgCard};\n  color: ${cardData.value.textCardColor};\n  border-radius: ${cardData.value.borderRadius}px;\n  padding: ${cardData.value.padding}px;\n  box-shadow: ${shadowMapping[cardData.value.shadowStyle] || 'none'};\n}\n.custom-card-btn {\n  background-color: ${cardData.value.bgBtn};\n  color: ${cardData.value.textBtnColor};\n}`
//  }
//  if (componenteActivo.value === 'table') {
//    return `.custom-table th {\n  background-color: ${tableData.value.colorCabecera};\n  color: ${tableData.value.textoCabecera};\n}\n.custom-table td {\n  padding: ${tableData.value.paddingCelda}px;\n  border-color: ${tableData.value.colorBorde};\n}`
//  }
//  if (componenteActivo.value === 'accordion') {
//    return `.accordion-item {\n  border-radius: ${accordionData.value.radiusAcc}px;\n}\n.accordion-button:not(.collapsed) {\n  background-color: ${accordionData.value.colorActiveBg};\n  color: ${accordionData.value.colorActiveText};\n}`
//  }
//  if (componenteActivo.value === 'dashboard') {
//    return `.kpi-card {\n  background-color: ${dashboardData.value.bgKpis};\n  color: ${dashboardData.value.textKpis};\n  box-shadow: ${shadowMapping[dashboardData.value.shadowKpis] || 'none'};\n  border-left: 4px solid ${dashboardData.value.accentColor};\n}`
//  }
//  if (componenteActivo.value === 'chart') {
//    return `.chart-bar {\n  background-color: ${chartData.value.colorBarras};\n  border-radius: ${chartData.value.radioBarras}px ${chartData.value.radioBarras}px 0 0;\n  max-height: ${chartData.value.alturaBarras}px;\n}`
//  }
//  if (componenteActivo.value === 'tabs') {
//    return `.nav-link.active {\n  background-color: ${tabsData.value.activeTabColor} !important;\n  border-radius: ${tabsData.value.borderRadiusTabs}px;\n}`
//  }
//  if (componenteActivo.value === 'navbar') {
//    return `.custom-navbar {\n  background-color: ${navbarData.value.bgNavbar} !important;\n  color: ${navbarData.value.textNavbarColor};\n}`
//  }
//  if (componenteActivo.value === 'activity') {
//    return `.timeline-icon {\n  background-color: ${activityData.value.accentActivityColor} !important;\n}`
//  }
//  if (componenteActivo.value === 'profile') {
//    return `.profile-banner {\n  background-color: ${profileData.value.bgHeaderProfile} !important;\n}`
//  }
//  return `/* Estilos CSS dinámicos listos para exportar para: .componente-${componenteActivo.value} */\n.componente-${componenteActivo.value} {\n  transition: all 0.2s ease-in-out;\n}`
//})

const descargarCSS = () => {
  const blob = new Blob([cssEnTiempoReal.value], { type: 'text/css' })
  const url = URL.createObjectURL(blob); const a = document.createElement('a')
  a.href = url; a.download = `estudio-${componenteActivo.value}.css`; a.click()
  URL.revokeObjectURL(url)
}
</script>

<template>
  <Layout>
    <template #sidebar-menu>
      <SidebarMenu :activo="componenteActivo" @cambiar-componente="id => componenteActivo = id" />
    </template>

    <template #workspace-canvas>
      <WorkspaceCanvas :activeComponent="componenteActivo">
        <CardStudio v-if="componenteActivo === 'card'" v-bind="cardData" />
        <TableStudio v-else-if="componenteActivo === 'table'" v-bind="tableData" />
        <AccordionStudio v-else-if="componenteActivo === 'accordion'" v-bind="accordionData" />
        <DashboardStudio v-else-if="componenteActivo === 'dashboard'" v-bind="dashboardData" />
        <ChartStudio v-else-if="componenteActivo === 'chart'" v-bind="chartData" />
        <CarouselStudio v-else-if="componenteActivo === 'carousel'" v-bind="carouselData" />
        <DataGridStudio v-else-if="componenteActivo === 'datagrid'" v-bind="dataGridData" />
        <TabStudio v-else-if="componenteActivo === 'tabs'" v-bind="tabData" />
        <BreadcrumbStudio v-else-if="componenteActivo === 'breadcrumb'" v-bind="breadcrumbData" />
        <NavbarStudio v-else-if="componenteActivo === 'navbar'" v-bind="navbarData" />
        <PaginationStudio v-else-if="componenteActivo === 'pagination'" v-bind="paginationData" />
        <SidebarStudio v-else-if="componenteActivo === 'sidebar'" v-bind="sidebarData" />
        <DialogStudio v-else-if="componenteActivo === 'dialog'" v-bind="dialogData" />
        <FormStudio v-else-if="componenteActivo === 'form'" v-bind="formData" />
        <ModalStudio v-else-if="componenteActivo === 'modal'" v-bind="modalData" />
        <SearchBarStudio v-else-if="componenteActivo === 'searchbar'" v-bind="searchBarData" />
        <WizardStudio v-else-if="componenteActivo === 'wizard'" v-bind="wizardData" />
        <CrudStudio v-else-if="componenteActivo === 'crud'" v-bind="crudData" />
        <FilterStudio v-else-if="componenteActivo === 'filter'" v-bind="filterData" />
        <ListStudio v-else-if="componenteActivo === 'list'" v-bind="listRowData" />
        <ActivityStudio v-else-if="componenteActivo === 'activity'" v-bind="activityData" />
        <NotificationStudio v-else-if="componenteActivo === 'notification'" v-bind="notificationData" />
        <ProfileStudio v-else-if="componenteActivo === 'profile'" v-bind="profileData" />
        <ReportStudio v-else-if="componenteActivo === 'report'" v-bind="reportData" />

        <template #footer>
          <CodeViewer :code="cssEnTiempoReal" />
        </template>
      </WorkspaceCanvas>
    </template>

    <template #property-inspector>
      <PropertyInspector>
        <CardProperties 
          v-if="componenteActivo === 'card'" 
          v-model:titulo="cardData.titulo" 
          v-model:contenido="cardData.contenido" 
          v-model:textoBoton="cardData.textoBoton" 
          v-model:borderRadius="cardData.borderRadius" 
          v-model:padding="cardData.padding" 
          v-model:shadowStyle="cardData.shadowStyle" 
          v-model:bgCard="cardData.bgCard" 
          v-model:textCardColor="cardData.textCardColor" 
          v-model:bgBtn="cardData.bgBtn" 
          v-model:textBtnColor="cardData.textBtnColor"
          v-model:backdropBlur="cardData.backdropBlur"
          v-model:hoverScale="cardData.hoverScale"
          v-model:borderLeftWidth="cardData.borderLeftWidth"
          v-model:borderLeftColor="cardData.borderLeftColor"
          v-model:aspectRatio="cardData.aspectRatio"
          v-model:boxReflect="cardData.boxReflect"
          v-model:letterSpacing="cardData.letterSpacing"
          v-model:backgroundBlendMode="cardData.backgroundBlendMode"
          v-model:textTransform="cardData.textTransform"
          v-model:lineHeight="cardData.lineHeight"
          v-model:outlineWidth="cardData.outlineWidth"
          v-model:transitionDuration="cardData.transitionDuration"
          v-model:maskGradient="cardData.maskGradient"
          v-model:clipPathStyle="cardData.clipPathStyle"
          v-model:wordBreakAll="cardData.wordBreakAll"
          @exportar="descargarCSS" 
        />
        <TableProperties 
          v-else-if="componenteActivo === 'table'" 
          v-model:striped="tableData.striped" v-model:hover="tableData.hover" v-model:bordered="tableData.bordered" v-model:smallTable="tableData.smallTable" v-model:paddingCelda="tableData.paddingCelda" v-model:colorCabecera="tableData.colorCabecera" v-model:textoCabecera="tableData.textoCabecera" v-model:colorBorde="tableData.colorBorde"
          v-model:captionSide="tableData.captionSide" v-model:hideEmptyCells="tableData.hideEmptyCells" v-model:tableLayoutFixed="tableData.tableLayoutFixed" v-model:verticalAlign="tableData.verticalAlign" v-model:preventCellWrap="tableData.preventCellWrap" v-model:textEllipsis="tableData.textEllipsis" v-model:stickyHeader="tableData.stickyHeader" v-model:borderCollapseMode="tableData.borderCollapseMode" v-model:borderSpacing="tableData.borderSpacing" v-model:rowPointerCursor="tableData.rowPointerCursor" v-model:tabularNumbers="tableData.tabularNumbers" v-model:scrollPaddingTop="tableData.scrollPaddingTop" v-model:outlineOffset="tableData.outlineOffset" v-model:tableAccentColor="tableData.tableAccentColor" v-model:innerRowShadow="tableData.innerRowShadow"
          @exportar="descargarCSS" 
        />
        <AccordionProperties 
          v-else-if="componenteActivo === 'accordion'" 
          v-model:radiusAcc="accordionData.radiusAcc" v-model:colorActiveBg="accordionData.colorActiveBg" v-model:colorActiveText="accordionData.colorActiveText" v-model:colorBgHeader="accordionData.colorBgHeader" v-model:fontSizeAcc="accordionData.fontSizeAcc"
          v-model:transitionHeightOnly="accordionData.transitionHeightOnly" v-model:accordionMaxHeight="accordionData.accordionMaxHeight" v-model:focusOutlineWidth="accordionData.focusOutlineWidth" v-model:focusOutlineColor="accordionData.focusOutlineColor" v-model:arrowRotation="accordionData.arrowRotation" v-model:roundOuterEdges="accordionData.roundOuterEdges" v-model:accordionMarginBottom="accordionData.accordionMarginBottom" v-model:scrollMarginTop="accordionData.scrollMarginTop" v-model:paddingInline="accordionData.paddingInline" v-model:headerGradientActive="accordionData.headerGradientActive" v-model:shadowOnlyWhenOpen="accordionData.shadowOnlyWhenOpen" v-model:hideOverflowOnAnimate="accordionData.hideOverflowOnAnimate" v-model:expandedFontSize="accordionData.expandedFontSize" v-model:accordionCursor="accordionData.accordionCursor" v-model:accordionBorderStyle="accordionData.accordionBorderStyle" v-model:customListIcon="accordionData.customListIcon"
          @exportar="descargarCSS" 
        />
        <DashboardProperties 
          v-else-if="componenteActivo === 'dashboard'" 
          v-model:kpiColumnas="dashboardData.kpiColumnas" 
          v-model:bgKpis="dashboardData.bgKpis" 
          v-model:textKpis="dashboardData.textKpis" 
          v-model:shadowKpis="dashboardData.shadowKpis" 
          v-model:accentColor="dashboardData.accentColor" 
          v-model:gridGap="dashboardData.gridGap"
          v-model:gridAutoRows="dashboardData.gridAutoRows"
          v-model:containerQueries="dashboardData.containerQueries"
          v-model:placeItems="dashboardData.placeItems"
          v-model:bgFixed="dashboardData.bgFixed"
          v-model:preventOverscroll="dashboardData.preventOverscroll"
          v-model:scrollbarGutterStable="dashboardData.scrollbarGutterStable"
          v-model:columnRuleWidth="dashboardData.columnRuleWidth"
          v-model:columnRuleColor="dashboardData.columnRuleColor"
          v-model:perspective3D="dashboardData.perspective3D"
          v-model:optimizeGPU="dashboardData.optimizeGPU"
          v-model:maxLayoutWidth="dashboardData.maxLayoutWidth"
          v-model:isolateContext="dashboardData.isolateContext"
          v-model:blockUserSelect="dashboardData.blockUserSelect"
          v-model:touchPanX="dashboardData.touchPanX"
          v-model:lazyRenderContent="dashboardData.lazyRenderContent"
          @exportar="descargarCSS" 
        />
        <ChartProperties 
          v-else-if="componenteActivo === 'chart'" 
          v-model:tipoGrafico="chartData.tipoGrafico" v-model:colorPrimario="chartData.colorPrimario" v-model:mostrarRejilla="chartData.mostrarRejilla" v-model:grosorLinea="chartData.grosorLinea" v-model:animarCarga="chartData.animarCarga" v-model:strokeDasharray="chartData.strokeDasharray" v-model:strokeDashoffset="chartData.strokeDashoffset" v-model:strokeWidth="chartData.strokeWidth" v-model:strokeLinecap="chartData.strokeLinecap" v-model:svgFillColor="chartData.svgFillColor" v-model:transformOrigin="chartData.transformOrigin" v-model:svgDropShadow="chartData.svgDropShadow" v-model:transitionTiming="chartData.transitionTiming" v-model:ignoreGridClicks="chartData.ignoreGridClicks" v-model:nonScalingStroke="chartData.nonScalingStroke" v-model:chartObjectFit="chartData.chartObjectFit" v-model:colorInterpolation="chartData.colorInterpolation" v-model:shapeRendering="chartData.shapeRendering" v-model:pixelatedExport="chartData.pixelatedExport" v-model:chartMixBlendMode="chartData.chartMixBlendMode"
          @exportar="descargarCSS" 
        />
        <CarouselProperties 
          v-else-if="componenteActivo === 'carousel'" 
          v-model:autoPlay="carouselData.autoPlay" v-model:intervaloCambio="carouselData.intervaloCambio" v-model:mostrarIndicadores="carouselData.mostrarIndicadores" v-model:estiloFlechas="carouselData.estiloFlechas" v-model:scrollSnapMandatory="carouselData.scrollSnapMandatory" v-model:carouselSmoothScroll="carouselData.carouselSmoothScroll" v-model:carouselAspectRatio="carouselData.carouselAspectRatio" v-model:carouselObjectFit="carouselData.carouselObjectFit" v-model:blockCarouselSelect="carouselData.blockCarouselSelect" v-model:touchActionPanX="carouselData.touchActionPanX" v-model:inactiveGrayscale="carouselData.inactiveGrayscale" v-model:inactiveSlideScale="carouselData.inactiveSlideScale" v-model:inactiveSlideOpacity="carouselData.inactiveSlideOpacity" v-model:carouselOuterShadow="carouselData.carouselOuterShadow" v-model:blockClicksOnMoving="carouselData.blockClicksOnMoving" v-model:hideNativeScrollbars="carouselData.hideNativeScrollbars" v-model:carouselIsolateLayers="carouselData.carouselIsolateLayers" v-model:preserve3DContext="carouselData.preserve3DContext" v-model:pauseAutoplayOnHover="carouselData.pauseAutoplayOnHover"
          @exportar="descargarCSS" 
        />
        <DataGridProperties 
          v-else-if="componenteActivo === 'datagrid'" 
          v-model:borderStyleGrid="dataGridData.borderStyleGrid" v-model:zebraStriping="dataGridData.zebraStriping" v-model:headerGradient="dataGridData.headerGradient" v-model:compactPadding="dataGridData.compactPadding" v-model:showFooter="dataGridData.showFooter" v-model:allowColumnResize="dataGridData.allowColumnResize" v-model:preventAccidentalSelect="dataGridData.preventAccidentalSelect" v-model:scrollSnapType="dataGridData.scrollSnapType" v-model:scrollSnapAlign="dataGridData.scrollSnapAlign" v-model:isolateGridRender="dataGridData.isolateGridRender" v-model:frozenColumnZIndex="dataGridData.frozenColumnZIndex" v-model:gridBgTexture="dataGridData.gridBgTexture" v-model:totalRowWeight="dataGridData.totalRowWeight" v-model:headerTextShadow="dataGridData.headerTextShadow" v-model:lineAcentWidth="dataGridData.lineAcentWidth" v-model:lineAcentColor="dataGridData.lineAcentColor" v-model:shimmerLoadingEffect="dataGridData.shimmerLoadingEffect" v-model:inactiveRowOpacity="dataGridData.inactiveRowOpacity" v-model:gridOverflowX="dataGridData.gridOverflowX" v-model:gridCaretColor="dataGridData.gridCaretColor" v-model:cssRowCounter="dataGridData.cssRowCounter"
          @exportar="descargarCSS" 
        />
        <TabProperties 
          v-else-if="componenteActivo === 'tabs'" 
          v-model:tabVariant="tabData.tabVariant" 
          v-model:alignTabs="tabData.alignTabs" 
          v-model:activeTabColor="tabData.activeTabColor" 
          v-model:borderRadiusTabs="tabData.borderRadiusTabs"
          v-model:borderBottomColor="tabData.borderBottomColor"
          v-model:elevateTabOnHover="tabData.elevateTabOnHover"
          v-model:distributeEqually="tabData.distributeEqually"
          v-model:tabGap="tabData.tabGap"
          v-model:lockHorizontalTabs="tabData.lockHorizontalTabs"
          v-model:tabTextDecoration="tabData.tabTextDecoration"
          v-model:smoothTabScroll="tabData.smoothTabScroll"
          v-model:innerTopGlow="tabData.innerTopGlow"
          v-model:paddingBlock="tabData.paddingBlock"
          v-model:activeFontWeight="tabData.activeFontWeight"
          v-model:tabLetterSpacing="tabData.tabLetterSpacing"
          v-model:disabledTabOpacity="tabData.disabledTabOpacity"
          v-model:tabPanelTransition="tabData.tabPanelTransition"
          v-model:tabMinimalistMode="tabData.tabMinimalistMode"
          v-model:tabMaterialDesignCaps="tabData.tabMaterialDesignCaps"
          @exportar="descargarCSS" 
        />
        <BreadcrumbProperties 
          v-else-if="componenteActivo === 'breadcrumb'" 
          v-model:separador="breadcrumbData.separador" 
          v-model:fontSizeBread="breadcrumbData.fontSizeBread" 
          v-model:uppercaseTabs="breadcrumbData.uppercaseTabs" 
          v-model:customColorActive="breadcrumbData.customColorActive"
          v-model:separatorContent="breadcrumbData.separatorContent"
          v-model:underlineOnHover="breadcrumbData.underlineOnHover"
          v-model:disableCurrentPageClicks="breadcrumbData.disableCurrentPageClicks"
          v-model:breadcrumbGap="breadcrumbData.breadcrumbGap"
          v-model:breadcrumbFontSize="breadcrumbData.breadcrumbFontSize"
          v-model:enableColorDepth="breadcrumbData.enableColorDepth"
          v-model:linkPadding="breadcrumbData.linkPadding"
          v-model:breadTextTransform="breadcrumbData.breadTextTransform"
          v-model:maxRouteWidth="breadcrumbData.maxRouteWidth"
          v-model:useEllipsisTruncate="breadcrumbData.useEllipsisTruncate"
          v-model:iconVerticalAlign="breadcrumbData.iconVerticalAlign"
          v-model:breadTransitionDuration="breadcrumbData.breadTransitionDuration"
          v-model:currentPageWeight="breadcrumbData.currentPageWeight"
          @exportar="descargarCSS" 
        />
        <NavbarProperties 
          v-else-if="componenteActivo === 'navbar'" 
          v-model:bgNavbar="navbarData.bgNavbar" 
          v-model:textNavbarColor="navbarData.textNavbarColor" 
          v-model:navbarSticky="navbarData.navbarSticky" 
          v-model:brandBold="navbarData.brandBold" 
          v-model:navSpacing="navbarData.navSpacing"
          v-model:navbarPosition="navbarData.navbarPosition"
          v-model:navbarBlur="navbarData.navbarBlur"
          v-model:navbarZIndex="navbarData.navbarZIndex"
          v-model:navbarHeight="navbarData.navbarHeight"
          v-model:navbarJustify="navbarData.navbarJustify"
          v-model:navbarBorderBottomWidth="navbarData.navbarBorderBottomWidth"
          v-model:navbarBorderColor="navbarData.navbarBorderColor"
          v-model:navbarFloatingShadow="navbarData.navbarFloatingShadow"
          v-model:allowScrollShrink="navbarData.allowScrollShrink"
          v-model:navbarPaddingInline="navbarData.navbarPaddingInline"
          v-model:collapseOnSmallScreens="navbarData.collapseOnSmallScreens"
          v-model:navbarGradientActive="navbarData.navbarGradientActive"
          v-model:navbarMaxWidth="navbarData.navbarMaxWidth"
          @exportar="descargarCSS" 
        />
        <PaginationProperties 
          v-else-if="componenteActivo === 'pagination'" 
          v-model:sizePagi="paginationData.sizePagi" v-model:pagiAlignment="paginationData.pagiAlignment" v-model:borderRadiusPagi="paginationData.borderRadiusPagi" v-model:bgActivePagi="paginationData.bgActivePagi" v-model:textActivePagi="paginationData.textActivePagi"
          v-model:blockTextHighlight="paginationData.blockTextHighlight" v-model:forcePerfectSquare="paginationData.forcePerfectSquare" v-model:pagMinSize="paginationData.pagMinSize" v-model:paginationGap="paginationData.paginationGap" v-model:lockDisabledButtons="paginationData.lockDisabledButtons" v-model:pagBorderRadius="paginationData.pagBorderRadius" v-model:pagActiveWeight="paginationData.pagActiveWeight" v-model:useInnerShadowOnActive="paginationData.useInnerShadowOnActive" v-model:pagHoverScale="paginationData.pagHoverScale" v-model:cleanAccessOutline="paginationData.cleanAccessOutline" v-model:pagMarginTop="paginationData.pagMarginTop" v-model:alternateEdgeBg="paginationData.alternateEdgeBg"
          @exportar="descargarCSS" 
        />
        <SidebarProperties 
          v-else-if="componenteActivo === 'sidebar'" 
          v-model:sidebarWidth="sidebarData.sidebarWidth" v-model:bgSidebarCustom="sidebarData.bgSidebarCustom" v-model:textSidebarCustom="sidebarData.textSidebarCustom" v-model:compactMode="sidebarData.compactMode"
          v-model:sidebarTransitionSpeed="sidebarData.sidebarTransitionSpeed" v-model:independentYScroll="sidebarData.independentYScroll" v-model:useThinScrollbar="sidebarData.useThinScrollbar" v-model:sideBorderRightWidth="sidebarData.sideBorderRightWidth" v-model:sideBorderRightColor="sidebarData.sideBorderRightColor" v-model:sideOverlapShadow="sidebarData.sideOverlapShadow" v-model:sidebarBlocksGap="sidebarData.sidebarBlocksGap" v-model:lockLabelWrapping="sidebarData.lockLabelWrapping" v-model:useClipTextTruncate="sidebarData.useClipTextTruncate" v-model:hideOffCanvasMobile="sidebarData.hideOffCanvasMobile" v-model:sideWillChangeWidth="sidebarData.sideWillChangeWidth"
          @exportar="descargarCSS" 
        />
        <DialogProperties v-else-if="componenteActivo === 'dialog'" v-model:dialogType="dialogData.dialogType" v-model:dialogTitle="dialogData.dialogTitle" v-model:dialogOpened="dialogData.dialogOpened" v-model:borderRadiusDialog="dialogData.borderRadiusDialog" v-model:okBtnColor="dialogData.okBtnColor" @exportar="descargarCSS" />
        <FormProperties v-else-if="componenteActivo === 'form'" v-model:inputStyle="formData.inputStyle" v-model:labelPosition="formData.labelPosition" v-model:formGutter="formData.formGutter" v-model:focusColor="formData.focusColor" @exportar="descargarCSS" />
        <ModalProperties v-else-if="componenteActivo === 'modal'" v-model:modalTitle="modalData.modalTitle" v-model:modalOpened="modalData.modalOpened" v-model:modalSizeWidth="modalData.modalSizeWidth" v-model:showHeaderBorder="modalData.showHeaderBorder" v-model:bgModalHeader="modalData.bgModalHeader" @exportar="descargarCSS" />
        <SearchBarProperties v-else-if="componenteActivo === 'searchbar'" v-model:barRoundness="searchBarData.barRoundness" v-model:showClearBtn="searchBarData.showClearBtn" v-model:showSearchIcon="searchBarData.showSearchIcon" v-model:bgSearchInput="searchBarData.bgSearchInput" v-model:borderColorSearch="searchBarData.borderColorSearch" @exportar="descargarCSS" />
        <WizardProperties 
          v-else-if="componenteActivo === 'wizard'" 
          v-model:wizardStyle="wizardData.wizardStyle" v-model:accentWizardColor="wizardData.accentWizardColor" v-model:allowBackStep="wizardData.allowBackStep"
          v-model:useNativeCssCounters="wizardData.useNativeCssCounters" v-model:progressBarBehindNodes="wizardData.progressBarBehindNodes" v-model:wizardActiveNodeBg="wizardData.wizardActiveNodeBg" v-model:wizardPendingNodeBg="wizardData.wizardPendingNodeBg" v-model:wizardProgressTransitionSpeed="wizardData.wizardProgressTransitionSpeed" v-model:boldActiveLabelOnly="wizardData.boldActiveLabelOnly" v-model:wizardNodeBorderStyle="wizardData.wizardNodeBorderStyle" v-model:pulseActiveNode="wizardData.pulseActiveNode" v-model:lockFutureStepsInteraction="wizardData.lockFutureStepsInteraction" v-model:wizardStepsGap="wizardData.wizardStepsGap" v-model:futureStepsOpacity="wizardData.futureStepsOpacity"
          @exportar="descargarCSS" 
        />
        <CrudProperties 
          v-else-if="componenteActivo === 'crud'" 
          v-model:actionBtnStyle="crudData.actionBtnStyle" v-model:showAvatar="crudData.showAvatar" v-model:tableCompact="crudData.tableCompact" v-model:accentCrudColor="crudData.accentCrudColor" 
          v-model:useAdvancedGridLayout="crudData.useAdvancedGridLayout" v-model:crudGap="crudData.crudGap" v-model:crudPadding="crudData.crudPadding" v-model:crudFitViewport="crudData.crudFitViewport" v-model:crudBorderRadius="crudData.crudBorderRadius" v-model:crudBorderThickness="crudData.crudBorderThickness" v-model:crudBgColor="crudData.crudBgColor" v-model:crudIsolationShadow="crudData.crudIsolationShadow" v-model:crudAlignToolbarItems="crudData.crudAlignToolbarItems" v-model:crudViewTransitionSpeed="crudData.crudViewTransitionSpeed" v-model:restrictCrudBtnSelection="crudData.restrictCrudBtnSelection" v-model:crudMinWidth="crudData.crudMinWidth" v-model:useContainLayoutOptim="crudData.useContainLayoutOptim"
          @exportar="descargarCSS" 
        />
        <FilterProperties 
          v-else-if="componenteActivo === 'filter'" 
          v-model:filterLayout="filterData.filterLayout" v-model:showBadgeCount="filterData.showBadgeCount" v-model:tagVariantStyle="filterData.tagVariantStyle" v-model:borderColorFilter="filterData.borderColorFilter"
          v-model:filterPanelLayoutWidth="filterData.filterPanelLayoutWidth" v-model:filterControlsGap="filterData.filterControlsGap" v-model:filterPadding="filterData.filterPadding" v-model:allowAdvancedCollapse="filterData.allowAdvancedCollapse" v-model:filterCollapseDuration="filterData.filterCollapseDuration" v-model:filterBgColor="filterData.filterBgColor" v-model:filterBorderRadius="filterData.filterBorderRadius" v-model:filterBorderBottomThickness="filterData.filterBorderBottomThickness" v-model:filterVerticalAlign="filterData.filterVerticalAlign" v-model:filterFontSize="filterData.filterFontSize" v-model:filterInsetShadowDepth="filterData.filterInsetShadowDepth" v-model:filterFreezeOnLoading="filterData.filterFreezeOnLoading"
          @exportar="descargarCSS" 
        />
        <ListProperties 
          v-else-if="componenteActivo === 'list'" 
          v-model:listSpacing="listRowData.listSpacing" v-model:showDivider="listRowData.showDivider" v-model:hoverEffectList="listRowData.hoverEffectList" v-model:listItemRadius="listRowData.listItemRadius"
          v-model:removeNativeListBullets="listRowData.removeNativeListBullets" v-model:listRowMarginBottom="listRowData.listRowMarginBottom" v-model:listRowBorderBottomThickness="listRowData.listRowBorderBottomThickness" v-model:enableRowHoverShift="listRowData.enableRowHoverShift" v-model:listRowHoverShiftDistance="listRowData.listRowHoverShiftDistance" v-model:listRowHoverBg="listRowData.listRowHoverBg" v-model:listRowPadding="listRowData.listRowPadding" v-model:rowInteractiveCursor="listRowData.rowInteractiveCursor" v-model:listDistributeEdges="listRowData.listDistributeEdges" v-model:listRowBorderRadius="listRowData.listRowBorderRadius" v-model:listRowCardShadow="listRowData.listRowCardShadow" v-model:listWillChangeTransform="listRowData.listWillChangeTransform"
          @exportar="descargarCSS" 
        />
        <ActivityProperties 
          v-else-if="componenteActivo === 'activity'" 
          v-model:timelineStyle="activityData.timelineStyle" v-model:showIcons="activityData.showIcons" v-model:accentActivityColor="activityData.accentActivityColor" 
          v-model:timelineLeft="activityData.timelineLeft" v-model:timelineLineWidth="activityData.timelineLineWidth" v-model:timelinePaddingLeft="activityData.timelinePaddingLeft" v-model:timelineCleanList="activityData.timelineCleanList" v-model:timelineBgColor="activityData.timelineBgColor" v-model:timelineBorderSize="activityData.timelineBorderSize" v-model:timelineTranslateY="activityData.timelineTranslateY" v-model:timelineMarginBottom="activityData.timelineMarginBottom" v-model:timelineFontWeight="activityData.timelineFontWeight" v-model:timelineTextColor="activityData.timelineTextColor" v-model:timelineFadeIn="activityData.timelineFadeIn"
          @exportar="descargarCSS" 
        />
        <NotificationProperties 
          v-else-if="componenteActivo === 'notification'" 
          v-model:notiPlacement="notificationData.notiPlacement" v-model:notiTypeStyle="notificationData.notiTypeStyle" v-model:dismissible="notificationData.dismissible" v-model:glassmorphism="notificationData.glassmorphism" 
          v-model:toastVAlign="notificationData.toastVAlign" v-model:toastHAlign="notificationData.toastHAlign" v-model:toastZIndex="notificationData.toastZIndex" v-model:toastMaxWidth="notificationData.toastMaxWidth" v-model:toastBlur="notificationData.toastBlur" v-model:toastRadius="notificationData.toastRadius" v-model:toastBorderColor="notificationData.toastBorderColor" v-model:toastOpacity="notificationData.toastOpacity" v-model:toastGap="notificationData.toastGap" v-model:toastPadding="notificationData.toastPadding" v-model:toastFontSize="notificationData.toastFontSize" v-model:toastInteractiveCursor="notificationData.toastInteractiveCursor"
          @exportar="descargarCSS" 
        />
        <ProfileProperties 
          v-else-if="componenteActivo === 'profile'" 
          v-model:avatarSize="profileData.avatarSize" v-model:profileCardAlignment="profileData.profileCardAlignment" v-model:showStatusIndicator="profileData.showStatusIndicator" v-model:bgHeaderProfile="profileData.bgHeaderProfile" 
          v-model:profileFlexDir="profileData.profileFlexDir" v-model:profileTextAlign="profileData.profileTextAlign" v-model:profileGap="profileData.profileGap" v-model:profileObjectFit="profileData.profileObjectFit" v-model:profileBorderThickness="profileData.profileBorderThickness" v-model:profileNegativeMargin="profileData.profileNegativeMargin" v-model:profileBgPosition="profileData.profileBgPosition" v-model:profileRoleFontSize="profileData.profileRoleFontSize" v-model:profileLetterSpacing="profileData.profileLetterSpacing"
          @exportar="descargarCSS" 
        />
        <ReportProperties 
          v-else-if="componenteActivo === 'report'" 
          v-model:showReportHeader="reportData.showReportHeader" v-model:gridMetricsColumns="reportData.gridMetricsColumns" v-model:reportTheme="reportData.reportTheme" 
          v-model:reportAvoidPageBreak="reportData.reportAvoidPageBreak" v-model:reportFontFamily="reportData.reportFontFamily" v-model:reportBorderBottom="reportData.reportBorderBottom" v-model:reportLineHeight="reportData.reportLineHeight" v-model:reportPrintMargin="reportData.reportPrintMargin" v-model:reportPaddingBlock="reportData.reportPaddingBlock" v-model:reportUseResetCounter="reportData.reportUseResetCounter" v-model:reportColumnCount="reportData.reportColumnCount" v-model:reportColumnGap="reportData.reportColumnGap"
          @exportar="descargarCSS" 
        />
      </PropertyInspector>
    </template>
  </Layout>
</template>