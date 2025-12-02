<template>
  <!-- sección de ubicación inicio -->
  <section class="location_section layout_padding" :id="id">
    <h2 class="section_title testimonial_taital">Nuestra Ubicación</h2>
    <p class="sizes_text">Visítanos en nuestra tienda principal o localízanos en el mapa</p>
    <div class="container">
      <div class="section_block">
        <div class="row location_row">
          <div class="col-md-6 info_col">
            <div class="cream_box">
              <div class="info">
                <h3 class="sabor_nombre">Heladería La Florida — Sucre</h3>
                <p class="sabor_descripcion">Calle Calvo Nº 123, Sucre — Chuquisaca</p>
                <div class="meta_tags">
                  <div class="tag_group">
                    <div class="tag">Horario: 9:00 - 21:00</div>
                    <div class="tag">Tel: +591 78000000</div>
                    <div class="tag">Email: contacto@heladeriadelicia.com</div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="col-md-6 map_col">
            <div class="cream_box map_box">
              <div class="cream_img map_frame">
                <!-- Mapa embed (puedes reemplazar la URL por la de tu negocio) -->
                <iframe
                  src="https://maps.google.com/maps?q=Calle+Calvo+123+Sucre+Bolivia&z=15&output=embed"
                  allowfullscreen="true"
                  loading="lazy"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
  <!-- sección de ubicación fin -->
</template>

<script setup lang="ts">
defineProps(['id'])
</script>

<style scoped>
.location_section {
  padding: 40px 0;
}
.location_section .cream_box {
  padding: 14px;
  width: 100%;
  float: none;
}
.location_section .sabor_nombre {
  color: #d81b60;
  font-size: 1.2rem;
  margin-bottom: 6px;
}
.location_section .sabor_descripcion {
  color: #666;
}

/* ajustar ancho y alineación de la sección para evitar centrados globales */
.location_section .section_block {
  max-width: 1100px;
  margin: 0 auto;
  text-align: left;
}
.location_section .info {
  padding: 22px;
}
.location_section .tag_group .tag {
  display: inline-block;
  margin-right: 12px;
  margin-top: 6px;
}

/* layout específico para esta sección: dos columnas en pantallas md+ */
.location_row {
  display: flex;
  gap: 24px;
  align-items: flex-start;
  flex-wrap: wrap;
}
.location_row .info_col,
.location_row .map_col {
  flex: 1 1 48%;
  max-width: 48%;
}
.location_row .info_col .info {
  text-align: left;
}
.map_box {
  padding: 0;
}
.map_frame {
  height: 360px;
}
.map_frame iframe {
  width: 100%;
  height: 100%;
  border: 0;
}

/* quitar efecto hover no deseado heredado de estilos globales */
.location_section .cream_box:hover {
  background-image: none !important;
  background-color: #fff !important;
  transform: none !important;
}

/* título centrado y en una sola línea */
.location_section .section_title {
  text-align: center !important;
  /* permitir que el título se muestre completo y centrado */
  white-space: normal;
  font-size: 48px !important;
}
@media (max-width: 900px) {
  .location_section .section_title {
    white-space: normal;
    font-size: 34px !important;
  }
}

@media (max-width: 767px) {
  .location_row .info_col,
  .location_row .map_col {
    flex: 1 1 100%;
    max-width: 100%;
  }
  .map_frame {
    height: 220px;
  }
}

.sizes_text {
  width: 100%;
  font-size: 18px;
  color: #7f8c8d;
  text-align: center;
  margin-bottom: 50px;
}
</style>
