<template>
  <section class="cream_section layout_padding" :id="id">
    <div class="container">
      <!-- Sección: Sabores -->
      <section class="section_block">
        <h2 class="testimonial_taital">Nuestros Sabores</h2>
        <p class="sizes_text">Elige tu sabor favorito de nuestra variedad</p>
        <div class="grid_sabores">
          <article v-for="sabor in sabores" :key="sabor.id" class="cream_box">
            <div class="cream_img">
              <img :src="getImageUrl(sabor.imagen)" :alt="sabor.nombre" />
            </div>
            <div class="info">
              <h3 class="sabor_nombre">{{ sabor.nombre }}</h3>
              <p class="sabor_descripcion">{{ sabor.descripcion }}</p>
              <div class="price_and_actions">
                <div class="price_text">Bs. {{ formatPrice(sabor.precio) }}</div>
                <div class="cart_bt">
                  <button @click="emitAddToCart(sabor)" class="btn_add">Agregar</button>
                </div>
              </div>
            </div>
          </article>
        </div>
      </section>

      <!-- Sección: Presentaciones -->
      <section class="section_block">
        <h2 class="testimonial_taital">Nuestras Presentaciones</h2>
        <p class="sizes_text">Selecciona la presentación cómo quieres tu helado</p>
        <div class="grid_sabores">
          <article v-for="p in presentaciones" :key="p.id" class="cream_box">
            <div class="cream_img">
              <img :src="getImageUrl(p.imagen)" :alt="p.nombre" />
            </div>
            <div class="info">
              <h3 class="sabor_nombre">{{ p.nombre }}</h3>
              <div class="price_and_actions">
                <div class="price_text">Bs. {{ formatPrice(p.precio) }}</div>
                <div class="cart_bt">
                  <button @click="emitAddToCart({ presentacion: p })" class="btn_add outline">
                    Seleccionar
                  </button>
                </div>
              </div>
            </div>
          </article>
        </div>
      </section>

      <!-- Sección: Tamaños -->
      <section class="section_block">
        <h2 class="testimonial_taital">Nuestros Tamaños</h2>
        <p class="sizes_text">Escoge el tamaño adecuado para tu helado</p>
        <div class="grid_sabores">
          <article v-for="t in tamanos" :key="t.id" class="cream_box">
            <div class="cream_img">
              <img :src="getImageUrl(t.imagen)" :alt="t.nombre" />
            </div>
            <div class="info">
              <h3 class="sabor_nombre">{{ t.nombre }}</h3>
              <p class="sabor_descripcion">
                {{ t.cantidadBolas ? t.cantidadBolas + ' bolas' : '' }}
              </p>
              <div class="price_and_actions">
                <div class="price_text">Bs. {{ formatPrice(t.precio) }}</div>
                <div class="cart_bt">
                  <button @click="emitAddToCart({ tamano: t })" class="btn_add outline">
                    Seleccionar
                  </button>
                </div>
              </div>
            </div>
          </article>
        </div>
      </section>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import http from '@/plugins/axios'
import { useToast } from 'primevue/usetoast'

defineProps(['id'])
const emit = defineEmits(['add-to-cart'])

const toast = useToast()

type Sabor = {
  id: number
  nombre: string
  descripcion?: string
  precio?: number
  imagen?: string
}

type Presentacion = { id: number; nombre: string; precio?: number; imagen?: string }
type Tamano = {
  id: number
  nombre: string
  cantidadBolas?: string | number
  precio?: number
  imagen?: string
}

const sabores = ref<Sabor[]>([])
const presentaciones = ref<Presentacion[]>([])
const tamanos = ref<Tamano[]>([])

function getImageUrl(imagen?: string) {
  if (!imagen)
    return new URL('@/assets/images/productos/envase/envase-frutilla.png', import.meta.url).href
  if (imagen.startsWith('http')) return imagen
  // si el backend devuelve solo el path relativo, usar la base URL
  const base = import.meta.env.VITE_BASE_URL_ENDPOINT || ''
  return base ? `${base.replace(/\/$/, '')}/${imagen.replace(/^\//, '')}` : imagen
}

function formatPrice(v: number | string | undefined) {
  const n = Number(v ?? 0)
  return n.toFixed(2)
}

async function cargarDatos() {
  try {
    const [sResp, pResp, tResp] = await Promise.all([
      http.get('sabores'),
      http.get('presentaciones'),
      http.get('tamanos'),
    ])
    sabores.value = sResp.data || []
    presentaciones.value = pResp.data || []
    tamanos.value = tResp.data || []
  } catch (error) {
    // mostrar mensaje genérico y log en consola para debugging
    console.error('Error cargando productos', error)
    toast.add({
      severity: 'error',
      summary: 'Error',
      detail: 'No se pudieron cargar los productos',
      life: 3000,
    })
  }
}

