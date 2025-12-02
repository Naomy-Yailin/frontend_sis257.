<script setup lang="ts">
import type { Presentacion } from '@/models/presentaciones'
import http from '@/plugins/axios'
import Dialog from 'primevue/dialog'
import { computed, ref, watch } from 'vue'
import { InputNumber } from 'primevue'

const ENDPOINT = 'presentaciones'
const props = defineProps({
  mostrar: Boolean,
  presentacion: {
    type: Object as () => Presentacion,
    default: () => ({}) as Presentacion,
  },
  modoEdicion: Boolean,
})
const emit = defineEmits(['guardar', 'close'])

const dialogVisible = computed({
  get: () => props.mostrar,
  set: (value) => {
    if (!value) emit('close')
  },
})

const presentacion = ref<Presentacion>({ ...props.presentacion })
watch(
  () => props.presentacion,
  (newVal) => {
    presentacion.value = { ...newVal }
  },
)

async function handleSave() {
  try {
    const body = {
      imagen: presentacion.value.imagen || '',
      nombre: presentacion.value.nombre,
      precio: Number(presentacion.value.precio),
    }
    if (props.modoEdicion) {
      await http.patch(`${ENDPOINT}/${presentacion.value.id}`, body)
    } else {
      await http.post(ENDPOINT, body)
    }
    emit('guardar')
    presentacion.value = {} as Presentacion
    dialogVisible.value = false
  } catch (error: any) {
    alert(error?.response?.data?.message)
  }
}
</script>

<template>
  <div class="card flex justify-center">
    <Dialog
      v-model:visible="dialogVisible"
      :header="props.modoEdicion ? 'Editar Presentación' : 'Crear Presentación'"
      style="width: 34rem"
    >
      <div class="form">
        <label class="form-label" for="nombre">Nombre</label>
        <input
          id="nombre"
          v-model="presentacion.nombre"
          type="text"
          class="form-input"
          placeholder="Nombre de la presentación"
          autofocus
        />

        <label class="form-label" for="precio">Precio (Bs)</label>
        <InputNumber
          id="precio"
          v-model="presentacion.precio"
          class="form-input"
          :min="0"
          :step="0.1"
          :minFractionDigits="2"
          :maxFractionDigits="2"
          mode="decimal"
          suffix=" bs"
        />

        <label class="form-label" for="imagen">Imagen (URL)</label>
        <input
          id="imagen"
          v-model="presentacion.imagen"
          type="text"
          class="form-input"
          placeholder="https://..."
        />
        <div class="preview" style="margin-top: 8px; text-align: center">
          <img
            :src="presentacion.imagen || '../../assets/images/img-2.png'"
            class="preview-img"
          />
        </div>

        <div class="form-actions">
          <button type="button" class="form-submit secondary" @click="dialogVisible = false">
            Cancelar
          </button>
          <button type="button" class="form-submit" @click="handleSave">Guardar</button>
        </div>
      </div>
    </Dialog>
  </div>
</template>

<style scoped>
.form {
  background: rgba(255, 255, 255, 0.98);
  border-radius: 1rem;
  padding: 1rem 1rem;
  display: flex;
  flex-direction: column;
}

.form-label {
  margin-top: 0.8rem;
  color: #fc95c4;
  font-weight: 600;
  margin-bottom: 0.3rem;
}

.form-input {
  padding: 10px 12px;
  border: 1.5px solid #fc95c4;
  border-radius: 0.5rem;
  color: #333;
  background: #fff;
  font-size: 0.95rem;
  transition: border 0.2s;
  outline: none;
}
.form-input:focus {
  border-color: #fc95c4;
  box-shadow: 0 0 0 4px #fc95c47a;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 14px;
}

.form-submit {
  background: #fc95c4;
  border: none;
  border-radius: 1.2rem;
  color: white;
  padding: 0.6rem 1rem;
  font-weight: 700;
  cursor: pointer;
}
.form-submit.secondary {
  background: #fff;
  color: #fc95c4;
  border: 1.2px solid #fc95c4;
}

.preview-img {
  width: 120px;
  height: 80px;
  object-fit: cover;
  border-radius: 6px;
  border: 1px solid #ffe5ec;
}
</style>