type Payload = Sabor | { presentacion: Presentacion } | { tamano: Tamano }

function emitAddToCart(item: Payload) {
  // Emitir el evento 'add-to-cart' con el payload que el padre espere
  emit('add-to-cart', item)
  let label = 'Elemento'
  if ('nombre' in item && item.nombre) label = item.nombre
  else if ('presentacion' in item && item.presentacion?.nombre) label = item.presentacion.nombre
  else if ('tamano' in item && item.tamano?.nombre) label = item.tamano.nombre

  toast.add({ severity: 'success', summary: 'Añadido', detail: `${label} agregado`, life: 1200 })
}

onMounted(() => {
  cargarDatos()
})
</script>

<style scoped>
.layout_padding {
  padding: 20px 0;
}
.header_row {
  text-align: center;
  margin-bottom: 24px;
}
.cream_taital {
  font-size: 2rem;
  margin: 0;
  color: #3b3b3b;
  text-align: center;
}
.cream_text {
  color: #6b6b6b;
  margin-top: 8px;
}

.grid_sabores {
  display: grid;
  /* aumentar min-width de las cards para que sean más anchas */
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 18px;
}
/* asegurar que los items dentro de la grid no sean afectados por float/width globales */
.section_block .grid_sabores > .cream_box,
.section_block .grid_sabores > article {
  width: auto !important;
  float: none !important;
}
.section_block .grid_sabores {
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)) !important;
}
.cream_box {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
}
.cream_img {
  /* aumentar un poco la altura para evitar recortes visibles */
  height: 280px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(180deg, #fff8f9, #fff);
}
.cream_img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  /* centrar la porción visible de la imagen para evitar recortes inestéticos */
  object-position: center center;
}
.info {
  padding: 12px;
}
.sabor_nombre {
  margin: 0;
  font-size: 1.1rem;
  color: #d81b60;
}
.sabor_descripcion {
  color: #666;
  font-size: 0.9rem;
  margin: 6px 0;
}
.price_and_actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.price_text {
  color: #d81b60;
  font-weight: 700;
}

/* evitar que la moneda y el importe se separen en diferentes líneas */
.price_text {
  white-space: nowrap;
  display: inline-flex;
  align-items: baseline;
  gap: 6px;
}
.btn_add {
  background: linear-gradient(90deg, #fc95c4, #f48fb1);
  border: none;
  color: #fff;
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
}
.btn_add:hover {
  transform: translateY(-2px);
}
.meta_tags {
  margin-top: 10px;
}
.tag_group {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
}
.tag {
  background: #f6f6f6;
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 0.85rem;
  color: #444;
}

@media (max-width: 900px) {
  /* ajustar en pantallas medianas */
  .cream_img {
    height: 220px;
  }
}

@media (max-width: 600px) {
  .cream_img {
    height: 180px;
  }
}

/* layout helpers and local overrides */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
}
.section_block {
  margin: 80px 0 90px;
  /* centrar títulos y subtítulos dentro de cada sección */
  text-align: center;
}
.section_title {
  font-size: 1.8rem;
  margin: 0 0 12px 0;
  color: #333;
  text-align: center;
}
.section_sub {
  color: #777;
  margin: 0 0 18px 0;
  line-height: 1.6;
  text-align: center;
}
.section_title.banner_taital {
  /* ajustar banner_taital para secciones */
  width: auto !important;
  font-size: 32px !important;
  text-align: center !important;
}
.section_sub.banner_text {
  /* ajustar banner_text para secciones */
  width: auto !important;
  font-size: 15px !important;
  color: #666 !important;
}

.info {
  padding: 16px;
}
.sabor_nombre {
  margin: 0 0 8px 0;
  font-size: 1.05rem;
  color: #d81b60;
}
.sabor_descripcion {
  color: #666;
  font-size: 0.95rem;
  margin: 0 0 14px 0;
  line-height: 1.6;
}
.price_and_actions {
  margin-top: 8px;
}
.grid_sabores {
  margin-top: 12px;
}
.cream_box.small .cream_img {
  height: 200px;
}
.btn_add.outline {
  background: transparent;
  color: #d81b60;
  border: 1px solid #f1c0d0;
}

/* ensure the section uses full width and no fixed positioning issues */
section.cream_section {
  width: 100%;
  display: block;
}

.sizes_text {
  width: 100%;
  font-size: 18px;
  color: #7f8c8d;
  text-align: center;
  margin-bottom: 50px;
}
</style>
